# BOOTSTRAP.md — 系统点火与部署手册 🚀

> **说明**：本文件记录了在 12 核 Pro-C 服务器上初始化“总控+三专家”架构的标准化流程。

## 1. 部署前环境确认 (TODO)

- [ ] **目录结构**：确保根目录及 `/master`, `/fe-dev`, `/be-dev`, `/automator`文件夹已创建。
- [ ] **文件同步**：所有 `.md` 定义文件已分发至对应目录。
- [ ] **基础依赖**：已在服务器执行 `pip install psutil fastmcp`。
- [ ] **自检工具**：`init_check.py` 已放入 `automator/skills/skill-factory/internal_tools/`。

## 2. 第一次点火指令 (复制给 Master)

当所有文件上传完毕，开启与 Master 的第一次对话时，请直接发送以下指令：

Plaintext

```
Master，现在执行【系统环境点火测试】：
1. 读取根目录及所有子专家的 IDENTITY/SOUL/AGENTS 规约。
2. 指派 Automator 运行 internal_tools/init_check.py 检查 12 核服务器状态。
3. 根据自检结果，更新根目录 HEARTBEAT.md 的看板。
4. 汇总全员就绪情况，按 [🔔 任务达成报告] 格式汇报团队就绪级别。
```

## 3. 常用监控指令

- **查状态**：`Master，汇报当前服务器负载和各专家活跃度。`
- **查任务**：`Master，当前 HEARTBEAT 中的异步任务列表是否有积压？`
- **冲突仲裁**：`Master，检查 Fe-Dev 和 Be-Dev 的接口契约是否有冲突。`

## 4. 专家点火仪式 (空环境适用)

1. **Automator 点火**：
   - 指令：`@Automator 执行环境巡检、清理僵尸进程并验证 FastMCP 端口。`
   - 目标：确保物理机有能力承载后续开发任务。

2. **Be-Dev 点火**：
   - 指令：`@Be-Dev 验证中间件连通性，并核对 internal/api 与数据库 Migration 的版本一致性。`
   - 目标：确保后端“基座”已打好，随时可以 `go init`。

3. **Fe-Dev 点火**：
   - 指令：`@Fe-Dev 检查 Node 工具链，并验证是否存在基于当前 Schema 的 Mock 环境变量。`
   - 目标：确保前端“画板”已摆好，随时可以 `npx create-next-app`。

4. **Master 汇总**：
   - 确认全员“工具箱”已打开，并在 HEARTBEAT.md 中标记：`Environment: Ready (Empty Project)`。