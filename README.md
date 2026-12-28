# visualizer-samples

> [English README](README.en.md)

プログラムの動きを 1 ステップずつ図で見せる Web アプリ「**Visualizer**」シリーズの、**サンプルコード集**です。JavaScript・Python・Java・C・C++・Go・Rust の 7 つの言語のコードがあり、リンクを開くだけで、ブラウザの中で動かして見られます。

技術記事の「試せるリンク」が、ここに置いたコードを読み込みます。ここにあるのはサンプルのデータだけで、アプリ本体は下の[言語とアプリ](#言語とアプリ)の各リポジトリにあります。

## まず見てみる

`b = a` のあとで `b` を変えると、`a` も変わるでしょうか。答えは言語によって違います。

| Python：同じリストを 2 つの変数が指す | Rust：持ち主が `b` に移り、`a` は使えなくなる |
|---|---|
| ![a と b の矢印が同じ list を指している](images/ja-py-memory.png) | ![a に moved と表示され、b だけがヒープの値を指している](images/ja-rs-memory.png) |

**動かしてみる**：[JavaScript](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F00-assign.json&view=memory)・[Python](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F00-assign.json&view=memory)・[Java](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F00-assign.json&view=memory)・[C](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F00-assign.json&view=memory)・[C++](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F00-assign.json&view=memory)・[Go](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F00-assign.json&view=memory)・[Rust](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F00-assign.json&view=memory)

1. リンクを開くと、コードが読み込まれます（インストールもアカウント登録も要りません）
2. 「▶ 実行」を押すと、メモリの図が開きます
3. 「人▷」で 1 ステップずつ進め、「◁人」で戻ります。タブを切り替えると、同じ実行を別の見方で見られます

コードはブラウザの中で実行され、サーバーには送られません。

## サンプルの一覧

| ファイル名 | 内容 | 言語 |
|---|---|---|
| `00-assign` | `b = a` のあとで `b` を変える（共有・コピー・ムーブの違い） | 7 言語すべて |
| `00-assign-moved` | ムーブしたあとの `a` を使う（コンパイルエラーになる例。[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F00-assign-moved.json&view=memory)） | Rust |
| `01-default-arg` | 引数の既定値に書いたリストが、呼び出しのあいだで共有される（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F01-default-arg.json&view=memory)） | Python |
| `01-default-arg-none` | 既定値を `None` にして、中でリストを作る（直した版）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F01-default-arg-none.json&view=memory)） | Python |
| `02-swap` | 値を渡す `swap`（効かない）と、ポインタを渡す `swap`（[開く](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F02-swap.json&view=memory)） | C |
| `03-plus` | 文字列の `+` と数の `+`、`int` のあふれ（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F03-plus.json&view=exprtrace)） | Java |
| `04-append` | `append` で元の配列の共有が続くときと切れるとき（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F04-append.json&view=memory)） | Go |
| `04-append-full` | 容量を区切ってから `append` し、元のスライスと切り離す（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F04-append-full.json&view=memory)） | Go |
| `05-event-loop` | 同期のコード・`Promise`・`await`・`setTimeout` が動く順（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F05-event-loop.json&view=exectrace)） | JavaScript |
| `05-event-loop-await` | 呼ぶ側にも `await` を書いて、終わるまで待つ（直した版）（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F05-event-loop-await.json&view=exectrace)） | JavaScript |
| `06-move` | `String` を関数に渡す（ムーブ）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-move.json&view=memory)） | Rust |
| `06-borrow` | `&s` を関数に渡す（借用）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-borrow.json&view=memory)） | Rust |
| `06-move-error` | ムーブしたあとの変数を使う（コンパイルエラー）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F06-move-error.json&view=memory)） | Rust |
| `07-push-back` | `push_back` のあとで、古いイテレーターを使う（途中で止まる）（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F07-push-back.json&view=memory)） | C++ |
| `07-push-back-fixed` | `push_back` のあとで、イテレーターを取り直す（直した版）（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F07-push-back-fixed.json&view=memory)） | C++ |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F08-int-div.json&view=exprtrace)） | Python |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F08-int-div.json&view=exprtrace)） | JavaScript |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F08-int-div.json&view=exprtrace)） | Java |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F08-int-div.json&view=exprtrace)） | C |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F08-int-div.json&view=exprtrace)） | C++ |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F08-int-div.json&view=exprtrace)） | Go |
| `08-int-div` | 整数の割り算と余り（負の数で、言語によって答えが変わる）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F08-int-div.json&view=exprtrace)） | Rust |
| `08-odd` | `n % 2 == 1` で奇数を判定する（負の数で、言語によって外れる）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F08-odd.json&view=exprtrace)） | Python |
| `08-odd` | `n % 2 == 1` で奇数を判定する（負の数で、言語によって外れる）（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F08-odd.json&view=exprtrace)） | Java |
| `09-grid` | `[[0] * 3] * 3` で作った表は、3 行が同じリストになる（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F09-grid.json&view=memory)） | Python |
| `09-grid-fixed` | 内包表記で 1 行ずつ作り、行を別々のリストにする（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F09-grid-fixed.json&view=memory)） | Python |
| `10-defer` | `defer` した呼び出しが動く時と順番（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer.json&view=lifetime)） | Go |
| `10-defer-loop` | ループの中の `defer`（関数の終わりまで動かない）（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer-loop.json&view=lifetime)） | Go |
| `10-defer-loop-fixed` | 1 回分を関数に分けた `defer`（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F10-defer-loop-fixed.json&view=lifetime)） | Go |
| `11-this` | 取り出したメソッドの `this`（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F11-this.json&view=state)） | JavaScript |
| `11-this-fixed` | `this` を失わない渡し方（アロー関数と `bind`）（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F11-this-fixed.json&view=state)） | JavaScript |
| `12-string` | 文字列の `==` と `equals`（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F12-string.json&view=memory)） | Java |
| `12-integer` | `Integer` の `==` と `equals`（127 と 128）（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F12-integer.json&view=memory)） | Java |
| `13-array` | 配列の `map` と `filter` が動く順番（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F13-array.json&view=exectrace)） | JavaScript |
| `13-lazy` | イテレーターの `map` と `filter` が動く順番（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F13-lazy.json&view=exectrace)） | JavaScript |
| `13-lazy` | `map` と `filter` が動く順番（遅延評価）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F13-lazy.json&view=exectrace)） | Python |
| `13-lazy` | `map` と `filter` が動く順番（遅延評価）（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F13-lazy.json&view=exectrace)） | Java |
| `13-lazy` | `map` と `filter` が動く順番（遅延評価）（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F13-lazy.json&view=exectrace)） | Go |
| `13-lazy` | `map` と `filter` が動く順番（遅延評価）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F13-lazy.json&view=exectrace)） | Rust |
| `14-bounds` | 配列の範囲の外に書く（[開く](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F14-bounds.json&view=colorbox)） | C |
| `14-bounds-fixed` | 配列の範囲の中だけに書く（[開く](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F14-bounds-fixed.json&view=colorbox)） | C |
| `15-rc` | `Rc` と `RefCell` で共有する（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-rc.json&view=memory)） | Rust |
| `15-panic` | 借りている間に `borrow_mut` する（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-panic.json&view=memory)） | Rust |
| `15-fixed` | 借りた値を先に返す（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F15-fixed.json&view=memory)） | Rust |
| `16-closure` | ループの中で作った関数が覚える変数（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure.json&view=state)） | Python |
| `16-closure-fixed` | ループの中で作った関数が覚える変数（既定値で直す）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure-fixed.json&view=state)） | Python |
| `16-var` | ループの中で作った関数が覚える変数（`var`）（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F16-var.json&view=state)） | JavaScript |
| `16-let` | ループの中で作った関数が覚える変数（`let`）（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F16-let.json&view=state)） | JavaScript |
| `16-closure` | ループの中で作った関数が覚える変数（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F16-closure.json&view=state)） | Go |
| `16-closure` | ラムダ式の `[&]` と `[=]`（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F16-closure.json&view=state)） | C++ |
| `16-closure-error` | ループの中で作った関数が覚える変数（コンパイルエラー）（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F16-closure-error.json&view=state)） | Java |
| `16-closure` | ループの中で作った関数が覚える変数（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F16-closure.json&view=state)） | Java |
| `17-raii` | デストラクタが呼ばれる時と順番（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-raii.json&view=lifetime)） | C++ |
| `17-new` | `new` したまま `delete` しない（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-new.json&view=lifetime)） | C++ |
| `17-unique` | `unique_ptr` に片付けを任せる（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F17-unique.json&view=lifetime)） | C++ |
| `18-sort` | `sort` が数を並べる順（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F18-sort.json&view=colorbox)） | JavaScript |
| `18-sort-fixed` | 比べる関数を渡した `sort`（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F18-sort-fixed.json&view=state)） | JavaScript |
| `19-deadlock` | 受け取り手のいない送信（デッドロック）（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-deadlock.json&view=state)） | Go |
| `19-goroutine` | ゴルーチンから送る（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-goroutine.json&view=state)） | Go |
| `19-range` | 閉じないチャネルを `range` で読む（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-range.json&view=state)） | Go |
| `19-range-close` | 送り終わったらチャネルを閉じる（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F19-range-close.json&view=state)） | Go |
| `20-value` | `return` のあとで動く `finally`（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F20-value.json&view=exectrace)） | Java |
| `20-override` | `finally` の中の `return`（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F20-override.json&view=exectrace)） | Java |
| `21-lost` | 2 つのスレッドの数え漏れ（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F21-lost.json&view=state)） | Python |
| `21-lost-lock` | ロックで数え漏れを防ぐ（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F21-lost-lock.json&view=state)） | Python |
| `21-lost` | 2 つのスレッドの数え漏れ（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F21-lost.json&view=state)） | Java |
| `21-lost` | 2 つのゴルーチンの数え漏れ（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F21-lost.json&view=state)） | Go |
| `21-counter` | 2 つのスレッドで同じ変数を増やす（データ競合）（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F21-counter.json&view=state)） | C++ |
| `21-mutex` | `mutex` で守って増やす（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F21-mutex.json&view=state)） | C++ |
| `21-counter-error` | 2 つのスレッドで同じ変数を増やす（コンパイルエラー）（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F21-counter-error.json&view=state)） | Rust |
| `21-mutex` | `Arc` と `Mutex` で共有する（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F21-mutex.json&view=state)） | Rust |
| `22-class-var` | クラス変数のリストの共有（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-class-var.json&view=objgraph)） | Python |
| `22-class-var-fixed` | インスタンスごとにリストを作る（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-class-var-fixed.json&view=objgraph)） | Python |
| `22-assign` | インスタンスに代入したとき（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F22-assign.json&view=objgraph)） | Python |
| `23-param` | 引数の中身を変える・引数に代入する（[開く](https://tntetsu.github.io/JSVisualizer-preview/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjs%2F23-param.json&view=state)） | JavaScript |
| `23-param` | 引数の中身を変える・引数に代入する（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F23-param.json&view=state)） | Python |
| `23-param` | 引数の中身を変える・引数に代入する（[開く](https://tntetsu.github.io/JavaVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fjava%2F23-param.json&view=state)） | Java |
| `23-param` | 引数の中身を変える・引数に代入する（[開く](https://tntetsu.github.io/CppVisualizer/c/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fc%2F23-param.json&view=state)） | C |
| `23-value` | `vector` を値で渡す（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F23-value.json&view=state)） | C++ |
| `23-ref` | `vector` を参照で渡す（[開く](https://tntetsu.github.io/CppVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fcpp%2F23-ref.json&view=state)） | C++ |
| `23-slice` | スライスを渡す（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F23-slice.json&view=state)） | Go |
| `23-array` | 配列を渡す（[開く](https://tntetsu.github.io/GoVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fgo%2F23-array.json&view=state)） | Go |
| `23-ref` | `&mut` で渡す（[開く](https://tntetsu.github.io/RsVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Frs%2F23-ref.json&view=state)） | Rust |
| `16-closure-func` | ループの中で作った関数が覚える変数（関数の中のループ）（[開く](https://tntetsu.github.io/PyVisualizer/?code=https%3A%2F%2Ftntetsu.github.io%2Fvisualizer-samples%2Fpy%2F16-closure-func.json&view=state)） | Python |

## 言語とアプリ

| 言語 | サンプル | アプリ | リポジトリ |
|---|---|---|---|
| JavaScript | [`js/`](js/) | [JSVisualizer](https://tntetsu.github.io/JSVisualizer/) | [GitHub](https://github.com/tntetsu/JSVisualizer) |
| Python | [`py/`](py/) | [PyVisualizer](https://tntetsu.github.io/PyVisualizer/) | [GitHub](https://github.com/tntetsu/PyVisualizer) |
| Java | [`java/`](java/) | [JavaVisualizer](https://tntetsu.github.io/JavaVisualizer/) | [GitHub](https://github.com/tntetsu/JavaVisualizer) |
| C | [`c/`](c/) | [CVisualizer](https://tntetsu.github.io/CppVisualizer/c/) | [GitHub](https://github.com/tntetsu/CppVisualizer) |
| C++ | [`cpp/`](cpp/) | [CppVisualizer](https://tntetsu.github.io/CppVisualizer/) | [GitHub](https://github.com/tntetsu/CppVisualizer) |
| Go | [`go/`](go/) | [GoVisualizer](https://tntetsu.github.io/GoVisualizer/) | [GitHub](https://github.com/tntetsu/GoVisualizer) |
| Rust | [`rs/`](rs/) | [RsVisualizer](https://tntetsu.github.io/RsVisualizer/) | [GitHub](https://github.com/tntetsu/RsVisualizer) |

JavaScript のサンプルのリンクは、新しい版の試しの公開（[JSVisualizer-preview](https://tntetsu.github.io/JSVisualizer-preview/)）で開きます。

## ファイルの形式

1 つのファイルが 1 つのサンプルで、タイトルとコードを入れた JSON です。

```json
{
  "title": "b = a のあとで b を変える",
  "code": "a = [1, 2, 3]\nb = a\n..."
}
```

- `<言語>/<番号>-<名前>.json`：タイトルが日本語の版
- `<言語>/<番号>-<名前>.en.json`：タイトルが英語の版（コードは同じ）

番号は、サンプルを使う記事の回です。

## 自分のコードを開くリンクを作る

どのアプリも、同じ形の JSON の URL を `code` に渡すと、そのコードを読み込んだ状態で開きます。授業の資料や記事に使えます。

```
https://tntetsu.github.io/PyVisualizer/?code=<JSON の URL>&view=memory
```

- `code`：JSON の URL（`encodeURIComponent()` でエンコードします）。別のサイトに置くときは、そのサーバーが外からの読み込み（CORS）を許している必要があります
- `view`：最初に開くビュー。`memory`（メモリ）・`trace`（変数）・`state`（コールスタック）・`exprtrace`（式評価）・`controlflow`（制御フロー）など

## 関連する記事

- [JSVisualizer で見るプログラムの動き](https://qiita.com/tntetsu/items/ec78facbf92f4d6f9b7a)（Qiita）：12 種類のビューの紹介。JavaScript を使います

## ライセンス

[MIT License](LICENSE)
