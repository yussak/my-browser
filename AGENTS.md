# my-browser の開発ガイド

## 変更箇所の選び方

- URL 入力から描画までの流れは [browser_flow.md](browser_flow.md) を参照する。
- HTML・CSS・JavaScript やレイアウトの処理は `saba_core` に置く。`no_std` と `alloc` で動く構成を保ち、Wasabi 固有の API は通信なら `net/wasabi`、入出力なら `ui/wasabi` に置く。
- 複数クレートが共有する依存関係はルートの `[workspace.dependencies]` で管理する。

## 確認方法

- コアを変更したら該当するテストを追加・更新し、ルートで `cargo test --locked -p saba_core` を実行する。
- アプリや依存関係を変更したら `make build` で Wasabi 向けのビルドも確認する。
- 画面や操作に影響する変更では [README](README.md) のサンプルを使う。描画データの確認と QEMU 上での操作確認は分けて報告する。
- 機能の対応範囲が変わったら [TODO](docs/TODO.md) と README に反映し、変更点を [CHANGELOG](CHANGELOG.md) の未リリース欄に記録する。
