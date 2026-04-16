# pipeline-report

## 职责

扫描 `midscene_run/runs/` 下的历史执行记录，生成跨轮次的质量趋势报告。

对应 Harness Engineering 的 **Observability Layer**：知道测试框架的健康状态、哪类问题在增加、AI 脚本质量是否在提升。

**只读取历史数据，不执行测试，不修改任何文件。**

---

## 执行步骤

### Step 1: 扫描历史 runs

```bash
ls -t midscene_run/runs/
```

读取每个 run 目录下的 `.pipeline-state.json`，跳过缺少此文件的目录（不完整的 run）。

若历史 run 数量为 0，输出：
```
[pipeline-report] 暂无历史执行记录
请先运行 /midscene-test-pipeline 生成执行数据
```

### Step 2: 聚合数据

从每个 `.pipeline-state.json` 提取：

| 字段 | 来源 |
|------|------|
| run_id | 根节点 |
| yaml 文件名 | `yaml_path` 文件名部分 |
| 总用例数 | `phase3.total` |
| 通过数 | `phase3.passed` |
| 失败数 | `phase3.failed` |
| TYPE-1 修复数 | `phase4.type1_fixed` |
| TYPE-2 Bug 数 | `phase4.type2_bugs` |
| TYPE-3 Flaky 数 | `phase4.type3_flaky` |
| TYPE-4 环境问题数 | `phase4.type4_env` |
| TYPE-5 设计问题数 | `phase4.type5_design` |
| 重跑次数 | `rerun_count` |

### Step 3: 计算指标

**核心指标**：

```
一次通过率    = 无需重跑即全部通过的 run 数 / 总 run 数
平均通过率    = 所有 run 的 (passed/total) 均值
TYPE-1 占比   = TYPE-1 总数 / 总失败数（脚本质量指标，应随时间下降）
TYPE-2 占比   = TYPE-2 总数 / 总失败数（产品 Bug 发现率）
Flaky 率      = TYPE-3 总数 / 总执行次数（稳定性指标）
平均重跑次数  = 所有 run 的 rerun_count 均值
```

**趋势判断**（按时间排序，对比前半段和后半段）：

- TYPE-1 占比下降 → 脚本生成质量在提升 ✅
- TYPE-1 占比上升 → `gen-midscene-yaml` 或 Lint 需要优化 ⚠️
- Flaky 率上升 → 被测应用稳定性下降或等待策略需调整 ⚠️
- 一次通过率 > 80% → 框架健康 ✅

### Step 4: 输出报告

**控制台摘要**：

```
[pipeline-report] 质量趋势报告
扫描范围：midscene_run/runs/（共 N 个 run）
时间跨度：YYYY-MM-DD ~ YYYY-MM-DD

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
核心指标
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  一次通过率：XX%   （目标 > 80%）
  平均通过率：XX%
  平均重跑次数：X.X 次
  Flaky 率：XX%     （目标 < 10%）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
失败根因分布（累计）
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TYPE-1 脚本问题：X 条（XX%）  → 已自动修复
  TYPE-2 产品 Bug：Y 条（XX%）  → 需开发跟进
  TYPE-3 不稳定：  Z 条（XX%）  → 已优化/待确认
  TYPE-4 环境问题：A 条（XX%）
  TYPE-5 设计问题：B 条（XX%）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
趋势分析
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TYPE-1 占比：前期 XX% → 近期 XX%  ✅ 下降（脚本质量提升）
  Flaky 率：   前期 XX% → 近期 XX%  ⚠️ 上升（建议排查）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Harness 优化建议
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  <根据指标自动生成的建议，见下方规则>
```

**Harness 优化建议生成规则**：

| 条件 | 建议 |
|------|------|
| TYPE-1 占比 > 40% | `gen-midscene-yaml` 的 Lint 规则需加强，或手工用例描述质量需提升 |
| TYPE-1 占比持续下降 | 当前 Lint 策略有效，继续保持 |
| TYPE-3 Flaky 率 > 15% | 检查被测应用的响应时间，考虑全局增加 `waitForNetworkIdle` |
| TYPE-4 环境问题 > 2 条/周 | `env-specialist` 检查项需补充，或 CI 环境需稳定化 |
| TYPE-5 设计问题 > 3 条 | 建议举办一次测试用例设计 review，优化 `spec-to-testcase` 的拆解规则 |
| 一次通过率 < 60% | 整体 Harness 需要系统性优化，建议逐层排查 |
| 重跑次数均值 > 1.5 | 自动修复效果有限，TYPE-1/3 的修复逻辑需要迭代 |

**写入 Markdown 文件**：

文件路径：`midscene_run/pipeline-report-<YYYYMMDD-HHMM>.md`

内容与控制台摘要一致，额外附上明细表：

```markdown
## 执行明细

| Run ID | 用例文件 | 总数 | 通过 | 失败 | 重跑 | 主要失败类型 |
|--------|---------|------|------|------|------|------------|
| 20260413-1430 | tc_login.yaml | 10 | 8 | 2 | 1 | TYPE-1 x1, TYPE-2 x1 |
| ... | | | | | | |
```

---

## 调用方式

```
/pipeline-report
```

可选参数：

```
/pipeline-report --since 20260401        # 只统计指定日期之后的 run
/pipeline-report --yaml tc_login.yaml   # 只统计特定用例文件的历史
/pipeline-report --last 10              # 只统计最近 10 次 run
```

---

## 注意事项

- 数据来源完全依赖 `.pipeline-state.json`，若某个 run 的 phase4 未完成（全部通过跳过了 Phase 4），TYPE 分布数据为空，不计入失败根因统计
- 趋势分析至少需要 5 个 run 才有意义，不足时只输出累计数据，不输出趋势判断
- 报告文件保存在 `midscene_run/` 根目录，不在 `runs/` 子目录下，避免被误当作执行产物
