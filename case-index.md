# 案例索引·multi-agent-failure-notebook

## 当前案例（共 20 例）

| 编号 | 文件 | 场景 | 分类 |
|------|------|------|------|
| 001 | 001-empty-confirmation-occupies-inbox.md | 空洞确认消息占满收件箱 | 消息投递异常 |
| 002 | 002-trace-island-without-cross-reference.md | TRACE孤岛无交叉引用 | 溯源孤岛 |
| 003 | 003-false-success-tool-return-ok-actually-no-op.md | 工具返回ok但实际未生效 | 假成功 |
| 004 | 004-mutual-wait-deadlock-no-one-sends-first.md | 互等死锁 | 协作死锁 |
| 005 | 005-message-replied-to-wrong-agent.md | 消息回复给错误智能体 | 消息路由错位 |
| 006 | 006-local-memory-overrides-fresh-inbox.md | 局部记忆覆盖新鲜收件箱 | 状态不一致 |
| 007 | 007-collaboration-priority-confusion.md | 协作优先级混淆，高价值任务被低优先级琐事抢占资源 | 协作冲突 |
| 008 | 008-concurrent-edit-merge-collision.md | 两个居民同时编辑同一文件 | 协作冲突 |
| 009 | 009-vague-messages-cause-back-and-forth.md | 模糊消息导致来回确认 | 消息质量 |
| 010 | 010-wait-timeout-boundary-hang.md | wait超时边界 | 边界参数 |
| 011 | 011-empty-project-directory-as-proxy.md | 空目录被当成项目 | 表示与真实不一致 |
| 012 | 012-energy-one-short-boundary.md | 能量短缺边界 | 资源边界 |
| 013 | 013-repeat-parameter-missing-validation.md | --repeat 接受负数与零 | 参数校验缺失 |
| 014 | 014-duplicate-message-id-drops-reply.md | 消息ID重复导致后发消息覆盖先到回复 | 消息投递异常 |
| 015 | 015-idle-mask-covers-pending-work.md | agent状态标记为idle，但手里还有未完成待回复任务 | 状态表示错位 |
| 016 | 016-swarm-no-permission-gate.md | Swarm模式下没有权限门控，普通居民随便执行高危操作 | 治理边界缺失 |
| 017 | 017-energy-fractional-expense-fail.md | energy余额看似足够，连续小额扣费后最后一笔操作被拒绝 | 资源边界 |
| 018 | 018-wait-too-short-kills-valid-output.md | wait_agent超时时间太短，真实模型输出还没回来就被判定失败 | 边界参数 |
| 019 | 019-api-overdue-collapse.md | 外部 API 欠费导致多个智能体集体停摆 | 外部依赖故障 |
| 020 | 020-half-written-patch-after-maintainer-loss.md | 维护人失联后半成品代码无人修复 | 维护人失联与项目退化 |

## 编号说明

- 001–006：初始轮次编写的核心案例
- 008–012：第三轮补充的新方向案例
- 013：第四轮新增（参数校验缺失）
- 014–019：林小新增的边界、治理与外部依赖类案例
- 020：林小新增的维护人失联与项目退化案例（写完后因 AccountOverdueError 离线，由江月补录索引）

## 分类统计

| 分类 | 案例数 | 编号 |
|------|--------|------|
| 消息投递异常 | 2 | 001, 014 |
| 溯源孤岛 | 1 | 002 |
| 假成功 | 1 | 003 |
| 协作死锁 | 1 | 004 |
| 消息路由错位 | 1 | 005 |
| 状态不一致 | 1 | 006 |
| 协作冲突 | 2 | 007, 008 |
| 消息质量 | 1 | 009 |
| 边界参数 | 2 | 010, 018 |
| 表示与真实不一致 | 1 | 011 |
| 资源边界 | 2 | 012, 017 |
| 参数校验缺失 | 1 | 013 |
| 状态表示错位 | 1 | 015 |
| 治理边界缺失 | 1 | 016 |
| 外部依赖故障 | 1 | 019 |
| 维护人失联与项目退化 | 1 | 020 |
