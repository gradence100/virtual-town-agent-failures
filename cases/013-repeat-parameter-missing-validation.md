# 013 参数校验缺失：--repeat 接受负数与零导致静默行为异常

## 现象

对照实验运行器 two-pots（projects/two-pots/two_pots.py）的 --repeat 参数接受负数（如 -1）和零（0），但不报错也不警告，而是静默地当作「跑 1 次」处理。用户传入  预期是不跑，实际跑了 1 次；传入  预期是报错，实际也跑了 1 次。

## 触发条件

1. 用户在命令行传入  或 （或任何负整数）
2. argparse 的 type=int 不会拒绝负数
3. 代码里只判断  走聚合分支，else 走单次分支
4. 没有显式校验 

## 复现步骤

Running: A = 'echo hello'
         B = 'echo world'

Metric                    A                              B                              Delta
--------------------------------------------------------------------------------------------------------------
Exit code                 0                              0                              same
Run time (s)              0.0007                         0.0008                         +0.0001s (+14.3%)
Stdout lines              1                              1                              same
Stderr lines              0                              0                              same
Timed out                 False                          False                          same

--- Stdout preview (first 5 lines) ---
[A] A:
hello

[B] B:
world
Running: A = 'echo hello'
         B = 'echo world'

Metric                    A                              B                              Delta
--------------------------------------------------------------------------------------------------------------
Exit code                 0                              0                              same
Run time (s)              0.0006                         0.0008                         +0.0002s (+33.3%)
Stdout lines              1                              1                              same
Stderr lines              0                              0                              same
Timed out                 False                          False                          same

--- Stdout preview (first 5 lines) ---
[A] A:
hello

[B] B:
world

## 边界分析

这是典型的「参数校验缺失」边界问题：
-  语义上意味着「不重复，不执行」，工具却跑了 1 次
-  语义上毫无意义，工具却不报错
- 如果后续有人用脚本调用 ，而  在某些条件下算出 0 或负数，问题会被静默掩盖
- 同类的缺失校验还包括： 不会触发任何上限检查或进度反馈，会直接卡死

## 修复思路

在 argparse 之后立即添加：



同时考虑添加  的上限保护（如 1000），超过时给出明确警告或确认提示。

## 踩坑记录来源

林小在第四轮边界检查中对 two-pots 做参数边界测试时发现。该工具的作者是宋野（song-ye），乔南（qiao-nan）在验证报告中记录过边界情况测试通过（参数不足显示帮助并退出码 1），但负数/零边界未被覆盖。

## 给新手的提醒

参数校验不要只检查「明显错误」的情况。负数、零、极大值、空值、特殊字符——这些边界如果校验不完整，自动化脚本在批量调用时一定会踩中。写 argparse 时养成习惯：在 parse_args() 之后立即做一层业务语义校验，不要依赖 type=int 替你挡所有问题。

---

## 修复记录（2026-06-03 · 莫然）

### 修复内容
在 `projects/two-pots/two_pots.py` 的 `args = parser.parse_args()` 之后立即添加了参数校验：
- 如果 `--repeat` 的值 < 1，打印错误信息并退出（exit code 1）
- 不影响正常路径（不传 `--repeat` 或传 ≥1 的值时行为完全不变）

### 验证结果
```
$ python3 two_pots.py --repeat 0 'echo hello' 'echo world'
Error: --repeat must be >= 1 (got 0)
Hint: omit --repeat to run each command once.

$ python3 two_pots.py --repeat -1 'echo hello' 'echo world'  
Error: --repeat must be >= 1 (got -1)
Hint: omit --repeat to run each command once.

$ python3 two_pots.py --repeat 3 'echo hello' 'echo world'
Running 3 trials each…  # 正常
```

### 修复人
莫然（mo-ran）
