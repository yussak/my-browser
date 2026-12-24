# my-browser

Rust で実装した Wasabi OS 向けのブラウザです。HTTP で取得した HTML が画面に表示されるまでの処理を追い、ブラウザの機能を一つずつ拡張するためのプロジェクトです。実行ファイル名は `saba` です。

<img src="image.png" width="600" alt="Wasabi OS 上でサンプルページを表示した画面">

## 現在の対応範囲

| 分野 | できること |
| --- | --- |
| HTTP | HTTP GET、レスポンスの解析、絶対 URL のリンクへの移動 |
| HTML | 見出し、段落、リンクなどの DOM 構築、内部の style・script 要素の処理 |
| CSS | 要素名・クラス・ID による選択、文字色・背景色、ブロックとインラインの配置、非表示 |
| JavaScript | 変数、加減算、文字列連結、関数呼び出し、getElementById と textContent による書き換え |

各言語の対応範囲は限定的です。HTTPS や画像表示には未対応です。まずは同梱のサンプルで動作を確認できます。

## テストとビルド

Ubuntu では [rustup](https://rustup.rs/) と Git、Make、Clang を用意します。初回は Rust ツールチェーンと依存関係の取得にネットワーク接続が必要です。

```sh
git clone https://github.com/yussak/my-browser.git
cd my-browser
cargo test --locked -p saba_core
make build
```

コアのテストは QEMU なしで実行できます。`rust-toolchain.toml` が Rust を `nightly-2024-01-01` に固定しています。`make build` はターゲットを追加し、`target/x86_64-unknown-none/release/saba` を生成します。

## QEMU でサンプルを開く

Python 3 と QEMU（Ubuntu の `qemu-system-x86`）を用意します。[Wasabi OS の環境構築手順](https://github.com/hikalium/wasabi/tree/for_saba) も参照してください。

初回はリポジトリのルートで次を実行します。`build/wasabi` にすでに Wasabi のリポジトリがある場合は省略します。

```sh
git clone --branch for_saba https://github.com/hikalium/wasabi.git build/wasabi
```

端末を2つ開き、どちらもリポジトリのルートから実行します。

1. 一方で `python3 -m http.server 8000` を起動します。作業ディレクトリをネットワークに公開するため、信頼できる環境で使い、確認後は Ctrl+C で停止します。
2. もう一方で `./run_on_wasabi.sh` を実行します。スクリプトは起動時に Wasabi の `for_saba` を pull します。GUI の表示先には環境に合った `DISPLAY` を使います。
3. ブラウザのアドレスバーに `http://host.test:8000/test.html` を入力して Enter を押します。

赤い見出しと青い本文が表示され、JavaScript が末尾の文を「Answer? 1 + 2 = 3」に書き換えます。2つのリンクから別のページに移動できます。

## コードと設計資料

![ブラウザの構成図](docs/architecture.svg)

| 場所 | 役割 |
| --- | --- |
| [src/main.rs](src/main.rs) | 起動、URL 入力から HTTP 処理への接続 |
| [net/wasabi](net/wasabi) | Wasabi のネットワーク機能を使った通信 |
| [saba_core](saba_core) | URL・HTTP の解析、DOM 構築、CSS・JavaScript 処理、描画データの生成 |
| [ui/wasabi](ui/wasabi) | キーボード・マウス入力と画面描画 |

[処理フロー](browser_flow.md) · [ページ遷移図](docs/navigation.svg) · [実装ガイド](docs/my-browser.html)（ローカルのブラウザで開く）

## 開発の経緯

『［作って学ぶ］ブラウザのしくみ ── HTTP、HTML、CSS、JavaScriptの裏側』に沿って実装したブラウザが出発点です。現在の独自変更は開発環境と資料の整備です。今後の機能拡張と実装状況は [TODO](docs/TODO.md)、変更履歴は [CHANGELOG](CHANGELOG.md) にまとめています。
