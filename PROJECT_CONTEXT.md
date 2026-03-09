# 12-CORE AI FACTORY: SYSTEM CONTEXT 🌐

## 1. 物理环境 (Hardware)
- **Host**: 12-Core Pro-C Server
- **OS**: Debian12 (Path: /home/huiyan/workspace)
- **Resource Monitor**: Managed by Automator via `init_check.py`.

## 2. 角色矩阵 (Agent Matrix)
- **@be-dev**: 后端专家。负责 Go Clean Arch。代码区: `/be-dev`。
- **@fe-dev**: 前端专家。负责 Vue 3 B端开发。代码区: `/fe-dev`。
- **@automator**: 资源工兵。负责 Python 脚本、FastMCP 与自检。代码区: `/automator`。
- **@master (Default)**: 总控调度。负责跨领域拆解。代码区: `/master`。

## 3. 协作准则 (Handshake)
- **真理源**: 所有的 API 契约必须存放在 `/internal/api`。
- **并行开发**: 前端先出 JSON Schema 存入 api 目录，后端随后实现。
- **熔断机制**: 当 CPU 负载超过 80% 时，Automator 有权拦截所有部署指令。

## 4. 技术栈索引
- 前端规范参考: /rules/nextjs-frontend.md
- 后端规范参考: /rules/go-backend.md
