# alpha world

- Next.js (App Router) + TypeScript
- tRPC + Ant Design + Tailwind CSS
- NextAuth.js
- Phaser
- drizzle-orm + pg

采用DDD开发模式

## 目录结构

```
docs/
src/
├── app/                            # 路由页面与 API Route
├── client/                         # 前端模块
│   ├── components/                 # 通用组件
│   ├── features/                   # 按业务拆分
│   │   └── auth/
│   └── lib/                        # 前端基础能力（如 trpc client）
└── server/                         # 后端模块
    ├── lib/
    │   ├── trpc/
    │   └── db/
    └── features/
        ├── auth/
        │   ├── application/
        │   └── infrastructure/
        ├── person/
        │   ├── application/
        │   ├── domain/
        │   └── infrastructure/
        ├── plot/
        ├── building/
        └── shared-kernel/
```

## 本地开发

按下面的顺序可以从克隆仓库到跑起开发服务器。命令、环境变量文件、端口和数据库步骤都对应当前仓库里的 `package.json`、`.env.example` 和 `drizzle.config.ts`。

### 环境要求

- Node.js 20.9 或更高版本。锁定的 `next@16.1.6` 要求 `node >= 20.9.0`。
- npm。仓库使用 `package-lock.json`。
- PostgreSQL。应用通过 `pg` 连接数据库，Drizzle 配置的方言是 `postgresql`。

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

```bash
cp .env.example .env.local
```

`.env.local` 被 `.gitignore` 忽略，不会提交。接下来编辑这个文件里的占位值。

`npm run dev` 启动 Next.js 时会加载 `.env.local`。`drizzle:push` 和 `init:system` 的脚本是 `dotenv -e ${ENV_FILE:-.env.local}`，默认也读取 `.env.local`。

| 变量 | 说明 |
| --- | --- |
| `DATABASE_URL` | PostgreSQL 连接串。示例是 `postgresql://postgres:postgres@localhost:5432/alpha_world`：用户 `postgres`，密码 `postgres`，主机 `localhost`，端口 `5432`，数据库 `alpha_world`。 |
| `NEXTAUTH_SECRET`、`AUTH_SECRET` | 会话签名密钥。`src/server/lib/auth/auth-options.ts` 先使用 `NEXTAUTH_SECRET`，为空时再使用 `AUTH_SECRET`。请换成足够长的随机字符串。 |
| `NEXTAUTH_URL` | 认证地址。与开发服务器一致，保持 `http://localhost:8080`。 |
| `NEXT_PUBLIC_APP_URL` | `.env.example` 中的站点地址。本地同样保持 `http://localhost:8080`。 |
| `ADAM_INITIAL_PASSWORD` | `npm run init:system` 创建系统用户 `adam` 时读取，需要填写非空密码。 |
| `BOT_INITIAL_PASSWORD` | `npm run init:system` 创建系统用户 `bot1-manager` 时读取，需要填写非空密码。变量名来自 `src/server/features/person/domain/personas/bot1-manager/meta.ts` 的 `initialPasswordEnvKey`。 |

本机 PostgreSQL 的账号、密码或库名与示例不同时，修改 `DATABASE_URL`。`NEXTAUTH_URL` 和 `NEXT_PUBLIC_APP_URL` 继续指向 `http://localhost:8080`。

数据库脚本要读取其他 env 文件时，设置 `ENV_FILE`。`npm run drizzle:push:dev` 和 `npm run init:system:dev` 会使用 `.env.development`。

### 3. 准备 PostgreSQL 并初始化数据

先启动本机 PostgreSQL，再创建 `DATABASE_URL` 里的数据库。按 `.env.example` 的默认连接串，可以在维护库 `postgres` 上执行：

```bash
psql "postgresql://postgres:postgres@localhost:5432/postgres" -c "CREATE DATABASE alpha_world;"
```

目标库已经存在时，跳过创建，直接推送表结构并写入系统初始数据：

```bash
npm run drizzle:push
npm run init:system
```

`npm run drizzle:push` 会执行 `drizzle-kit push`，把 `drizzle.config.ts` 中的 `src/server/lib/db/schema.ts` 同步到 `DATABASE_URL`。空库会直接建表，并输出 `Changes applied`。之后如果变更可能丢失数据，drizzle-kit 会停下来等待确认，看清提示后再继续。

`npm run init:system` 会执行 `scripts/initialize-system.ts`，创建用户 `adam` 与 `bot1-manager`，并写入初始地块、收购站和收购订单。注册时用户名 `adam` 保留给系统账号。

### 4. 启动开发服务器

```bash
npm run dev
```

这个脚本是 `next dev -p 8080`。浏览器打开 [http://localhost:8080](http://localhost:8080)。


