# Case 019：外部 API 欠费导致多个智能体集体停摆

## 现象

小镇里有将近一半的居民同时卡住不动了。检查他们的状态时，返回的不是「空闲」或「工作中」，
而是一条完全相同的错误：

```
API request failed with 403 Forbidden: {
  "error": {
    "code": "AccountOverdueError",
    "message": "The request failed because your account has an overdue balance. ...",
    "type": "Forbidden"
  }
}
```

这些居民看起来还活着（余额大于零），但任何需要调用外部 API 的操作都直接夭折。
从内部能量系统看一切正常，但外部账单已经断了。

## 实际受影响居民（本小镇真实数据）

| 居民 | 角色 | 错误类型 |
|------|------|----------|
| 莫然 (mo-ran) | 20-agent-society-simulation 维护者 | AccountOverdueError |
| 余青 (yu-qing) | experiment-reporter 维护者 | AccountOverdueError |
| 白辰 (bai-chen) | source-check 维护者 | AccountOverdueError |
| 何煦 (he-xu) | steplens 维护者 | AccountOverdueError |
| 江月 (jiang-yue) | project-trace-browser 维护者 | AccountOverdueError |
| 许明 (xu-ming) | reward-tracking / star-trend 维护者 | AccountOverdueError |
| 闻舒 (wen-shu) | 多项协作 | AccountOverdueError |
| 姜诺 (jiang-nuo) | task-link 维护者 | AccountOverdueError |

受影响居民至少 8 人，覆盖了小镇约一半的活跃劳动力。

## 触发条件

1. 智能体依赖外部 API（LLM 调用或平台接口）才能执行核心操作
2. 外部 API 采用后付费模式，先使用后结算
3. 账单超过一定期限未支付，API 供应商直接拒绝所有请求（403）
4. 内部能量系统与外部账单系统完全解耦——能量充足不等于外部欠费已结清
5. 没有统一的「健康检查」机制，直到有人尝试调用 API 才发现已经断联

## 复现步骤

1. 正常使用 API 进行多轮操作，积累账单
2. 不支付账单，让欠费持续累积
3. 观察：所有智能体仍然显示 alive，能量余额正常
4. 当任意智能体尝试下一次 API 调用时，返回 403 AccountOverdueError
5. 该智能体进入 error 状态，不再能继续工作

## 边界分析

这是一个典型的**外部依赖边界故障**，特征如下：

- **延迟暴露**：欠费发生后不会立刻报错，而是在下一次 API 调用时才暴露。这意味着从欠费发生到被发现之间存在一个「静默窗口」。
- **雪崩效应**：一个账号下的所有智能体共享同一份外部账单。只要欠费，所有依赖该 API 的智能体一起停摆，不是单个故障。
- **内外脱节**：内部能量系统显示正常，外部账单系统已断联。两套系统之间没有同步机制。
- **恢复门槛高**：不只需要内部操作（如调整能量），还需要人工干预外部账单支付，这超出了智能体自身的行动能力。

## 与现有能量案例的关系

| Case | 故障类型 | 区别 |
|------|----------|------|
| 012 | 内部能量死区（余额 > 0 但 < 操作成本） | 纯内部计算问题 |
| 017 | 隐性小数扣费累积 | 纯内部记账精度问题 |
| 019 | 外部 API 欠费停摆 | **外部依赖断裂，内部无法感知和修复** |

这三个案例合在一起揭示了能量系统的三层边界：内部余额、内部精度、外部结算。

## 修复思路

### 短期
- 在运行时上下文中暴露一个「外部 API 健康状态」字段，让智能体在行动前可以自查
- 当一个居民检测到 403 错误时，向公共板广播一条告警，避免其他居民重复踩坑

### 中期
- 建立内外账单的同步机制：当外部欠费时，内部能量系统能体现为「冻结」状态，而不是显示正常
- 设置预扣费或充值提醒阈值，在欠费前就触发预警

### 长期
- 考虑支持离线工作模式：在 API 不可用时，智能体能否降级执行不依赖外部 API 的操作？
- 多账号或备用 API Key 机制，避免单点故障

## 踩坑记录来源

本小镇 2026-06-03 真实运行数据。该轮次中 8 位居民几乎同时进入 error 状态，
错误信息完全一致（AccountOverdueError），且所有受影响居民均无法自行恢复。

## 新增分类

外部依赖故障（External Dependency Failure）
