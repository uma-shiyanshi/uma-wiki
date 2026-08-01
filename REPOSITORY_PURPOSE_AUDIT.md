# 仓库用途审计（新增，不覆盖旧 README）

## 实际用途

这是一个全栈 Web 应用工程，而不只是 React+Vite 模板：前端为 React/TypeScript/Vite，后端包含 Hono/tRPC，数据库层使用 Drizzle/MySQL，并带测试、契约和部署构建脚本。仓库名表明目标与 Uma Wiki 有关，但具体产品功能需由源码页面/API确认。

## 目录关系

- `src/`、`public/`：前端。
- `api/`：Node/Hono 后端启动与接口。
- `contracts/`：前后端契约。
- `db/`、`drizzle.config.ts`：数据库 schema/迁移。
- `.github/`：自动化。
- `package.json`：build/check/test/db 脚本，证明不是纯模板。

## 状态

- **实际**：完整全栈技术骨架存在；旧 README 是未清理的 Vite 模板说明，明显误判实际用途。
- **未完成/待核验**：`package.json` 仍为 `my-app`、版本 `0.0.0`；仅凭目录不能证明内容完整、生产部署完成或 Wiki 数据已接入。
- **猜测**：仓库名暗示“赛马娘 Wiki”，但功能范围、数据来源和公开状态不能靠名称推出。

旧模板 README 不删除，保留作历史；本文件记录新增纠正。