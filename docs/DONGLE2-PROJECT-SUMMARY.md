# Dongle2 プロジェクト 総合まとめ

**プロジェクトオーナー**: 宮下博行 (mityashitaAdacotech)
**作成日**: 2026年4月14日
**ステータス**: 情報収集・計画フェーズ

---

## 1. プロジェクト概要

### 背景
アダコテックでは、製品のライセンス認証にSentinel LDK（Thales/Gemalto製）のUSBドングルを使用してきた。しかし、このドングルが**2026年5月1日で販売終了**となるため、新しいドングルへの移行が必要となった。

### 経緯
1. 当初はドングルレス化（PC個体認証方式）が検討された
2. 2026年4月9日の会議（宮下・松本・植草）で、ドングルレス化の課題を整理
3. 既存ユーザーの対応負荷、現場の利便性、VTV環境の制約から**ドングルレス化は断念**
4. **全製品で新ドングルへの移行を決定**

### 目標
- 新しいドングルの選定と対応
- 既存の読み込みライブラリ・書き込みアプリケーションの拡張or置き換え
- 新旧ドングル両対応のSDK開発
- ADIリリースのブロッカー解消

---

## 2. 現行システム

### 現行ドングル: Sentinel LDK v7.10
- **メーカー**: Thales (旧 Gemalto / SafeNet)
- **タイプ**: USB Type-A
- **販売終了**: 2026年5月1日
- **特徴**: 専用DLLを使わないと読み書きできない高セキュリティ仕様

### ドングルの使われ方（2パターン）

#### パターン1: ADIC（AI開発プラットフォーム）
- ADICで学習 → モデルを暗号化（公開鍵使用）
- ローカルPCでドングルの秘密鍵で復号化して実行
- **モデルとドングルが1対1で紐づく**
- 暗号キー種別: ADI Solo / Fusion の2種 + 4社個別キー

#### パターン2: その他（Shiwaketter, SDK等）
- アプリケーション自体にロックをかける
- ドングルが挿さっているか＋対応するドングルかを照合
- モデルの暗号化は関係なし

### 認証フロー（新ドングル対応後）
```
ドングル挿入 → モデル確認
  ├─ 暗号化されている → 秘密鍵で復号化（旧来方式）
  └─ 暗号化されていない → ライセンスキー照合
       ├─ ADI Solo キーに適合？
       ├─ Fusion キーに適合？
       └─ 4社個別キーに適合？
```

### ライセンス種別一覧
| 種別 | 用途 | 対象プロダクト |
|------|------|---------------|
| ada-common | 共通ライセンス | 汎用 |
| Shiwake-L | 仕訳L | Shiwaketter |
| Shiwake-R | 仕訳R | Shiwaketter |
| Fusion | フュージョン | ADI Fusion |
| pokamiru-solo | ポカミルソロ | ポカミル |
| Adacotech PoC | PoC用 | デモ・評価 |
| Adacotech Demo | デモ用 | デモ・評価 |

---

## 3. 既存リポジトリ

### ada-archiver (C++)
- **用途**: ドングル読み書き・暗号化・復号化など多機能
- **利用実績**: 様々なプロダクトで利用
- **場所**: `vendor/ada-archiver` (git submodule)
- **備考**: H.ARCフレームワークのDLLビルドがこれを使って復号化している

### dongle-handler (Rust)
- **用途**: ドングルの読み込み＆鍵照合のみのミニマム実装
- **利用実績**: Shiwaketter系統
- **場所**: `vendor/dongle-handler` (git submodule)
- **備考**: ada-archiverをRustで呼ぶのが面倒だったため作られた

### mint
- **用途**: ライセンス発行、管理、ドングルの書き込み
- **場所**: `vendor/mint` (git submodule)
- **備考**: 機能過多。全機能の再現は不要。ライセンスの発行・管理・秘密鍵の書き込みができればOK
- **現状**: ライセンス発行以外の管理機能はほぼ使われていない。連携機能も最近動作しなくなった

### pubkey_creater
- **用途**: ドングルから公開鍵を抽出するツール
- **場所**: `vendor/pubkey_creater` (git submodule)
- **備考**: siriusからバイナリを拾ってくるのが手っ取り早い

---

## 4. 技術的課題

### 課題1: DLLとの互換性
- dongle-handlerがRust版で書かれている
- 既存システムで利用されているDLLとの互換性で手直しが必要な可能性
- Sentinel DLLは専用のもの（僕らしか発行できないDLL）

### 課題2: 複数ドングル問題
- 同じマシンにドングルが2本挿さった場合、どちらを選択するかのインターフェースがSentinel DLLにない
- 学習用とランタイム用で秘密鍵を分けたドングルを作成することでビジネス的に回避可能
- 開発用には両方の機能を持つドングルが既に存在

### 課題3: 暗号化モデルのバイナリ互換性
- 既存ユーザーの暗号化モデルをそのまま動作させることが**必須条件**
- 新SDKは旧来の暗号化モデルも新しいモデルも両方読めるようにする必要がある
- モデルは認証プロセスから切り離されている（旧モデルも新モデルも動く）

### 課題4: 新ドングル未選定
- 新しいドングルのメーカー・型番はまだ未定
- 要件: 旧ドングルのサポートが可能であること
- USB Type-C対応が望ましいが、VTV環境はType-Aのみの場合あり

### 課題5: 既存ユーザー移行
- **Shiwaketter系**: SDK更新のみでOK（ライト）
- **ADI Solo**: SDK更新 + ドングル変更なし
- **ADI 個別契約(4社)**: SDK更新 + ドングル変更 + モデル再暗号化の可能性（ヘビー）
- **東洋鋼鈑パターン**: 自社開発実行モジュールの変更が必要（DLL差し替えで対応予定）

---

## 5. 開発スコープ

### 必須の開発アイテム
1. **新ドングルの選定** — 互換性、Type-A/C、価格、供給性を考慮
2. **読み込みライブラリの更新** — 新ドングルのAPIを使った読み込み・鍵照合
3. **書き込みアプリケーション** — mintの必要機能をミニマムに再実装
4. **SDK更新** — 新旧ドングル両方に対応する認証ロジック

### mintの再実装方針
- 全機能の再現は**重要ではない**
- 必要な機能:
  - ライセンスの発行
  - ライセンスの管理
  - ドングルへの秘密鍵の書き込み
- ミニマムに作り直してOK

### 開発言語
- Rustを希望（dongle-handlerの延長線）
- 詳細は別途検討（Google Docに議論あり）

---

## 6. ブロッカーと依存関係

```
新ドングル選定
  └→ 読み込みライブラリ開発
       └→ SDK更新
            └→ ADIオンプレ版リリース ← ブロッカー
  └→ 書き込みアプリ(mint後継)開発
       └→ ライセンス発行業務
```

- **ADIリリースのブロッカー**: 新ドングル対応を完了させないとADIをリリースできない
- ADIオンプレの開発と並行して進める必要がある

---

## 7. 関係者

| 名前 | 役割 |
|------|------|
| 宮下博行 | プロジェクトオーナー、技術詳細把握 |
| 植草康二 | ドングル関連リポジトリ管理者、現状整理担当 |
| 松本和希 | プロダクト側、ライセンス運用、顧客対応 |
| 酒井隆太郎 | エンジニアチームマネジメント |
| 小嶋陽介 | エンジニア（ドングルから公開鍵抽出の担当） |

---

## 8. 参考資料

### Slack
- チャンネル: `#03_プロダクト開発部` (C04KLH96EQ7)
- ドングル関連スレッド: 2026-04-10 14:37 (植草→宮下)
- Miroボード共有: 2026-04-13 12:47 (植草)

### Notion
- [AdICライセンス発行手順書](https://www.notion.so/adacotech/AdIC-680b862c3beb4ceeb9010b56eeefb095)
  - ドングルの初期化手順
  - mintを使用したドングルへの暗号キー書き込み手順
  - AdaInspector Cloudと暗号キーの紐づけ手順
  - ドングルの管理手順

### Google Drive
- [Sentinel LDK v7.10 SDK](https://drive.google.com/drive/folders/1O-7YFPN6paGlbu6ltQ7gtYjd6IywoIy-) (Windows/Linux/MacOS/Android)
- [LDKデモ動画](https://drive.google.com/drive/folders/1twGsy-XRvlkAZpVOkUfqJfgYZ2zc3yzK)
- [ライセンスUSBドングル管理表](https://docs.google.com/spreadsheets/d/11mEQX_NUVl2xJGAbnNLcajabEU7X6ckaVu3m64RbAYc)

### Google Meet議事録
- [ドングル サ終ゴール地点すり合わせ](https://docs.google.com/document/d/1t4CadZSt_Ii8BBC7SW8KKwJwib8-DBj3KcbuOCsAqDY) (2026-04-09)
- [ドングル継続になったのでドングルについて](https://docs.google.com/document/d/110-t7tNTBL4W6XzuJYrSPX43MpslhFQYjawgGIXmR8s) (2026-04-09)

### Miro
- [ドングルの使われ方整理](https://miro.com/app/board/uXjVGj7Hx90=/?share_link_id=977259518388) (植草作成)

### GitHub リポジトリ
- [ada-archiver](https://github.com/adacotech/ada-archiver) — C++, ドングル読み書き・暗号化
- [dongle-handler](https://github.com/adacotech/dongle-handler) — Rust, ドングル読み込み&鍵照合
- [mint](https://github.com/adacotech/mint) — ライセンス発行・管理・書き込み
- [pubkey_creater](https://github.com/adacotech/pubkey_creater) — 公開鍵抽出ツール

---

## 9. 用語集

| 用語 | 説明 |
|------|------|
| Sentinel LDK | 現行ドングル製品（Thales/Gemalto製）。2026年5月販売終了 |
| ADIC | AdaInspector Cloud。AI学習プラットフォーム |
| ADI | AdaInspector。製品ブランド |
| ADI Solo | ADIの単体ライセンス形態 |
| Fusion | ADI + Shiwaketter統合ライセンス形態 |
| Shiwaketter | 仕訳検査システム |
| ポカミル | ポカヨケ検査システム |
| VTV | 顧客のクローズドネットワーク環境（クラウド通信不可） |
| mint | ライセンス発行・管理・ドングル書き込みアプリ |
| ada-archiver | ドングル読み書き・暗号化ライブラリ(C++) |
| dongle-handler | ドングル読み込み・鍵照合ライブラリ(Rust) |
| H.ARCフレームワーク | アダコテックの推論実行フレームワーク |
| SDK | ソフトウェア開発キット（顧客に提供するDLL等） |
| DLL | ダイナミックリンクライブラリ（Windows） |
| 秘密鍵 | ドングル内に格納される暗号鍵。1ドングルに1つ |
| 公開鍵 | 秘密鍵と対になる鍵。クラウド側やADICで使用 |
