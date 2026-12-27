# AGENTS.md — SlimefunItemAlias

给在本仓库工作的 AI / 协作者的实操指南，动手前先读完。

## 1. 项目概况

Slimefun 物品 ID 别名/合并附属：按 `config.yml` 的 `injects` 配置，把一组物品 ID 映射到同一套带 `DistinctiveItem` 的包装物品，使不同历史 ID 的物品能互相堆叠；卸载对应附属时会回滚注入。

- Bukkit 插件名：`SlimefunItemAlias`（见 `src/main/resources/plugin.yml`）
- 主类：`com.balugaq.sia.SlimefunItemAlias`
- 依赖（plugin.yml）：`Slimefun（强依赖）`
- Issue 跟踪：<https://github.com/balugaq/SlimefunItemAlias/issues>

## 2. 技术栈与构建

- **构建系统**：Gradle（Kotlin DSL，`build.gradle.kts` + `gradle/libs.versions.toml`），由 Maven 迁移而来（`pom.xml` 已删除）。
- **Java 版本**：`options.release = 21`（编译 Java 21 字节码），运行环境建议 Java 21+。
- **构建命令**：`./gradlew clean build`（本地可用系统 `gradle clean build --console=plain`）。
- **产物**：`build/libs/SlimefunItemAlias-<version>.jar`（shadowJar 产物，已注入版本号），`build/libs/` 之外的 `original`/旧 `target/` 文件不可部署。
- **版本号唯一来源**：`gradle.properties` 的 `version=`，`release.yml` 据此打 `v<version>` 标签发版。
- **plugin.yml 占位符**：为 `${version}`，由 `processResources` 的 `expand(...)` 注入，不要手填固定版本号。

## 3. 代码结构

```
├── src/main/java/com/balugaq/sia/
│   ├── ConfigManager.java
│   ├── injectors/  (5 类) — BlockInjector, ItemInjector, PluginInjector, Rollback, Utils
│   ├── interfaces/  (1 类) — Compatible
│   ├── SlimefunItemAlias.java
```

资源文件：`config.yml`、`plugin.yml`

### 核心模块

- 主类 `onLoad` 注册 `PluginInjector` 并延迟 1 tick 注入。
- `injectors/ItemInjector`：按 `injects` 组包装原物品（`canStack` 判断 PDC 中物品 ID 是否属于同组），并为组内每个 ID 生成 `fixedId` 注册到 Slimefun 注册表。
- `injectors/BlockInjector`、`Rollback`、`Utils`：方块处理、回滚与包装辅助。
- 配置：`injects`（每项是以空格分隔的一组物品 ID 字符串，解析在 `ConfigManager`）。
- **风险点**：使用 ByteBuddy 生成子类并直接修改 `Slimefun.getRegistry()`，插件卸载顺序变化时需重点测试。

## 4. 依赖与红线

- Slimefun 相关 API 一律通过 `SlimefunAddon` 规范注册；硬依赖写 `depend`，可选联动写 `softdepend`。
- 当前 Gradle 编译依赖：spigot-api 1.17、Slimefun4 2025.1、GuizhanLibPlugin 1.7.6（compileOnly）、ByteBuddy/byte-buddy-agent、bstats、Lombok。修改依赖请先更新 `gradle/libs.versions.toml`，不要在 `build.gradle.kts` 里硬写坐标。
- `compileJava.options.release` 与 Lombok 版本（当前 1.18.48）需与构建 JDK 匹配；旧 Lombok（<1.18.36）在高版本 JDK 上会注解处理失效。
- 提交前本地验收至少跑通 `gradle clean build`；不要把 `build/`、`.gradle/`、`run/`、`server/` 等产物提交进 git。
- 本仓库的 CI 包含 `build.yml`、`release.yml`、`test-compatibility.yml`，修改 workflow 后确保 `./gradlew` 前有 `chmod +x gradlew`。
