# Plan — LMili 适配版

- 原仓：https://github.com/plan-player-analytics/Plan （克隆时 HEAD `4fffcc8`，2026-12-24；上游 5.9 线，最新 tag `5.9.3986`，本版版本固定为 `5.9-lmili.1`）
- 协议：LGPL-3.0，保留原仓 `LICENSE` 与署名。
- 通用 jar（Bukkit/Folia/Sponge/Velocity/Bungee/Nukkit 同包），Gradle 根在 `Plan/` 子目录。

## 调度适配（上游 Folia 优先）

上游已声明 `folia-supported: true`，并有独立 `folia` 模块
（platform-abstraction-layer-folia）；主类 `Plan.onLoad()` 检测到 Folia 后
反射加载 `FoliaPlatformLayer`，其 RunnableFactory 负责全部定时/异步任务，
`cancelAllTasks()` 在 Folia 上跳过 `Bukkit.getScheduler().cancelTasks()`。
本次保留上游 Folia 路径，仅在 `Plan.isFolia()` 增加 LMili 检测
（反射 `fun.bm.mili.api.Mili.isSupported()`，无编译期依赖），
使 LMili 上必然走 FoliaPlatformLayer。未引入 lmili-api 适配层。

## 改动清单

- 新增 `Plan/bukkit/src/main/resources/lmili.json`：id `lmili.plan`，
  通用插件声明真实主类 `com.djrapitops.plan.Plan`，随 shadowJar 进 jar 根目录。
- `plugin.yml`：新增 `mili-supported: true`（`folia-supported: true` 上游已有）。
- `Plan/build.gradle`：版本固定 `5.9-lmili.1`。上游靠
  `git rev-list --count HEAD` 推导 build 号，浅克隆得到负数、删 `.git` 后解析失败。
- `Plan/common/build.gradle`：资产时间戳任务的 `git log` 加 `ignoreExitValue`，
  无 `.git` 时回退当前时间（上游代码本有空输出回退）。
- 新增 `.github/workflows/build-release.yml`：push(main)+workflow_dispatch，
  JDK 25，在 `Plan/` 下 `bash gradlew :plugin:shadowJar -x test`，
  softprops 发 `Plan/builds/Plan-*.jar`（shadowJar 的 destinationDirectory
  是 `$rootDir/builds/`，非 manifest 预估的 `Plan/plugin/build/libs/`）。

## 已知限制（未改，如实记录）

- Web/DB/处理仍是上游自建线程池，未替换为 LMili 统一调度：
  内嵌 Jetty Web 服务、`Processing` 的 cached/single 线程池、
  `SQLDB` 的单线程 DB 执行器（HikariCP 连接池同理）、导入器的 cached 池。
  这是上游架构（离线分析 + 内嵌 Web/DB），本次不改，只如实声明；
  游戏内任务走上游 Folia RunnableFactory。
- 构建含 React dashboard（node-gradle 下载 Node、yarn 构建），本地与 CI 均需网络。
- 未做 LMili 实机运行验证；通用 jar 内其它平台（Sponge/Velocity 等）代码未动。
