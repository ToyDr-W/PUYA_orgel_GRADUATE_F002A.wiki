Welcome to the PUYA_orgel_GRADUATE_F002A wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (GRADUATE_F002A)

安価なマイコン **PY32F002A** を使用し、IMA-ADPCMによる高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

## 🌟 プロジェクトの概要と特徴
- **高音質再生**: SPI接続のフラッシュメモリ（または内蔵）から、IMA-ADPCM形式の音声をクリアに再生。
- **おもちゃ修理に最適**: 16ピン/20ピン仕様の回路をベースに、CdS（光センサ）や各種スイッチ（SW1、CVD0）によるトリガー再生に対応。
- **面実装（SMD）の練習基板**: JLCPCB等の格安基板製造サービスを活用し、ドクターの面実装技術向上を兼ねた設計。
- **低コスト**: 10cm角の基板に6〜9枚を面付け可能（1枚あたり数十円の超低コスト）。

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **音声出力モード**: `BTL=3` （差動出力による大音量化）
- **音量制限**: 内部回路およびプログラム側で減衰率（例: 60%）をコントロール可能。
- **インジケータ**: LED 2個連動（音声再生のピッチや強弱に同期して点灯）。

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :--- | :--- | :--- |
| **orgel1_4/** | PUYA電子オルゴール Ver1.4 プロジェクト本体 | 各種ソースコード、インクルードファイル一式 |
| ├── **orgel_SW_F002A_8/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx` (開発環境用プロジェクト) |
| ├── **orgel_SW_F002A_16/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`dev_F002A_16.c` など |
| ├── **orgel_SW_F002A_20/** | 20ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`dev_F002A_20.c` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **onpu_XXXX.asm** | 各種メロディ・効果音の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |

---

## 📊 回路図・基板レイアウト・プロトタイプ

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
  <img src="https://github.com/user-attachments/assets/5d061bb9-e4ac-4426-93e8-1664690587ff" alt="回路図 (Circuit Schematic)" width="80%">
  <br>
  <em>▲ orgel_SW_F002A_16_SPI_BTL 回路図</em>
</p>

<br>

### 🗺 基板レイアウト (PCB Layout)
<img width="940" height="1240" alt="orgel_GRADUATE_F002A_16 (1)" src="https://github.com/user-attachments/assets/3101e27d-fae7-4372-b90f-15231294b6f4" />
<img width="1057" height="715" alt="orgel_GRADUATE_F002A_16 (2)" src="https://github.com/user-attachments/assets/6c5a0c45-e1ec-46af-b31e-a2c19670691d" />

<p align="center">
  <!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
  <img src="https://github.com/user-attachments/assets/3101e27d-fae7-4372-b90f-15231294b6f4" alt="基板レイアウト 表面" width="80%">
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：3Dイメージ）</em>

  <img src="https://github.com/user-attachments/assets/6c5a0c45-e1ec-46af-b31e-a2c19670691d" alt="基板レイアウト 裏面" width="80%">
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGNDノイズ対策仕様）</em>
</p>

### 💡 プロトタイプと面実装（SMD）の練習
1. **フラックスの活用**: 表面実装IC（CVD0等）のはんだ付けには、フラックスを塗布して41秒〜37秒程度で素早く作業するのがコツです。
2. **CVD（コンデンサ）チューニング**: スズメッキ線等でのパターン微調整。

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 更新情報
- **2026/10/05 (v1.4)**: `voiceS_GRADUATE` プロジェクトのカスタムフォルダを公開。一部バグ修正とアップデート。
- **2026/10/03**: 初版リリース。SW1、CdS、CVD0によるトリガー動作確認。SPI-ADPCMサポート。

</details>

---

## 📝 参考文献・リンク
- **開発者ブログ**: <a href="https://tutujith.blog.fc2.com/blog-entry-1077.html" target="_blank">ＰＵＹＡ電子オルゴールVer1_4（ＡＤＰＣＭをサポート） - 名張市つつじが丘おもちゃ病院</a>
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ）](https://blog.canpan.info/charts/archive/527)
- **実機動作動画**: [YouTube 動作確認動画](https://youtu.be)
- **使用ツール**: EasyEDA / JLCPCB
