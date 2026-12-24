# my-browser 開発 TODO

書籍『［作って学ぶ］ブラウザのしくみ』の実装を起点に、既存の動作を確認しながら独自機能を追加する。

## 1. 書籍完了時点を保存する

- [ ] 書籍の実装を終えたコミットを確認し、`v0.1.0` タグを付ける。
- [ ] 現行の `nightly-2024-01-01` で下記の動作確認を行い、比較用に結果と画面を保存する。

## 2. 開発基盤を整える（v0.2.0 案）

- [ ] [README](../README.md) に目的、対応機能と制限、環境構築、起動・テスト手順を書く。書籍の出典と独自拡張の範囲を明記する。
- [ ] README から [実装ガイド](my-browser.html)、[構成図](architecture.svg)、[ページ遷移の流れ](navigation.svg) を参照できるようにする。
- [ ] `Cargo.toml` の `default-rn` を `default-run` に直し、プロジェクトの説明を追加する。
- [ ] `run_on_wasabi.sh` の起動時の自動 pull をやめ、Wasabi OS と `Cargo.lock` 内の noli のコミットを揃える。新規 clone 直後でも起動できることを確認する。
- [ ] サンプル3ページの描画内容、JavaScript 実行結果、リンクのクリック判定を `saba_core` の回帰テストに追加する。
- [ ] GitHub Actions で PR ごとにコアのテストと Wasabi 向けビルドを実行する。
- [ ] Rust の更新候補 `nightly-2026-12-24` で下記の動作確認を行う。問題がなければ `rust-toolchain.toml` に固定する。Edition は 2021 を維持する。
- [ ] 書籍付属コードの利用条件を確認し、ライセンスと必要なクレジットを明記する。

### 更新前後の動作確認

リポジトリのルートで実行する。

```sh
cargo test --locked -p saba_core
make build
```

- [ ] 既存の58件と追加した回帰テストがすべて通り、Wasabi 向けのビルドが成功する。
- [ ] `python3 -m http.server 8000` を起動し、別端末で `DISPLAY=1 ./run_on_wasabi.sh` を実行する。QEMU 上で `http://host.test:8000/test.html` を開く。
- [ ] 見出しが赤、本文が青で表示され、非表示指定の「none」が画面に出ない。
- [ ] JavaScript で「original text」が「Answer? 1 + 2 = 3」に変わる。
- [ ] トップの両リンクが正しいページを開く。Page 1 と Page 2 を往復でき、赤い背景の段落と青い背景の見出しがそれぞれ表示される。

## 3. 独自機能の候補（順序未定）

- [ ] ネイティブ起動を試す。`saba_core` を共用し、`net/native` と `ui/native` で QEMU を使わずサンプルページを表示する。
- [ ] 戻る・進む・再読み込みと閲覧履歴を実装する。
- [ ] CSS の margin、padding、border の対応範囲を調べ、ボックスモデルを拡張する。
- [ ] JavaScript の比較演算、条件分岐、クリックイベントを追加する。
- [ ] 相対 URL を解決し、外部リソースを取得できるようにする。
- [ ] 画像をデコードし、ページ内に描画する。
