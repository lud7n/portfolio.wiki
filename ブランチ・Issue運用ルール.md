# ブランチ・Issue 運用ルール

## ブランチ戦略

| ブランチ | 用途 |
|----------|------|
| `main` | 本番。直接コミット不可 |
| `feat/*` | 新機能開発 |
| `fix/*` | バグ修正 |
| `style/*` | スタイル・デザイン調整 |
| `refactor/*` | リファクタリング |
| `docs/*` | ドキュメント更新 |

### ブランチ命名例

```
feat/loading-screen
feat/skills-page
fix/circle-reveal-flash
style/scrollcta-hover
```

## Issue 運用

1. 機能追加・バグは必ず Issue を立ててから着手
2. Issue タイトル形式: `feat: 〇〇の実装` / `fix: 〇〇のバグ修正`
3. PR マージ時に Issue を自動クローズ（`Closes #番号` を PR 本文に記載）

## PR 運用

1. PR は `/ship` スキル（Claude Code）で作成
2. squash merge でマージ
3. マージ後はブランチを削除

## コミットメッセージ

```
feat: 変更内容の要約
fix: バグ修正内容
style: スタイル変更
refactor: リファクタリング内容
docs: ドキュメント更新
```

## プロジェクトボードとの連携

Issue 作成 → `Todo` に自動追加  
PR レビュー中 → `In Progress` に手動移動  
PR マージ → `Done` に自動移動
