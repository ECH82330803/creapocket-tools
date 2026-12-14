# CreaPocket Tools

A collection of **100% client-side, privacy-first browser utilities** built for backend developers and digital creators. Everything runs locally in your browser—**zero server uploads, zero data retention, no sign-up required**.

🌐 **Live Portal:** [https://creapocket.xyz/](https://creapocket.xyz/)

## Included Tools

| Tool | Best For | Key Advantage |
| :--- | :--- | :--- |
| [**Java SQL Log Parameter Binder**](https://creapocket.xyz/sql-log-binder.html) | Java / Spring Boot / Backend Devs | Binds Hibernate, MyBatis, JdbcTemplate, EclipseLink & jOOQ logs into runnable SQL locally |
| [**Batch Folder Image Compressor**](https://creapocket.xyz/image-compressor.html) | Creators, Indie Devs, Designers | Compresses entire nested folders & preserves original subfolder structure in ZIP |
| [**Webtoon & Tapas Slicer**](https://creapocket.xyz/webtoon-slicer.html) | Webtoon / Comic Artists | Auto-slices tall canvases to `800×1280` (WEBTOON) or `940×1280` (Tapas) in-browser |

## 1. Java SQL Log Parameter Binder

> 🔗 **Try it online:** [https://creapocket.xyz/sql-log-binder.html](https://creapocket.xyz/sql-log-binder.html)

Stop pasting production or staging SQL logs into unknown backend servers just to replace `?` placeholders.

**Supported Frameworks & Dialects:**
- **Frameworks:** Hibernate 5 (`BasicBinder`), Hibernate 6/7 (`orm.jdbc.bind`), MyBatis / MyBatis-Plus (`Preparing:` / `Parameters:` including JSON & commas inside strings), Spring `JdbcTemplate`, EclipseLink, and jOOQ.
- **SQL Dialects:** MySQL, PostgreSQL, Oracle (`TO_TIMESTAMP` & `1/0`), and SQL Server.

**Related Guides:**
- [Complete Guide: Hibernate, JPA, MyBatis, EclipseLink & jOOQ SQL Log Parameters](https://creapocket.xyz/blog/hibernate-jpa-mybatis-sql-log-parameter-guide.html)
- [How to Fix Missing Hibernate BasicBinder Logs in Spring Boot 3](https://creapocket.xyz/blog/fix-hibernate-basicbinder-spring-boot-3-sql-logging.html)
- [Convert MyBatis Preparing & Parameters Logs to Runnable SQL](https://creapocket.xyz/blog/mybatis-preparing-parameters-to-runnable-sql.html)

## Maven `pom.xml` ↔ Gradle & Version Catalog Converter

> 🔗 **Try it online:** [https://creapocket.xyz/maven-gradle-converter.html](https://creapocket.xyz/maven-gradle-converter.html)

Convert full `pom.xml` files or single `<dependency>` snippets into **Gradle Groovy (`build.gradle`)**, **Kotlin DSL (`build.gradle.kts`)**, or **Gradle Version Catalog (`libs.versions.toml`)** locally in your browser—handling scopes, Lombok `annotationProcessor`, `<exclusions>`, BOMs, and `${property}` variables.

**Related Guide:**
- [How to Convert Maven pom.xml to Gradle (Groovy, Kotlin DSL & libs.versions.toml)](https://creapocket.xyz/blog/convert-pom-xml-to-build-gradle-kts-and-version-catalogs.html)

## 2. Batch Folder Image Compressor & Resizer

> 🔗 **Try it online:** [https://creapocket.xyz/image-compressor.html](https://creapocket.xyz/image-compressor.html)

Most online compressors flatten your files or cap you at 20 images. This tool uses `webkitdirectory` and `DataTransferItem.webkitGetAsEntry()` to process entire directory trees locally.

- **Preserves Nested Folders:** Outputs a single ZIP keeping your exact directory structure.
- **Smart Size Guard:** Prevents accidental PNG size inflation during conversion.
- **Zero Upload Limit:** Process hundreds of images without waiting on server queues.

**Related Guide:**
- [How to Batch Compress an Image Folder Without Losing Subfolder Structure](https://creapocket.xyz/blog/batch-compress-image-folder-keep-structure.html)

## 3. Webtoon & Tapas Long-Strip Slicer

> 🔗 **Try it online:** [https://creapocket.xyz/webtoon-slicer.html](https://creapocket.xyz/webtoon-slicer.html)

Built with HTML5 Canvas + JSZip so heavy comic episodes never leave your machine.

- **Presets:** WEBTOON Canvas (`800×1280`), Tapas (`940×1280`), or custom slice height.
- **Instant ZIP Export:** Cleanly numbered sequential slices ready for upload.

**Related Guide:**
- [WEBTOON Canvas Size Guide (Dimensions, File Limits & Best Settings)](https://creapocket.xyz/blog/webtoon-canvas-size-guide.html)

## Privacy Guarantee

All tools on [CreaPocket](https://creapocket.xyz/) execute strictly inside your browser's memory. Your SQL logs, database values, and artwork are never transmitted to any server.
