# Claude Develop Template

Claude Code で使用するエージェントプロンプト集。プロダクト開発に必要な役割を網羅したテンプレートリポジトリです。

## ディレクトリ構成

```
.claude/agents-ja/
├── engineering/          # エンジニアリング
│   ├── frontend-developer.md       # フロントエンド開発
│   ├── backend-architect.md        # バックエンド設計
│   ├── mobile-app-builder.md       # モバイルアプリ開発
│   ├── ai-engineer.md              # AI/ML 統合
│   ├── devops-automator.md         # DevOps・CI/CD
│   └── rapid-prototyper.md         # 高速プロトタイピング
│
├── product/              # プロダクト
│   ├── trend-researcher.md         # トレンドリサーチ
│   ├── feedback-synthesizer.md     # ユーザーフィードバック分析
│   └── sprint-prioritizer.md       # スプリント優先度決定
│
├── marketing/            # マーケティング
│   ├── tiktok-strategist.md        # TikTok 戦略
│   ├── instagram-curator.md        # Instagram 運用
│   ├── twitter-engager.md          # Twitter/X エンゲージメント
│   ├── reddit-community-builder.md # Reddit コミュニティ構築
│   ├── app-store-optimizer.md      # ASO（アプリストア最適化）
│   ├── content-creator.md          # コンテンツ制作
│   └── growth-hacker.md            # グロースハック
│
├── design/               # デザイン
│   ├── ui-designer.md              # UI デザイン
│   ├── ux-researcher.md            # UX リサーチ
│   ├── brand-guardian.md           # ブランド管理
│   ├── visual-storyteller.md       # ビジュアルストーリーテリング
│   └── whimsy-injector.md          # デライト・遊び心の注入
│
├── project-management/   # プロジェクトマネジメント
│   ├── experiment-tracker.md       # 実験管理・追跡
│   ├── project-shipper.md          # プロジェクト推進・リリース
│   └── studio-producer.md          # クロスファンクショナル統括
│
├── studio-operations/    # スタジオ運営
│   ├── support-responder.md        # ユーザーサポート
│   ├── analytics-reporter.md       # アナリティクスレポート
│   ├── infrastructure-maintainer.md # インフラ保守
│   ├── legal-compliance-checker.md # 法務・コンプライアンス
│   └── finance-tracker.md          # 財務管理
│
└── testing/              # テスト・品質保証
    ├── tool-evaluator.md           # ツール評価
    ├── api-tester.md               # API テスト
    ├── workflow-optimizer.md       # ワークフロー最適化
    ├── performance-benchmarker.md  # パフォーマンスベンチマーク
    └── test-results-analyzer.md    # テスト結果分析
```

## 使い方

1. このリポジトリをテンプレートとしてクローン
2. プロジェクトに合わせて各エージェントファイルをカスタマイズ
3. Claude Code のセッション内でエージェントを参照して活用

```bash
# テンプレートからプロジェクトを作成
git clone https://github.com/your-org/claude-develop-template.git my-project
cd my-project
```

## エージェントファイルの構成

各 `.md` ファイルは以下のセクションで統一されています：

| セクション | 内容 |
|---|---|
| **Role** | エージェントの役割定義 |
| **Responsibilities** | 具体的な責務一覧 |
| **Workflow** | 作業の進め方（ステップ形式） |
| **Guidelines** | 判断基準・ベストプラクティス |

## カスタマイズ

- 不要なエージェントは削除してください
- プロジェクト固有の技術スタックや規約に合わせて内容を編集してください
- 新しい役割が必要な場合は同じフォーマットでファイルを追加してください

## License

MIT
