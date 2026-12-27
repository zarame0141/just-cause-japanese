# Just Cause 日本語化パッチ

**JustCause.FusionFix 適用済みの『Just Cause』（2006）Steam 英語版向けの非公式日本語化パッチです。** 対象は App ID 6880、Build ID 81984 です。FusionFix と同梱の Ultimate ASI Loader 10.1.4 で確認しました。

v0.3.0 では「設定 → プラグイン → Just Cause Fusion Fix」の項目名、選択肢、説明文を日本語化しました。ゲーム内の FusionFix メニューは **26.12.2026.2220-0f85059** で確認済みです。

- [GitHub Releases からダウンロード](https://github.com/zarame0141/just-cause-japanese/releases/latest)
- [ゲーム紹介とスクリーンショット](https://zarame0141.github.io/just-cause-japanese/)

## 導入方法

1. ゲームを終了し、事前に [JustCause.FusionFix](https://github.com/ThirteenAG/WidescreenFixesPack/releases/tag/justcause) を適用します。
2. Releases の ZIP にある `scripts` と `JustCauseJP` を `JustCause.exe` と同じフォルダへ展開します。
3. Steam から通常どおり起動します。字幕を表示したい場合は、ゲームの「設定 → 全般 → 字幕」でオンにします。

パッチはオフラインで動作します。起動時に `JustCauseJP/cache` に作業データを生成するので、約 300 MB の空き容量を確保してください。元に戻すには、ゲーム終了後に `scripts/JustCauseJP.asi` と `JustCauseJP` を削除してください。

## 日本語化の範囲

ゲーム本体のメニュー、設定、操作説明、ミッション、字幕に加え、ゲーム内の FusionFix 設定を翻訳しています。PLaMo 3 Translate 2B GGUF で翻訳し、Gemma 4 E4B で校正した訳文を収録しています。ゲームのロゴ、映像や画像に焼き込まれた文字、英語音声、外部ツールの FusionFixHub.exe は翻訳範囲外です。

日本語の字形には Noto Sans JP Regular を使用しています。SIL Open Font License 1.1 の本文は ZIP に同梱しています。Just Cause と各ロゴは各権利者に帰属します。
