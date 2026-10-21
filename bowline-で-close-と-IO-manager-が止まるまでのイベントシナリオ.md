2026-10-17 作成、2026-10-21 更新。bowline で、Do53Stub の権威への close が長時間止まる問題を、スレッドごとに、起きる順に説明します。各段階の証拠と、bowline のコードの経路も示します。設計の議論は、別のメモにまとめています（Wiki には未掲載）。GHC の既知の issue（#21969 など）との関係は、[上流（GHC）の issue との関係](#上流ghcの-issue-との関係)にまとめています。

**主な証拠は run9-a1（2026-10-20）です。** shim を入れていない、調査時のままの bowline（86dc7613）で、monitor の `wstats` に close の停止が表示され続ける形の停止を、`wstats`、イベントログ、core の 3 つで、同じ時点について記録しました。run5〜run7 の証拠は、細部（fd 番号ごとの操作、表が汚れる瞬間）を補うものとして残しています。

> この資料の証拠（イベントログ、core、fd の操作の記録など）は、手元に保存しています。本文の `run5/`、`run6/`、`run7-a2/` で始まるファイル名は、その保存場所です。必要なら別途お送りします。
>
> コードへのリンクは、調査した時点のコミット `86dc7613`（bowline。目印のブランチ `claude-fdtrace-202610`）、GHC 9.6.7、Hackage の各ライブラリの版（network 3.2.9.0、network-run 0.6.0、http2-tls 0.5.5、time-manager 0.3.2、recv 0.1.2）に固定しています。ライブラリの行番号は、その版のソースのものです（Hackage のソース表示には行番号のアンカーがないので、リンク先はモジュールのページです）。

## 概要

1. **表が汚れる**：閉じられた直後の fd 番号に、別のスレッド（生き残った DoT の reader）が I/O の待ちを登録しようとして失敗し、待ちの表に、その番号の登録だけが残る。
2. **MVar が失われる**：その番号を再利用したソケットを close すると、`closeFdWith` が表の MVar を取ったまま、返さずに抜ける。
3. **close が止まり、worker も止まる**：同じ bucket の fd を close するスレッド（Do53Stub）が、失われた MVar を永久に待つ。その終わりを待つ q1 と worker も、外からの例外を受けない待ちに入り、止まる。worker が止まると、monitor の `wstats` に、close の停止が表示され続ける（run9-a1 の形）。
   - 止まる順序によっては、worker は先に抜け、`wstats` には何も表示されない。close で止まったスレッドとその親は、表示されないまま残る（run7-a2、run5 の形。[補足](#補足monitor-に停止が見えない順序run7-a2run5)）。
4. **IO manager が止まる**（同時に開いている fd が多いときの展開）：IO manager のスレッドが、失われた MVar を永久に待つ。その manager に待ちを登録しているスレッドは、すべて起こされなくなる（run7-a2）。run9-a1 では起きていない。

---

## 0. 前提：登場する仕組み

### 0.1 I/O の待ちの表

GHC のスレッドがソケットのデータを待つときは、自分でブロックせず、IO manager に「この fd が読めるようになったら起こして」と頼みます。

- **IO manager**：capability（cap）ごとに 1 つ。bowline は `-N4` なので 4 つ（cap 0〜3）。それぞれが、自分の epoll と、自分専用のスレッド（`IOManager on cap N`）を持つ。
- **待ちの表**：各 IO manager が持つ「fd 番号 → 待っているスレッドの一覧」。
  - 表は、fd 番号を 32 で割った余りで、**32 個の bucket に分かれている**。
  - bucket ごとに **MVar**（鍵）が 1 つある。表を読み書きするときは、その bucket の MVar を取り（`takeMVar`）、終わったら返す（`putMVar`）。
  - MVar が返されないと、次にその bucket を使うスレッドは、取れるまで永久に待つ。
- 表のキーは **fd 番号だけ**。ある番号が閉じられて、別のソケットに再利用されても、表は区別しない。

### 0.2 表に触る 3 つの操作

表に触る操作は 3 つです。それぞれの手順①〜⑤と、GHC 9.6.7 の該当箇所を示します（ファイルは `libraries/base/GHC/Event/` の下。[`MVar.hs`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/Control/Concurrent/MVar.hs) だけは `libraries/base/Control/Concurrent/` の下）。

#### 待ちの登録（`threadWaitRead fd`）：読みたいスレッドが行う

| 手順 | 何をするか | コード |
|---|---|---|
| （入口） | `threadWaitRead` → `threadWait`。全体を `mask_`（中断可能な mask）で囲む。今いる cap の manager を選ぶ | [`Thread.hs:96-97`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L96-L97)、[`Thread.hs:157-161`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L157-L161) |
| ① | その fd の bucket の MVar を取る。`withMVar` の中の `takeMVar` | [`Manager.hs:323`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L323)、[`MVar.hs:191-193`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/Control/Concurrent/MVar.hs#L191-L193) |
| ② | **先に表に登録を足す** | [`Manager.hs:324`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L324) |
| ③ | `epoll_ctl(MOD)` を呼ぶ。ENOENT なら `epoll_ctl(ADD)` で入れ直す。それ以外の失敗（EBADF など）は例外 | [`Manager.hs:333`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L333)、[`EPoll.hsc:91-103`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L91-L103) |
| ④ | MVar を返す（`withMVar` の終わり。例外のときも `onException` で返す） | [`MVar.hs:194-195`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/Control/Concurrent/MVar.hs#L194-L195) |
| ⑤ | 起こされるまで眠る（自分専用の MVar `m` を `takeMVar`） | [`Thread.hs:162`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L162) |

#### イベントの配達（`onFdEvent`）：IO manager のスレッドが行う

| 手順 | 何をするか | コード |
|---|---|---|
| ① | `epoll_wait` で、読めるようになった fd を受け取り、fd ごとに `onFdEvent` を呼ぶ | [`Manager.hs:296-301`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L296-L301)、[`EPoll.hsc:108-122`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L108-L122) |
| ② | その fd の bucket の MVar を取る（`withMVar`） | [`Manager.hs:466`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L466) |
| ③ | 登録を取り出す（1 回限りの登録は表から消す。残す登録は入れ直す） | [`Manager.hs:467`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L467) |
| ④ | MVar を返す（`withMVar` の終わり） | [`Manager.hs:466-467`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L466-L467) |
| ⑤ | 待っていたスレッドを起こす（登録のコールバック `putMVar m e`） | [`Manager.hs:468`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L468)、[`Thread.hs:161`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L161) |

#### close（`closeFdWith`）：閉じるスレッドが行う

| 手順 | 何をするか | コード |
|---|---|---|
| ① | **4 つの manager すべての**、その fd の bucket の MVar を取る。`uninterruptibleMask_` の中なので、外からの例外では中断されない | [`Thread.hs:136-137`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L136-L137) |
| ② | 各表から、その番号の登録を消す。登録があった manager の epoll からは `epoll_ctl(DEL)` で外す（失敗は例外） | [`Thread.hs:153`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L153)、[`Manager.hs:443-451`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L443-L451)、[`EPoll.hsc:82-89`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L82-L89)、[`EPoll.hsc:193-195`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L193-L195) |
| ③ | `c_close(fd)`。呼び出し側が渡した close の関数 | [`Thread.hs:154`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L154) |
| ④ | MVar を返す（`finally` の後始末の `finish`） | [`Thread.hs:154`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L154)、[`Thread.hs:120`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L120) |
| ⑤ | 登録していたスレッドを「閉じられた」として起こす（`finish` の `cbApp`） | [`Thread.hs:120`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L120)、[`Manager.hs:452-454`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L452-L454) |

この後のシナリオで鍵になる性質は 2 つです。

- **待ちの登録の③で `epoll_ctl` が失敗すると（例：fd が閉じていて EBADF）、例外で抜け、②で足した登録は消されない**。
  - [`EPoll.hsc:103`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L103) の `throwErrno` で例外になる。
  - 失敗のときに登録を元に戻す `IT.reset`（[`Manager.hs:336`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L336)）は、`modifyFdOnce` が `False` を返したときだけ呼ばれる。例外のときには呼ばれない。
  - MVar は④で返されるので、表の鍵は無事。残るのは、閉じた番号の登録だけ。
- **close の②で `epoll_ctl(DEL)` が失敗すると、例外で抜け、①で取った 4 つの MVar は返されない。③の `c_close` も呼ばれない**。
  - [`Manager.hs:450`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L450) の `modifyFd` → [`EPoll.hsc:195`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/EPoll.hsc#L195) の `throwErrnoIfMinus1_` で例外になる。
  - 例外は [`Thread.hs:153`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L153) で起きる。MVar を返す `finally` は次の行（[`Thread.hs:154`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L154)）にあるので、効かない。

### 0.3 network の受信の手順

network の `recvBuf`（[`Buffer.hsc:151-153`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Buffer.html)、[`Internal.hs:238-240`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Internal.html)）は、次の順に動きます。

1. `Socket` の中の IORef から、fd 番号 N を読む。
2. `c_recv(N)` を呼ぶ。データがあれば返る。
3. データが無ければ（EAGAIN）、`threadWaitRead N` で待ちを登録して眠る。
4. 起こされたら、2. に戻る。**番号は 1. で読んだ N を使い続ける**（IORef は読み直さない）。

network の `close` は、IORef を -1 にしてから `closeFdWith` を呼びます（[`Types.hsc:248-251`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Types.html)）。そのため、close の後に**始まった** recv は、-1 を読んで EBADF で止まります（安全）。危ないのは、close の前に N を読み終えて、2.〜3. の途中にいるスレッドです。

### 0.4 シナリオのスレッドと、bowline / ライブラリの対応

シナリオでは、スレッドを A、B、D、E、F、G と呼びます。それぞれが、どのコードで作られ、どのコードを実行しているかの対応です。ラベルは、tstats やイベントログに出るスレッド名です。

**DoT の 1 本の接続のスレッドの木**（`[bowline]` は bowline のコード、`[lib]` はライブラリのコード）：

```
bw.tls-srv.nn                     [bowline] bowline.hs:163 の TAsync の木の中で、TLS.hs:51 を実行
│  TLS.hs:51  H2.runTLSWithSocket … go                                  [bowline] → [lib] http2-tls
│  http2-tls Server.hs:124  runTCPServerWithSocket                      [lib] http2-tls → network-run
│  network-run TCP/Timeout.hs:86-88  accept ループ → forkConnection      [lib] network-run
│
└─ (forkFinally, Core.hs:300)  ← network-run が接続ごとに作る。bowline の TAsync の木の外
   B: "TCP timeout server"
      network-run TCP/Timeout.hs:92  T.withHandleKillThread             [lib] time-manager にタイマー登録
      http2-tls Server.hs:127-131   handshake、timeoutIOBackend          [lib] http2-tls、tls
      TLS.hs:64-88  go                                                   [bowline]
      │  ├─ (forkIO, TLS.hs:71)  ← bowline が作る。B の木の外
      │  │  A: "bw.tls-reader"
      │  │     TLS.hs:90-96 reader → H2.recv                             [bowline] → [lib]
      │  │     http2-tls IO.hs:61 recv' → IO.hs:105 recvTLS              [lib] http2-tls
      │  │     tls Core.hs:251 recvData                                  [lib] tls
      │  │     recv Recv.hs:22 receive                                   [lib] recv
      │  │     network Buffer.hsc:151 recvBuf → Internal.hs:239          [lib] network
      │  │     GHC Thread.hs:157 threadWaitRead                          [lib] base（GHC）
      │  └─ (withAsync, TLS.hs:87)  ← bowline が作る。B の木の中
      │     "bw.tls-recv" / "bw.tls-send"   Pipeline.hs の receiver / sender   [bowline]
      http2-tls Server.hs:133  bye ctx                                   [lib] http2-tls、tls
      network-run Core.hs:300 finish → Core.hs:235 gcloseWith            [lib] network-run
      network Shutdown.hs:56 gracefulClose → Types.hsc:248 close         [lib] network
      GHC Thread.hs:115 closeFdWith                                      [lib] base（GHC）
```

**対応表**：

| シナリオ | ラベル（例） | 作るコード | 実行するコード（表に触る所まで） |
|---|---|---|---|
| A | `bw.tls-reader` | [bowline] [`TLS.hs:71`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L71)（`TStat.forkIO`） | [bowline] [`TLS.hs:90-96`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L90-L96) → [lib] http2-tls → tls → recv → network `recvBuf` → GHC `threadWaitRead` |
| B | `TCP timeout server` | [lib] network-run [`Core.hs:300`](https://hackage.haskell.org/package/network-run-0.6.0/docs/src/Network.Run.Core.html)（`forkFinally`）。bowline からは [`TLS.hs:51`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L51) の `H2.runTLSWithSocket` 経由 | [lib] time-manager → http2-tls → [bowline] `go`（[`TLS.hs:64-88`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L64-L88)）→ [lib] network-run の後始末 → network `gracefulClose` / `close` → GHC `closeFdWith` |
| W | `bw.worker  NN` | [bowline] [`Pipeline.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/Pipeline.hs) の worker（TAsync の木） | [bowline] [`Norec.hs:41`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L41) `norec` → [`SteppedWait.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs)（q1、q2 を作り、終わり際に残りを `killThread`。[`SteppedWait.hs:238-239`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L238-L239)） |
| Q | `"<名前>" <型>: [(<アドレス>,53),…].q1`（q2 も同じ） | [bowline] [`SteppedWait.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs) の `doFork`（`TStat.forkIO`。W の木の外） | [bowline] [`Norec.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs) `norec_` → [bowline の dnsext-do53] [`Resolve.hs:70`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-do53/DNS/Do53/Resolve.hs#L70) `raceAnyL`（[`Resolve.hs:125`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-do53/DNS/Do53/Resolve.hs#L125)。[`ThreadAsync.hs:39`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-utils/DNS/ThreadAsync.hs#L39) の `withAsyncs` = async の `withAsync`） |
| D、E | `"<名前>" <型>: [(<アドレス>,53)].q1: <tid>.do53-res: <アドレス>` | [bowline] Norec（[`Norec.hs:44`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L44)）が q1/q2 のスレッドを作り、その下で [bowline の dnsext-do53] [`Resolve.hs:70`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-do53/DNS/Do53/Resolve.hs#L70) の `raceAnyL` が、権威のアドレスごとに `do53-res` のスレッドを作る | [bowline] [`Do53Stub.hs:118`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Do53Stub.hs#L118) `bracket open close_` → `:171` `close_` → [bowline] [`SocketClose.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SocketClose.hs) `withClose`（network の `invalidateSocket` を使う）→ GHC `closeFdWith` |
| F、G（例） | `bw.udp-recv` | [bowline] [`UDP.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/UDP.hs)（TAsync） | [bowline] [`UDP.hs:61`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/UDP.hs#L61) `NSB.recvMsg` → [lib] network → GHC `threadWaitRead` |
| F、G（例） | `bw.h2-srv.nn`、`bw.tls-srv.nn` | [bowline] TAsync の木 | [lib] network-run の accept ループ → network `accept` → GHC `threadWaitRead` |
| F、G（例） | `bw.monitor` | [bowline] [`Monitor.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-bowline/bowline/Monitor.hs) | [bowline] [`Monitor.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-bowline/bowline/Monitor.hs) の `hGetLine` → [lib] GHC の Handle → `threadWaitRead` |
| （付録 A） | ラベルなし | [lib] time-manager [`TimeManager.hs:209`](https://hackage.haskell.org/package/time-manager-0.3.2/docs/src/System.TimeManager.html)（TimerManager の中で `forkIO`） | `throwTo B TimeoutThread` |
| （付録 A） | `TimerManager` | [lib] GHC（RTS が起動） | 期限の処理：[bowline] VcTimer（[`Pipeline.hs:572`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/Pipeline.hs#L572)）と、[lib] time-manager（[`TimeManager.hs:130`](https://hackage.haskell.org/package/time-manager-0.3.2/docs/src/System.TimeManager.html)）の両方 |
| IO manager | `IOManager on cap N` | [lib] GHC（RTS が cap ごとに起動） | [lib] GHC [`Manager.hs`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs) の `step`（`epoll_wait` → `onFdEvent`） |

- 表を汚すのは A（bowline が作り、ライブラリ経由で network を呼ぶ）です。
- 表に触って MVar を失うのは D（bowline の Do53Stub）、または B（ライブラリの後始末）です。run5 では D、run6 の fd 53 では次の接続の B でした。
- 止まるのは、E（bowline の Do53Stub、B など）、E の終わりを待つ Q と W、そして IO manager（GHC）です。

### 0.5 monitor の `wstats` に表示される仕組み

`wstats` は、worker ごとの観測点（`WorkerStatOP`）と、その worker の「タスク」の観測点（`BlockingStatOP`）を表示します（[`WorkerStats.hs`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-utils/DNS/WorkerStats.hs)）。

- W は、問い合わせを始めると、Q を作るたびに Q の観測点をタスクに足します（[`SteppedWait.hs:220`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L220)）。Q は、権威のアドレスごとに E の観測点を足します（[`Norec.hs:63`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L63)）。E は、そこに `udp-rslv.recv`、`udp-rslv.close`、`udp-rslv.c_close` などを書きます。
- 終わったスレッドの観測点も、最後の状態（`unblocked`）のまま残ります。
- タスクを消すのは、W が Norec を抜けるときの `bracket_ setThId closeTasks body` の `clearTasks` だけです（[`Norec.hs:41`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L41)、[`Norec.hs:48`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L48)）。
- タスクを表示するのは、W が動いているか、何かで止まっているときだけです。次の要求を待っている W は、「waiting dequeues: N workers」と数が出るだけです（[`WorkerStats.hs:30`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-utils/DNS/WorkerStats.hs#L30)、[`WorkerStats.hs:35`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-utils/DNS/WorkerStats.hs#L35)、[`WorkerStats.hs:47`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-utils/DNS/WorkerStats.hs#L47)）。

つまり、**E の close の停止が `wstats` に出続けるのは、W が Norec から抜けられずにいる間だけ**です。W が先に抜けると、E が止まっていても、`wstats` には何も出ません。

---

## シナリオ 1：表が汚れる

### 登場するスレッド

| | スレッド | bowline での正体 |
|---|---|---|
| A | 受信するスレッド | DoT の `bw.tls-reader`（[`TLS.hs:71`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L71) で `forkIO`。[`TLS.hs:94`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L94) で `H2.recv` → TLS → network の `recvBuf`） |
| B | close するスレッド | DoT の接続スレッド（`TCP timeout server`）。network-run の後始末の `gracefulClose` → `close`（[`Core.hs:300`](https://hackage.haskell.org/package/network-run-0.6.0/docs/src/Network.Run.Core.html)、[`Shutdown.hs:56-57`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Shutdown.html)） |

Timeout の例外（付録 A）は、このシナリオの前段に効いています。本来、B は close の前に A を止めます（[`TLS.hs:71`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L71) の `killThread`）。それが打ち切られて、A が生き残ったまま、B が close に進むことが、このシナリオの出発点です。

### イベントの順序

| # | スレッド | すること | fd 番号 N と表の状態 |
|---|---|---|---|
| 1 | A | 最後の問い合わせの後、次のデータを待つ：IORef から番号 N を読み、`c_recv(N)` → EAGAIN → `threadWaitRead N`。今いる cap の manager（k）の表に登録して眠る | 表 k に「N を A が待つ」 |
| 2 | B | 30 秒のアイドル。VcTimer で tls-recv / tls-send が終わり、[`TLS.hs:71`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L71) の後始末で `killThread A` に入る。その待ちの間に、time-manager の `TimeoutThread` が B に届き、**`killThread` が打ち切られる**（付録 A） | **A は眠ったまま生き残る** |
| 3 | B | network-run の後始末で `gracefulClose`（[`Shutdown.hs:56-57`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Shutdown.html)）：`shutdown(SHUT_WR)` で FIN を送り、相手の FIN かデータを最大 5 秒待つ（[`Shutdown.hs:94-111`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Shutdown.html)）。STM の待ちを、今いる cap の manager（j）の表に登録 | 表 k に A、表 j に B。**同じ N に 2 つの待ち** |
| 4 | （クライアント） | データを送ってくる（今回の負荷では、30〜33 秒黙った後の次の問い合わせ。実際のクライアントでは、タイムアウト間際の新しい問い合わせや、TLS の close_notify など） | |
| 5 | IO manager k、j | それぞれの表から A と B の登録を取り出して消し、**A と B の両方を起こす** | **N を待っている登録は、どの表にも無くなる** |
| 6 | B | データを `recvBufNoWait` で読み捨てる（[`Shutdown.hs:111`](https://hackage.haskell.org/package/network-3.2.9.0/docs/src/Network.Socket.Shutdown.html)） | 受信バッファは空 |
| 7 | A | 起きて `c_recv(N)` → **EAGAIN**（データは B が読み捨てた）。A が先に読んだ場合も、A はそのデータを処理した後の次の `c_recv(N)` で EAGAIN になり、同じく手順 9 に進む | |
| 8 | **B** | **`close`**：IORef を -1 にして `closeFdWith` に入る。4 つの manager の bucket（N mod 32）の MVar を取り、各表から N の登録を消そうとする。**A は今、登録していないので、消すものも起こす相手もない**。`c_close(N)`、MVar を返す | **N は閉じた番号** |
| 9 | **A** | **`threadWaitRead N`**（手順 1 で読んだ N をそのまま使う）。今いる cap の manager（k'）の bucket の MVar を取る（B が手順 8 で握っている間は、その後ろで待つ）。取れたら、**表 k' に「N を A が待つ」を足す** | 表 k' に N の登録 |
| 10 | A | `epoll_ctl(k', MOD/ADD, N)` → **EBADF**（N は閉じている）→ 例外で抜ける。**足した登録は消されない** | |
| 11 | A | 例外で終わる（stderr に `modifyFdOnce: invalid argument (Bad file descriptor)`） | **表 k' に、閉じた番号 N の登録が残る（汚れ）** |

ポイント：

- B の close（手順 8）は、「その時点で登録しているスレッド」しか起こさない。A は、手順 5 で登録が消えてから、手順 9 で登録し直すまでの間にいたので、close に守られなかった。
- この隙間ができるのは、手順 4 でデータが届き、A と B が同時に起こされたためです。相手が FIN だけを送った場合は、手順 7 の `c_recv(N)` が 0（EOF）を返し、A は普通に終わるので、表は汚れません。
- A が生き残っていなければ（手順 2 で `killThread` が届いていれば）、手順 4 以降に A は存在せず、表は汚れない。

### 実際の記録：A が B の close の後ろに並んで待っていた例

run6 の fd 53（shim あり）、run7-a2 の reader 266472（shim なし）では、手順 9 で、A が「B が手順 8 で握っている MVar」の後ろに並んで待っていたことが、イベントログに残っています。

run7-a2（shim なし。`run7-a2/ev-survivor-266472.txt`）：

```
14:19:05.204287  B (266471)  stop: blocked on throwTo   ← 手順 2（killThread A の待ち）
14:19:05.204289  B           run                        ← 2 µs 後に再開。killThread は打ち切り
   … 約 3 秒、B は gracefulClose で待つ（手順 3）
14:19:08.109179  B           wakeup        ← データ到着（手順 4〜5）
14:19:08.109182  A (266472)  wakeup
14:19:08.109222  B           run           ← 手順 6、8 へ
14:19:08.109230  A           run           ← 手順 7
14:19:08.109286  A           stop: blocked on MVar   ← 手順 9：B が握っている MVar を待つ
14:19:08.109325  A           wakeup        ← B が MVar を返した（手順 8 の終わり）
14:19:08.109332  B           stop: finished
14:19:08.109439  A           stop: finished ← 手順 10〜11（EBADF で終わる）
```

run9-a1（shim なし）でも、イベントログ全体を走査すると、DoT の reader が接続スレッドより後まで生き残った例が 17 件あり、どれも接続スレッドの `blocked on throwTo` の後でした（`run9-a1/evscan.txt`）。stderr には、表の汚れ（`modifyFdOnce` の EBADF）が 1 件ありました。shim がないので、どの生き残りが、どの番号を汚したかまでは特定できません。

run6 の fd 53（shim あり）では、同じ並びに加えて、fd の操作も記録されています（`run6/fdtrace.log`）。

```
1792206361.528977 fd=53 EPCTL epfd=9 op=MOD …                  "TCP timeout server"   ← 手順 3（gracefulClose の待ち。12:06:01.529）
1792206363.209665 fd=53 CLOSE res=0 …                         "TCP timeout server"   ← 手順 8（12:06:03.209665）
1792206363.209696 fd=53 EPCTL epfd=5 op=MOD … err=EBADF        "bw.tls-reader"        ← 手順 10（31 µs 後）
```

---

## シナリオ 2：汚れた表で MVar が失われる

### 登場するスレッド

| | スレッド | bowline での正体 |
|---|---|---|
| D | 番号 N を再利用するスレッド | 例：Do53Stub の worker の孫（[`Do53Stub.hs:118`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Do53Stub.hs#L118) `bracket open close_`） |

### イベントの順序

| # | スレッド | すること | 状態 |
|---|---|---|---|
| 1 | （シナリオ 1 の結果） | | 表 k' に、閉じた番号 N の登録が残っている |
| 2 | D | `socket()`：Linux は空いている最小の番号を返すので、**N が再利用される** | N は D の新しいソケット。epoll k' には入っていない |
| 3 | D | 問い合わせを送り、応答を受け取る。**manager k' には待ちを登録しない**（応答が先に届いていた、別の cap にいた、接続を拒否されてすぐ失敗した、など） | 表 k' の N の登録は、A の古いもののまま |
| 4 | D | `close`（[`Do53Stub.hs:171`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Do53Stub.hs#L171) → `closeFdWith`）。4 つの manager の bucket（N mod 32）の MVar を取る（`uninterruptibleMask_` の中） | **MVar は D が持つ** |
| 5 | D | manager k' の表に N の登録がある（A の古いもの）→ `epoll_ctl(k', DEL, N)` | |
| 6 | D | epoll k' に N は登録されていない → **ENOENT** → 例外 | |
| 7 | D | 例外が、MVar を返す処理の外で起きるので、**4 つの MVar は返されないまま、D は抜ける**。`c_close(N)` も呼ばれない | **4 つの manager の bucket（N mod 32）の MVar が、空のまま失われる**。fd N は開いたまま残る |
| 8 | D | 例外は Do53Stub の `tryDNS` が `NetworkFailure` に変える。info レベルのログには出ない | |

D が manager k' に待ちを登録していた場合（手順 3）は、N が epoll k' に入るので、手順 5 の `DEL` は成功し、A の古い登録も一緒に消えます。この場合、汚れは害なく消えます。

### 実際の記録

run5 の fd 106（shim と strace の両方で記録。`run5/fdtrace.log`、`run5/strace.log`）：

```
…342.617552 fd=106 CLOSE …                                     "TCP timeout server"   ← シナリオ 1 の手順 8（B）
…342.617701 fd=106 EPCTL epfd=16 op=MOD … err=EBADF             "bw.tls-reader"        ← シナリオ 1 の手順 10（A）
…342.666019 fd=106 SOCKET type=2 …   "a26cf8ab.refuse.test." A                          ← 手順 2（D：49 ms 後に再利用）
…342.666042 fd=106 CONNECT port=5301
…342.666179 fd=106 EPCTL epfd=16 op=DEL … err=ENOENT    "a26cf8ab.refuse.test." A      ← 手順 5〜6
```

汚れた manager（epfd=16）と、`DEL` に失敗した manager が一致しています。D（Do53Stub の UDP）は、接続を拒否されるポートへの問い合わせで、一度も待ちを登録していません。

run9-a1（shim なし）では、MVar を失った close そのものは記録していません。結果だけが core に残っています。4 つの表すべてで、bucket 16 の MVar が空でした（[付録 C.0](#c0-run9-a1worker-も止まる形の停止shim-なし)）。

---

## シナリオ 3：close が止まり、worker も止まる（主な証拠：run9-a1）

### 登場するスレッド

| | スレッド | bowline での正体 |
|---|---|---|
| W | worker | `bw.worker  NN`。Norec（[`Norec.hs:41`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Norec.hs#L41)）→ `steppedWait` で Q を作る。0.5 秒ごとに次の Q（q2）を作り、答えが出たら、終わり際の処理で残りの Q を `killThread` する（[`SteppedWait.hs:235`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L235)、[`SteppedWait.hs:238-239`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L238-L239)） |
| Q | q1（q2） | `"<名前>" <型>: [(<アドレス>,53),…].q1`。`raceAnyL`（[`Resolve.hs:70`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-do53/DNS/Do53/Resolve.hs#L70)、[`Resolve.hs:125`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-do53/DNS/Do53/Resolve.hs#L125)）で、権威のアドレスごとに子（E′、E）を作る。最初の答えを取ったら、後始末で残りの子を async の `uninterruptibleCancel` で取り消し、**その終わりを待つ**。この待ちの間、Q は外からの例外を受けない |
| E′ | Q の子 | `do53-res`。先に答えを受け取る |
| E | Q の子 | `do53-res`。Do53Stub（[`Do53Stub.hs:118`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Do53Stub.hs#L118) `bracket open close_`）。fd 番号 M が、M mod 32 = B |

### イベントの順序

| # | スレッド | すること | 状態 |
|---|---|---|---|
| 1 | （シナリオ 2 の結果） | | 4 つの manager の bucket B の MVar が空 |
| 2 | Q | 2 つの子 E′ と E を作る。どちらも問い合わせを送り、応答を待つ | |
| 3 | E′ | 答えを受け取り、自分のソケット（bucket は B 以外）を閉じて終わる | |
| 4 | Q | 最初の答えを取ったので、後始末で E を `uninterruptibleCancel`。E に例外を投げ、E の終わりを待つ | **Q は外からの例外を受けない** |
| 5 | E | 応答を待っていたので（中断可能）、例外を受ける。`bracket` の後始末で `close`（[`Do53Stub.hs:171`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/Do53Stub.hs#L171)、wstats の観測点 `udp-rslv.close`）→ `closeFdWith` | |
| 6 | E | `uninterruptibleMask_` の中で、bucket B の MVar を取ろうとする（[`Thread.hs:136-137`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L136-L137)） | **MVar は空。永久に待つ**。`udp-rslv.c_close` には達しない |
| 7 | Q | E の終わりを待ち続ける | **永久に待つ** |
| 8 | W | Q が 0.5 秒で終わらないので、次の Q（q2）を作る。q2 の答えが出る | |
| 9 | W | 終わり際の処理で、Q を `killThread`。Q は外からの例外を受けないので、届かない | **W も永久に待つ** |
| 10 | W | Norec から抜けられないので、`clearTasks` が呼ばれない | **monitor の `wstats` に、W、Q、E の行が表示され続ける**（0.5） |

ポイント：

- E、Q、W は終了していません。**ブロックしたまま**残ります。CPU は使いません。
- fd M は閉じられずに残ります。
- **close が止まるのは、fd 番号の bucket が B のときだけ**です。番号がおおむね均等に散らばっていれば、close 1 回あたり約 1/32 の確率で止まります。
- 手順 4〜5 で E を close に向かわせるものは、Q の取り消しに限りません。E 自身の応答のタイムアウト（Do53Stub の `timeout`）や、応答を正常に受け取った後の close でも、E は手順 6 で止まります。
- 止まった W の分だけ、使える worker が減ります。ほかの worker は動き続けるので、問い合わせの解決は続きます。

同じ bucket の fd で**受信を待つ**スレッドは、どうなるか：

- 待ちの登録（0.2 の待ちの登録の①）でも、bucket B の MVar を取ろうとして待ちます（[`Manager.hs:323`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs#L323) の `withMVar` → [`MVar.hs:193`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/Control/Concurrent/MVar.hs#L193) の `takeMVar`）。
- ただし、こちらは中断可能な待ちなので、取り消しやタイムアウトの例外で抜けます。そのため、「recv の停止」としては見えません。
  - 登録の全体は `threadWait` の `mask_`（[`Thread.hs:158`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L158)）、`withMVar` の `mask`（[`MVar.hs:192`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/Control/Concurrent/MVar.hs#L192)）の中にあります。どちらも中断可能な mask です。
  - 中断可能な mask の中でも、**ブロックする `takeMVar` は、例外を受け取れる「中断可能な操作」**です。そのため、空の MVar で待っている間に例外が届くと、そこで抜けます。MVar はまだ取っていないので、返す必要もありません。
  - close の①（[`Thread.hs:136`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Thread.hs#L136)）は `uninterruptibleMask_` なので、同じ `takeMVar` でも例外を受け取りません。違いは、この mask の種類だけです。
- 抜けた後、bracket の後始末で close（手順 5）に進み、そこで止まります。

観測された「close の停止は多数、recv の停止は無し」は、この違いによるものです。

### 実際の記録（run9-a1、shim なし、2026-10-20）

負荷を軽くして（DoT のタイマーの競合 12 本、UDP 4 本、DoH 2 本）、開始から約 12 分で、この形になりました。

**イベントログ**（`python3 -I evshow.py run9-stuck`）：

| 時刻（10:43） | スレッド | 出来事 | 手順 |
|---|---|---|---|
| 56.745632 | Q（54538） | 動き出し、子 E′（54539、172.64.33.208）と E（54540、173.245.59.208）を作る | 2 |
| 56.746065 / 56.746390 | E′ / E | 応答を待つ（blocked on MVar） | 2 |
| 56.753003 | E′ | 答えを受け取り、ソケット（fd 79、bucket 15）を閉じて終わる | 3 |
| 56.753017 | Q | E を取り消す（blocked on throwTo） | 4 |
| 56.753036 | E | 例外を受けて起きる | 5 |
| 56.753043 | E | `closeFdWith` で、bucket 16 の MVar を待つ（blocked on MVar）。**以後動かない** | 6 |
| 56.753054 | Q | E の終わりを待つ（blocked in STM）。**以後動かない** | 7 |
| 57.245940〜57.253975 | W（114）、q2（54768） | W が q2 を作り、q2 が答えて終わる | 8 |
| 57.254017 | W | Q を `killThread`（blocked on throwTo）。**以後動かない** | 9 |

**core**（gcore、10:46:00。`python3 -I coreshow.py run9`）：

| スレッド | 状態 |
|---|---|
| W（tid 114、`bw.worker  75`） | `BlockedOnMsgThrowTo`。`MessageThrowTo` の相手は Q（54538）。スタックは `steppedWaitLoop` → `killThread` |
| Q（54538） | `BlockedOnSTM`。async の `uninterruptibleCancel` の中の、E の終わりの待ち（`raceAny` の後始末） |
| E（54540） | `BlockedOnMVar`。`bracket` の後始末 → `closeFdWith` の `takeMVar`。待っている MVar は、表 0 の bucket 16 |

ヒープの EventManager の表は、**4 つすべてで、空の MVar が bucket 16 だけ**でした。E の fd 80 は、80 mod 32 = 16 です（[付録 C.0](#c0-run9-a1worker-も止まる形の停止shim-なし)）。

**monitor**（`run9-a1/w-104559.txt`。`snap/` に 10 秒ごとの記録）：

```
workers: 75:  123.0s:  blocking: tid 114: UDP: "8501accf.example.org." HTTPS IN: killThread: stepped-wait: ThreadId 114 (bw.worker  75) -> ThreadId 54538 (… .q1)
workers:        123.5s:  blocking: tid 54538: I/O: "8501accf.example.org." A: [(172.64.33.208,53),(173.245.59.208,53)].q1
workers:        123.5s: unblocked: tid 54539: I/O: udp-rslv.close.<socket: 79>, bn: 15: 172.64.33.208#53/UDP
workers:        123.5s: unblocked: tid 54539: I/O: udp-rslv.c_close.fd: 79, bn: 15: 172.64.33.208#53/UDP
workers:        123.5s:  blocking: tid 54540: I/O: udp-rslv.close.<socket: 80>, bn: 16: 173.245.59.208#53/UDP
workers:        123.0s: unblocked: tid 54768: I/O: "8501accf.example.org." A: [(172.64.33.208,53),(173.245.59.208,53)].q2
  …（q2 の子 2 つも、close と c_close を終えた unblocked）
```

- E の `udp-rslv.close` の `blocking` は、10 秒ごとの記録で 6.2 秒（10:44:02）から 122.8 秒（10:45:59）まで増え続け、core の後も 125.2 秒で残っていました。`c_close` の行は出ません。
- q2 とその子の行が `unblocked` のまま残っているのは、q2 は終わっているが、W が Norec から抜けられないので、タスクが消されないためです（0.5）。
- この間、ほかの worker は動き、IO manager も止まっていません（`summary.txt` の `iomgr-blocked=none`）。

### 補足：monitor に停止が見えない順序（run7-a2、run5）

同じ「E の close が止まる」でも、W と Q のどちらが先に動くかで、W が止まるかどうかと、monitor の見え方が変わります。**どちらの順序でも、close で止まったスレッドは回復しません。** 違うのは、`wstats` に表示されるかどうかだけです。

| | 手順 4 で Q を動かすもの | その後 | monitor の `wstats` |
|---|---|---|---|
| run9-a1 | E′ の答え。Q は通常の終わり方で E を取り消し、外からの例外を受けない待ちに入る | 後から来た W の `killThread` が Q に届かず、W も止まる | W、Q、E の行が残る |
| run7-a2、run5 | W の `killThread`。Q はまだ中断可能な待ち（`raceAnyL` の STM の待ち）にいる | `killThread` はすぐ届き、W は Norec を抜けて `clearTasks` する。Q は、例外の後始末で E を取り消し、E がそこで close に入って止まる | **何も出ない**。W は次の要求を待つ（「waiting dequeues」に数えられるだけ） |

run7-a2 では、問い合わせ先が `127.0.0.1:5302`（応答するサーバがない）と `127.0.0.1:5300` でした。片方はすぐ失敗し、もう片方は応答が遅かったので、Q が答えを取る前に、W の `killThread` が届きました。

run7-a2 のイベントログ（`python3 -I evshow.py run7-hidden`）：

| 時刻（14:19） | スレッド | 出来事 |
|---|---|---|
| 07.224061 | W（tid 75） | Q（287627）を作る。Q は子 287628（:5302）と 287629（:5300）を作る（子はアドレスの並びの順に作られる） |
| 07.224411 | 287628 | すぐ失敗して終わる |
| 08.225299 | W | 終わり際の処理で Q を `killThread`（blocked on throwTo） |
| 08.225306 | Q | 例外を受けて起き、後始末で 287629 を取り消す（blocked on throwTo） |
| 08.225336 | 287629 | 例外を受け、`closeFdWith` で bucket 7 の MVar を待つ。**以後動かない** |
| 08.225351 | W | `killThread` が終わり、先に進む。**W は止まらない** |
| 08.225366 | Q | 287629 の終わりを待つ（blocked in STM）。**以後動かない** |

#### 止まり続けるスレッド

W は止まりませんが、次のスレッドが、終了しないまま残り続けます。どれも CPU は使いません。

| run | スレッド | core での状態 | 止まっている場所 | 外から止められるか | 見える場所 |
|---|---|---|---|---|---|
| run7-a2 | E（287629、`….q1: 287627.do53-res: 127.0.0.1`） | `BlockedOnMVar` | `bracket` の後始末 → `closeFdWith` の `takeMVar`（bucket 7）。`c_close` の手前 | いいえ（`uninterruptibleMask_` の中） | `tstats`：`…q1: 287627.do53-res: 127.0.0.1: 287629: ThreadBlocked BlockedOnMVar` |
| run7-a2 | Q（287627、`….q1`） | `BlockedOnSTM` | `raceAny` の後始末の async の `uninterruptibleCancel` で、E の終わりを待つ | いいえ（uninterruptible な mask の中） | `tstats`：`…q1: 287627: ThreadBlocked BlockedOnSTM` |
| run5 | q1（1314072、`"04985769.office.com." TXT: [(13.107.236.5,53)].q1`） | `BlockedOnMVar` | 権威のアドレスが 1 つなので子を作らず、q1 自身が Do53Stub を実行していた。`tryDNS` → `bracket` の後始末 → `closeFdWith` の `takeMVar` | いいえ | `tstats`：`…q1: 1314072: ThreadBlocked BlockedOnMVar` |
| run5 | Do53Stub の `timeout` のスレッド（1314780、ラベルなし） | `BlockedOnMsgThrowTo` | q1 に `Timeout` を投げようとして、届かないまま待つ（[付録 C.4](#c4-timeout-が-close-の停止から抜けられないrun5shim-ありシナリオ-3-の補足)） | 投げる側なので、投げる相手が止まっている限り終わらない | ラベルがないので `tstats` には出ない。core でだけ見える |

- 止まったスレッドが持つ fd も、閉じられずに残ります（run7-a2 で開いたまま残った bucket 7 の fd：39、71、103、135。`fd-141948.txt`）。
- `tstats` には止まってからの時間が出ないので、同じ tid が何回取っても `BlockedOnMVar` / `BlockedOnSTM` のまま残っているかで判断します。
- W は止まらないので、使える worker は減りません。止まったスレッドと fd が、表示されないまま溜まっていきます。

この run の記録との対応：

- run7-a2 の core（`run7-a2/core-analysis/tsos.txt`）：`BlockedOnMsgThrowTo` のスレッドは 1 本もなく、W が止まっていないことと合います。
- run7-a2 の monitor（`run7-a2/w-141948.txt`）：「workers: waiting dequeues: 128 workers」だけで、`blocking` の行はありませんでした。見張りの `long-close`（2 秒以上の close の `blocking`）も、最後まで 0 でした。
- run5 の monitor（`run5/w-stuck.txt`）：同じく `blocking` の行はありませんでした。run5 にはイベントログがないので、順序は直接は見ていません。W が止まっていない（`BlockedOnMsgThrowTo` は `timeout` のスレッドの 1 本だけ）ことから、run7-a2 と同じ順序だったと考えています。

---

## シナリオ 4：IO manager が止まる（主な証拠：run7-a2）

**同時に開いている fd が多いときの展開です。** run9-a1 では起きていません。IO manager が止まるのは、MVar が失われた時点で、bucket B に待ちを登録済みの fd があり、その fd にイベントが来たときだけです。run7-a2 は、DoT の接続を数十本保つ重い負荷だったので、ほぼ必ず該当する fd があり、最初の close の停止から約 0.2 秒で IO manager が止まりました。

### 「止まる」の意味

IO manager のスレッド（`IOManager on cap N`）は**終了しません**。**ブロックしたまま（`BlockedOnMVar`）**、二度と動かなくなります。

IO manager のスレッドは、次のループを 1 本のスレッドで回しています（[`Manager.hs`](https://github.com/ghc/ghc/blob/ghc-9.6.7-release/libraries/base/GHC/Event/Manager.hs) の `step`）。

```
loop:
  epoll_wait で、読めるようになった fd の一覧を受け取る
  一覧の fd ごとに onFdEvent:
      その fd の bucket の MVar を取る → 登録を取り出す → MVar を返す → 待っていたスレッドを起こす
  loop に戻る
```

1 つの `onFdEvent` が MVar を取れずに止まると、このループ全体が止まります。

### 登場するスレッド

| | スレッド | 役割 |
|---|---|---|
| F | bucket B の fd X で、受信を待っていたスレッド | MVar が失われる**前に**、manager k に待ちを登録していた（例：DoT の reader、受け口のスレッド） |
| IO manager k | cap k の IO manager | |
| G | manager k に待ちを登録している、ほかのスレッド | fd の bucket は問わない |

### イベントの順序

| # | スレッド | すること | 状態 |
|---|---|---|---|
| 1 | F | （MVar が失われる前に）fd X（X mod 32 = B）で `threadWaitRead`。表 k の bucket B に登録し、epoll k に X を入れて眠る | |
| 2 | （シナリオ 2） | bucket B の MVar が、4 つの manager すべてで失われる | |
| 3 | （相手） | X にデータが届く | |
| 4 | IO manager k | `epoll_wait` が X を返す → `onFdEvent X` → bucket B の MVar を取ろうとする | **MVar は空。永久に待つ** |
| 5 | IO manager k | ループが止まる。**`epoll_wait` を二度と呼ばない** | |
| 6 | G | 自分の fd（どの bucket でも）にデータが届いても、manager k は `epoll_wait` を回していないので、**誰も起こさない** | G は眠ったまま |

ポイント：

- シナリオ 3 は「bucket B の fd だけ」が影響を受けますが、シナリオ 4 では、**その manager に待ちを登録した、すべての fd** が影響を受けます。
- どの manager が止まるかは、「MVar が失われる前に bucket B の fd の待ちを登録していて、その後にイベントが来たかどうか」で決まります。
- 止まった manager の cap にいたスレッドが、待ちに入ると、その manager に登録するので、起こされなくなります。生きている manager の cap にいたスレッドは、普通に動きます。

### 実際の記録（run7-a2、shim なし）

| 時刻 | 出来事 | 証拠 |
|---|---|---|
| 14:19:08.225336 | Do53Stub の孫 287629 が close で止まる（シナリオ 3） | eventlog、core |
| 14:19:08.446601 | `IOManager on cap 3` が止まる | eventlog（`evscan.txt`） |
| 14:19:08.454073 | `bw.udp-recv`（cap 3）が待ちに入り、以後起こされない | eventlog |
| 14:19:12.294230 | `IOManager on cap 1` が止まる | eventlog |

core（14:19:48）：

- `IOManager on cap 3` と `cap 1` が、それぞれ表 3 と表 1 の bucket 7 の MVar で `onFdEvent` → `takeMVar` のまま（`buckets.txt`、`tsos.txt`）。
- 止まった cap 3 にいた受け口のスレッドだけが止まり、cap 0 の受け口は動いていた（`tsocap.txt`）。

| スレッド | cap | 停止後の様子 |
|---|---|---|
| `bw.udp-recv`（UDP 1053） | 3 | 受信キューに 212,160 バイトが溜まったまま |
| `bw.h2-srv.nn`（DoH 1443 の accept） | 3 | backlog 22 本が溜まったまま |
| `bw.tls-srv.nn`（DoT 1853 の accept） | 3 | backlog 42 本が溜まったまま |
| `bw.tcp-srv.nn`（TCP 1053 の accept） | 0 | 正常（backlog 0） |
| `bw.h2c-srv.nn`（h2c 1080 の accept） | 0 | 正常（backlog 0） |

monitor：

- 接続してすぐ送ると応答し、1 秒待ってから送ると、6 回中 5 回応答しなかった。
- 待たずに読める場合は動き、待ちを止まった manager に登録すると起こされない、という手順 6 のとおりの振る舞いです。

---

## 上流（GHC）の issue との関係

2026-10-19 時点の状況です。GitLab の公開 API で確認しました。

### 対応する issue と MR

| 番号 | 内容 | 状態 |
|---|---|---|
| [#21969](https://gitlab.haskell.org/ghc/ghc/-/work_items/21969) | 「Application locks up after getting `epollControl: does not exist` error」。2022-08 報告、GHC 9.0.2 / 8.10.7 | open（P::high） |
| [!10643](https://gitlab.haskell.org/ghc/ghc/-/merge_requests/10643) | `registerFd_` で backend が例外を出したら、表への登録を元に戻す（`undoRegistration`） | 2024-10 に merge。**GHC 9.14.1 以降**。9.6.7〜9.12.3 には入っていない |
| [!16703](https://gitlab.haskell.org/ghc/ghc/-/merge_requests/16703) | 「Fix the IO manager lock-up of #21969」。`closeFdWith` が例外のときも MVar を返す、`closeFd_` が backend の失敗を無視する、など | open。target は master。バックポートのラベルなし |
| [!16705](https://gitlab.haskell.org/ghc/ghc/-/merge_requests/16705)（#27821） | Darwin で、`registerFd_` が常に backend に伝える | open（承認済み） |
| [#27801](https://gitlab.haskell.org/ghc/ghc/-/work_items/27801) | `threadWaitRead` と、並行する close の振る舞いが仕様として決まっていない | open |
| [!16709](https://gitlab.haskell.org/ghc/ghc/-/merge_requests/16709) | `threadWaitRead` の Haddock を、「待っている fd を閉じてはいけない」という義務に書き直す | open |
| [CLC #449](https://github.com/haskell/core-libraries-committee/issues/449) | `closeFdWith` を非推奨にし、廃止する提案 | 審議中（2026-10-02 提出） |

### この文書のシナリオとの対応

| この文書 | 上流での記述 |
|---|---|
| シナリオ 1：表が汚れる | #21969 の本文。登録で `modifyFdOnce` が EBADF の例外を出し、表に登録が残る。再現プログラムの出力 `modifyFdOnce: invalid argument (Bad file descriptor)` は、bowline の stderr の文字列と同じ。!10643 で修正（9.14.1 以降） |
| シナリオ 2：MVar が失われる | #21969 の本文。再利用された番号の close で `epollControl: does not exist`（ENOENT）が出て、`putMVar` が飛ばされる |
| シナリオ 3：close が止まり、worker も止まる | #21969 の本文には明記がない（「lock up する」とだけある）。!16703 の説明に明記されている：後の `closeFdWith` が `uninterruptibleMask_` の中の `takeMVar` で止まり、`killThread` にも `timeout` にも反応しなくなる |
| シナリオ 4：IO manager が止まる | 明記なし。!16703 の 4 点目（`selectCallbacks` の例外で、その cap の EventManager が終了する）は、別の形。今回は、`onFdEvent` の `takeMVar` でブロックしたまま残る形だった |
| 起点：生き残った reader が、閉じた fd 番号を使う | #27801 で dcoutts が指摘した、network の `invalidateSocket` と `withFdSocket` の競合（close の前に番号を読み、close の後で使う）。CLC #449 は network 3.2.9.0 をこの例に挙げ、「再利用されたソケットへの誤った読み書き」が起きうると書いている。付録 C.5 の混線（netlink のソケットを読んだ件）は、その実際の観測例 |

### 修正が入った GHC で、何が変わるか

| | GHC 9.6.7（bowline） | !10643（9.14.1 以降） | ＋ !16703 | `closeFdWith` の廃止（CLC #449 の最終形） |
|---|---|---|---|---|
| 起点（reader が閉じた番号を使う） | 起きる | 起きる | 起きる | 起きる |
| シナリオ 1〜4（close と IO manager の停止） | 起きる | 1 が起きないので、断たれる | 2〜4 も起きない | 起きない |
| 混線（再利用された番号の読み書き） | 起きる | 起きる | 起きる | 起きる |
| 閉じた fd の待ちが、永久に起こされない | 起きにくい（`closeFdWith` が起こす） | 同左 | 同左 | 起きうる（epoll は通知しない） |

- この部分は、GHC に付属する base / ghc-internal の中にあるので、GHC を上げないと修正は入らない。
- GHC の修正の有無に関係なく、起点は bowline 側の構造の問題であり、bowline 側の修正（fd の利用者を、閉じる側の木の中に置き、取り消してから閉じる）が必要。

---

## 付録 A：A（DoT の reader）が生き残る理由

| # | スレッド | すること |
|---|---|---|
| 1 | （30 秒前） | 最後の応答の送信で、2 つのタイマーが同時に延長される。bowline の VcTimer（[`TLS.hs:72`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L72)）と、network-run の time-manager（[`TCP/Timeout.hs:92`](https://hackage.haskell.org/package/network-run-0.6.0/docs/src/Network.Run.TCP.Timeout.html)） |
| 2 | TimerManager | 30 秒後、同じ周回で両方の期限を処理する |
| 3 | （VcTimer の処理） | tls-recv / tls-send が普通に終わる → B は [`TLS.hs:71`](https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/TLS.hs#L71) の `bracket` の後始末で `killThread A` を呼ぶ |
| 4 | （time-manager の処理） | 新しいスレッドを作り、B に `TimeoutThread` を投げる（[`TimeManager.hs:209`](https://hackage.haskell.org/package/time-manager-0.3.2/docs/src/System.TimeManager.html)） |
| 5 | B | `killThread A`（= `throwTo`）は、A に届くまで待つ。**この待ちは中断可能** |
| 6 | B | 待っている間に `TimeoutThread` が届き、`killThread` が打ち切られる。**A には何も届かない** |
| 7 | B | `TimeoutThread` は [`TimeManager.hs:118`](https://hackage.haskell.org/package/time-manager-0.3.2/docs/src/System.TimeManager.html) で握りつぶされ、B は `gracefulClose` → close へ進む（シナリオ 1 の手順 3） |

イベントログの例（run6 の fd 53）：

```
12:06:01.528793  TimerManager       run
12:06:01.528819  TimerManager       create 206531          ← 手順 4
12:06:01.528894  B (186272)         stop: blocked on throwTo   ← 手順 5
12:06:01.528897  206531             wakeup             ← 手順 6（TimeoutThread が B に届いた）
12:06:01.528902  B                  run                ← 8 µs 後に B が再開
```

run7-a2（shim なし）では、イベントログ全体を走査し、DoT の reader 567 本のうち 30 本が、接続スレッドより後まで生き残っていました。すべて、接続スレッドの `blocked on throwTo` の後に起きていました（`run7-a2/evscan.txt`）。

## 付録 B：証拠のファイル

| run | 条件 | 主なファイル |
|---|---|---|
| run5 | shim + strace | `fdtrace.log`、`strace.log`（fd 106 のシナリオ 1〜2）、`core.753419`、`core-analysis/` |
| run6 | shim + eventlog | `fdtrace.log`、`ev-fd53-taint.txt`、`ev-fd39.txt`、`ANALYSIS*.md`、`bowline.err` |
| **run9-a1** | **shim なし**、eventlog のみ。軽い負荷。**worker も止まり、monitor に残る形**（主な証拠） | `ANALYSIS.md`、`w-104559.txt`、`w-after-core.txt`、`snap/`（10 秒ごとの `wstats` / `tstats`）、`bowline.eventlog`、`evscan.txt`、`core.3645522`、`core-analysis/`（`tsos.txt`、`buckets.txt`）、`summary.txt`、`bowline.err` |
| run7-a2 | **shim なし**、eventlog のみ。重い負荷。IO manager が止まる展開 | `bowline.eventlog`、`evscan.txt`、`ev-survivor-266472.txt`、`core.922731`、`core-analysis/`（`tsos.txt`、`buckets.txt`、`tsocap.txt`）、`fd-141948.txt`、`ss-141948.txt`、`ANALYSIS.md` |

本文で引用したイベントログと shim の記録は、`evshow.py` で場面ごとに再表示できる（`fdtrace` のディレクトリで実行）。

| 場面 | 内容 |
|---|---|
| `run9-stuck` | run9-a1（shim なし）：Q の取り消し → E の close が止まる → W の `killThread` が届かない（シナリオ 3） |
| `run7-hidden` | run7-a2（shim なし）：W の `killThread` が先に届き、W は止まらない（シナリオ 3 の補足） |
| `survivor-266472` | run7-a2（shim なし）：reader の生き残りと、閉じた番号への登録（シナリオ 1、付録 A） |
| `fd53-kill-abort` | run6 の fd 53：2 つのタイマーの同時満了と、killThread の打ち切り（付録 A） |
| `fd53-close-race` | run6 の fd 53：B の close と、A の閉じた番号への登録（シナリオ 1 の手順 4〜11） |
| `fd39` | run6 の fd 39：同じ形のもう 1 例 |
| `fd106-poison` | run5 の fd 106：表の汚れ → 再利用 → DEL の失敗（shim の記録のみ） |
| `run7-stall` | run7-a2（shim なし）：close の停止と IO manager の停止の始まり（シナリオ 3〜4） |

```sh
python3 -I evshow.py list                 # 場面の一覧
python3 -I evshow.py survivor-266472      # 1 つの場面
python3 -I evshow.py all                  # すべて
python3 -I evshow.py custom run7-a2 14:19:08.109000 14:19:08.109500 266471 266472   # 任意の時間帯とスレッド
EVDAY=2026-10-20 python3 -I evshow.py custom run9-a1 10:43:56.745 10:43:56.754 54538 54540   # 別の日の run
```

道具：`evtrace.py`（指定スレッドの時系列）、`evall.py`（短い時間帯の全スレッド）、`evscan.py`（生き残りと止まったスレッドの走査）、`core-analysis/tsodump.py`、`buckets.py`、`tsocap.py`（core の解析）。

## 付録 C：core の解析結果

イベントログと shim の記録は「何がどの順で起きたか」を示し、core は「止まった後に、どんな状態になっているか」を示します。特に C.1 は、shim を入れていない bowline で、MVar の喪失（シナリオ 2 の結果）を直接示す証拠です。

再表示：`python3 -I coreshow.py [run9|buckets|caps|stacks|throwto|netlink]`（保存した解析結果から表示する。core をもう一度開く必要はない）。

core の解析のしかた：gdb の Python で、RTS の構造体（GHC 9.6.7 の `StgTSO`、`StgStack`、`StgMVar` などのオフセット）をたどり、すべての Haskell のスレッド（TSO）の待ちの理由、待っている MVar、スタック上の戻り先を読んだ。スタックの関数名は、戻り先のアドレスに近いシンボルから引いたもので、目安です（`core-analysis/tsodump.py`）。

### C.0 run9-a1：worker も止まる形の停止（shim なし）

ヒープの EventManager の表（`run9-a1/core-analysis/buckets.txt`）：

| 表 | 空の bucket | その MVar を待っているスレッド |
|---|---|---|
| 0 | 16 | E（do53-res 54540、close の中） |
| 1 | 16 | なし |
| 2 | 16 | なし |
| 3 | 16 | なし |

止まったスレッド（`run9-a1/core-analysis/tsos.txt`）：

| スレッド | 待ち | スタック（上が直近） |
|---|---|---|
| W（tid 114、`bw.worker  75`） | `BlockedOnMsgThrowTo`。`MessageThrowTo` の source は 114、target は 54538（`msgtarget.py`） | `throwTo` ← `WorkerStats` の `killThread` ← `SteppedWait.steppedWaitLoop` |
| Q（54538） | `BlockedOnSTM` | STM の待ち ← async の `uninterruptibleCancel` ← `DNS.Do53.Resolve.raceAny` ← `resolve` ← `Norec.norec_` |
| E（54540） | 表 0 の bucket 16 の MVar | `takeMVar` ← `GHC.Event.Thread`（`closeFdWith`。二重の mask の下）← `bracket` の後始末 ← `Do53Stub.tryDNS` |

IO manager は 4 つとも動いていました。

### C.1 ヒープの EventManager の表：bucket 7 だけが空（run7-a2、shim なし。シナリオ 2〜4）

ヒープの中から、要素数 32 で、すべての要素が `MVar` の配列（各 IO manager の bucket の配列）を探すと、ちょうど 4 つ見つかった。4 つすべてで、空の MVar は bucket 7 だけだった（`core-analysis/buckets.py`、`buckets.txt`）。

| 表 | 空の bucket | その MVar を待っているスレッド |
|---|---|---|
| 0 | 7 | Do53Stub の孫 287629（close の中） |
| 1 | 7 | `IOManager on cap 1`、`bw.tls-reader` 270402 |
| 2 | 7 | なし |
| 3 | 7 | `IOManager on cap 3`、DoT の接続スレッドの close 2 本 |

`closeFdWith` が、4 つの manager の bucket 7 の MVar を取ったまま、返さずに抜けた状態と一致する。開いたまま残った fd（39、71、103、135）が、すべて bucket 7 であることとも一致する（`fd-141948.txt`）。

### C.2 止まったスレッドのスタック（run7-a2。シナリオ 3〜4）

| スレッド | 待ち | スタック（上が直近） |
|---|---|---|
| Do53Stub の孫 287629（E） | 表 0 の bucket 7 | `takeMVar` ← `GHC.Event.Thread`（`closeFdWith`。二重の mask の下）← `bracket` の後始末 ← `Do53Stub.tryDNS` ← `udpTcpResolver1` |
| `IOManager on cap 3` | 表 3 の bucket 7 | `takeMVar` ← `GHC.Event.Manager.onFdEvent` ← `step` |
| `IOManager on cap 1` | 表 1 の bucket 7 | `takeMVar` ← `GHC.Event.Manager.onFdEvent` ← `step` |
| DoT の接続スレッド 270401 | 表 3 の bucket 7 | `takeMVar` ← `GHC.Event.Thread`（`closeFdWith`）← `Network.Socket.Shutdown.gracefulClose` ← network-run の後始末 |
| `bw.tls-reader` 270402 | 表 1 の bucket 7 | `takeMVar` ← `GHC.Event.Manager.unregisterFd_` ← `threadWait` ← `Network.Socket.Buffer.recvBuf` ← recv ← tls |

### C.3 止まった cap の受け口だけが止まった（run7-a2。シナリオ 4）

| スレッド | cap | 停止後の様子 |
|---|---|---|
| `IOManager on cap 1` / `cap 3` | 1 / 3 | `BlockedOnMVar`（止まっている） |
| `IOManager on cap 0` / `cap 2` | 0 / 2 | `epoll_wait` の中（動いている） |
| `bw.udp-recv`、`bw.h2-srv.nn`、`bw.tls-srv.nn` | 3 | 起こされない（UDP の受信キュー、DoH / DoT の backlog が溜まった） |
| `bw.tcp-srv.nn`、`bw.h2c-srv.nn` | 0 | 正常 |

（`core-analysis/tsocap.py`、`tsocap.txt`）

### C.4 Timeout が close の停止から抜けられない（run5、shim あり。シナリオ 3 の補足）

- `System.Timeout` のスレッド（tid 1314780）が `BlockedOnMsgThrowTo` のまま止まっている。
- その `MessageThrowTo` を読むと、相手は Do53Stub の孫（tid 1314072）で、相手は `closeFdWith` の `takeMVar`（`uninterruptibleMask_` の中）で止まっている。
- 例外が届かないので、タイムアウトでも close の停止から抜けられない、ことの直接の証拠（`run5/core-analysis/msg.py`）。

### C.5 混線による getaddrinfo の停止（run6、shim あり。シナリオ 1 の 5.4 にあたる、もう 1 つの害）

- OS スレッドが 5,487 本あり、そのうち 5,475 本が `getaddrinfo` → `__lll_lock_wait_private`（glibc の内部のロック待ち）。
- ロックを持ったまま、`getaddrinfo` の中の `recvmsg` で止まっているスレッドが 1 本ある。その `rdi`（`recvmsg` の fd）は 67 で、fd 67 は NETLINK_ROUTE のソケット。
- 生き残った reader が、閉じられて glibc の netlink ソケットに再利用された番号 67 を読み、netlink の応答（`NLMSG_DONE`）を奪ったため（stderr の `ChangeCipherSpec … expected: the single byte 1`）。

（`run6/gdb-bt.txt`、`run6/ANALYSIS.md`）
