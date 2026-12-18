---
title: 配置说明
description: Halo 运行时配置：环境变量、端口、数据库连接与工作目录等说明。
---

在前面的部署文档中，为了保证部署流程的简洁，只说明了运行所必须的配置，但除了运行之外，Halo 还提供了不少其他的配置以及我们所使用的 Web 框架的配置，这个文档我们将详细介绍 Halo 的完整配置。

## 配置方式

Halo 支持通过多种方式进行配置，目前 [Docker Compose 部署文档](./docker-compose.md) 的示例是通过运行参数配置，[JAR 文件部署方式](./jar-file.md) 是通过配置文件进行配置。

### 通过运行参数

通常我们在使用 Docker Compose 部署的时候推荐使用这种方式进行配置，配置方式为在 Docker Compose 配置文件的 `command` 添加对应的配置条目即可，比如：

```yaml {5-10}
services:
  halo:
    image: registry.fit2cloud.com/halo/halo-pro:2.28
    ...
    command:
      - --spring.r2dbc.url=r2dbc:pool:postgresql://halodb/halo
      - --spring.r2dbc.username=halo
      - --spring.r2dbc.password=openpostgresql
      - --spring.sql.init.platform=postgresql
      - --halo.external-url=http://localhost:8090/
```

### 通过配置文件

通常我们在使用 JAR 文件部署的时候更推荐使用这种方式进行配置，配置文件名称为 `application.yaml`，并且需要在运行的时候通过 `--spring.config.additional-location` 参数指定配置文件存放的目录，运行示例：

```bash
java -jar halo.jar --spring.config.additional-location=optional:file:$HOME/.halo2/
```

配置示例：

```yaml title="~/.halo2/application.yaml"
spring:
  r2dbc:
    url: r2dbc:h2:file:///${halo.work-dir}/db/halo-next?MODE=MySQL&DB_CLOSE_ON_EXIT=FALSE
    username: admin
    password: 123456
  sql:
    init:
      mode: always
      platform: h2
```

:::info 查看 JAR 文件部署步骤
完整的 JAR 文件部署文档可查阅：[使用 JAR 文件部署](./jar-file.md)
:::

当然，使用 Docker Compose 部署同样支持通过这种方式配置，只需要将 `application.yaml` 放在工作目录的挂载目录即可，示例：

```tree
├── docker-compose.yaml
└── halo2
    └── application.yaml
```

其中，`docker-compose.yaml` 的 Halo 服务的 `volumes` 应该包含 `./halo2:/root/.halo2`。

## 配置列表

### Halo 独有配置

通常用于生产环境的配置：

| 配置路径                                           | 说明                                                                                                                                                                                                                                                                       | 生产环境默认值                    |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `halo.work-dir`                                    | Halo [工作目录](../prepare.md#工作目录)，通常不建议修改                                                                                                                                                                                                                    | `${user.home}/.halo2`             |
| `halo.external-url`                                | 网站的实际访问地址，如：`https://www.halo.run`。未配置时，初始化页面会根据当前请求预填外部访问地址                                                                                                                                                                         | --                                |
| `halo.use-absolute-permalink`                      | 永久链接是否生成为绝对地址，设置为 `true` 时，请确保正确配置了 `halo.external-url`                                                                                                                                                                                         | `false`                           |
| `halo.security.frame-options.disabled`             | 是否禁用 `X-Frame-Options` 响应头。设为 `true` 后将不再通过该响应头限制 iframe 嵌入                                                                                                                                                                                        | `false`                           |
| `halo.security.frame-options.mode`                 | iframe 嵌入模式，默认为同源，可设置的值为 `DENY`、`SAMEORIGIN`                                                                                                                                                                                                             | `SAMEORIGIN`                      |
| `halo.security.referrer-options.policy`            | Referrer-Policy 是一个 HTTP 头部字段，用于控制浏览器在发送请求时如何处理 Referer 信息，可设置的值请参考 [https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Referrer-Policy](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Referrer-Policy)             | `strict-origin-when-cross-origin` |
| `halo.security.remember-me.token-validity`         | 保持登录会话的有效期，默认为 14 天（14d）                                                                                                                                                                                                                                  | `14d`                             |
| `halo.security.basic-auth.disabled`                | 是否禁用 API 的 Basic Auth 认证                                                                                                                                                                                                                                            | `true`                            |
| `halo.security.two-factor-auth.disabled`           | 是否禁用系统全局的两步验证                                                                                                                                                                                                                                                 | `false`                           |
| `halo.security.sudo.disabled`                      | 从 2.28.0 开始，是否禁用敏感操作的安全确认。默认设为 `false`，敏感操作（如修改密码、管理个人访问令牌）需要通过邮箱或两步验证等方式确认身份；设为 `true` 时，敏感操作不再要求安全确认。安全确认状态绑定当前登录用户，退出登录或切换账号后需要重新确认。修改后需重启服务生效 | `false`                           |
| `halo.proxy.trusted-proxies`                       | 从 2.28.0 开始，可信反向代理的 IP 或 CIDR 列表。仅当直连来源命中该列表时，才会信任 `X-Forwarded-*` 等转发头；设为空列表可关闭转发头解析。详情见[反向代理与真实 IP 配置](#反向代理与真实-ip-配置)                                                                           | 回环与私有网段（见下方说明）      |
| `halo.proxy.client-ip-header`                      | 从 2.28.0 开始，可选的单一真实客户端 IP 请求头名称（如 `CF-Connecting-IP`）。仅在直连代理命中 `halo.proxy.trusted-proxies` 时生效；留空则按标准从右向左解析 `X-Forwarded-For`（缺失时回退 `X-Real-IP`）                                                                    | --                                |
| `halo.notification.transient-email-cleanup-cron`   | 从 2.28.0 开始，用于清理不再使用的邮箱验证、邮箱登录、安全确认及密码重置通知订阅的 cron 表达式，使用调度器默认时区，设置为 `-` 可禁用该清理任务                                                                                                                            | `0 30 3 * * ?`                    |
| `halo.attachment.resource-mappings[0].pathPattern` | 附件资源代理匹配规则，这个设置通常适用于从其他平台迁移的场景                                                                                                                                                                                                               | `/upload/**`                      |
| `halo.attachment.resource-mappings[0].locations`   | 附件资源代理目录，只能放置在[工作目录](../prepare.md#工作目录)的 `attachments` 目录                                                                                                                                                                                        | `migrate-from-1.x`                |
| `halo.attachment.thumbnail.disabled`               | 是否禁用附件缩略图功能，如果不需要此功能，可以选择禁用                                                                                                                                                                                                                     | false                             |
| `halo.attachment.thumbnail.concurrent-threads`     | 生成附件缩略图的并发数                                                                                                                                                                                                                                                     | 1                                 |
| `halo.attachment.thumbnail.quality`                | 附件缩略图的生成质量，数值为 0-1 之间                                                                                                                                                                                                                                      | -                                 |

通常用于开发环境的配置：

| 配置路径                   | 说明           | 默认值 |
| -------------------------- | -------------- | ------ |
| `halo.plugin.runtime-mode` | 插件的运行模式 | --     |

:::info 已移除的 UI 代理配置
从 Halo 2.28 开始，Console 和 UC 由后端在同一端口提供，开发环境不再启动独立的 UI 开发服务器，`halo.ui.proxy.enabled` 和 `halo.ui.proxy.endpoint` 已被移除，配置后不会生效。开发时请参考[开发环境运行](../../developer-guide/core/run.mdx)使用 `-PuiDev` 构建诊断版 UI。
:::

### Web 框架本身的配置

Halo 使用了 [Spring Boot](https://docs.spring.io/spring-boot/) 和 [Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)，完整的配置可查阅：[Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.core)，以下将列出关于 Halo 常用的配置：

Web 服务相关：

| 配置路径                                                    | 说明                                                                                                                                            | 默认值  |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| `server.port`                                               | Web 服务端口                                                                                                                                    | `8090`  |
| `server.compression.enabled`                                | 是否开启 gzip 压缩                                                                                                                              | `true`  |
| `spring.web.resources.cache.cachecontrol.max-age`           | 设置静态资源的缓存存储的最大周期，超过这个时间缓存被认为过期                                                                                    | `365d`  |
| `spring.web.resources.cache.cachecontrol.no-cache`          | 设置静态资源响应头的 `Cache-Control` 为 `no-cache`，在发布缓存副本之前，强制要求缓存把请求提交给原始服务器进行验证（协商缓存验证）              | `false` |
| `spring.web.resources.cache.cachecontrol.use-last-modified` | 是否为静态资源添加 Last-Modified 响应头，Last-Modified 表示服务器上资源的最后修改时间。当浏览器第一次请求资源时，服务器会在响应头中包含这个字段 | `true`  |
| `spring.thymeleaf.cache`                                    | 是否开启模版引擎缓存                                                                                                                            | `true`  |

数据库相关：

| 配置路径                   | 说明                                                        | 默认值 |
| -------------------------- | ----------------------------------------------------------- | ------ |
| `spring.r2dbc.url`         | 数据库连接地址，详细可查阅下方的 `数据库配置`               | --     |
| `spring.r2dbc.username`    | 数据库用户名                                                | --     |
| `spring.r2dbc.password`    | 数据库密码                                                  | --     |
| `spring.sql.init.platform` | 数据库平台名称，支持 `postgresql`、`mysql`、`mariadb`、`h2` | --     |

数据库配置：

| 链接方式    | 链接地址格式                                                                       | `spring.sql.init.platform` |
| ----------- | ---------------------------------------------------------------------------------- | -------------------------- |
| PostgreSQL  | `r2dbc:pool:postgresql://{HOST}:{PORT}/{DATABASE}`                                 | postgresql                 |
| MySQL       | `r2dbc:pool:mysql://{HOST}:{PORT}/{DATABASE}`                                      | mysql                      |
| MariaDB     | `r2dbc:pool:mariadb://{HOST}:{PORT}/{DATABASE}`                                    | mariadb                    |
| H2 Database | `r2dbc:h2:file:///${halo.work-dir}/db/halo-next?MODE=MySQL&DB_CLOSE_ON_EXIT=FALSE` | h2                         |

## 反向代理与真实 IP 配置

从 Halo 2.28.0 开始，为防止客户端通过伪造 `X-Forwarded-For`、`X-Forwarded-Host` 等请求头绕过登录、评论、注册等限流机制，Halo 仅在直连 TCP 来源命中 `halo.proxy.trusted-proxies` 时才会解析转发头，并在解析 `X-Forwarded-For` 时按从右向左的顺序跳过可信代理，取第一个不可信的 IP 作为真实客户端 IP（未携带 `X-Forwarded-For` 时回退读取 `X-Real-IP`）。

目前 Halo 仅支持标准 `X-Forwarded-*` 与 `X-Real-IP` 请求头，暂不支持 RFC 7239 的 `Forwarded` 请求头，也不支持通过 `server.request.header.forwarded.naming=rfc-7239` 或 `server.request.header.forwarded.use-prefix=true` 开启其他命名或前缀模式；配置这些不支持的模式时，Halo 会禁用转发头解析并将直连地址视为客户端 IP。无论 `server.request.header.forwarded.strategy` 配置为 `web-server`（或旧属性 `native`）还是 `framework`，Halo 都会按上述可信代理规则校验转发头。

`halo.proxy.trusted-proxies` 默认信任本地回环与内网私有网段：

- `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`169.254.0.0/16`
- `::1/128`、`fc00::/7`、`fe80::/10`

### 常见部署场景

1. **同机 Nginx / Caddy、Docker Compose、1Panel 或宝塔反代**

   代理与 Halo 位于本机或同一内网网段，已命中默认可信范围，通常**无需额外配置**。反向代理保持标准转发头即可，例如 Nginx：

   ```nginx
   proxy_set_header Host $host;
   proxy_set_header X-Real-IP $remote_addr;
   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
   proxy_set_header X-Forwarded-Proto $scheme;
   ```

2. **Cloudflare 或其他公网 CDN → 本地反向代理 → Halo**

   如果前置 Nginx 未通过 `set_real_ip_from` 还原客户端 IP，仅使用 `$proxy_add_x_forwarded_for`，Halo 从右向左跳过本地代理后会停在 CDN 回源节点 IP 上。你可以二选一进行配置：

   - **方式一：指定单一 CDN 请求头（推荐用于仅允许该 CDN 回源的站点）**

     通过启动参数指定 CDN 注入的真实 IP 请求头（以 Cloudflare 的 `CF-Connecting-IP` 为例）：

     ```yaml
     command:
       - --halo.proxy.client-ip-header=CF-Connecting-IP
     ```

     :::warning 注意回源安全
     使用 `halo.proxy.client-ip-header` 时，请确保前置反向代理或防火墙仅允许对应 CDN 回源（或在反向代理层覆盖该请求头），避免客户端绕过 CDN 直接向源站伪造该请求头。
     :::

   - **方式二：将 CDN / 外部代理的 IP 段加入 `halo.proxy.trusted-proxies`**

     在 `application.yaml` 中保留所需内网段并追加上游 CDN / 负载均衡器 CIDR（配置该项会覆盖默认列表）：

     ```yaml title="~/.halo2/application.yaml"
     halo:
       proxy:
         trusted-proxies:
           - 127.0.0.0/8
           - 10.0.0.0/8
           - 172.16.0.0/12
           - 192.168.0.0/16
           - ::1/128
           - 198.51.100.0/24 # 替换为实际外部代理或 CDN 回源网段
     ```

3. **公网 CDN 直接回源到 Halo（不经过本地反向代理）**

   当 CDN 直接连接 Halo 的 `8090` 端口时，Halo 看到的直连 IP 是 CDN 回源节点 IP，默认不在 `halo.proxy.trusted-proxies` 中。此时仅配置 `halo.proxy.client-ip-header` 不会生效，需要先将 CDN 回源 IP 或 CIDR 加入 `halo.proxy.trusted-proxies`（配置该项会覆盖默认列表，请保留实际存在的内网和回环网段），再按需配置 `halo.proxy.client-ip-header`：

   ```yaml title="~/.halo2/application.yaml"
   halo:
     proxy:
       trusted-proxies:
         - 198.51.100.0/24 # 替换为实际 CDN 回源网段
         - 127.0.0.0/8
         - 10.0.0.0/8
       client-ip-header: CF-Connecting-IP # 可选，留空时使用 X-Forwarded-For 解析
   ```

   同时应通过安全组或防火墙限制 `8090` 仅允许 CDN 回源地址访问。使用 CDN 专属客户端 IP 请求头时，需确认 CDN 会覆盖客户端自带的同名请求头；若 CDN 仅追加标准 `X-Forwarded-For`，可不设置 `halo.proxy.client-ip-header`，Halo 会从右向左跳过可信的 CDN 回源地址。

4. **直接公网暴露 8090 端口（无反向代理）**

   默认配置下公网直连请求的来源 IP 不会命中私有网段，伪造的转发头已被忽略；如需彻底关闭所有转发头处理，可显式置空可信代理列表：

   ```yaml
   command:
     - --halo.proxy.trusted-proxies=
   ```

## Redis 集成

:::note 仅限 Halo 付费版
限 [Halo 付费版](../prepare.md#发行版本) 可用。
:::

Halo 付费版在 2.16 中新增了集成 Redis 的功能，目前提供将用户登录 Session 存入 Redis 的支持。

### 配置方式

如果使用 Docker 或者 Docker Compose 部署，需要添加以下启动参数：

```yaml
- --spring.data.redis.host=localhost # Redis 服务地址
- --spring.data.redis.port=6379 # Redis 服务端口
- --spring.data.redis.database=0 # Redis 数据库
- --spring.data.redis.password= # Redis 密码
- --halo.session.store-type=redis # 声明 session 存储方式为 redis,默认不配置则为 in-memory
- --halo.redis.enabled=true # 启用 Redis 服务
```

:::info 确认 Redis 主机地址
请特别注意 `spring.data.redis.host` 的指向，在 Docker 容器中，可能并不是 localhost，需要确保 Halo 容器中能够正常访问到你的 Redis 服务。
:::

Docker Compose 配置片段如下：

```yaml {26-33}
version: "3"

services:
  halo:
    image: registry.fit2cloud.com/halo/halo-pro:2.28
    restart: on-failure:3
    stop_grace_period: 120s
    depends_on:
      halodb:
        condition: service_healthy
    networks:
      halo_network:
    volumes:
      - ./halo2:/root/.halo2
    ports:
      - "8090:8090"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8090/actuator/health/readiness"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 30s
    command:
      ...

      # Redis 相关配置开始
      - --spring.data.redis.host=localhost  # Redis 服务地址
      - --spring.data.redis.port=6379       # Redis 服务端口
      - --spring.data.redis.database=0      # Redis 数据库
      - --spring.data.redis.password=       # Redis 密码
      - --halo.session.store-type=redis     # 声明 session 存储方式为 redis,默认不配置则为 in-memory
      - --halo.redis.enabled=true
      # Redis 相关配置结束
networks:
  halo_network:
```

如果你是使用的 Docker Compose 部署 Halo，并且希望将 Redis 服务编排在一起，以下是配置示例：

```yaml {27-34,38-45}
version: "3"

services:
  halo:
    image: registry.fit2cloud.com/halo/halo-pro:2.28
    restart: on-failure:3
    stop_grace_period: 120s
    depends_on:
      halodb:
        condition: service_healthy
    networks:
      halo_network:
    volumes:
      - ./halo2:/root/.halo2
    ports:
      - "8090:8090"
    healthcheck:
      test:
        ["CMD", "curl", "-f", "http://localhost:8090/actuator/health/readiness"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 30s
    command:
      # ...

      # Redis 相关配置开始
      - --spring.data.redis.host=redis # Redis 服务地址
      - --spring.data.redis.port=6379 # Redis 服务端口
      - --spring.data.redis.database=0 # Redis 数据库
      - --spring.data.redis.password= # Redis 密码
      - --halo.session.store-type=redis # 声明 session 存储方式为 redis,默认不配置则为 in-memory
      - --halo.redis.enabled=true
      # Redis 相关配置结束

  # ...

  # 新增的 Redis 编排
  redis:
    image: redis:7.2.5
    networks:
      halo_network:
    volumes:
      - ./redis-data:/data
    restart: always
networks:
  halo_network:
```
