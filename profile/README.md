<img src="pgextwin-mark.svg" alt="pgextwin" width="180">

# pgextwin

pgextwin is an independent community project that publishes unofficial Windows x64 binaries for PostgreSQL extensions. The catalog covers 63 extensions (296 builds) for PostgreSQL 15–19 on Windows x64. Browse available packages on the [Website](https://pgextwin.github.io/catalog/) ([English](https://pgextwin.github.io/catalog/en/) / [日本語](https://pgextwin.github.io/catalog/ja/)), which also lists [30 not-included items](https://pgextwin.github.io/catalog/en/not-included.html).

## CLI (v1.0.0)

`pgextwin.exe` (v1.0.0) provides four commands: `list`, `download`, `verify`, and `install`.

- Verifies packages using a signed feed and an install grant.
- `install` runs in dry-run mode by default; pass `--apply` to place the files.
- Run `CREATE EXTENSION` separately via SQL as a database administrator.
- See the [CLI Guide](https://pgextwin.github.io/catalog/en/cli.html) for details.

## Repositories & Distribution

- **Canonical repositories:**
  - [pgextwin/build](https://github.com/pgextwin/build) — Builds, recipes, and Releases
  - [pgextwin/catalog](https://github.com/pgextwin/catalog) — Catalog, website, and CLI
- **Legacy repositories:** Earlier per-extension repositories are archived. Current distribution is maintained in `pgextwin/build` and `pgextwin/catalog`.
- **Package managers & listings:** The Scoop bucket ([pgextwin/scoop-pgextwin](https://github.com/pgextwin/scoop-pgextwin)) is published. Submissions to winget and awesome-postgres are in progress.

## Notice & Licenses

- pgextwin is unaffiliated with PostgreSQL, EDB, or any upstream project, and is not an officially endorsed distribution.
- Licenses are bundled with each distributed package.
- Refer to each upstream project for extension features and usage.

## Links

- [Website](https://pgextwin.github.io/catalog/) ([English](https://pgextwin.github.io/catalog/en/) / [日本語](https://pgextwin.github.io/catalog/ja/))
- [CLI Guide](https://pgextwin.github.io/catalog/en/cli.html) ([日本語](https://pgextwin.github.io/catalog/ja/cli.html))
- [Not-Included Items (30)](https://pgextwin.github.io/catalog/en/not-included.html) ([日本語](https://pgextwin.github.io/catalog/ja/not-included.html))
- [pgextwin/build](https://github.com/pgextwin/build)
- [pgextwin/catalog](https://github.com/pgextwin/catalog)
- [pgextwin/scoop-pgextwin](https://github.com/pgextwin/scoop-pgextwin)

---

# pgextwin（日本語）

pgextwin は、PostgreSQL 拡張機能の非公式 Windows x64 バイナリを公開する独立したコミュニティプロジェクトです。PostgreSQL 15–19（Windows x64）向けに 63 拡張・296 枠を収録しています。収録一覧は [Website](https://pgextwin.github.io/catalog/)（[日本語](https://pgextwin.github.io/catalog/ja/) / [English](https://pgextwin.github.io/catalog/en/)）で公開しており、[非収録項目 30 件](https://pgextwin.github.io/catalog/ja/not-included.html)も Website に掲載しています。

## CLI（v1.0.0）

`pgextwin.exe`（v1.0.0）は `list` / `download` / `verify` / `install` の 4 コマンドを提供します。

- 署名付き feed と install grant による検証を行います。
- `install` は dry-run が既定で、`--apply` を指定するとファイルを配置します。
- 配置後の `CREATE EXTENSION` は管理者が SQL で実行してください。
- 詳細は [CLI 案内](https://pgextwin.github.io/catalog/ja/cli.html) を参照してください。

## リポジトリと配布

- **正本リポジトリ:**
  - [pgextwin/build](https://github.com/pgextwin/build) — ビルド・レシピ・Releases
  - [pgextwin/catalog](https://github.com/pgextwin/catalog) — カタログ・Website・CLI
- **旧リポジトリ:** 以前の拡張別リポジトリはアーカイブ扱いです。現在の配布は `pgextwin/build` と `pgextwin/catalog` が正本です。
- **パッケージマネージャ・掲載:** Scoop bucket（[pgextwin/scoop-pgextwin](https://github.com/pgextwin/scoop-pgextwin)）を公開しています。winget と awesome-postgres へは提出中です。

## 注意事項とライセンス

- pgextwin は PostgreSQL、EDB、各上流プロジェクトとは無関係であり、公式の承認を受けた配布ではありません。
- 各拡張機能のライセンスは配布物に同梱されています。
- 拡張機能の機能や使い方については、各上流プロジェクトの案内を参照してください。

## リンク

- [Website](https://pgextwin.github.io/catalog/)（[日本語](https://pgextwin.github.io/catalog/ja/) / [English](https://pgextwin.github.io/catalog/en/)）
- [CLI 案内](https://pgextwin.github.io/catalog/ja/cli.html)（[English](https://pgextwin.github.io/catalog/en/cli.html)）
- [非収録項目（30 件）](https://pgextwin.github.io/catalog/ja/not-included.html)（[English](https://pgextwin.github.io/catalog/en/not-included.html)）
- [pgextwin/build](https://github.com/pgextwin/build)
- [pgextwin/catalog](https://github.com/pgextwin/catalog)
- [pgextwin/scoop-pgextwin](https://github.com/pgextwin/scoop-pgextwin)
