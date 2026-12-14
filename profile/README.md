<img src="pgextwin-mark.svg" alt="pgextwin" width="180">

# PostgreSQL extensions for Windows

pgextwin is an independent community project that publishes **unofficial Windows x64 binaries** for selected PostgreSQL extensions.

- **Extension catalog**: Browse **52 extensions** for PostgreSQL **15–19** on the [English extension catalog](https://pgextwin.github.io/catalog/en/) or [published GitHub Releases](https://github.com/pgextwin/build/releases). A new upstream version becomes available to download only after its Release is published.
- **Windows CLI**: Use the [pgextwin Windows CLI](https://pgextwin.github.io/catalog/en/cli.html) (v0.8.0) to search and download pgextwin extension ZIPs individually or in bulk, as well as verified external provider packages (such as PostGIS/pgRouting/pgSphere bundles, `oracle_fdw`, `pg_trickle`, `pg_crash`, PgBouncer, and psqlODBC) with SHA-256 verification.

Choose the ZIP matching your PostgreSQL major version, verify its SHA-256 checksum, and follow the extension's installation instructions. External packages downloaded through the CLI come directly from their respective providers rather than pgextwin builds, and follow each provider's license and compatibility terms. Additional verification materials depend on the Release.

Upstream authors maintain extension functionality and documentation. pgextwin is not affiliated with or endorsed by PostgreSQL, EDB, or these upstream projects. The applicable license is included with each distribution.

[English catalog](https://pgextwin.github.io/catalog/en/) · [Windows CLI (EN)](https://pgextwin.github.io/catalog/en/cli.html) · [Build & Releases](https://github.com/pgextwin/build) · [Catalog repo](https://github.com/pgextwin/catalog)

---

# Windows向けPostgreSQL拡張機能

pgextwinは、PostgreSQL拡張機能の**非公式Windows x64バイナリ**を公開するコミュニティプロジェクトです。

- **拡張機能カタログ**：PostgreSQL **15〜19**向けの**52種類の拡張機能**を[日本語の拡張機能カタログ](https://pgextwin.github.io/catalog/ja/)または[公開済みGitHub Releases](https://github.com/pgextwin/build/releases)で確認・ダウンロードできます。新しい上流バージョンは、各拡張機能のReleaseが公開された後に取得可能になります。
- **Windows CLI**：[pgextwin Windows CLI](https://pgextwin.github.io/catalog/ja/cli.html)（v0.8.0）を使うと、pgextwin配布の拡張機能ZIPを個別または一括で取得できるほか、外部提供元の公式パッケージ（PostGIS／pgRouting／pgSphereバンドル、`oracle_fdw`、`pg_trickle`、`pg_crash`、PgBouncer、psqlODBC など）もSHA-256照合付きでダウンロードできます。

利用中のPostgreSQLメジャーバージョンに一致するZIPを選び、SHA-256チェックサムを照合してから、各拡張機能のREADMEに従って導入してください。CLI経由で取得する外部パッケージはpgextwin独自ビルドではなく各提供元の原本であり、ライセンスや互換性は各提供元に従います。SHA-256以外の検証資料の有無はReleaseによって異なります。

拡張機能の機能・使い方は上流プロジェクトが案内しています。pgextwinはPostgreSQL、EDB、各拡張機能の開発元とは独立しており、公式の承認を受けた配布ではありません。ライセンスは配布物に同梱されています。

[日本語カタログ](https://pgextwin.github.io/catalog/ja/) · [Windows CLI（日本語）](https://pgextwin.github.io/catalog/ja/cli.html) · [ビルド・リリース](https://github.com/pgextwin/build) · [カタログリポジトリ](https://github.com/pgextwin/catalog)
