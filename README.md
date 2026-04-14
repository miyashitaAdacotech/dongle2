# dongle2

アダコテック製品群（ADI、Shiwaketter、ポカミル等）の新ドングル認証システム。

現行の Sentinel LDK v7.10（Thales/Gemalto製）が 2026/5/1 で販売終了となるため、後継ドングルへの移行を行うプロジェクト。

## ステータス

情報収集・計画フェーズ

## ディレクトリ構成

```
dongle2/
├── README.md                          このファイル
├── .claude/rules/domain-expert.md     AI アシスタント用ドメイン知識
├── docs/
│   ├── DONGLE2-PROJECT-SUMMARY.md    プロジェクト総合まとめ（最重要）
│   ├── meetings/                      会議議事録
│   ├── notion/                        Notion から取得した資料
│   └── references/                    参考資料（Sentinel LDK情報、Miro等）
└── vendor/                            既存関連リポジトリ（git submodule）
    ├── ada-archiver/                  C++ ドングル読み書き・暗号化
    ├── dongle-handler/                Rust ドングル読み込み・鍵照合
    ├── mint/                          ライセンス発行・管理・書き込み
    └── pubkey_creater/                公開鍵抽出ツール
```

## 参考ドキュメント

- **[プロジェクト総合まとめ](docs/DONGLE2-PROJECT-SUMMARY.md)** — 背景・現行システム・課題・開発スコープ・関係者・資料リンク
- [会議議事録（ゴール地点すり合わせ）](docs/meetings/2026-04-09_dongle-goal-alignment.md)
- [会議議事録（技術詳細）](docs/meetings/2026-04-09_dongle-technical-details.md)
- [Sentinel LDK 情報](docs/references/sentinel-ldk-info.md)

## git submodule の取得

```bash
git submodule update --init --recursive
```
