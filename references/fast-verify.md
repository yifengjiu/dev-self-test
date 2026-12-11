# 快速验证：AI 临时改代码 mock 数据/状态

这是 `dev-self-test` 阶段 3 的手册。目标：**用最小、可回滚的改动，确认一个具体假设**，而不是搭一套长期测试。

---

## 一、先判断该不该用

适合：

- 改动集中在一段逻辑，但依赖重（DB、RPC、缓存、时钟）
- 造真实数据成本高，或数据状态很难自然出现
- 想先确认某个 if 分支到底走没走、变量到底是多少
- 修 bug 时想复现一个边角状态

不适合：

- 需要验证真实依赖的行为（超时、重试、事务隔离）
- 性能、容量、并发安全
- 需要长期防回归的路径（这些应该写成自动化测试）
- 涉及生产数据（永远不要在真实数据上做临时改动验证）

---

## 二、写一个可证伪的假设

格式：

> 我怀疑【条件】下会【结果】，因为【原因】。

好假设：

> 我怀疑 `status=2` 且 `expire_at < now` 时，重试任务扫不到这条记录，因为查询条件只有 `status IN (1,3)`。

坏假设：

> 看看重试逻辑对不对。（不可证伪，跑完也不知道算不算验证）

一次只写一个假设。要验第二个，先还原再重来。

---

## 三、选桩点

从外到内，优先改依赖边界，最后才改入口：

```
外部依赖（HTTP/RPC/DB/缓存/MQ）
        ↓  优先
配置 / 开关 / 环境变量
        ↓
时钟 / 随机数 / ID 生成
        ↓
入口参数（绕过了真实链路，最后选）
```

判断标准：**改完之后，被测逻辑本身一行没动。**

---

## 四、Go 的六种做法

### 1. interface + fake（最干净）

```go
// 生产代码已经是接口
type PlanRepo interface {
    Get(ctx context.Context, id int64) (*Plan, error)
}

// 临时 fake，放在 _test 或带 build tag 的文件里
type fakePlanRepo struct{ p *Plan }

func (f *fakePlanRepo) Get(context.Context, int64) (*Plan, error) { return f.p, nil }
```

在 `main` 或装配处替换：

```go
//go:build mockverify

package main

func init() { newPlanRepo = func() PlanRepo { return &fakePlanRepo{...} } }
```

### 2. httptest 假下游

```go
srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    http.Error(w, `{"code":503,"msg":"mock timeout"}`, http.StatusServiceUnavailable)
}))
defer srv.Close()
cfg.AdxEndpoint = srv.URL // 只改配置
```

### 3. build tag 隔离临时文件

```go
//go:build mockverify

package plan

func init() {
    now = func() time.Time { return time.Date(2026, 12, 11, 0, 0, 0, 0, time.UTC) }
}
```

运行：`go test -tags mockverify ./internal/plan -run TestExpire`

好处：不带 tag 编译时文件不参与，天然不会进生产。

### 4. 环境变量 / 开关覆盖

```go
if v := os.Getenv("MOCK_PLAN_STATUS"); v != "" {
    p.Status = mustAtoi(v)
}
```

只允许出现在装配层或明确标注的 mock 文件里，不能散落在业务判断中。

### 5. 时钟注入

```go
var now = time.Now // 包级变量，生产默认值

// mockverify 文件里覆盖
func init() { now = func() time.Time { return fixed } }
```

### 6. 直接造 DB 状态（本地/测试库）

```sql
-- 只对本地或测试库执行
UPDATE plan SET status = 2, expire_at = NOW() - INTERVAL 1 HOUR WHERE id = 123;
```

跑完恢复：

```sql
UPDATE plan SET status = 1, expire_at = NULL WHERE id = 123;
```

> 红线：绝不连生产库、绝不用真实用户数据做临时验证。

---

## 五、改动前的基线

三种方式，按场景选：

```bash
# 方式 A：独立 worktree，最稳
git worktree add ../plan-verify -b tmp/verify-expire

# 方式 B：临时分支
git switch -c tmp/verify-expire

# 方式 C：已有改动未提交
git stash push -m "baseline before mock verify"
```

验证结束后必须回到干净状态：

```bash
git status --short          # 应该为空
git diff --stat             # 应该无输出
git worktree remove ../plan-verify
git branch -D tmp/verify-expire
```

---

## 六、验证记录模板

每次验证写一段，放在 PR 描述或自测报告里：

```markdown
### 验证：过期计划是否被重试任务扫到

- 假设：status=2 且 expire_at 已过期时，任务不会扫描
- 桩点：本地测试库造 1 条过期数据（id=123），未改业务代码
- 改动：无（仅 SQL 造数）
- 命令：go test ./internal/retry -run TestScan -v
- 关键输出：
  ```
  scan candidates: 0
  --- PASS: TestScan (0.01s)
  ```
- 结论：假设成立，查询条件需要补 expired 分支
- 后续：ST-06 转为集成测试；SQL 已还原
```

注意「关键输出」贴原始片段，不要只写"通过"。

---

## 七、反模式与真实坑

### 坑 1：mock 和实现共享同一个错误假设

AI 写实现时把字段名写成 `expireAt`，写 mock 时也用 `expireAt`，测试全绿，线上读 `expire_at` 为空。

**对策**：mock 数据从真实契约（schema、接口文档、线上样本脱敏）来，不从实现代码反推。

### 坑 2：mock 结果当验收证据

"我用 mock 跑通了"不能证明真实链路通。

**对策**：mock 结论只能写"待固化"，最终证据必须来自真实依赖或自动化测试。

### 坑 3：忘记还原

临时加的 `if uid == "123"` 混进提交。

**对策**：R6 硬规则 + 提交前 `git diff` 逐行看；最好用 build tag，让临时文件天然不参与生产编译。

### 坑 4：一次改多处

同时改了时钟、DB 返回值、开关，跑出来符合预期，但不知道是哪一处起的作用。

**对策**：一次一个变量；要组合验证，先分别验，再组合验。

### 坑 5：只验 happy path

mock 永远返回成功，等于没测异常。

**对策**：至少再跑一次失败态（超时、错误码、空返回）。

### 坑 6：改了被测逻辑

为了让结果"符合预期"，顺手把判断条件也改了——这时验证的是新逻辑，不是线上逻辑。

**对策**：R2。改逻辑可以，但那是修复，不是验证；验证要在改之前做。

---

## 八、从 mock 到固化

| 验证结果 | 下一步 |
|---|---|
| 假设成立，是 bug | 先写失败测试，再修；测试留下防回归 |
| 假设不成立，逻辑正确 | 把这条用例补进用例表，标注"已验证" |
| 只能手工复现 | 写造数脚本 + 手工步骤，进回归清单 |
| 依赖真实环境 | 标记"未验证（依赖环境）"，上线前补 |

**判断标准**：这条验证如果三个月后有人重跑，能不能一键跑？不能，就还没固化完。
