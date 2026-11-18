Welcome to the PUYA_orgel_GRADUATE_F002A wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」に対応した最新のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月14日以前の初期回路（旧プロトタイプ基板など）の情報をお探しの場合は、こちらの [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_GRADUATE_F002A/wiki/v1.0.0_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_GRADUATE_F002A/wiki/v1.0.0_Proto) page for early circuit designs and legacy prototype boards used prior to October 14, 2026.
>


# 🧸 PUYAマイコン搭載 電子オルゴール基板 (GRADUATE_F002A)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、IMA-ADPCMによる高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

<p align="center">
  <br>
  <a href="https://youtu.be/FwJ6YM8uWrc222">
<img width="45%" alt="261004_SNOW_MIKU" src="https://github.com/user-attachments/assets/acd4ddbc-037a-4638-8822-6f3d534f3b81" />
  <br>
       <em>▶️ YouTubeで動作確認動画を再生する ↗</em>
  </a>
</p>

---

## 🌟 プロジェクトの概要と特徴
- **高音質再生**: SPI接続のフラッシュメモリ（または内蔵）から、IMA-ADPCM形式の音声をクリアに再生。
- **おもちゃ修理に最適**: 8ピン/16ピン仕様の回路をベースに、CdS（光センサ）や各種スイッチ（SW1、CVD0）によるトリガー再生に対応。
- **面実装（SMD）の練習基板**: JLCPCB等の格安基板製造サービスを活用し、ドクターの面実装技術向上を兼ねた設計。
- **低コスト**: 10cm角の基板に6〜9枚を面付け可能（1枚あたり数十円の超低コスト）。

---

### 🛠️ 現役ドクターの皆様へ：修理報告・カルテ募集中！
本プログラム（PUYA_orgelシリーズ）を活用し、おもちゃのマイコン換装やオルゴール化による修理（蘇生）に成功しましたら、ぜひ知見をご共有ください！
皆様が残した1つのカルテが、全国の同志の「次の臨床」を支える大きな力になります。

#### 👉 **[おもちゃ修理・マイコン換装 報告フォームからカルテを投稿する](https://github.com/ToyDr-W/PUYA_orgel_GRADUATE_F002A/issues)**
（Issues画面右上の「New issue」ボタンをクリックし、報告フォームを選択）

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **音声出力モード**: `BTL=3` （ブリッジ出力による大音量化）
- **音量制限**: 内部回路およびプログラム側で減衰率（例: 60%）をコントロール可能。
- **インジケータ**: 16ピンでは `LED 2個連動`（音声再生のピッチや強弱に同期して点灯）。

> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 開発元（名張市つつじが丘おもちゃ病院様）の公開ダウンロードファイルは随時更新されます。次のアップデートがあったときは、本リポジトリへの反映は しばらく様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、 リポジトリTOPページ右上にある緑色の [ <> Code ] ボタンをクリックし、メニューの一番下にある Download ZIP から一括ダウンロードできます。 
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/PUYA_orgel_GRADUATE_F002A/archive/refs/heads/main.zip)
> ダウンロード（166 MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> The file made available for download by the developer (Nabari City Tsutsujigaoka Toy Hospital) is updated periodically. When a new update is released, it will not be immediately incorporated into this repository; instead, we will monitor it for a while, and once it has proven stable, we plan to release it as **v1.2.0 (stable version)**.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/PUYA_orgel_GRADUATE_F002A/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (166 MB ZIP file) will begin immediately.
> 


---

## 📂 リポジトリの構成 (格納ファイル案内)

> [!NOTE]
> フォルダ構成を一段深めて階層化し、GitHub上での視認性とアクセス性を大幅に向上させています。
> 

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。


| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意 |
| ├── **orgel_GRADUATE_F002A_8/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_GRADUATE_F002A_16/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_Mirrorna/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| └── **voiceS_GRADUATE/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **effect_XXXX.asm** | 内蔵効果音のソースコード | `effect_BLINKER.asm`、`effect_KANE.asm` など |
| **enve_XXXX.asm** | オルゴール曲の減衰波形データ | `enve_EXP.asm`、`enve_TREMOLO.asm`、`enve_VIB.asm` など |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **onpu_XXXX.asm** | オルゴール曲の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |
| **pitch_XXXX.asm** | ピッチ制御のソースコード | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **song_XXXX.asm** | オルゴール曲の設定ファイル群 | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **voice_XXXX.c** | 内蔵音声のソースコード | `voice_WAN.c`、`voice_DAME.c`、`voice_CHIKO.c` などの短い音声データ |
| **wave_XXXX.asm** | オルゴール曲の音源波形データ | `wave_SIN14.asm`、`wave_RING3.asm`、`wave_SHEPARD.asm` など |
|  |  |  |
| **orgel_4_260929** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（旧）、旧版プロとタイプはコチラに移動して保管中 |

---

## 📊 回路図・基板レイアウト・プロトタイプ

> [!NOTE]
> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」に対応した最新のピン割り当て・回路図**を掲載しています。
> 

ハードウェア構成及び基板レイアウト例は、[別リポジトリの `PUYA_orgel_SW_F002A_SPI_BTL` ](https://github.com/ToyDr-W/PUYA_orgel_SW_SPI_BTL/wiki)を使っています。（再掲します。）

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
<img width="80%" alt="PUYA_orgel_F002A_16_SPI_BTL" src="https://github.com/user-attachments/assets/f982b324-94f2-4dc4-b9b8-7fbbcd5714e6" />
  <br>
  <em>▲ orgel_GRADUATE_F002A_16 回路図</em>
  <br>
  <br>
<img width="80%" alt="PUYA_orgel_F002A_8_SPI_BTL" src="https://github.com/user-attachments/assets/5aa26d75-bc4f-4158-be0e-1b68986c8a6d" />
  <br>
  <em>▲ orgel_GRADUATE_F002A_8 回路図</em>
  <br>
</p>


### 🗺 基板レイアウト (PCB Layout)

<p align="center">
  <!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="38%" alt="PUYA_orgel_F002A_16_SPI_BTL (1)" src="https://github.com/user-attachments/assets/1416b5d8-1c3f-485d-825f-c15140335434" />
<img width="40%" alt="PUYA_orgel_F002A_8_SPI_BTL (1)" src="https://github.com/user-attachments/assets/e26ad868-0912-4b9e-adb2-910650182b92" />
  <br>
<img width="38%" alt="PUYA_orgel_F002A_16_SPI_BTL (2)" src="https://github.com/user-attachments/assets/0cbb202c-fad3-4553-b1bc-b9904ca9d3f0" />
<img width="40%" alt="PUYA_orgel_F002A_8_SPI_BTL (2)" src="https://github.com/user-attachments/assets/865ef848-0649-4132-b0e5-b926eb1e458e" />
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：3Dイメージ）</em>
  <br>
  <br>
<img width="35%" alt="PUYA_orgel_F002A_16_SPI_BTL (3)" src="https://github.com/user-attachments/assets/4701d556-f6dd-4c02-8627-535bc64901a4" />
<img width="39%" alt="PUYA_orgel_F002A_8_SPI_BTL (3)" src="https://github.com/user-attachments/assets/a5abd468-4d61-491d-a45d-bd2fa0465c16" />
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGNDノイズ対策仕様）</em>
  <br>
</p>

### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（PY32等）のはんだ付けには、フラックスを活用するのがコツです。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。
<img src="https://github.com/user-attachments/assets/b5408cc8-f927-4564-9822-16aa7b7236d5" alt="261004_GRADUATE (0)" width="30%">
 <img src="https://github.com/user-attachments/assets/918297a7-33f5-4bb5-ad27-0e0875e74cf3" alt="261004_SNOW_MIKU" width="30%">
 <img src="https://github.com/user-attachments/assets/e397bdcd-33c8-4351-b9df-66618970af80" alt="261004_GRADUATE (1)" width="30%">

---

## 🤝 若き技術者の皆様へ（お力添えのお願い）

このプロジェクトをご覧いただき、ありがとうございます。管理人の ToyDr-W（渡辺）です。
私はおもちゃを直したいという情熱や、諸先輩方の素晴らしい回路・コードを自分なりにカスタマイズする楽しさに惹かれて活動していますが、実は事務畑一筋で生きてきたため、現代のITコミュニティにおける「スマートなファイル管理」や「オープンな開発環境（PlatformIOなど）への最適化」といった最新のセオリーには詳しくありません。
現在のリポジトリは、手元にあるソースコードや階層構造をそのまま登録した状態です。もしよろしければ、皆様が普段使われている「Gitの整理術」や「モダンなビルド環境の知識」を、このプロジェクトを未来へ繋ぐために少しだけお分けいただけないでしょうか。

### 📁 例えば、以下のようなアドバイスや実務を歓迎します

• リポジトリのクリーンアップ：ビルド時の一時ファイルを除外する .gitignore の適切な設定など
• モダンな環境へのコンバート：VSCode等で誰もが一発でビルドできるようにするための環境構築の提案
• コードの見通し改善：他のドクターが曲の差し替えやピンアサインをより簡単に行えるような、フォルダ配置や構成のリファクタリング提案

### 📬 参加方法

高度な技術論で私からお返しすることは難しいかもしれませんが、皆様からいただいたご提案（プルリクエストやIssue）は、責任を持って丁寧・誠実に確認し、承認（マージ）させていただきます。
世代を超えて、この小さな電子オルゴールの技術を次の時代へ、そして未来の子供たちへ残すため、バックアップメンバーとして力を貸していただける方をお待ちしております。どうぞよろしくお願いいたします。

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/11/08**: v1.0.4 回路図・基板レイアウト例を変更 ピン割り当て変更を反映して更新
- **2026/11/08**: v1.0.3 メインソースのupdate `SPIのISP書き込み` に対応してピン割り当てを変更
- **2026/11/08**: v1.0.2 アプリソースのupdate `apl_SW_GRADUATE.c` を `SPIのISP書き込み` に対応
- **2026/11/08**: v1.0.1 フォルダ構成の見直し 新旧プロジェクト別にフォルダ作成し、TOP画面の視認性を大幅に改善
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版）
</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [PUYA電子オルゴールVer1_4 (ADPCMをサポート) - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1077.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/527)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
