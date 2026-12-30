# 贸易金融业务管理系统 — 项目说明

## 项目概述

公司贸易金融业务管理系统，覆盖业务计算器、三阶段业务统计（投标/中标/完成）、贸易子公司贷款类业务统计、贸易子公司统计，以及飞书每日 18:00 自动日报推送。

## 任务分级与模型选择规则

本项目后续接收的指令，先分级再执行；派发子代理（Agent 工具）时按级别用 `model` 参数指定性价比最高的模型：

| 级别 | 特征 | 典型任务 | 模型 |
|------|------|---------|------|
| L1 简单 | 单点改动、无需设计 | 文案/样式微调、文件复制同步、数据查询、git 提交推送 | haiku |
| L2 中等 | 单一功能、局部逻辑改动 | 新增卡片/表格字段、导出功能、飞书推送内容调整 | sonnet |
| L3 复杂 | 多文件联动、数据迁移、架构调整 | 跨模块重构、Supabase 表结构变更、复杂 bug 排查 | opus |

- 级别判断不确定时按 L2 处理；执行中发现比预期复杂，升级到更高模型重做
- 主对话直接处理的小任务（不派子代理）不受此表限制
- 涉及数据删除、表结构变更等不可逆操作前，必须先备份（参照 `E:\AI\数据备份\` 的备份方式）

## 文件结构

| 文件 | 用途 | 备注 |
|------|------|------|
| `贸易金融业务管理系统（Supabase）.html` | **当前主版本**（Supabase 云端存储） | 所有功能开发在此文件进行 |
| `index.html` | GitHub Pages 部署副本 | 必须与 Supabase 版本保持同步，每次修改后需手动复制 |
| `贸易金融业务管理系统.html` | 旧版本（localStorage 本地存储） | 已弃用，不再维护 |
| `贸易金融业务管理系统（飞书共享）.html` | 飞书 Base iframe 嵌入版 | 已弃用，不再维护 |
| `飞书关键词助手.py` | 飞书卡片推送核心逻辑 | 含 Supabase 查询 + 飞书 Webhook 发送 |
| `贸易项目推送.py` | 每日推送入口脚本 | GitHub Actions 定时调用 |
| `.github/workflows/daily_push.yml` | GitHub Actions 定时任务 | UTC 9:30（北京 17:30）触发 |
| `贸易金融业务统计表-prompt.md` | 统计系统原始规格文档 | 参考用 |

## 技术架构

### 前端
- 纯 HTML + CSS + JavaScript **单文件**应用
- 无框架，无构建工具，无 node_modules
- 通过 `display: none/block` + `showView()` 实现视图切换（SPA 风格）

### 数据存储：Supabase
- 项目 URL：`https://jpcjwhyotcrhxstzwzid.supabase.co`
- 匿名 Key（公开安全）：`sb_publishable_hE4GbUYp-NYiD1SYBvw0wg_yUNtV6Bg`
- **trade_stats 表**：三阶段统计共用，`stage` 字段区分（`bid`/`win`/`done`）；done 行含 `profit_included` 布尔列（默认 true）——「计入利润」勾选，取消勾选的行不计入网页三汇总与飞书日报总利润；2026-11-28 起含重点项目看板 4 列：`key_project`（布尔默认 false，「纳入重点项目看板」勾选）、`progress`（项目进展）、`obstacle`（障碍）、`progress_updated_at`（进展最后更新时间）
- **loan_businesses 表**：贷款业务独立表（独立统计、独立通知）
- **subsidiary_companies 表**：贸易子公司信息汇总表（独立统计，仅查看，不推送飞书日报）；2026-12-01 起含 real_address/invoice_info/bank_accounts 三列（详见建表参考），前6月两发票列前端已弃用
- **finance_costs 表**：财务看板成本录入表（`cost_type`：fixed=公司固定成本 / chain=链条费 / reimburse=报销费 / **tax=税费（2026-12-30 新增）** / other=其他支出；金额单位**元**）

### REST API 封装（HTML 中）
```js
sbGet(stage)       // GET  ?stage=eq.{stage}&order=created_at.desc
sbInsert(records)  // POST Prefer: return=representation
sbUpdate(id,fields)// PATCH ?id=eq.{id}
sbDelete(ids)      // DELETE ?id=in.({ids})

loanGetAll()       // GET  loan_businesses?order=due_date.asc
loanInsert(records)// POST loan_businesses
loanUpdate(id,fields)// PATCH loan_businesses?id=eq.{id}
loanDelete(id)     // DELETE loan_businesses?id=eq.{id}

subsidiaryGetAll()       // GET  subsidiary_companies?order=company_name.asc
subsidiaryInsert(records)// POST subsidiary_companies
subsidiaryUpdate(id,fields)// PATCH subsidiary_companies?id=eq.{id}
subsidiaryDelete(id)     // DELETE subsidiary_companies?id=eq.{id}

finGetAll()        // GET  finance_costs?order=id.asc
finInsert(records) // POST finance_costs（Prefer: return=representation）
finUpdate(id,fields)// PATCH finance_costs?id=eq.{id}
finDelete(ids)     // DELETE finance_costs?id=in.({ids})（单个 id 或数组）

invGetAll()        // GET  self_invoices?order=id.asc
invInsert(records) // POST self_invoices（Prefer: return=representation）
invUpdate(id,fields)// PATCH self_invoices?id=eq.{id}
invDelete(id)      // DELETE self_invoices?id=eq.{id}
```

### 飞书推送
- Webhook URL：通过环境变量 `FEISHU_TRADE_WEBHOOK` 读取（GitHub Secrets）
- Supabase Key：通过环境变量 `FEISHU_SUPABASE_KEY` 读取（GitHub Secrets）
- 推送卡片格式：`msg_type: interactive`，蓝色 header template，lark_md 正文
- 完成阶段「实际总利润」只统计 `profit_included ≠ false` 的行（`飞书关键词助手.py` 的 `计入利润()` 谓词，与网页三汇总同口径）；财务看板数据**不**推送日报

## 主页卡片结构

```
🧮 业务计算器（max-width: 1008px，每行3张）
  └── 银承套利 | 信用证套利 | 报价计算器

📋 贸易业务统计汇总（max-width: 1008px，每行3张）
  └── 📝 投标阶段 | 🏆 中标阶段 | ✅ 完成阶段
  └── 💰 贸易子公司贷款类业务统计 | 🏢 贸易子公司统计（仅查看） | ⚠️ 错误总结日志（第二行）
  └── 📖 业务模式指南 | 🎯 重点项目进度看板（第三行左对齐；看板卡 2026-11-28 新增）

💹 财务板块（max-width: 1008px，每行3张、第4张起自动换行左对齐；后续财务类模块新增到此标题下）
  └── 💹 自营财务看板（2026-12-30 由「财务看板」更名；有前端密码门，不推送飞书日报）
  └── 🧾 自营发票统计（上传模版自动入库 / 筛选 / 导出Excel，不推送飞书日报）
  └── 📥 回款汇总（完成阶段全项目回款清单 · 按区域/城投汇总，不推送飞书日报，2026-12-22 新增）
  └── 📊 利润分类报告（股东季报/年报四区块，与财务看板共享密码门，不推送飞书日报，2026-12-30 新增）
```

- 卡片容器：`.home-cards`，`justify-content: flex-start`，`max-width: 1008px`
- 新增卡片自动换行并与第一行首张卡片左对齐

## JS 对象结构

### `Stats` 对象（三阶段统计）
- `Stats.render(stage,skipLoad)` — 渲染指定阶段表格（第二参 truthy 跳过 load 拉取、走缓存，供负责人筛选交互用，避免逐键发请求）
- 完成阶段「负责人」表头筛选（2026-12-14）：`#done-person-btn` 弹 fixed 面板（`.kp-panel` 复用；`.stats-table-wrapper` overflow-x 会裁剪 absolute 故必须 fixed，打开时按按钮 rect 定位、下方放不下自动上翻）；关键词替换式自动勾选（`personSearch(kw)`，同 kpSearch 语义：小写子串命中「张三-王五」类复合值、无匹配=不筛选显示全部）、手动增减叠加式（`togglePersonOptIdx(idx,checked)` 索引反查防注入，选项文本 escHtml）、`clearPersonFilter()` 清空本组并清搜索框；`Stats._personFilter` 与 `_segFilter` AND 叠加，负责人空值行在筛选生效时被滤除；选项=`_personOpts()`（缓存去重 trim 去空、zh 排序），每次 render done 尾部 `_refreshPersonPanel()`+`_syncPersonSum()`（按钮摘要 全部/首项 等N项，生效时蓝色高亮）；计数栏 `共N条 · 筛选「自营｜负责人：X 等N项」M条`（textContent 不转义）；筛选中改 person 触发重渲染（cellUpdate 条件仅 `_personFilter` 非空时加 person）；点面板外自动关闭（document click + contains 豁免 + `e.target.isConnected` 守卫——点选项时 change 同步重建面板、旧节点脱链，无守卫会误关）；面板打开时即重建选项、cellUpdate 改 person 无条件刷新选项盒（防未筛选时编辑致列表陈旧+索引反查错位，终审修复）；**表头继承坑（2026-12-15 用户实测×2）**：面板挂在 `.stats-table thead th`（color:#fff;font-weight:600）内，`.kp-panel` 与 `#done-person-btn` 必须显式 `color:#2d3748;font-weight:normal`，否则选项文字白底白字不可见/整体半粗（字重与业务板块下拉框一致为用户拍板）——JSDOM 测不出视觉样式，用 C 段静态 CSS 断言钉住；面板水平居中于按钮正下方（`r.left+r.width/2−offsetWidth/2`，视口两端钳位，offsetWidth 为 0 时回退 220；D 段行为断言 mock rect 验证，用户反馈"整体右偏"修复）；@media print 隐藏 `#done-person-filter`；利润汇总/Excel 导出仍全量、PDF 所见即所得（与板块筛选同口径）；测试 `/e/tmp/sdd-test/doneperson.test.mjs`（A/B/C/D 段 72 项）
- `Stats.addBid()` — 投标阶段添加记录
- `Stats.batchDelete(stage)` — 批量删除
- `Stats.migrateBidToWin()` — 投标→中标迁移（入库前生成项目名称；`selectQuote` 报价选定路径同样生成）
- `Stats.migrateWinToDone()` — 中标→完成迁移（迁移时自动重生成项目名称随新记录入库）
- `Stats.cellUpdate(stage,id,field,value)` — 单元格 onblur 自动保存（三阶段改 time/biz_type/amount/bank 时重算项目名称并入同一 PATCH；bid/win 名称 span 原地更新不整表刷新，done 维持整表重渲染；布尔分支含 profit_included/key_project）；**done 表区域/城投公司两列 2026-12-22 起开放编辑**（用户要求，此前只读 span）：改可编辑 input（照 bid 表同两列既有模式），onblur→cellUpdate，PATCH 恰 `{字段值,updated_at}` 两键，**不**重生成项目名称（autoProjectName 不含 region/company）、**不**整表重渲（与 done trader 同路径）；金融机构列与 win 表同两列维持只读；测试 `doneedit.test.mjs`（12 项，含 XSS value 回显/PATCH 键数/win 只读范围守卫），donesort（时间列改按 td[7] 格位定位）/segfilter/doneperson（城投名读 input.value 优先）三文件读法已同步适配
- 三阶段表尾列「纳入重点项目看板」勾选（class=kp-cb，onchange→cellUpdate(stage,id,'key_project',checked)）；列数/colspan 现状：bid 11 列（报价行与空表 colspan=11）、win 15（空表 15）、done 16（空表 16）
- 三阶段表第一列「项目名称」均系统自动生成、只读（2026-11-27 用户拍板）：`autoProjectName(r)` = 金融机构 + 时间规整6位年月（5位数字补月零、6位原样、其余保留修剪原文）+ 业务类型 +（规模）；规模 ≥10000 万换算 X亿（去尾零，如 4.5亿/1.97亿），否则 X万；金额空/0 不输出括号段。表头灰字「(系统自动生成)」；bid/win 名称 span id=`pname-{stage}-{id}`；Excel 导出三阶段首数据列均为项目名称（xlsText 防注入）。done 存量老记录名称不动；bid/win 存量 48 条空名已于 2026-11-27 一次性补齐（补齐前备份 `E:\AI\数据备份\trade_stats备份_2026-11-27投中补名前.json`）
- 收款信息弹窗（done 收入项「收款信息」按钮 → modal-payee）：户名/账号/开户行/核对完成勾选/**核对时间**（2026-12-01 加，`#payee-verified-at` input type=month，存 `profit_detail.payee[key].verified_at` 'YYYY-MM'）；勾「核对完成」且时间空时自动填当前年月（`Stats.payeeVerifiedChange()`，checkbox onchange），已有值不覆盖、取消勾选不清空；payee 对象五键 name/acct/bank/verified/verified_at；待回款 `pendingReceive` 口径只看 verified、与 verified_at 无关

### `LoanStats` 对象（贷款统计）
- `LoanStats.render()` — 渲染贷款表格（含行着色）
- `LoanStats.addRecord()` — 添加新记录并进入编辑模式
- `LoanStats.startEdit(id)` / `saveEdit(id)` / `cancelEdit()` — 编辑模式切换
- `LoanStats.deleteRecord(id)` — 删除单条记录
- `LoanStats.exportPDF()` — 导出 PDF

### `SubsidiaryStats` 对象（贸易子公司统计）
- `SubsidiaryStats.render()` — 渲染子公司信息表格（2026-12-01 起 11 列：操作/公司名称/成立时间/注册资本/实缴资本/地址/社保人数/长期发票额度/**是否实际地址**/**开票信息**/**银行信息**；前6月三列已删，DB 旧字段保留仅前端停读停写；空表 colspan=11）
- `SubsidiaryStats.addRecord()` — 添加新记录并进入编辑模式（默认含 real_address:false）
- `SubsidiaryStats.startEdit(id)` / `saveEdit(id)` / `cancelEdit()` — 编辑模式切换（编辑态含 `#sub-edit-realAddress` 勾选）
- `SubsidiaryStats.deleteRecord(id)` — 删除单条记录
- `SubsidiaryStats.toggleRealAddress(id,checked)` — 「是否实际地址」勾选即时保存（class=sub-ra-cb，PATCH 恰 `{real_address:bool}` 单键，成功仅同步 _cache 不重渲、失败 alert＋render 回滚；老记录字段 undefined 显示未勾选）
- `SubsidiaryStats.showInvInfo(id)` / `saveInvInfo()` / `closeInvInfo()` — 开票信息弹窗（modal-invinfo，6 项：名称/税号/地址/电话号码/开户行/账号 → `invoice_info` JSON 对象 `{name,tax_no,address,phone,bank,acct}`；按钮 class `sub-info-btn sub-inv-btn`，六键任一非空加 filled 高亮；回显一律 .value 赋值防注入）
- `SubsidiaryStats.showBankInfo(id)` / `addBankRow(a)` / `delBankRow(btn)` / `saveBankInfo()` / `closeBankInfo()` — 银行信息弹窗（modal-bankinfo 多账户：每账户一张 .bank-row-card＝户名/开户行/账号/网银额度（万）＋电票系统开通（是/否）勾选（.bk-name/.bk-bank/.bk-acct/.bk-quota/.bk-ebill/.bk-del；2026-12-03 电票标签改名、账号下加网银额度 number 行），addBankRow 固定模板建行、数据全走属性赋值（老数据无 net_quota 键回显空）；保存过滤 name/bank/acct/net_quota 全空行 → `bank_accounts` JSON 数组 `[{name,bank,acct,net_quota,ebill}]`（net_quota 字符串、万元、''=未填）；按钮 class `sub-info-btn sub-bank-btn`，有 N 账户文案「🏦 银行信息(N)」＋filled，无账户打开自动给 1 空行卡；损坏/非数组 JSON 按 [] 降级）
- 顶层 `subParseJSON(s,fallback)` — 子公司 JSON 字段容错解析（空/损坏/非对象→fallback）
- `SubsidiaryStats.exportExcel()` — 导出 Excel（8 数据列＋序号，尾列「是否实际地址」输出 是/否，xlsText 防注入＋BOM）；`exportPDF()` — 照页面打印（隐藏选择器 `.btn-action,.loan-action-btn,.sub-info-btn`）
- 开票信息/银行账户内容**不进导出**（2026-12-01 用户拍板：导出只加是否实际地址列）

### `FinanceStats` 对象（财务看板）
- `FinanceStats.cardClick()` / `pwdOk()` — 卡片密码门（前端密码，会话内免重复询问：sessionStorage `fin_unlocked`）
- `FinanceStats.render()` — 加载数据（done/finance_costs/subsidiary_companies）并渲染三大区块
- `FinanceStats.renderSummary()` — ①**自营利润汇总**（2026-12-30 用户拍板更名+口径变更）。**finAggregate 口径**：项目收入=Σ勾选自营行利润合计（effProfit，万元）；**成本支出=finance_costs 中 fixed/chain/tax ÷10000（恰为利润分类报告的「自营经营成本」三类；reimburse/other 无法区分自营/咨询板块，只在成本录入统计、不汇总，供利润分类报告④调用）**；合计=收入−成本；**表仅三行**（项目收入/成本支出/合计，其他支出行已移除，finAggregate 不再返回 other）。列布局按所选年分段：≤2026 为「小计|上一年|当年|1-3季度|10-12月」，≥2027（`FIN_MONTHLY_YEAR`）为「小计|上一年|当年|12个月」。由此新增派生恒等：**看板合计行=利润分类报告①自营利润行**（同年份同列）；Excel 导出段题「自营利润汇总」、文件名 `自营财务看板_YYYYMMDD.xls`、PDF 标题「自营板块利润情况」同步更名
- `FinanceStats.openAddMonth()` / `addMonthCol()` / `removeMonthCol(key)` — ＋加月份列（localStorage `finance_extra_months` 记忆，仅本浏览器有效）
- `FinanceStats.renderRevenue()` — ②项目收入明细（只读同步 done 表勾选自营行，21 列含操作列，✏️去修改 跳完成表）；利润合计/收入小计/支出小计 三列数据行与合计行加粗（`.fin-rev-sum{font-weight:700}`，2026-12-22 用户要求，仅页面显示、导出不带样式）
- `FinanceStats.renderTabs()` / `setTab(t)` / `renderCosts()` — ③成本录入五页签（FIN_TABS：fixed/chain/reimburse/**tax**/other；税费页签 2026-12-30 用户临时需求新增、位于报销费与其他支出之间，groups:null 无分组列、items=税种 datalist 建议可自由输入；fixed 页签内旧「税费」明细项保留兼容历史数据，新税费录 tax 页签）；**finAggregate 口径（2026-12-30 第二次变更）：成本支出=fixed/chain/tax ÷10000；reimburse/other 两页签只录入不汇总（无法区分板块，供利润分类报告④公司口径调用）**
- `FinanceStats.addRecord()` / `startEdit(id)` / `saveEdit(id)` / `cancelEdit()` / `deleteRecord(id)` — 成本行内 CRUD（期间选择器仅 全年/月 两档；历史季度记录编辑回显全年、保存转年粒度）
- `FinanceStats.exportExcel()` / `exportPDF()` — 导出：Excel 单文件三段表（汇总含追加列所见即所得＋收入明细 20 列＋成本明细全页签合并，xlsText 防注入＋BOM）；PDF 打印注入标题「贸易板块利润情况」

### `InvoiceStats` 对象（自营发票统计）
- `InvoiceStats.render()` — 拉 self_invoices → 筛选 → 排序（period desc、同月 id desc）→ 渲染表格＋合计行（当前筛选之和）＋筛选下拉选项
- `InvoiceStats.onFile(evt)` — 懒加载 SheetJS CDN（仅上传时注入 script，带 SRI sha384）→ `_parseWorkbook(wb)` 按表头文字定位模版 6 标黄列（开票日期→'YYYY-MM'、空发票号/空开票日期行跳过、金额归一 number；一行科目＝一条记录、同票多科目行全保留）→ **行级入库规则**：同发票号+同科目+同价税合计＝DELETE 原行＋INSERT 覆盖（used 保留）；不匹配的原记录保留不动、模版行作新行插入 → alert 新增/覆盖/跳过条数
- `InvoiceStats.addRecord()` / `startEdit(id)` / `saveEdit(id)` / `cancelEdit()` / `deleteRecord(id)` — 行内 CRUD（period 用 month 选择器、amount number、used 勾选）
- `InvoiceStats.toggleUsed(id,checked)` — 「是否使用」勾选即时 PATCH，**按发票号联动**（同 invoice_no 所有行一起勾/取消）；勾选行红 loan-row-red / 未勾选绿 loan-row-green
- `InvoiceStats.setFilter(k,v)` / `clearFilters()` — 筛选：销方/购买方/货物下拉（distinct）、是否使用 是/否/全部、开票年月 from~to 范围（任端留空＝不限）
- `InvoiceStats.exportExcel()` — 当前筛选所见即所得导出（含合计行、是否使用→是/否、xlsText 防注入＋BOM），文件名 `自营发票统计_YYYYMMDD.xls`；不做 PDF

### `KeyProjStats` 对象（重点项目进度看板，2026-11-28 上线）
- 数据源：单次 GET `trade_stats?select=*&key_project=eq.true`（服务端过滤，进入看板每次重拉）；三阶段勾选行自动汇入，跨阶段迁移天然携带勾选与进展（迁移为整行复制，零额外代码）
- `KeyProjStats.render()` — load→响应非数组（字段未加）时 #kp-error 降级提示「请先执行加列 SQL」→ _buildToolbar＋_applyFilters；三区块（bid/win/done）上下排、区内 doneTimeVal 降序；空区块提示 colspan 10/11/15
- 只读列：bid 7 列（项目名称/区域/城投公司/业务类型/业务规模/投标时间/负责人）、win 8 列（+贸易方）、done 12 列（+实际利润/收入合计/待回款金额/支出合计，均万元 toFixed(2)；2026-11-28 用户拍板待回款列前移至支出合计前）；**`pendingReceive(r)`** = profit_detail 收入项中 payee[k].verified≠true 的金额合计（没填收款信息=未核对计入），无明细/损坏 JSON 回退 actual_revenue||0
- `KeyProjStats.cellSave(id,field,value)` — 项目进展/障碍 textarea onblur 保存，PATCH 恰三键 {字段值, progress_updated_at, updated_at}；时间格 `kput-{id}` 原地更新（YYYY-MM-DD HH:mm，空值灰色「尚未更新」），不整表重渲
- 筛选：区域/城投公司/业务类型/负责人/贸易方五下拉（`_f` 勾选值集），跨字段 AND、字段内 OR；`kpSearch(field,kw)` 输入关键词→「包含 kw」的选项整体设为勾选集（替换式，之后 toggleOpt 手动增减为叠加式）；**贸易方筛选仅作用 win/done 区块（bid 豁免）**；字段空值行在该筛选生效时被滤除；业务类型选项按 BIZ_TYPES 序、其余中文排序、空值不入选项；按钮摘要「首项 等N项」，任一筛选生效显示「✕ 清空筛选」（该按钮静态放在导出按钮行 stats-actions 内、不进筛选工具条——工具条是 space-between 布局，恒 5 个子元素才不会因按钮出现而重排移位，2026-11-29 用户反馈）
- `KeyProjStats.exportExcel()` / `exportPDF()` — 导出（2026-11-29 用户要求）：Excel 为 **SheetJS 生成的真 .xlsx**（2026-12-13 改——旧版 HTML 文本伪装 .xls 电脑 Excel/WPS 能嗅探打开，但微信预览按后缀严格解析真格式、判「文件损坏」拒开；真 xlsx=ZIP 包微信可直接预览；**其余 5 个模块导出仍是 HTML 伪装 .xls，微信同样打不开，未改**）：async 方法，复用 `InvoiceStats._ensureXLSX()` 懒加载器（加载失败 alert「Excel 组件加载失败」不下载；构建异常 alert「导出失败」）；单工作表「重点项目进度看板」三段表（📝/🏆/✅ 区块标题行 !merges 整行合并＋表头＋数据），!cols 定宽 16 列，**随当前筛选所见即所得**（_filtered 与渲染共用），纯数字列输出数值便于求和（cellVal 归一），文本原样入单元格（xlsx 非 HTML 无注入面，旧 xlsText 转义与 BOM 不再需要），文件名 `重点项目进度看板_YYYYMMDD.xlsx`；免费版 SheetJS 不支持单元格样式，旧深蓝表头底色/加粗已去除（用户 2026-12-13 确认接受）；PDF 照页面打印（注入标题、隐藏按钮/筛选条/错误条、**textarea 临时换静态 span 防打印截断**、500ms 还原、document.title 复原）
- 数据列单源：`_dataVals(stage,r)` 由渲染与 Excel 导出共用（防列序漂移，done 金额列序=利润|收入|待回款|支出）
- 不推送飞书日报
- 部署记录：2026-11-28 用户已在 Supabase 后台执行加列 SQL（key_project/progress/obstacle/progress_updated_at），加列前全表备份 `E:\AI\数据备份\trade_stats备份_2026-11-28重点看板加列前.json`（86 行）

### `ReceiveStats` 对象（回款汇总，2026-12-22 上线）
- 数据源：`sbGet('done')` 单次拉完成阶段**全部行、前端零过滤**（含未勾「计入利润」、非自营板块、非重点行——用户拍板：催收不该漏项目）；进入视图每次重拉；加载失败/非数组 → `#rcv-error` 降级提示
- 口径（万元）：实际利润=`effProfit`；收入合计=有 profit_detail 时 Σincome、无则 actual_revenue 回退；待回款=`pendingReceive`；**已回款=收入合计−待回款**（主定义、恒等式按构造成立；≤0 的未核对收入项计入已回款为定义内边界）；「待回款>0」阈值统一 0.005（行着色与开关同口径）
- 布局：汇总表在上（维度分组＋「(空)」组 zh 排序固定最后＋合计行=明细行直接累加）、明细在下 12 列（11 数据＋✏️去修改 跳完成表）；空项目名显示「(未填项目名)」（用户拍板）、业务规模空显示 `-`（有意选择非看板惯例）；明细 doneTimeVal 降序；行着色复用 loan-row-red（待回>0）/loan-row-green（待回≈0 且收入>0），收入 0 不着色；明细标题带 `.rcv-legend` 行底色图例（三色块与实际行色一致，2026-12-22 用户要求）
- `_dataVals(r)` 11 值单源（渲染与 Excel 导出共用防列序漂移，金额 toFixed(2) 字符串）；`_detailRows()` 过滤链固定顺序=当前维度勾选→只看待回款→降序（渲染/汇总/导出三处共用）
- 筛选：「按区域/按城投公司」维度二选（`.rcv-dim-btn` 照 fin-year-btn 样式独立类名）＋值勾选面板（复用 `.kp-panel`：fixed 定位 rect 居中上翻钳位、关键词替换式 `rcvSearch`、索引反查 `toggleOptIdx` 防注入、点外关闭＋isConnected 守卫，照 done 负责人面板终版）；**两维度勾选独立记忆、非当前维度不生效**；「(空)」不入选项、筛选生效时空值行被滤除（同看板语义）；「✕ 清空筛选」清两维度＋搜索框、**不重置**只看待回款开关、可见性=当前维度勾选非空
- 「只看待回款」开关：明细与汇总**同时**过滤（保持明细加总=汇总合计恒等）；选项列表始终按全部行生成（防勾选值悄然失效）
- 合计行：汇总表 tfoot 合计＋**明细表 tfoot 合计行**（2026-12-22 用户要求：四金额落在各自明细列正下方、文本列留空、随筛选联动、空数据显示全 0；两 tfoot 加粗＋居中 `#rcv-sum-tfoot td,#rcv-detail-tfoot td{font-weight:700;text-align:center;...}`——**踩坑：`.stats-table` 只给 thead/tbody 定了 text-align:center，tfoot 无规则落浏览器默认左对齐，合计数字与上方居中的列错开（2026-12-22 用户实测反馈），凡新表用 tfoot 必须显式补居中**）；四处合计（汇总 tfoot/明细 tfoot/Excel 两段尾行）共用 `_totals()` 单源防口径漂移
- 导出：Excel=真 xlsx（复用 `InvoiceStats._ensureXLSX`，单工作表「回款汇总」两段表：汇总块（含合计行）＋明细块（**尾行合计**，金额对齐第 8-11 列位、序号列占第 0 位）、!merges 标题合并、金额 cellVal 数值化、随筛选所见即所得、文件名 `回款汇总_YYYYMMDD.xlsx`、加载失败 alert 与看板逐字一致）；PDF=照页面打印（标题注入/隐藏按钮工具条错误条开关label/500ms 还原）
- 不推飞书日报、无密码门；测试 `/e/tmp/sdd-test/receive.test.mjs`（145 项）；设计/计划文档 `docs/superpowers/specs|plans/2026-12-22-回款汇总*`

### `ProfitReportStats` 对象（利润分类报告，2026-12-30 上线）
- 定位：股东季末/半年末/年末经营汇总分析；数据源 `Promise.all([sbGet('done'), finGetAll()])` 进入每次重拉；失败/非数组 → `#pr-error` 降级＋五表全清（照回款汇总终审惯例防旧数据残留）
- 密码门：与财务看板**共享** `sessionStorage.fin_unlocked`（一处输密两处通行）；独立弹窗 modal-report-pwd（照 modal-finance-pwd 结构改 id/回调）、校验同 `FINANCE_PWD`、FinanceStats 零改动
- 行口径：仅 `profit_included!==false`；板块三分类 自营/咨询/**未分类**（segment 空或其他值）；金额全键口径（有 parseDetail Σincome/Σexpense、无则 actual_revenue/actual_cost 回退；与财务看板②收入明细的模板键口径差异为理论边界）；利润=effProfit；负数红 #e53e3e（`_amtTd` 统一、阈值 -0.005）
- **孤儿规则**：v=doneTimeVal；v=0（空/不可解析）→ 不进任何年份区块、①下灰字披露「另有未填完成时间 N 条·利润 X 万」（与所选年份无关）；m=0（仅年份）→ 进①②④不进③；未分类 → 只进①④；成本行 finParsePeriod null（坏期间）→ ④排除
- `_rowFacts(r)` 行归一单源 `{seg,biz,inc,exp,profit,v,y,m}`（四区块与 Excel 共用）；聚合 `_segAgg/_typeAgg/_monthAgg/_costAgg`（页面与导出同函数）
- **自营经营成本（2026-12-30 用户拍板）**：`_opexFor(y)`＝finance_costs 中 fixed+chain+tax 三类当年合计（÷10000 万元），**计入①自营板块成本**（咨询/未分类不分摊）；月度均摊规则=年粒度÷12、季粒度÷3 到所覆盖各月、月粒度记当月，③自营成本/利润列随之（均摊后单月利润可为负、红色显示）；①下灰字 `#pr-opex-note` 披露数额与规则、②下灰字 `#pr-type-note` 声明项目直接成本口径；**④净利润公式=①合计利润−报销费−其他支出**（固定/链条/税费已在①扣过，再扣即双计；④三行标注「已计入自营板块」）
- 四区块：①板块总览（利润率 `_pct` den≤0→'-'）②类型明细（**项目直接成本口径**，BIZ_TYPES 序→预设外 zh 序→「(未填)」最后；占比分母=板块小计；map 用 Object.create(null) 防原型键；②自营小计=①自营+自营经营成本）③月度趋势（固定 12 行；灰字差额利润口径量化两类互斥完备：未分类 X 万＋未填月份 Y 万，**恒等式 ③合计+X+Y=①合计**；**表格下方随附柱线组合图** `#pr-month-chart`（2026-12-30 用户要求、同日二次迭代）：月度利润=三色柱（自营蓝#257de0/咨询橙#f47230/合计青#00b894，slot1-3）＋**累计利润折线**（黄#f2a600 slot4，2月点=1-2月合计…12月点=全年合计，**恒等于表格合计行合计利润——测试钉死**）；`_monthSvg(ma)` 与表格同一次 _monthAgg 结果防漂移、柱/累计点悬停 title、单轴（柱线同万元）、负值掉零线下）④公司整体口径（成本按年归属÷10000；五行成本=固定/链条/报销/**税费**/其他（税费 2026-12-30 用户临时需求加，_costAgg/renderCompany/exportExcel④段三处同步）；行1=「利润合计（已扣自营经营成本）」=①合计；净利润=行1−报销−其他）
- **与财务看板派生恒等（测试跨模块钉死，2026-12-30 口径变更后）**：①自营利润＝看板汇总「项目收入」行「{Y}全年」列−自营经营成本（看板保持项目口径不动；**看板该行历史命名"项目收入"实为 ΣeffProfit 利润口径**，本文档 finAggregate 节早有记载）
- tfoot 合计/小计全部加粗居中（`#view-profit-report tfoot td` 显式规则——.stats-table 只给 thead/tbody 定了居中）
- 年份按钮 `.pr-year-btn`（照 fin-year-btn 样式独立类名）：集合=done 年份∪costs 年份∪{当前年,_year}
- **年度趋势弹窗（2026-12-30 用户需求，同日迭代为按钮弹窗）**：页面顶部「📈 年度趋势」按钮 → `modal-trend` 弹窗（openTrend 打开时现渲、closeTrend 关闭），**不在页面流——PDF 打印不含趋势图**；弹窗内三张手绘内联 SVG 单轴组合图（零图表库零CDN、矢量清晰、JSDOM 可测）＋各配数据表（无障碍）：**自营板块**（柱=收入蓝#257de0/成本橙#f47230，线=利润青#00b894 实线圆点；成本含自营经营成本）、**咨询板块**（同构，项目口径）、**公司整体**（线=**净利润**黄#f2a600 虚线方点；收入/成本=全板块合计含未分类，**成本柱另加报销+其他使 收入−成本=净利润 图内自洽**，小节标题带口径注释——用户拍板加柱）；三图共用 `_trendSvg(rows,lineLabel,lineColor,dash)` 渲染器防漂移、`_trendDataBySeg()` 数据单源（复用 _segAgg/_costAgg）；年份=有数据年份（不强含当前年防空零柱）、所选年份轴标签加粗、柱/点带 `<title>` 悬停、线端直接标注（末年值）、**非末年点数值直接标注**（`text.prpt` 白描边 paint-order:stroke 防压柱、负值标点下正值标点上，2026-12-30 用户要求）；Excel ⑤段=三口径数据子块（`⑤ 年度趋势·自营板块/咨询板块/公司整体`，年份×收入/成本/利润或净利润）
- 导出：Excel 真 xlsx（单工作表「利润分类报告」**五段表**——⑤段为年度趋势数据（图形无法进 xlsx，SheetJS 免费版无图表能力，数据段替代）、灰字披露逐字随表、金额数值化、文件名 `利润分类报告_{Y}年_{YYYYMMDD}.xlsx`）；PDF 照页面打印（h2 含所选年、SVG 图矢量随印、500ms 还原）
- 不推飞书日报；测试 `/e/tmp/sdd-test/profitreport.test.mjs`（129 项）；设计/计划文档 `docs/superpowers/specs/2026-12-29-利润分类报告-design.md`、`plans/2026-12-30-利润分类报告.md`

## 行着色规则（贷款统计）
- 🟢 `#c6f6d5`（绿色）：距到期日 > 2 个月
- 🟡 `#fefcbf`（黄色）：≤ 2 个月且 > 1 个月
- 🔴 `#fed7d7`（红色）：≤ 1 个月

## 修改后必须执行的操作

1. **同步 index.html**：
   ```bash
   cp "贸易金融业务管理系统（Supabase）.html" index.html
   ```

2. **提交并推送**：
   ```bash
   git add "贸易金融业务管理系统（Supabase）.html" index.html
   git commit -m "描述信息"
   git push origin main
   ```

3. **等待 GitHub Pages 重新部署**（约 1-3 分钟）

## Supabase 建表参考（loan_businesses）

```sql
CREATE TABLE loan_businesses (
  id BIGSERIAL PRIMARY KEY,
  company_name TEXT NOT NULL DEFAULT '',
  bank_name TEXT NOT NULL DEFAULT '',
  region TEXT NOT NULL DEFAULT '',
  amount NUMERIC NOT NULL DEFAULT 0,
  biz_type TEXT NOT NULL DEFAULT '',
  start_date DATE,
  due_date DATE,
  remark TEXT DEFAULT '',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE loan_businesses ENABLE ROW LEVEL SECURITY;
CREATE POLICY "允许匿名读取" ON loan_businesses FOR SELECT TO anon USING (true);
CREATE POLICY "允许匿名插入" ON loan_businesses FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "允许匿名更新" ON loan_businesses FOR UPDATE TO anon USING (true) WITH CHECK (true);
CREATE POLICY "允许匿名删除" ON loan_businesses FOR DELETE TO anon USING (true);
```

## Supabase 建表参考（subsidiary_companies）

```sql
CREATE TABLE subsidiary_companies (
  id BIGSERIAL PRIMARY KEY,
  company_name TEXT NOT NULL DEFAULT '',
  established_date DATE,
  registered_capital NUMERIC NOT NULL DEFAULT 0,
  region TEXT NOT NULL DEFAULT '',
  paid_capital NUMERIC NOT NULL DEFAULT 0,
  long_term_invoice_quota NUMERIC NOT NULL DEFAULT 0,
  social_insurance_count INTEGER NOT NULL DEFAULT 0,
  invoice_issued_6m NUMERIC NOT NULL DEFAULT 0,   -- 已弃用（2026-12-01 起前端停读停写，DB 保留）
  invoice_used_6m NUMERIC NOT NULL DEFAULT 0,     -- 已弃用（同上）
  real_address BOOLEAN NOT NULL DEFAULT false,    -- 是否实际地址（2026-12-01 加）
  invoice_info TEXT NOT NULL DEFAULT '',          -- 开票信息 JSON 对象 {name,tax_no,address,phone,bank,acct}（2026-12-01 加）
  bank_accounts TEXT NOT NULL DEFAULT '',         -- 银行账户 JSON 数组 [{name,bank,acct,net_quota,ebill}]（2026-12-01 加；12-03 加 net_quota 网银额度万元字符串）
  created_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE subsidiary_companies ENABLE ROW LEVEL SECURITY;
CREATE POLICY "允许匿名读取" ON subsidiary_companies FOR SELECT TO anon USING (true);
CREATE POLICY "允许匿名插入" ON subsidiary_companies FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "允许匿名更新" ON subsidiary_companies FOR UPDATE TO anon USING (true) WITH CHECK (true);
CREATE POLICY "允许匿名删除" ON subsidiary_companies FOR DELETE TO anon USING (true);
```

字段说明（单位均为"万元"除特别说明外）：
| 字段 | 含义 |
|------|------|
| `company_name` | 公司名称 |
| `established_date` | 成立时间 |
| `registered_capital` | 注册资本（万元） |
| `paid_capital` | 实缴资本（万元） |
| `region` | 地址（市/区） |
| `social_insurance_count` | 社保人数（整数） |
| `long_term_invoice_quota` | 长期发票额度（万元） |
| `invoice_issued_6m` | 前6月已开发票量（万元）——**已弃用**：2026-12-01 起前端不显示不读写，DB 字段保留 |
| `invoice_used_6m` | 前6月使用发票量（万元）——**已弃用**（同上） |
| `real_address` | 是否实际地址（布尔，表格勾选列即时保存） |
| `invoice_info` | 开票信息 JSON 对象：`{name,tax_no,address,phone,bank,acct}`（弹窗录入，六键任一非空按钮高亮） |
| `bank_accounts` | 银行账户 JSON 数组：`[{name,bank,acct,net_quota,ebill}]`（弹窗多账户录入，net_quota=网银额度（万）字符串 ''=未填，ebill=电票系统开通（是/否）布尔；保存过滤 name/bank/acct/net_quota 全空行） |

部署记录：2026-12-01 用户已在 Supabase 后台执行加列 SQL（real_address/invoice_info/bank_accounts），加列前全表备份（17 行）`E:\AI\数据备份\subsidiary_companies备份_2026-12-01加列前.json`

## Supabase 建表参考（finance_costs）

```sql
CREATE TABLE finance_costs (
  id BIGSERIAL PRIMARY KEY,
  cost_type TEXT NOT NULL DEFAULT 'fixed',   -- fixed=公司固定成本 chain=链条费 reimburse=报销费 tax=税费 other=其他支出
  group_name TEXT NOT NULL DEFAULT '',       -- fixed:公司名称 chain:品种(化肥/橡胶…) reimburse/other:留空
  item_name TEXT NOT NULL DEFAULT '',        -- fixed:房租（含水电）/人力成本/代理记账费/税费/其他 chain:链条费/货转仓储费/城投公司利润留存 reimburse:业务招待费/差旅费/礼品… other:自填明细名
  period TEXT NOT NULL DEFAULT '',           -- 年'2025' / 季度'2026-Q1' / 月'2026-10'
  amount NUMERIC NOT NULL DEFAULT 0,         -- 单位：元
  remark TEXT DEFAULT '',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE finance_costs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "允许匿名读取" ON finance_costs FOR SELECT TO anon USING (true);
CREATE POLICY "允许匿名插入" ON finance_costs FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "允许匿名更新" ON finance_costs FOR UPDATE TO anon USING (true) WITH CHECK (true);
CREATE POLICY "允许匿名删除" ON finance_costs FOR DELETE TO anon USING (true);
```

单位与粒度约定：成本按**元**录入存储，财务看板汇总自动 ÷10000 转万元（2位小数）；收入侧 profit_detail 本身即万元。2026 年 10 月起按月录入（用户 2026-11-19 拍板），历史季度记录（2026-Q1/Q2/Q4）保留照常显示，编辑时只能改成年/月粒度。

## Supabase 建表参考（self_invoices）

```sql
CREATE TABLE self_invoices (
  id BIGSERIAL PRIMARY KEY,
  invoice_no TEXT NOT NULL DEFAULT '',   -- 数电发票号码
  seller TEXT NOT NULL DEFAULT '',       -- 销方名称
  buyer TEXT NOT NULL DEFAULT '',        -- 购买方名称
  period TEXT NOT NULL DEFAULT '',       -- 开票年月 'YYYY-MM'
  goods TEXT NOT NULL DEFAULT '',        -- 货物或应税劳务名称
  amount NUMERIC NOT NULL DEFAULT 0,     -- 价税合计（元）
  used BOOLEAN NOT NULL DEFAULT false,   -- 是否使用
  created_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE self_invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY "允许匿名读取" ON self_invoices FOR SELECT TO anon USING (true);
CREATE POLICY "允许匿名插入" ON self_invoices FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "允许匿名更新" ON self_invoices FOR UPDATE TO anon USING (true) WITH CHECK (true);
CREATE POLICY "允许匿名删除" ON self_invoices FOR DELETE TO anon USING (true);
```

发票模版：`财务看板资料\全量发票查询导出结果.xlsx`（首工作表、表头第 1 行、6 个标黄列）；解析按**表头文字**定位列（不依赖列序），扫描全部工作表找含"数电发票号码"表头者。
