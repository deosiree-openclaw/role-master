# 12-CORE MATRIX: ARCHITECTURE MAP 🗺️

## 1. 目录权责 (Directory Ownership)
| 路径            | 负责人     | 核心任务                                |
| :-------------- | :--------- | :-------------------------------------- |
| `/master`       | @master    | 任务拆解、资源调度、跨部门仲裁          |
| `/be-dev`       | @be-dev    | Go 核心逻辑、数据库存储、API 实现       |
| `/fe-dev`       | @fe-dev    | Vue 3 UI 组件、状态管理、用户交互       |
| `/internal/api` | **公共区** | 定义协议：JSON Schema & Protobuf        |
| `/automator`    | @automator | 12 核资源监控、MCP 工具部署、自动化脚本 |

## 2. 数据流向协议 (Data Flow Protocol)
1. **Schema First**: 任何接口变更必须先在 `/internal/api` 更新定义。
2. **Handshake**: @fe-dev 根据 Schema 编写 Mock，@be-dev 必须通过测试用例后方可提交。
3. **Storage**: 所有持久化数据必须经过 `be-dev` 的 Data Access Layer。

## 3. 技术标准 (Technical Stack)
- **后端**: Go (Clean Architecture), Wire (DI), GORM.
- **前端**: Vue 3 (Composition API), Element Plus, Pinia.
- **通讯**: RESTful API / WebSocket (视场景而定).

## 4. 仲裁规则 (Arbitration)
- 如果前端组件需求导致 API 变更，由 @master 评估对 12 核计算资源的负担。
- 优先保证 API 的向下兼容性。