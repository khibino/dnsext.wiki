**概要**

タイマーマネージャのサンクの black hole の評価を引き継いだときに、RTS の無限ループにつかまってしまう。ただし、問題の性質としては、タイマーマネージャのサンクである必要は無い。bowline の作りだと、そこで起きやすいというだけである。

- **問題そのもの (RTS の不具合、[ghc#27983](https://gitlab.haskell.org/ghc/ghc/-/work_items/27983))**：あるサンクの評価が非同期例外で途中で中断されると、そのサンクは AP_STACK (評価の途中の状態) になる。後で誰か (別のスレッドでも、例外を捕まえた同じスレッドでもよい) がそれを再開するとき、そのスレッドが約 1 KB (`-kb`) 以上のスタックを積んでいると、`-kc2k -kb1k` では、RTS がほぼ空のスタックチャンクを足し続ける無限ループになる。どの共有のサンクでも起きうる。
- **bowline でタイマーの表が舞台になりやすい理由**：
  - GHC のタイマーマネージャの表 (`emTimeouts`) は、プロセスに 1 つの `IORef` で、worker の `steppedWait`、Do53 の `timeout`、QUIC の損失検出、Warp (time-manager) など、ほとんどのスレッドが頻繁に書き換える。
  - 書き換えは `atomicModifyIORef'` で、サンクを IORef に置いてから評価するので、評価の途中の層が他のスレッドと共有される時間がある。
  - 書き換える時が、ちょうど例外を受ける時と重なる。`timeout` は期限の例外を受けた直後の後始末でタイマーを解除し、cancel された接続のスレッドも後始末でタイマーを触る。QUIC の `sendFinal` は、10 µs の `timeout` の中でタイマーの表を書き換える。
- **起きた後**：引き継いだスレッドの評価は終わらないので、そのサンクはそのスレッドの black hole のまま残る。表は共有なので、タイマーを使うスレッド (TimerManager、Warp、worker、DoT / DoQ の接続など) がすべてその後ろで止まり、bowline はほとんど答えなくなる。続いて、スタックの伸長でコピー GC が長くなり、メモリを使い尽くす。
- **対策の軸**：`-kc2k` を変えること (例：`-kc` の指定を外す、`-kc4k` にする)。タイマーの使い方を変えても、AP_STACK ができる場所が減るだけで、ループそのものはなくならない。

**この再現では**

1. プロファイル無しの bowline (本番と同じ RTS の指定 `-N4 -qn1 -T -A32m -kc2k`) で、QUIC の受信スレッド (R：`receiver`) が、タイマーの表の評価の途中で凍結された計算 (AP_STACK) を再開し、RTS がスタックチャンクを足し続けるループに入った。
2. `-kc2k` では、足したチャンクで検査に使える空きが毎回 832 バイトしかなく、AP_STACK が一度に要求する 8,208 バイト以上に届かない。チャンクを 2 倍にする判定も働かないので、ほぼ空のチャンクが積み重なり続けた。
3. タイマーの表は、プロセスに 1 つの GHC のタイマーマネージャが持つ共有の値なので、TimerManager を含む他のスレッドも、R の black hole で次々に止まった。AP_STACK を作ったのは、別の QUIC 接続 X の後始末 (cancel された X の receiver (B)、または X の本体 (A：`QUIC runServer`) が `sendFinal` で受けた 10 µs の `timeout`) と推定している。

> ループの仕組み (チャンクの大きさと AP_STACK の要求の関係) は、GHC に報告した [ghc#27983](https://gitlab.haskell.org/ghc/ghc/-/work_items/27983) に、最小の再現プログラムと合わせてまとめた。このページは、その仕組みが bowline の中でどのスレッドのどの出来事から始まったかを、証拠と合わせて示す。
>
> この資料の証拠 (イベントログ、core、ログ) は、手元に保存している。本文の `testrootnew-20261018-170237/` などで始まるファイル名は、その保存場所。証拠から抜き出したテキストは、[bowline-runaway-kc2k/evidence-noprof/](bowline-runaway-kc2k/evidence-noprof/) に置いた。

## 目次

- [対象の再現](#対象の再現)
- [登場するスレッド](#登場するスレッド)
- [時系列](#時系列)
- [暴走の後に起きること](#暴走の後に起きること)
- [チャンクの大きさの計算 (漸化式)](#チャンクの大きさの計算-漸化式)
- [証拠の一覧](#証拠の一覧)
- [確定していないこと](#確定していないこと)
- [証拠を見るためのスクリプト](#証拠を見るためのスクリプト)
- [後半：プロファイル付きのビルドでの再現 (2026-10-16)](#後半プロファイル付きのビルドでの再現-2026-10-16)
- [参考：コードの参照箇所](#参考コードの参照箇所)

## 対象の再現

| 項目 | 内容 |
| --- | --- |
| bowline | khibino/dnsext の `bp-debug-close` ブランチ ([`86dc7613`][c86dc7613]) を、プロファイル無しでビルドしたもの。close 停止の問題の観測用に、`invalidateSocket` を export した network 3.2.9.0 をリンクし、`c_close` の前後に観測点を入れている |
| GHC、主なライブラリ | GHC 9.6.7、quic 0.3.16、network 3.2.9.0 (上の変更入り)、async 2.2.6、tls 2.4.9、crypton 2.1.10、http3 0.1.7 |
| RTS の指定 | バイナリに埋め込まれた `-N4 -qn1 -T -A32m -kc2k` (本番と同じ。`-K` 無し、`-xc` 無し) に、イベントログ (`-l`) だけを追加 |
| 負荷 | 試験用のルート (ローカルの権威サーバ。ECDSA P-256 で署名したゾーン、パケットの 15% を落とし 25% を遅らせる、CNAME の連鎖) への問い合わせ (30 qps + 存在しない TLD 5 qps)。DoQ 4 本、DoH3 4 本、DoH2 4 本、DoT 3 本のクライアントを回し続け、それぞれ 1/4 の確率で 0.15 秒で強制終了する |
| 経過 | 2026-10-18 17:02:37 に起動。19:06:21 ごろ (起動から約 7,423.36 秒) に暴走が始まり、19:06:22 に検出して SIGABRT で core を取った |
| 時刻の表し方 | このページの時刻は、イベントログの時刻 (RTS の開始からの秒数) |

## 登場するスレッド

スレッドの番号はイベントログと core の TSO の番号で、ラベルは core から読んだもの。

| 呼び名 | thread | ラベル | 役割 |
| --- | --- | --- | --- |
| **A** | 5322467 | `QUIC runServer` | QUIC 接続 X の本体。プロトコルのスレッドが終わった後、`sendFinal` で接続の終わりを送る。**AP_STACK を作った候補** |
| **B** | 5322476 | `receiver` | 接続 X の受信スレッド (A の子)。ループの直前にタイマーの表を評価していて、接続 X の終わりとともに消えた。**AP_STACK を作った候補** |
| **R** | 5324724 | `receiver` | 別の QUIC 接続 Y の受信スレッド。**AP_STACK を再開して暴走したスレッド** |
| **W1** | 96 | `bw.worker  54` | bowline の worker。問い合わせの `steppedWait` のタイマーを付け替えようとして、A の black hole で待つ |
| **W2** | 102 | `bw.worker  60` | bowline の worker。同じく、R の black hole で直接待つ |
| **T** | 6 | `TimerManager` | GHC のタイマーマネージャ (プロセスに 1 つ)。期限の来たタイマーを取り出そうとして、W1 の black hole で待つ |

接続 X のプロトコルのスレッドは、A の作成の直後 (7420.2098〜7420.2099 秒) に作られている (N3b)。X の receiver は thread 5322476 (B) で、R (5324724) は別の接続のもの。

**QUIC の接続ごとのスレッドの木** (quic 0.3.16。`[bowline]` は bowline のコード、`[lib]` はライブラリのコード)：

```
QUIC dispatcher                      [lib] quic Server/Reader.hs。bowline からは QUIC.hs:38 の QUIC.runWithSockets 経由
└─ A: "QUIC runServer"               [lib] quic Server/Run.hs:228 runServer (接続ごとに 1 本)
   │  Run.hs:296-301  c5 = concurrently_ (… c4 …) s6      プロトコルのスレッドを作り、終わるまで待つ
   │  ├─ "sender"     Run.hs:263  sender conn
   │  ├─ "receiver"   Run.hs:264  receiver conn             ← 接続 X では B、R は別の接続 Y のこのスレッド
   │  ├─ "resender"   Run.hs:265  resender ldcc
   │  ├─ "ldccTimer"  Run.hs:266  ldccTimer ldcc
   │  └─ "QUIC server" Run.hs:267 server                    [bowline] QUIC.hs の go (DoQ のセッション)
   │  Run.hs:302-303  ex <- E.try runThreads; sendFinal conn
   └─ Sender.hs:352-362  sendFinal = 最大 30 回の timeout 10µs sendP
```

**対応表**：

| 呼び名 | 作るコード | 実行するコード (タイマーの表に触る所まで) |
| --- | --- | --- |
| A | [lib] quic [`Server/Run.hs:221-305`][q-runServer] (`runServer`、接続ごと)。bowline からは [`QUIC.hs:38`][b-quic] の `QUIC.runWithSockets` | [lib] quic [`Run.hs:302-303`][q-runServer-final] → [`Sender.hs:352-362`][q-sendFinal] (`sendFinal`：`timeout (Microseconds 10)` で `sendP` を最大 30 回) → [`Connection/Timeout.hs:19-20`][q-timeout] → base [`System.Timeout.timeout`][timeout] (`registerTimeout` / `unregisterTimeout`) → [`editTimeouts`][editTimeouts] |
| B、R | [lib] quic [`Run.hs:264`][q-receiver-fork] (`labelMe "receiver" >> receiver conn`) | [lib] quic [`Receiver.hs:356`][q-onAckReceived-call] (ACK の処理) → [`Recovery/LossRecovery.hs:67-`][q-onAckReceived] → [`Recovery/Release.hs:65-75`][q-onPacketsLost] (`onPacketsLost`) → [`Recovery/Timer.hs:162-`][q-setLossDetectionTimer] (`setLossDetectionTimer`) → [`Timer.hs:97-105`][q-cancelLDT]、[`:130-146`][q-updateLDT] (`registerTimeout` / `unregisterTimeout`) → base [`editTimeouts`][editTimeouts] |
| W1、W2 | [bowline] [`bowline.hs:162`][b-workers] (`TAsync.concurrentlyList_ (withNum "bw.worker" workers)`) | [bowline] [`SteppedWait.hs:206-`][b-steppedWaitLoop] (`steppedWaitLoop`) の [`:237`][b-renewTimer] `renewTimer` (= `timDel_` → `newTimer`、[`:253-258`][b-newTimer]) → base `unregisterTimeout` / `registerTimeout` → [`editTimeouts`][editTimeouts] |
| T | [lib] GHC (RTS が起動) | base [`GHC/Event/TimerManager.hs:170-`][tm-step] (`step`：期限の来たタイマーを `emTimeouts` から取り出す) |

これらのスレッドはすべて、同じ `emTimeouts` (タイマーの表を入れた `IORef`。プロセスに 1 つ) を [`atomicModifyIORef'`][atomicModifyIORef'] で書き換える ([`editTimeouts`][editTimeouts])。`atomicModifyIORef'` は、IORef に「新しい表を計算する thunk」(`sel_0 (f old)`) を置いてから評価する。前の層の thunk がまだ評価されていなければ、それも評価することになるので、評価中の thunk は評価しているスレッドの black hole になり、他のスレッドはそこで待たされる。

## 時系列

```mermaid
sequenceDiagram
    participant A as A: QUIC runServer (5322467)
    participant R as R: receiver (5324724)
    participant W1 as W1: bw.worker 54 (96)
    participant W2 as W2: bw.worker 60 (102)
    participant T as T: TimerManager (6)
    Note over A: 7420.2083 作成 (接続 X)<br/>7420.2098〜 concurrently_ でプロトコルのスレッドを待つ
    Note over T: 7423.3385 接続 X の receiver (B) の black hole で待つ<br/>7423.3422 起こされる (B が持ち主でなくなる)
    Note over A: 7423.3425 プロトコルのスレッドが終わり始める<br/>7423.3556 QUIC server が終わり、A が起こされる
    Note over A: 7423.3556〜 sendFinal (timeout 10µs × 最大 30 回)<br/>タイマーの表を評価し、bw.worker 2 / 88 の black hole で待つ
    Note over R: 7423.336〜7423.360 何度も起こされる (cap 2 の記録は欠落)
    A-->>R: 7423.3598 R の black hole で待つ
    Note over R: 7423.3611〜 stack overflow の連発<br/>(チャンクの追加のループ)
    W1-->>A: (core) A の black hole で待つ
    W2-->>R: (core) R の black hole で待つ
    T-->>W1: (core) W1 の black hole で待つ
    Note over R: 7423.4 ごろ 検出、SIGABRT
```

各段の詳細と証拠 (N1〜N8 は [証拠の一覧](#証拠の一覧) の番号)：

### 1. 接続 X が終わり、A が後始末に入る (7420.208〜7423.356)

| 時刻 | thread | 出来事 | 証拠 |
| --- | --- | --- | --- |
| 7420.208329 | A | `QUIC runServer` を作成 (接続 X) | N3 |
| 7420.209799〜7420.209917 | A の子 | `concurrently4`、`QUIC server`、`ldccTimer`、`resender`、**B (`receiver`、5322476)**、`handshaker`、`sender` などを作成 | N3b |
| 7420.209803 | A | MVar で待つ。[`Run.hs:296-301`][q-runServer] の `concurrently_` で、プロトコルのスレッドと server の終わりを待っている | N3 |
| 7423.338454 | T | **B の black hole で待つ**。B がタイマーの表の層を評価している | N3b |
| 7423.342184 | T | 起こされる (B が、その black hole の持ち主でなくなった。評価を終えたか、中断されたか) | N3b |
| 7423.342312〜.342355 | B | yield して cap 0 へ移る。cap 0 のその後の記録は残っていない (N2)。core の時点で B は生きていない | N3b、N5 |
| 7423.342531〜.342551 | A の子 | `concurrently1`〜`3`、`resender` が終わる (`concurrently_` が、終わったスレッドの兄弟を cancel して終わる) | N3b |
| 7423.347572 | A | 起こされる。すぐにまた MVar で待つ (残りの server の終わりを待つ) | N3 |
| 7423.355446〜.355621 | `QUIC server` | `throwTo` で 3 回待たされた後に終わる | N3b |
| 7423.355621 | A | 起こされ、[`Run.hs:302-303`][q-runServer-final] の `sendFinal conn` に進む | N3、N7 |

### 2. A が `sendFinal` の `timeout` の中でタイマーの表を評価し、black hole で待たされる (7423.3556〜7423.3598)

| 時刻 | thread | 出来事 | 証拠 |
| --- | --- | --- | --- |
| 7423.355630 | A | black hole で待つ (持ち主 thread 38 = `bw.worker   2`) | N3 |
| 7423.356485 | A | black hole で待つ (持ち主 thread 130 = `bw.worker  88`) | N3 |
| 7423.359806 | A | **black hole で待つ (持ち主 R)** | N3 |
| (core の時点) | A | スタックは、`withConnectionCount` → … → `sendFinal` → `catch` → base の `bracket` (`System.Timeout.timeout`) → quic の Recovery の中の継続 → `editTimeouts` → `sel_0` の selector thunk → `stg_enter`。`timeout` の中で、タイマーの表の層を評価している途中で R を待っている | N7 |

[`sendFinal`][q-sendFinal] は、`sendP` を [`timeout (Microseconds 10)`][q-timeout] で包んで、最大 30 回繰り返す。base の [`timeout`][timeout] は、1 回ごとに `registerTimeout` と `unregisterTimeout` でタイマーの表を書き換え、10 µs で期限が来ると、別のスレッドから `Timeout` の例外を投げる。そのため、A がタイマーの表の層を評価している最中に例外が届きやすい。評価の途中で例外が届くと、評価していた thunk は AP_STACK (評価の途中の状態) で上書きされ、次にその値を評価したスレッドが続きを引き継ぐ。

### 3. R が AP_STACK を再開し、チャンクの追加のループに入る (7423.3611〜)

| 時刻 | thread | 出来事 | 証拠 |
| --- | --- | --- | --- |
| 7423.336522〜7423.359778 | R | 7 回起こされる。R は cap 0 / cap 2 で動いていたが、その cap の記録はイベントログに残っていない (N2) | N3 |
| 7423.361117 | R | **stack overflow の連発が始まる** (最初の 1,478 件は 2 ms) | N4 |
| 7423.363178〜7423.387 | R | stack overflow 2,045 件 (チャンク 2,045 枚 ≒ 4 MB) ごとに heap overflow が 1 件、の繰り返し。イベントログに残っている範囲で 22,975 件 | N1、N4 |

core で見た R のスタック (N6)：

```
thread 5324724 label='receiver'
  flags=0xc (BLOCKEX,INTR)  tot_stack_size=25839505 語 (197.1MB)  届いていない非同期例外=0
  スタック：102132 チャンク。使用量 (語数) の分布 [(2, 102130), (130, 1), (3, 1)]

[チャンク 0 = 最上部、130 語]
  stg_enter_info                                   ← AP_STACK に入り直すための stg_enter フレーム
  GHC.Event.PSQ.delete                             ← タイマーの表から 1 件消す計算 (unregisterTimeout の層)
  stg_marked_upd_frame / stg_sel_0_upd             ← emTimeouts の古い値 (sel_0 の selector thunk) を評価
  GHC.Event.PSQ.delete
  stg_marked_upd_frame
  GHC.Event.TimerManager.$weditTimeouts
  quic Network.QUIC.Recovery.Timer.setLossDetectionTimer の中の継続
  quic Network.QUIC.Recovery.Release.onPacketsLost の中の継続
  catch / maskUninterruptible / mask の各フレーム
[チャンク 1〜102130]  それぞれ 2 語 (underflow フレームだけ)
[チャンク 102131 = 最下部、3 語]  catch、stop_thread
```

- 最上部のチャンクは 130 語 = 1,040 バイトで、stg_enter フレームを含めて移した kb (1,024 バイト) と underflow フレーム (16 バイト) の合計。その下の 102,130 枚は、どれも underflow フレームだけが残ったチャンクで、[漸化式](#チャンクの大きさの計算-漸化式) の `-kc2k -kb1k` の例のとおりの形をしている。
- R の元のスタックは 1 KB ほどしかなく、チャンクを足すたびに、ほぼ全部が新しいチャンクへ移っている。スタックが深いから起きたのではなく、`-kb` (1 KB) 以上を積んでいれば起きる。
- 届いていない非同期例外は 0、flags は `BLOCKEX,INTR` (中断できる mask の中)。`-K` を付けていないので、上限に達することも無く、チャンクが増え続ける。core の時点で 197 MB。

### 4. 待ちの鎖が伸び、タイマーマネージャも止まる (core の時点)

| thread | 待っているもの | スタックの最上部 | 証拠 |
| --- | --- | --- | --- |
| W2 (102) | R の black hole | `steppedWaitLoop` → `editTimeouts` → `stg_enter` | N5、N7 |
| A (5322467) | R の black hole | 段 2 のとおり | N5、N7 |
| W1 (96) | A の black hole | `steppedWaitLoop` → `editTimeouts` → `PSQ.delete` → `sel_0` → `stg_enter` | N5、N7 |
| T (6) | W1 の black hole | `TimerManager.$wstep` → `sel_0` → `stg_enter` | N5、N7 |

- core の時点で、black hole で待っているスレッドは 101 本。待ちの鎖をたどると、R に行き着くのが 26 本 (A、W1、W2、T を含む)。
- タイマーマネージャの鎖は T → W1 → A → R。タイマーマネージャが止まると、プロセス全体で `timeout`、`threadDelay`、QUIC の再送のタイマーなどが発火しなくなる。
- 見張りの記録では、検出の直前まで `/stats` は約 1 ms で応答しており、検出の直後の 1 回は 0.4 秒で応答しなかった (N1)。

### 5. 検出 (19:06:22)

- 見張りのスクリプトが、イベントログから R の stack overflow のイベントの急増 (2 秒で 5,000 件) を検出し、SIGABRT で core を取った (N1)。
- そのときの RSS は 1.06 GB で、それまでの値 (キャッシュが埋まった後の横ばい) からほとんど増えていなかった。検出が早かったので、メモリを使い尽くす前に止められた。
- OS スレッドは、1 本が GC の中 (`evacuate1`)、残りは libc の中 (待ち) だった (N8)。

## 暴走の後に起きること

ループが始まると、表に出る異常は 2 段階で進む。1 段目はこの再現の core で見えたもの、2 段目は本番のイベントログ (手元の `event-logs/ANALYSIS.md` にまとめた、イベントログ `bowline.20251024`、`bowline.20251104` の暴走) で見えたもの。

### 1 段目：タイマーを使う処理が止まる (ループの直後から)

R の評価は終わらないので、R が評価しているタイマーの表の層は、R の black hole のまま残る。タイマーを登録・解除するスレッドは、表の古い値を評価しようとして、R につながる black hole の鎖で止まる。この待ちは解けない。

core の時点で black hole で待っていたスレッド (101 本) の内訳 (N5)：

| 種類 | 本数 | 何をしようとして止まったか |
| --- | --- | --- |
| Do53 の問い合わせ (`… .q1` / `… .q2`) | 42 | `timeout` などでタイマーの表を書き換える |
| `bw.worker` | 41 (128 本中) | `steppedWait` のタイマーの付け替え (W1、W2 など) |
| QUIC の `receiver` | 7 | 損失検出のタイマー (DoQ / DoH3 の接続) |
| ラベル無し | 4 | ― |
| `TCP timeout server` / `timeout server` | 3 | network-run / time-manager のタイマー (DoT、DoH2 などの接続) |
| `Warp just forked` | 1 | WebAPI の接続。time-manager の `register` |
| `H2 receiver` | 1 | DoH2 の接続 |
| `TimerManager` | 1 | 期限の来たタイマーの取り出し (T) |
| `QUIC runServer` | 1 | `sendFinal` の `timeout` (A) |

- WebAPI の接続のスレッド (`Warp just forked`、thread 5324806) のスタックは、time-manager の `register` → `editTimeouts` → `sel_0` → `stg_enter` で、待ちの鎖は 5324806 → 90 → 71 → 61 → 84 → 166 → 5324590 → 5324803 → 130 → 5322671 → 140 → 5324794 → 5324793 → 5324792 → 103 → 5324656 → 146 → 6 (T) → 96 (W1) → 5322467 (A) → 5324724 (R) の 20 段だった。見張りの記録で、`/stats` がループの直前 (19:06:21.457) まで約 1 ms で応答し、直後 (19:06:22.355) に 0.4 秒で応答しなかったこと (N1) と合う。
- タイマーマネージャ自身も止まるので、期限の処理も動かない。`timeout`、`threadDelay`、QUIC の再送などのタイマーは発火しない。
- 問い合わせの処理 (`steppedWait`、Do53 の `timeout`)、WebAPI、DoT / DoQ / DoH の接続は、どれもタイマーを使うので、この段階で bowline はほとんど答えなくなる。タイマーを使わない処理 (monitor など) は、まだ動きうる。

本番でも、イベントログ `bowline.20251206` の暴走 (2026-01-21) の前後に、多数の worker と `do53-res` が一斉に black hole で待たされていた (`event-logs/ANALYSIS.md` の追記 10)。この 1 段目と合う観測である。ただし、本番で、どの時点から応答が止まったかまでは確かめていない。

### 2 段目：スタックが伸び、コピー GC が長くなる (数秒後から)

R は、イベントログに残っている 26 ms でチャンクを 22,975 枚 (約 45 MB) 足し、core の時点では 102,132 枚 (197 MB) になっていた (N4、N6)。`-K` が無いので、この伸長は止まらない。

`-kc2k` のチャンク (2 KB) は、GHC の大きなオブジェクトの閾値 ([`LARGE_OBJECT_THRESHOLD`][large-object] = ブロックの 8/10 ≒ 3.2 KB) より小さいので、普通のオブジェクトとして、コピー GC のたびに全部コピーされる。`-kc32k` のチャンクは大きなオブジェクトになり、コピーされない。

本番の 2 回の暴走 (`event-logs/ANALYSIS.md`)：

| | `bowline.20251024` (暴走は 2025-10-30) | `bowline.20251104` (暴走は 2025-11-04) |
| --- | --- | --- |
| 環境 | メモリ 2 GB の VMware | 同じ |
| 暴走したスレッドのスタック伸長 (stack overflow のイベント) | 306,769 件 | 284,482 件 |
| 最後のヒーププロファイルの `STACK` | 600.1 MB (全体 604.1 MB) | 556.4 MB (全体 559.8 MB) |
| ヒープの大きさ | 144 MB → 1,366 MB | 140 MB → 1,269 MB |
| 長い GC | 84.5 秒、14.2 秒 | 101.4、79.1、66.3、47.2、37.0 秒 |

- スタック伸長 1 件 = 2 KB のチャンク 1 枚で、30 万件で約 600 MB。ヒーププロファイルの `STACK` と一致する。この `STACK` は、この再現の R と同じく、ほぼ空のチャンクの山と考えられる (当時の分析では「止まらない再帰」と書いたが、AP_STACK の再開でのチャンクの追加のループと読み替える)。
- GC の間は、すべての Haskell のスレッドが止まる。1 回 37〜101 秒の GC の間は、タイマーを使わない処理 (monitor など) も含めて、bowline は何も答えない。
- 伸びている間の RSS は、スタックの約 2〜2.5 倍 (本番は約 2.3 倍) だった。コピー GC が、コピー元とコピー先の両方の領域を使うため。`-kc32k` での実験ではほぼ 1 倍だった (`event-logs/ANALYSIS.md` の追記 6)。2 GB の環境では、これでメモリを使い尽くす。

この再現では、1 段目に入った直後 (RSS 1.06 GB) で検出して止めたので、2 段目には入っていない。

## チャンクの大きさの計算 (漸化式)

段 3 で、チャンクを足しても空きが増えない理由を、[`threadStackOverflow`][chunk-size] と [AP_STACK の入口の検査][ap-stack-check] の規則を写した漸化式で示す。詳しい対応 (コードの引用、他の `-kc` / `-kb` の組み合わせ) は [ghc#27983](https://gitlab.haskell.org/ghc/ghc/-/work_items/27983) を参照。単位はすべてバイト (x86_64、1 語 = 8 バイト、プロファイル無しの RTS)。

| 記号 | 意味 | `-kc2k -kb1k` での値 |
| --- | --- | --- |
| kc | RTS の指定 `-kc`。普通に足すスタックチャンク 1 枚の大きさ (ヘッダ込み) | 2,048 |
| kb | RTS の指定 `-kb`。チャンクを足すたびに、今のチャンクの上部から新しいチャンクへ移すフレームの最大量 | 1,024 |
| need | AP_STACK の再開が一度に要求する空き = ap (AP_STACK の中身) + 8,192 (`AP_STACK_SPLIM`) + 16 (更新フレーム) | 8,208 以上 |
| U | 再開するスレッドが、最初に今のチャンクで使っている量 | ― |
| size(n) / used(n) | n 回目の検査のときの、今のチャンクの大きさ / 使用量 (検査に失敗したときに積む stg_enter フレームは含まない) | 下の例 |
| free(n) | n 回目の検査で使える空き (`Sp` から `SpLim` まで) = size(n) − 24 − 168 − used(n) | 下の例 |

24 は `StgStack` のヘッダ、168 は `RESERVED_STACK_WORDS` (21 語)、size(n+1) の条件の 16 は stg_enter フレーム。

```
need       = ap + 8,192 + 16
size(0)    = kc
used(0)    = U
free(n)    = size(n) - 24 - 168 - used(n)       free(n) ≥ need なら収まる。そうでなければチャンクを足して n + 1 へ
size(n+1)  = 2 × size(n)    (used(n) + 16 < (size(n) - 24) / 2 のとき)
           = kc              (それ以外)
used(n+1)  = min(kb, used(n))
```

`-kc2k -kb1k` で、U = 1,512 の場合：

```
free(0) = 2,048 - 24 - 168 - 1,512 = 344      < 8,208  不足。used(0) + 16 = 1,528 ≥ 1,012 → size(1) = 2,048
free(1) = 2,048 - 24 - 168 - 1,024 = 832      < 8,208  不足。used(1) + 16 = 1,040 ≥ 1,012 → size(2) = 2,048
→ 以降 size(n) = 2,048、free(n) = 832 のまま
```

ループの条件は kb + 16 ≥ (kc − 24) / 2 (U ≥ kb のとき)。`-kc2k -kb1k` はちょうど当てはまり、RTS の `-kb` の検査 (kb ≤ kc / 2) も通る。`-kc4k -kb1k` や既定の `-kc32k` では、チャンクが 2 倍ずつ増えて収まる。

## 証拠の一覧

[show-evidence-noprof.sh](bowline-runaway-kc2k/show-evidence-noprof.sh) の出力を [bowline-runaway-kc2k/evidence-noprof/](bowline-runaway-kc2k/evidence-noprof/) に置いた。元のデータ (イベントログ、core、ログ) は手元の `xc-run/testrootnew-20261018-170237/` にある。

| 番号 | 示すこと | 元のデータ | 出力 |
| --- | --- | --- | --- |
| N1 | 検出の記録 (stack overflow の急増、スレッドごとの件数、RSS と `/stats` の推移) | 見張りの記録 | [N1-detection.txt](bowline-runaway-kc2k/evidence-noprof/N1-detection.txt) |
| N2 | イベントログの cap ごとの範囲。cap 0〜2 は最後の 0.2〜3.6 秒が欠けている | イベントログ | [N2-ev-caps.txt](bowline-runaway-kc2k/evidence-noprof/N2-ev-caps.txt) |
| N3 | A の作成、A / R / W1 / W2 / T の時系列 (7423.33〜7423.3612) | イベントログ | [N3-timeline.txt](bowline-runaway-kc2k/evidence-noprof/N3-timeline.txt) |
| N3b | 接続 X のスレッドの作成と終わり、T が B の black hole で待ったこと | イベントログ | [N3b-connection-x.txt](bowline-runaway-kc2k/evidence-noprof/N3b-connection-x.txt) |
| N4 | R の stack overflow の続き方 (2,045 件ごとに heap overflow) | イベントログ | [N4-receiver-so.txt](bowline-runaway-kc2k/evidence-noprof/N4-receiver-so.txt) |
| N5 | 生きているスレッドの一覧、black hole の待ちの鎖 | core | [N5-core-threads.txt](bowline-runaway-kc2k/evidence-noprof/N5-core-threads.txt) |
| N6 | R の TSO (flags、`tot_stack_size`、チャンクの使用量の分布) とスタック全体 | core | [N6-core-receiver.txt](bowline-runaway-kc2k/evidence-noprof/N6-core-receiver.txt) |
| N7 | A、W1、W2、T の状態とスタック | core | [N7-core-others.txt](bowline-runaway-kc2k/evidence-noprof/N7-core-others.txt) |
| N8 | OS スレッドのバックトレース | core (gdb) | [N8-gdb-backtrace.txt](bowline-runaway-kc2k/evidence-noprof/N8-gdb-backtrace.txt) |

主な値の抜粋：

```
# N2：イベントログの cap ごとの範囲 (RTS の開始からの秒数)
cap  最初のイベント  最後のイベント  件数
  0     7293.899733     7422.493043  2904463
  1     7290.467442     7419.763858  2910783
  2     7293.292105     7423.195272  2906206
  3     7290.334266     7423.387074  3031703

# N5：black hole の待ちの鎖
  thread 5324724 'receiver': 26
  鎖 (thread 6 'TimerManager'): 6 -> 96 -> 5322467 -> 5324724
  鎖 (thread 96 'bw.worker  54'): 96 -> 5322467 -> 5324724
  鎖 (thread 102 'bw.worker  60'): 102 -> 5324724
```

## 確定していないこと

- **AP_STACK を作ったスレッド**：イベントログには非同期例外 (`throwTo`) の記録が無く、さらに cap 0〜2 の最後の数秒が欠けている (N2) ので、どのスレッドの中断が R の再開した AP_STACK を作ったかは確定できない。有力な候補は、どちらも接続 X の後始末にある。
  - **B (接続 X の receiver)**：7423.338〜7423.342 にタイマーの表の層を評価していて (T がその black hole で待った)、直後に `concurrently_` が兄弟を cancel して接続 X のスレッドが終わっている。評価の途中で cancel の例外を受けたなら、その thunk は AP_STACK になる。
  - **A の `sendFinal` の 10 µs の `timeout`**：A は R のループの直前 (7423.3556〜7423.3598) に、`timeout` の中でタイマーの表の層を評価していた。10 µs で期限が来るので、評価の途中で `Timeout` の例外が届きやすい。
  - ほかに、別の DoQ / DoH3 の接続の cancel や、問い合わせの `timeout` (後半の再現の経路) で作られた可能性もある。
- **凍結された計算の中身**：R のスタックからは、R が `unregisterTimeout` の層 (`PSQ.delete`) を評価し、その中で AP_STACK に入ったことまでは分かる (N6)。AP_STACK の中身がどの層の計算かは特定していない。
- **R が受け取った ACK と接続 Y の状態**：R が `onPacketsLost` → `setLossDetectionTimer` に進んだ理由 (どの ACK を処理していたか、接続 Y がどういう状態か) は調べていない。core のシンボルは、そのアドレスの前にある最も近いシンボルなので、`onPacketsLost` / `setLossDetectionTimer` の名前は、インライン化された継続の場所を示しているだけの可能性がある。
- **鎖の残り**：black hole で待っている 101 本のうち 68 本は、thread 48 (`bw.worker  10` と見られる) に行き着く。core から読めた thread 48 の TSO は終わったスレッドの写しで、生きている写しを読めていない。R の暴走との関係は確かめていない。
- **本番との違い**：バイナリは close 停止の調査用の変更が入った `bp-debug-close` のビルドで、負荷も試験用のルートとローカルのクライアント。別のセッションでは、同じバイナリで、実際のインターネットへの問い合わせを含む負荷でも再現している。

## 証拠を見るためのスクリプト

すべて Python 3 の標準ライブラリだけで動く。core を読むスクリプトは gdb も使う。

| スクリプト | 用途 |
| --- | --- |
| [ev-timeline.py](bowline-runaway-kc2k/ev-timeline.py) | イベントログ (バイナリ) から、指定したスレッドの出来事を時系列に出す。black hole の待ちは持ち主のスレッドも出す。stack overflow が続くところは件数でまとめる。`--rate` で 0.1 秒ごとの件数 |
| [ev-caps.py](bowline-runaway-kc2k/ev-caps.py) | イベントログの、cap ごとの最初と最後のイベントの時刻と件数。どの cap の記録がどこまで残っているかを確かめる |
| [core-threads.py](bowline-runaway-kc2k/core-threads.py) | core から TSO を読む。一覧 (待っている理由、flags、スタックの合計、届いていない例外、black hole の持ち主、待ちの鎖の終点)、指定したスレッドの詳細 (スタック全体のフレーム)。プロファイル付きの RTS では `--prof` |
| [show-evidence-noprof.sh](bowline-runaway-kc2k/show-evidence-noprof.sh) | N1〜N8 (N3b を含む) をまとめて出す |
| [show-evidence.sh](bowline-runaway-kc2k/show-evidence.sh) | 後半のプロファイル付きの再現の E1〜E9 をまとめて出す |

```sh
# cap ごとの記録の範囲
python3 -I ev-caps.py ev.tail.eventlog

# 指定したスレッドの時系列 (時刻は RTS の開始からの秒数)
python3 -I ev-timeline.py ev.tail.eventlog --tid 5322467 5324724 96 102 6 --from 7423.33 --until 7423.3612 --wakeups

# core：生きているスレッドの一覧と、black hole の待ちの鎖
python3 -I core-threads.py ./bowline-new core.3927818 --chain 96 102

# core：R の詳細とスタック全体
python3 -I core-threads.py ./bowline-new core.3927818 --tid 5324724 --frames 0 --whole

# まとめて
sh show-evidence-noprof.sh ../../testrootnew-20261018-170237 ../../bowline-new ./evidence-noprof
```

注意：

- `core-threads.py` には、core を取ったときと同じ実行ファイルを渡す。ビルドし直すとシンボルのアドレスがずれて読めない。
- TSO は core の中から探すので、GC の後に残った古い写しも見つかる。一覧では生きているスレッド (`what_next = run`) だけを出し、ラベルが壊れている写しは除いている。
- TSO の中の位置は GHC 9.6 の `rts/include/rts/storage/TSO.h` に合わせている。他の版では確かめていない。
- イベントログは cap ごとのバッファに溜めてから書き出すので、SIGABRT で止めると、cap によって最後の数秒が残らない。時系列を読む前に `ev-caps.py` で範囲を確かめる。

## 後半：プロファイル付きのビルドでの再現 (2026-10-16)

最初の再現は、プロファイル付きのビルドで `-xc -K32m` を付けて取った。同じ仕組みが、別の経路 (問い合わせの `timeout` の後始末) で起きている。プロファイル無しの再現と合わせて読むと役に立つ点をまとめる。証拠は [bowline-runaway-kc2k/evidence/](bowline-runaway-kc2k/evidence/) (E1〜E9)、元のデータは手元の `xc-run/exp-20261016-150233/`。

| 項目 | 内容 |
| --- | --- |
| bowline | `pre-release-20251105` をプロファイル付きでビルド (`profiling-detail: late`、依存は 2025-11-06 時点の Hackage) |
| RTS の指定 | 埋め込みの `-N4 -qn1 -T -A32m -kc2k` に、`-xc -K32m -l` を追加 |
| 負荷 | 偽の権威サーバ (stub-zone `zN.lab.`。パケットの 15% を落とし、25% を遅らせる)、本番の名前など。reload 無し |
| 経過 | 15:02:34 に起動。起動から 1086.48 秒 (15:20:40) に暴走が始まり、15:20:41 に検出 |

### 暴走したスレッドと経路

- 暴走したのは、worker 48 の問い合わせのために [`steppedWait`][p-steppedWait] が作った 2 段目のスレッド `.q2` (thread 1085257、ラベル `[(127.0.0.11,53)].q2`)。
- `.q2` は、グルーの無い委任で得た 127.0.0.11:53 (何も待っていない) に問い合わせ、`recv` が接続の拒否で失敗した。例外で [`udpResolver` の `timeout`][p-sendQueryRecvAnswer] の本体を抜け、後始末の [`cleanupTimeout`][cleanupTimeout] (`uninterruptibleMask_`) で `unregisterTimeout` → `editTimeouts` が `emTimeouts` の層を評価する途中で、AP_STACK を再開した。
- 経路は違うが、「タイマーの表の層を評価していて、誰かが凍結した AP_STACK に入る」という形は、プロファイル無しの再現と同じ。タイマーの表を書き換えるスレッドが多く、非同期例外で中断されやすいほど起きやすい。

| 時刻 | thread | 出来事 | 証拠 |
| --- | --- | --- | --- |
| 1086.460965 | `.q1` | 作成 (127.0.0.11:53 への 1 段目) | E1 |
| 1086.468181 | `.q1` | 接続の拒否で終了 | E1、E7 |
| 1086.470132 | `.q2` | 作成 (2 段目、同じアドレス) | E1 |
| 1086.474516 | `.q2` | black hole で待つ (持ち主 worker 53)。`timeout` の始めの位置 | E1、E2 |
| 1086.476618 | 1084903 (`do53-res: ::1`) | 他のスレッドが待っている black hole の持ち主のまま終了 | E2 |
| 1086.478200 | `.q2` | `recv` が接続の拒否で失敗し、`cleanupTimeout` の中で AP_STACK に入る | E1、E5 |
| 1086.478203 | `.q2` | stack overflow の連発が始まる | E1、E3 |

### プロファイル付きのビルドでだけ見えたこと

- **`-K` に達した後の空回り**：`-K32m` に達すると、RTS は StackOverflow を `.q2` 自身に投げる ([`-K` の判定][k-limit])。しかし `.q2` は `cleanupTimeout` の `uninterruptibleMask` の中 (flags が `BLOCKEX` だけ) なので、例外は届かずに溜まる。core では、届いていない StackOverflow が 466,369 件あった (E5)。チャンクは増えなくなり、RSS は 320 MB 前後のまま、stack overflow のイベントだけが毎秒 20 万〜50 万件続いた (E3、E9)。本番 (`-K` 無し) やプロファイル無しの再現では、この空回りにはならず、チャンクが増え続ける。
- **`-xc` の出力が無い**：`-xc` を付けていたが、stack overflow の報告は 1 件も無かった (E8)。例外が mask の中で届いていないことと一致する。`-xc` は、この暴走の検出には使えない。
- **チャンクの中身**：`.q2` のスタックは 16,707 チャンクで、各チャンクに underflow フレームと `stg_restore_cccs_eval_info` (プロファイル付きの RTS のフレーム、2 語) が 1 つずつ残っていた (E5)。プロファイル無しの R では、各チャンクは underflow フレームだけ (2 語) だった。
- **待ちの鎖**：core の時点で black hole で待っていた 130 本は、すべて `.q2` に行き着いた。タイマーマネージャも、6 → 1085266 → 97 → 1085259 → 1085267 → 1085263 → 1084893 → 1085257 の鎖で `.q2` を待っていた (E4、E6)。

### ビルドの設定の影響

プロファイル付きのビルドと、最適化しないビルド (`-O0`) では起きやすい。同じ処理でもフレームが大きくなり、再開するスレッドが `-kb` (1 KB) 以上のフレームを積んでいる、という前提を満たしやすくなるため。GHC に報告した再現プログラムでは、ループに入り始める再帰の深さが、`-O1` の 120 段に対して、`-O1 -prof` で 50 段、`-O0` で 28 段、`-O0 -prof` で 14 段だった。`-g` とデバッグ用の RTS (`-debug`) は影響しなかった。チャンクを 2 倍にする判定が働く設定 (例：`-kc4k -kb1k`) は、プロファイル付きでもループしない。

### 後半の証拠

[show-evidence.sh](bowline-runaway-kc2k/show-evidence.sh) の出力。

| 番号 | 示すこと | 出力 |
| --- | --- | --- |
| E1 | worker 48、`.q1`、`.q2`、worker 53、165、タイマーマネージャの時系列 (1086.460〜1086.480) | [E1-timeline.txt](bowline-runaway-kc2k/evidence/E1-timeline.txt) |
| E2 | 同じ時間帯の全スレッドの、black hole の待ち (持ち主つき) と終了 | [E2-blackhole-chain.txt](bowline-runaway-kc2k/evidence/E2-blackhole-chain.txt) |
| E3 | `.q2` の stack overflow の件数 (0.1 秒ごと) | [E3-so-rate.txt](bowline-runaway-kc2k/evidence/E3-so-rate.txt) |
| E4 | 生きているスレッドの一覧、black hole の待ちの鎖の終点 (130 本すべて `.q2`) | [E4-core-threads.txt](bowline-runaway-kc2k/evidence/E4-core-threads.txt) |
| E5 | `.q2` の TSO (flags、`tot_stack_size`、届いていない例外)、cost-centre stack、スタック全体 | [E5-core-q2.txt](bowline-runaway-kc2k/evidence/E5-core-q2.txt) |
| E6 | タイマーマネージャ、worker 48 / 53 / 123 の状態 | [E6-core-others.txt](bowline-runaway-kc2k/evidence/E6-core-others.txt) |
| E7 | 127.0.0.11:53 への問い合わせが、接続の拒否で失敗している | [E7-log-refused.txt](bowline-runaway-kc2k/evidence/E7-log-refused.txt) |
| E8 | `-xc` の出力に stack overflow の報告が無い | [E8-xc.txt](bowline-runaway-kc2k/evidence/E8-xc.txt) |
| E9 | 検出の記録 (stack overflow の急増、スレッドごとの件数、RSS の推移) | [E9-detection.txt](bowline-runaway-kc2k/evidence/E9-detection.txt) |

## 参考：コードの参照箇所

プロファイル無しの再現は、bowline の [`86dc7613`][c86dc7613] (`bp-debug-close`)、quic の [`v0.3.16`](https://github.com/kazu-yamamoto/quic/tree/v0.3.16) (Hackage の 0.3.16 と同じ内容であることを確かめた)、GHC の `ghc-9.6.7-release` に向けている。後半のプロファイル付きの再現は、bowline の `pre-release-20251105` に向けている。

| 対象 | 場所 |
| --- | --- |
| DoQ のサーバ (quic の起動) | dnsext-iterative [`Server/QUIC.hs:38`][b-quic] |
| bowline の worker | dnsext-bowline [`bowline.hs:162`][b-workers] |
| `steppedWait` のタイマー | dnsext-iterative [`SteppedWait.hs:206-`][b-steppedWaitLoop] (`steppedWaitLoop`)、[`:237`][b-renewTimer] (`renewTimer`)、[`:253-258`][b-newTimer] (`newTimer`) |
| QUIC の接続のスレッドと後始末 | quic [`Server/Run.hs:221-305`][q-runServer] (`runServer`)、[`:264`][q-receiver-fork] (receiver)、[`:302-303`][q-runServer-final] (`sendFinal conn`) |
| `sendFinal` の 10 µs の `timeout` | quic [`Sender.hs:352-362`][q-sendFinal]、[`Connection/Timeout.hs:19-20`][q-timeout] |
| ACK の処理から損失の検出 | quic [`Receiver.hs:356`][q-onAckReceived-call]、[`Recovery/LossRecovery.hs:67-`][q-onAckReceived]、[`Recovery/Release.hs:65-75`][q-onPacketsLost] |
| 損失検出のタイマー (GHC のタイマーマネージャを使う) | quic [`Recovery/Timer.hs:97-105`][q-cancelLDT] (`cancelLossDetectionTimer`)、[`:130-146`][q-updateLDT] (`updateLossDetectionTimer'`)、[`:162-`][q-setLossDetectionTimer] (`setLossDetectionTimer`) |
| `timeout` | base [`System/Timeout.hs:98-142`][timeout]、[`:123-126`][cleanupTimeout] (`cleanupTimeout = uninterruptibleMask_ $ … unregisterTimeout`) |
| タイマーの表の書き換え | base [`GHC/Event/TimerManager.hs:222-237`][registerTimeout] (`registerTimeout`、`unregisterTimeout`)、[`:250-266`][editTimeouts] (`editTimeouts`)、[`:170-`][tm-step] (タイマーマネージャの `step`) |
| `atomicModifyIORef'` (IORef に thunk を置いてから評価する) | base [`GHC/IORef.hs:151-157`][atomicModifyIORef'] |
| AP_STACK の入口の空きの検査 | GHC [`rts/Apply.cmm:682`][ap-stack-check]、[`rts/include/Cmm.h:557-561`][stk-chk-enter] (`STK_CHK_ENTER`)、[`rts/include/rts/storage/TSO.h:269-272`][splim] (`SpLim`) |
| 検査に失敗したときの戻り先 | GHC [`rts/HeapStackCheck.cmm:191-200`][gc-enter] (`stg_enter`、`__stg_gc_enter_1`)、[`rts/Schedule.c:550-555`][schedule-so] |
| チャンクの大きさの決定、フレームの移動 | GHC [`rts/Threads.c:613-621`][chunk-size]、[`:657-709`][chunk-copy] (`threadStackOverflow`) |
| mask の中の上限 (後半) | GHC [`rts/Threads.c:549-577`][k-limit]、[`rts/RaiseAsync.c` の Note [Throw to self when masked]][throw-to-self] |
| `-kb` の検査 | GHC [`rts/RtsFlags.c:1883-1888`][kb-check] |
| 後半：`.q2` の問い合わせの `timeout`、`steppedWait` | dnsext-do53 [`Do53.hs:134-139`][p-sendQueryRecvAnswer]、dnsext-iterative [`SteppedWait.hs:185-189`][p-steppedWait] (`pre-release-20251105`) |

<!-- dnsext (86dc7613、bp-debug-close) -->
[c86dc7613]: https://github.com/khibino/dnsext/tree/86dc7613dcb189d18025b811a4c02477aaf6bba6
[b-quic]: https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Server/QUIC.hs#L38
[b-workers]: https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-bowline/bowline/bowline.hs#L162
[b-steppedWaitLoop]: https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L206
[b-renewTimer]: https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L237
[b-newTimer]: https://github.com/khibino/dnsext/blob/86dc7613dcb189d18025b811a4c02477aaf6bba6/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L253-L258

<!-- dnsext (pre-release-20251105) -->
[p-steppedWait]: https://github.com/khibino/dnsext/blob/pre-release-20251105/dnsext-iterative/DNS/Iterative/Query/SteppedWait.hs#L185-L189
[p-sendQueryRecvAnswer]: https://github.com/khibino/dnsext/blob/pre-release-20251105/dnsext-do53/DNS/Do53/Do53.hs#L134-L139

<!-- quic (v0.3.16) -->
[q-runServer]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Server/Run.hs#L221-L305
[q-receiver-fork]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Server/Run.hs#L264
[q-runServer-final]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Server/Run.hs#L302-L303
[q-sendFinal]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Sender.hs#L352-L362
[q-timeout]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Connection/Timeout.hs#L19-L20
[q-onAckReceived-call]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Receiver.hs#L356
[q-onAckReceived]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Recovery/LossRecovery.hs#L67
[q-onPacketsLost]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Recovery/Release.hs#L65-L75
[q-cancelLDT]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Recovery/Timer.hs#L97-L105
[q-updateLDT]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Recovery/Timer.hs#L130-L146
[q-setLossDetectionTimer]: https://github.com/kazu-yamamoto/quic/blob/v0.3.16/Network/QUIC/Recovery/Timer.hs#L162

<!-- GHC (ghc-9.6.7-release) -->
[timeout]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/System/Timeout.hs#L98-142
[cleanupTimeout]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/System/Timeout.hs#L123-126
[registerTimeout]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/GHC/Event/TimerManager.hs#L222-237
[editTimeouts]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/GHC/Event/TimerManager.hs#L250-266
[tm-step]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/GHC/Event/TimerManager.hs#L170
[atomicModifyIORef']: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/libraries/base/GHC/IORef.hs#L151-157
[ap-stack-check]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/Apply.cmm#L682
[stk-chk-enter]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/include/Cmm.h#L557-561
[splim]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/include/rts/storage/TSO.h#L269-272
[gc-enter]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/HeapStackCheck.cmm#L191-200
[schedule-so]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/Schedule.c#L550-555
[k-limit]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/Threads.c#L549-577
[chunk-size]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/Threads.c#L613-621
[chunk-copy]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/Threads.c#L657-709
[throw-to-self]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/RaiseAsync.c#L95-127
[kb-check]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/RtsFlags.c#L1883-1888
[large-object]: https://gitlab.haskell.org/ghc/ghc/-/blob/ghc-9.6.7-release/rts/include/rts/storage/Block.h#L59
