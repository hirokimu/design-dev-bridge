# design-dev-bridge

Figmaとコードを横断するためのClaude Codeスキル群。デザインエンジニアである[作者](https://github.com/hirokimu)がクライアントワークやプロダクト開発に実戦投入しているもので、日々更新されます。

ターゲットユーザー: フロントエンドの実装に関わるデザイナー、Figma上のデザインやデザインシステムを取り扱うエンジニア、Claudeをデザインワークフローに取り入れているチーム

**[README.md](./README.md)**

## スキル

### `figma-to-code`, `code-to-figma`
Figma MCPを介してFigmaのデザインをコードに実装、もしくは実装済みの画面をFigmaに書き出す際に、既存のデザイントークンやコンポーネントへのマッピングがより忠実に行われるようにするためのスキル。局所的な実装やレイヤーが生成されることを抑止する。

### `handoff-to-code`
Claude DesignやFigma Makeのhandoffファイルをコードに反映する際の精度を高めるスキル。既存のAIエージェント向けドキュメント類やデザインシステムと付き合わせながら、プロトタイプが忠実に実装されるようにする。

### `write-design-system-doc`
コードベースがすでにあるプロジェクトに実装されているデザインシステムを解析し、AIエージェント向けの `DESIGN.md` として書き出すスキル。
スキル内で別MCP/SaaS等を使用していない（クライアントワークで使用する際の条件を考慮）。
監査モードがあり、作成済みの `DESIGN.md` とコードの乖離をチェック可能。
[stitch-skills](https://github.com/google-labs-code/stitch-skills) をベースとしている。

## 要件

- `figma-to-code` `code-to-figma` は要Figma MCP。`code-to-figma` は Figmaへの組み込みを公式スキル(`figma-use`、`figma-generate-design` 等)へ委譲する。Code Connectは必須ではない。

## インストール

```
/plugin marketplace add hirokimu/design-dev-bridge
/plugin install design-dev-bridge@hirokimu
```

## ライセンス

Apache-2.0 - [LICENSE](./LICENSE), [NOTICE](./NOTICE) を参照
