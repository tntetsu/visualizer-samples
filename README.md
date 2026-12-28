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
