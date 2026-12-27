# visualizer-samples

プログラムの動きを 1 歩ずつ見るツール（JSVisualizer のファミリー）で開く、題材コードの置き場所です。技術記事の「試せるリンク」が、ここの JSON を読み込みます。

Sample programs for the JSVisualizer family of step-by-step program visualizers. The "try it" links in our articles load the JSON files in this repository.

| ディレクトリ / Directory | ツール / Tool |
|---|---|
| `js/` | [JSVisualizer](https://tntetsu.github.io/JSVisualizer/) |
| `py/` | [PyVisualizer](https://tntetsu.github.io/PyVisualizer/) |
| `java/` | [JavaVisualizer](https://tntetsu.github.io/JavaVisualizer/) |
| `c/` | [CVisualizer](https://tntetsu.github.io/CppVisualizer/c/) |
| `cpp/` | [CppVisualizer](https://tntetsu.github.io/CppVisualizer/) |
| `go/` | [GoVisualizer](https://tntetsu.github.io/GoVisualizer/) |
| `rs/` | [RsVisualizer](https://tntetsu.github.io/RsVisualizer/) |

各ファイルは `{ "title", "code" }` の JSON です。`.en.json` はタイトルが英語の版です。
Each file is a JSON object with `title` and `code`. Files ending in `.en.json` have English titles.

例 / Example:
<https://tntetsu.github.io/PyVisualizer/?code=https://tntetsu.github.io/visualizer-samples/py/00-assign.json&view=memory>
