<p align="center">
  <img src="tray.png" width="96" alt="Tar V アイコン">
</p>

<h1 align="center">Tar V</h1>

<p align="center">
  <strong>高速・シンプル・カスタマイズ自在な Windows ローカルランチャーパネル</strong><br>
  <sub>アプリ・ゲーム・ファイル・フォルダ・ショートカットを一元管理 · 完全ローカル動作 · サンドボックス＆厳格 CSP</sub>
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <strong>日本語</strong>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="#画面プレビュー">画面プレビュー</a>
  &nbsp;·&nbsp;
  <a href="#主な機能">主な機能</a>
  &nbsp;·&nbsp;
  <a href="#インストールと更新">インストール</a>
  &nbsp;·&nbsp;
  <a href="#セキュリティ設計">セキュリティ</a>
  &nbsp;·&nbsp;
  <a href="#開発とビルド">開発</a>
  &nbsp;·&nbsp;
  <a href="#よくある質問">FAQ</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.1-61269C?style=flat-square" alt="Version 2.0.1">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/framework-Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="MIT License"></a>
</p>

---

## 概要

Tar V は Windows 向けのローカル・クイックランチャーです。アプリケーション、Steam ゲーム、ファイル、フォルダ、URL、ショートカットをグローバルホットキーひとつで呼び出せるパネルに集約し、デスクトップやスタートメニューに散らばる起動導線をすっきり整理します。

ドラッグ＆ドロップ追加、グループ管理、一括編集、管理者権限起動、自動非表示、多彩なキーボード／マウス切替に対応。設定やアイコンキャッシュはすべてローカルに保存され、アカウントやクラウド通信は一切不要です。

---

## 画面プレビュー

### ランチャーパネル

<p align="center">
  <img src="docs/screenshots/panel.png" width="760" alt="Tar V ランチャーパネル">
  <br>
  <sub>グループ分類、即時検索、Windows ネイティブアイコン、ワンクリック起動</sub>
</p>

### 設定センター

<table>
  <tr>
    <td align="center"><strong>ダークモード</strong></td>
    <td align="center"><strong>ライトモード</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/settings.png" alt="Tar V ダーク設定センター"></td>
    <td><img src="docs/screenshots/settings-light.png" alt="Tar V ライト設定センター"></td>
  </tr>
</table>

> [!NOTE]
> スクリーンショットはテスト設定および Windows 標準項目を使用しており、個人ファイル・アカウント・ローカルパスは含みません。

---

## 主な機能

- **素早い呼び出しと起動**：カスタムグローバルホットキー、シングル／ダブルクリック起動、通常起動・都度管理者起動、起動後／フォーカス喪失時／`Esc` 自動非表示、画面中央またはカーソル付近表示。
- **項目とグループ管理**：アプリ・ゲーム・ファイル・フォルダ・URL・`.lnk`/`.url` 対応、ドラッグ＆ドロップ追加、フォルダ一括取り込み、グループ作成／並べ替え、挿入・入替ドラッグモード、右クリックメニュー操作。
- **検索と一括メンテナンス**：名称・グループ即時絞り込み、複数項目の一括移動や引数／管理者フラグ変更、名前順ソート、重複排除、リンク切れ検出・削除、空グループ整理。
- **外観とタブ切替**：ダーク／ライト／システム連動テーマ、配色・透過率・角丸・列数・フォントサイズ・アイコンのみ表示に対応。クリック・ホバー・ホイール・数字キー `1`–`9` でグループ切替。
- **バックアップと復元**：JSON 書き出し、型・長さ・参照整合性検証、自動起動・ホットキー・管理者項目を明示確認する安全なインポート。

---

## 設定センター構成

| カテゴリ | 設定項目 |
| :--- | :--- |
| **一般** | 表示言語、サインイン時自動起動、検索ボックス表示 |
| **外観** | テーマ、設定センター連動モード、配色、透過率、角丸、列数、ラベル表示、文字サイズ |
| **動作設定** | シングル／ダブルクリック、ドラッグ方式、起動後非表示、フォーカス喪失時非表示 |
| **表示・非表示** | グローバルホットキー、`Esc` 挙動、ウィンドウ位置と中央配置 |
| **タブ切替** | ホバー・マウスホイール・数字キー切替 |
| **標準ツール** | Windows 組み込みユーティリティへのショートカット |
| **メンテナンス** | アイコン修復、並び替え、重複整理、リンク切れ・空グループ削除 |
| **バックアップ** | 設定のエクスポート、差分確認付きインポート |

---

## インストールと更新

1. [Releases](../../releases) から `Tar V Setup 2.0.1.exe` をダウンロードして実行します。
2. インストール先フォルダとショートカット作成有無を選択します（NSIS ビルド、Windows アンインストール一覧へ自動登録）。
3. 起動後、設定センターでグローバルホットキーとよく使う項目を登録します。

2.0.0 / 1.x からのアップグレードでは既存グループ・項目・設定を保持し、廃止された実験フィールドを自動整理します（念のため更新前に JSON バックアップ取得を推奨）。

<details>
<summary><strong>2.0.1 メンテナンス更新・2.0.0 大型刷新の要点を見る</strong></summary>

- **2.0.1**：取り込み保存失敗時の整合性修正、ショートカット元情報の保持と再解決、フォルダ種別アイコンの一貫化、Discord 等 Squirrel.Windows アプリを含むアイコン解析改善、完全ソース単位キャッシュ分離、トランザクション設定保存、構造化エラー表示。
- **2.0.0**：ショートカット指定アイコン／Steam プロトコル対応、横並びタブの刷新設定センター（即時プレビュー＆キャンセル復元）、主設定からの大型アイコンデータ分離、LRU 上限管理、厳格サンドボックス／CSP 強化。

</details>

---

## セキュリティ設計

| 境界 | 防護策 |
| :--- | :--- |
| **起動引数** | 引数を配列解析しシェル経由せずプロセス生成；バッチファイルは専用エスケープし `%VAR%` / `!VAR!` 展開ペイロードを拒否 |
| **管理者起動** | Windows UAC 経由で都度昇格要求し、対象パスと引数を厳密分離 |
| **PowerShell** | UTF-16LE `EncodedCommand` でリテラル渡し |
| **Renderer 隔離** | `sandbox` / `contextIsolation` 有効、`nodeIntegration` 無効、外部遷移・ポップアップ遮断 |
| **CSP** | 外部スクリプト・インラインスクリプト・インラインイベント・プラグインを全面禁止しフォントをローカル同梱 |
| **設定インポート** | 許可フィールド／型／上限チェック、孤立グループ・重複 ID 拒否、機微変更の明示確認 |
| **IPC & ファイル境界** | 送信元ウィンドウ／フレーム検証、項目 ID のみ受け取りメインプロセスで再読込、正規化パス境界チェック |
| **リリース監査** | パッケージ内のローカルパス・認証情報パターン・個人痕跡を自動スキャン |

> [!CAUTION]
> 悪用可能な脆弱性詳細は公開 Issue に記載しないでください。技術詳細を含まない Issue で非公開連絡窓口を依頼してください。

---

## 開発とビルド

要件：Windows 10 / 11（x64）、Node.js 20+、npm。

```powershell
git clone https://github.com/StarsofDeduce/Tar-V.git
cd Tar-V
npm install
npm start
```

```powershell
npm test               # Node.js 機能・セキュリティテスト
npm run test:renderer  # Electron レンダラー回帰テスト（サンドボックス・CSP 検証）
npm run dist           # NSIS インストーラー＆展開版ビルド
npm run audit:release  # リリース成果物の機微情報監査
```

<details>
<summary><strong>プロジェクト構成を見る</strong></summary>

```text
Tar-V/
├── main.js                  # Electron メインプロセス・トレイ・IPC
├── preload.js               # 制限付き Renderer API ブリッジ
├── lib/                     # 引数処理・設定検証・アイコンキャッシュ・セキュリティ境界
├── renderer/                # パネル・設定センター UI・スタイル・ローカルフォント
├── scripts/                 # リリース監査スクリプト
├── test/                    # 機能・セキュリティ・UI 回帰テスト
├── docs/screenshots/        # README スクリーンショット
└── LICENSE                  # MIT License
```

</details>

---

## よくある質問

<details>
<summary><strong>一部ゲームが汎用アイコンになる理由は？</strong></summary>

`steam://` 等のプロトコルリンクは直接画像を持たないことがあります。ショートカット記載のローカルアイコンを優先し、存在しない場合はプロトコル既定アイコンへフォールバックします。更新後に古いアイコンが残る場合は「設定センター → メンテナンス → アイコン修復」を実行してください。

</details>

<details>
<summary><strong>複数 PC 間で同期できますか？</strong></summary>

クラウド同期はありません。「バックアップと復元」から JSON を書き出して他 PC へインポートしてください。

</details>

<details>
<summary><strong>macOS / Linux に対応していますか？</strong></summary>

現在 Windows 専用です（アイコン抽出・ショートカット解決・グローバル起動・NSIS パッケージングが Windows 依存のため）。

</details>

---

## ライセンス

[MIT License](./LICENSE)

<p align="center">
  <sub>Made with care by <a href="https://github.com/StarsofDeduce">StarsofDeduce</a></sub>
</p>
