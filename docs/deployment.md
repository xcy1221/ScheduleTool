# 部署流程

新环境先执行首装 SQL 创建 V1—V3，再以维护身份执行 [V4 增量 SQL](../deploy/upgrade-v4.sql)（替换应用 host），最后启动当前应用。不要改写已执行迁移。已有环境按 [维护说明](maintenance.md) 备份与演练后仅执行 V4。

## 1. 准备环境

服务器需要 Docker Engine、支持 `--wait` 的 Compose v2、已有 MySQL 8.4 和 HTTPS 反向代理。应用不创建 MySQL 或 Caddy 容器，不发布宿主机端口。

确认 MySQL 与反代的外部网络已存在，MySQL 网络配置了 IPAM 子网；选择空闲固定地址作为 `MYSQL_IPV4`。MySQL 用户 host 必须与数据库观察到的应用来源匹配。外部数据库需按实际拓扑调整 Compose 网络。

```sh
git clone https://github.com/xcy1221/ScheduleTool.git
cd ScheduleTool
cp .env.example .env
chmod 600 .env
docker network inspect mysql_default caddy-proxy
```

填写 `.env` 的数据库连接、密码、登录哈希、网络名和固定 IP。`DB_URL` 使用可解析的 MySQL 服务名，要求 TLS；需要校验证书身份时另配 JVM 信任库并使用 `VERIFY_IDENTITY`。业务时区为 `Asia/Shanghai`。

若页面与 `/schedule/api/*` 均仅允许内网访问，可设置 `APP_WEB_AUTO_LOGIN=true`，访问页面自动进入日历，无需输入密码；会话过期后自动恢复。默认 `false`。此开关不检查来源 IP，内网限制由反代/防火墙保证；不要向公网开放 REST API 或 `/auth/me`。Cookie、CSRF 和审计保留，MCP/OAuth 仍需原有认证，`APP_PASSWORD_HASH` 继续配置。改回 `false` 后清理 `auth_tokens` 可立即撤销已有免登录会话。

## 2. 首次初始化数据库

把 `deploy/database-init.sql` 复制到受保护位置，替换 `REPLACE_WITH_APP_HOST` 和 `REPLACE_WITH_RANDOM_PASSWORD`；host 使用应用实际来源，密码与 `.env` 的 `DB_PASSWORD` 一致。修改库名和账号时同步替换所有引用。

用 MySQL 管理员在同一会话完整执行私有副本：

```sh
mysql --host=DB_HOST --user=DB_ADMIN --password --ssl-mode=REQUIRED --execute='source production-init.sql'
```

密码使用交互提示。客户端遇错停止，不使用 `--force`。脚本仅用于全新库：创建 V1—V3、匹配的 Flyway 历史、应用账号和表级权限，最后输出 `SCHEDULETOOL_DATABASE_READY`。DDL 自动提交，出错后核对已执行部分，不直接重跑。

生产设置 `SPRING_FLYWAY_ENABLED=false`，不需要迁移凭据。不要授予应用库级 DML；具备审计 UPDATE/DELETE 权限时应用会拒绝启动。V1/V2 旧库只按 [V3 增量说明](../deploy/mcp/README.md) 升级。

## 3. 构建与生成登录哈希

从源码构建，无需宿主机 Java/Node：

```sh
docker compose build
docker compose run --rm --no-deps scheduletool --hash-password
```

从标准输入输入至少 12 位网页登录密码，Linux 用 Ctrl+D 结束输入；哈希命令随后退出，不连接数据库。把 BCrypt 写入 `.env`，用单引号包围以保留 `$`。填写哈希前可先用占位值构建。

构建会运行前端检查和 Maven 测试。先在工作站测试再传输 JAR 时，使用 [预构建发布包](../deploy/README.md)。离线部署需在匹配架构环境构建，传输后核对镜像和 JAR 校验和。

## 4. 配置 HTTPS 入口

统一 Nginx 托管按 [独立前端](independent-web.md) 配置，保留页面、版本资源与 API 的分流。以下片段仅用于仍保留前端入 JAR 的一体部署，保留 `/schedule` 前缀：

```caddyfile
redir /schedule /schedule/ 308
handle /schedule/* {
    reverse_proxy scheduletool:8080
}
```

Caddy 与应用必须同在 `PROXY_NETWORK`。内部 CA 需在浏览器和客户端安装信任；Compose 固定 Secure Cookie，生产须使用 HTTPS。

若配置由生成器或管理工具维护，应修改生成源、验证后 reload，避免修改生成结果后被覆盖。代理应覆盖外部传入的转发头，并限制入口到预期网络。

## 5. 启动与验证

```sh
# 只校验，不打印展开后的密码
docker compose config --quiet
docker compose up -d --wait --wait-timeout 120
docker compose ps
docker compose logs --tail 80 scheduletool
```

访问 `https://schedule.example.com/schedule/`，验证登录、CRUD、重复例外和 `/schedule/api/docs`。写入应有 `X-Request-ID`、`X-Audit-Sequence`，审计校验有效；重启后数据保留。完整项目见 [回归清单](acceptance.md)。

日志在专用 volume；日程、审计和 OAuth 授权在外部 MySQL。记录 Git 提交、镜像 ID/digest、JAR SHA-256 和迁移版本，并备份私有 `.env`。

## 6. 可选 MCP/OAuth

基础部署完成后，按 [MCP 接入](mcp.md) 和 [MCP 容器部署](../deploy/mcp/README.md) 准备 OAuth 密钥与隧道发布包。无需 AI 接入时保持默认关闭。

## 7. 部署记录

### 2026-12-17 MCP 隧道恢复

- 11 月 29 日 Docker 重启时，其他容器先取得隧道在反代网络中的固定地址，导致隧道启动失败。12 月 17 日 22:12（上海时间）将该网络改为动态分配，仅用原镜像重建隧道。后端未重启，MySQL 地址、Caddy 规则及密钥未变。
- 隧道与后端均健康，Codex 重新授权后实测 `schedule_status`、`schedule_list` 通过。配置已备份，管理基线已同步，`serverctl plan schedule` 无差异或漂移。

### 2026-11-20 顶栏与内容滚动

- 前端 `20261120-scroll1` 将垂直滚动限制在公共顶栏下方。周／日时间网格、桌面侧栏和 TODO 列表保留独立滚动。
- 本地构建和 6 项前端测试通过。Chrome 以常驻滚动条验证 1365px、360px 的顶栏宽度、日历／TODO 滚动、窄屏登录及外观面板。
- 仅切换静态前端，回退目标为 `20261120-vue-shell1`。实际上线状态由服务器管理项目记录，可用 `serverctl web inspect schedule` 核验。

### 2026-11-20 公共 Vue 外壳

- 前端 `20261120-vue-shell1` 从 `ed87d54b1da2392b349bb199676b4f8bc3e15605` 构建，公共 theme/ui 为 `1.1.0`。日历、TODO 和登录共用顶栏与外观面板，兼容周／日刻度及旧偏好。
- 经 `serverctl web publish` 切换并核验静态入口，上一版为 `20261114-vue1`。后端仍为 `4df85f6`。
- 线上 Chrome 1365px、360px 验证页面加载、外观面板与返回。健康接口返回 `UP`。

### 2026-11-15 agent 自报来源

- 已部署 [PR #11](https://github.com/xcy1221/ScheduleTool/pull/11)，后端程序源 `4df85f6b3eceba90aff5e3cc0f0ae2220875f777`；镜像 `scheduletool:agent-source-7a783f9337a0`，JAR SHA-256 `7a783f9337a00a7bb42a8c627bf1700ec6718211c599f2d60075606f981e859e`。本次无需数据库迁移；前端保持 `20261114-vue1`（程序源 `984236f`），Tunnel 镜像不变。
- 来源约定为 `CHATGPT`、`DOT`、`CODEX`，其他 agent 自报名称，不再默认填 `UNKNOWN`；本机 skill 与 Python 客户端已同步。50 项后端测试通过。
- 应用与 Tunnel 均 healthy，健康检查为 UP；真实连接器 `schedule_status` 与 OAuth MCP 验证通过，14 个工具正常，7 个写工具的来源 schema 已更新。
- 8 条日程、12 条待办、73 条审计及关联指纹不变，审计链有效。数据库与服务配置已备份并校验，`serverctl plan` 无差异或漂移，临时令牌与验证会话已撤销。

### 2026-11-14 独立前端与仅 API 后端

- 新增不可变版本资源前缀、`external-web` 后端打包 profile 及独立 `/schedule/health`；部署和 Tunnel 启动探针不再检查首页。
- `/schedule/` 及 API、Cookie/CSRF、内网免登录和 OAuth/MCP 路径保持，未修改业务数据、数据库结构、密钥或授权名单。
- 前后端实际构建源均为 `984236f0df1d76e423ebe00c6dba5e6ee36c826d`，前端版本 `20261114-vue1`，公共包 1.0.0；应用镜像 `scheduletool:web-split-3e3ad8408a71`，JAR SHA-256 `3e3ad8408a71904e2169269c215a8e772d1d479e0213c4292e870495314343e7`。后续模板/文档提交不冒充程序提交。
- 首次健康过渡发布的 `--build` 连带构建既有 Tunnel，因远端缺原二进制和许可证制品失败；serverctl 已自动回退并复核旧服务健康。随后预构建应用，以及基于原固定镜像、仅替换入口脚本的 Tunnel 薄层，再不带 `--build` 完成发布；问题已解决。Tunnel 为 `scheduletool-tunnel:0.0.16-health-20261114`，保留原客户端、许可证、密钥与授权配置。
- 本地 TypeScript/生产构建、6 项前端和 48 项隔离后端测试通过；覆盖增改删、重复与单次例外。桌面/390 px 明暗五色共 20 组布局一致，首页及外观浮层各 4 组截图逐像素一致，旧偏好、默认恢复和返回入口通过。
- 生产 1365/390 px 月/周/日、15/60 分钟刻度、明暗/色调、TODO 与返回通过；健康 200/UP，匿名 REST/无效 Bearer 为 401，缺 CSRF 为 403，OAuth 元数据及动态登录页正常，旧 JAR 两项实际静态资源路径为 404。生产未新增或修改日程，写入与重复规则使用隔离样例验证。
- 2026-11-14 17:06:56（Asia/Shanghai），实际连接器 `schedule_status` 成功返回服务器状态，确认既有 OAuth/Tunnel 真链路。前端实际切回旧版再发布 `20261114-vue1` 已通过，演练未重启后端；构建与恢复见 [独立前端](independent-web.md)。

### 2026-11-14 内网页面免登录

- 已部署 [PR #8](https://github.com/xcy1221/ScheduleTool/pull/8)，前后端均构建自 `43921791d3eda7188452712731940fa479f1a933`；镜像 `scheduletool:lan-auto-60f8f65df23d`，JAR SHA-256 为 `60f8f65df23dce56ff7627c2a8683673f7d37b3acc6cc760bcb258850358905b`。
- 生产开启 `APP_WEB_AUTO_LOGIN=true`，页面与 REST API 仍限制为内网访问。两个全新客户端免登录、Cookie/CSRF、审计链和实际 MCP 调用验证通过；应用与隧道 healthy，发布计划无差异或漂移，原有业务与审计数据指纹不变。
- 前端构建、6 项前端测试和 46 项后端测试通过。已备份数据库和配置并校验备份；未创建业务测试数据，验证会话已撤销。详细证据保留在私有维护目录。
- [PR #7](https://github.com/xcy1221/ScheduleTool/pull/7) 随后合并为 `81e277e`，仅同步下述 ISP 出站模板与说明，未替换线上 JAR。

### 2026-11-13 Tunnel ISP 出站

2026-11-13 23:09:49（Asia/Shanghai）：按用户授权将 ScheduleTool Tunnel 控制平面切换至 `http://isp-gateway:17890`。仅重建 `scheduletool-tunnel`，出站移入既有 `isp-gateway_default` 网络；Caddy 固定地址、tunnel ID、运行密钥及 `0.0.16-startup1` 镜像不变，镜像 ID 为 `sha256:d97a1dce7177e246877d908511c424dc6376eaa91d1ff3ac4ba6c830302ad3fc`。

切换前 `serverctl plan` 无漂移；配置变更后 `pull schedule --replace` 刷新基线，仅两个配置文件变化。容器官方健康检查要求的控制平面轮询已通过；应用 JAR、MySQL 和 OAuth 配置未改动，ScheduleTool 后端及既有 OpenClaw 容器的 ID、启动时间均保持。模板基线为 `7decf757`。

当日 23:15:43（Asia/Shanghai），通过现有 ChatGPT ScheduleTool 插件的真实 OAuth 通路只读调用 `schedule_status` 成功，返回 `Asia/Shanghai` 且服务器时间正常。

回退时恢复原 Tunnel 代理地址和出站网络，再单独重建 Tunnel worker；运行配置及备份保存在私有目录，不写入本文。模板和说明已通过 PR #7 合并；上述运行切换当时未部署应用代码。
