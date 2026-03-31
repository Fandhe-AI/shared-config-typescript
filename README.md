# @fandhe-ai/shared-config-typescript

TypeScript（tsconfig）の共有設定。

## エクスポート

| パス | 説明 |
|------|------|
| `@fandhe-ai/shared-config-typescript/base` | strict モードの基本設定 |
| `@fandhe-ai/shared-config-typescript/react-library` | base + JSX（React ライブラリ向け） |
| `@fandhe-ai/shared-config-typescript/react-router` | base + JSX + Vite types（React Router アプリ向け） |

## 使用方法

`tsconfig.json` で `extends` に指定する:

```json
{
  "extends": "@fandhe-ai/shared-config-typescript/react-library",
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

## 開発

### セットアップ

```bash
pnpm install
```

### コミット規約

[Conventional Commits](https://www.conventionalcommits.org/ja/) を採用。
[commitlint](https://commitlint.js.org/) + [lefthook](https://github.com/evilmartians/lefthook) により自動検証。

```
<type>: <description>

# 例
feat: 新しいルールを追加
fix: 設定の不具合を修正
chore: 依存関係を更新
```

## ライセンス

Copyright © Fandhe Inc.
