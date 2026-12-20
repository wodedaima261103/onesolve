# SEO 文章发布与收录 SOP（标准操作流程）

> 适用站点：OneSolve Studio 官网（GitHub Pages 静态站）
> 线上地址：https://wodedaima261103.github.io/onesolve/
> 最近更新：2026-12-14
> 本文件是**定稿流程**，供老板核对、供 AI 每次照做。过程脚本和原图放在 `_process/`，不进 git（版本管理）。

---

## 0. 给老板的极简版（您只需要做 3 件事）

1. **给选题**：告诉我想写哪个关键词/问题（例如“双周薪和半月薪区别”），或从 AI 给的候选里挑一个。
2. **拍板**：AI 写完、自查通过后，把文章链接或摘要给您过目，您说“可以发”再推送上线。
3. **看结果**：上线后 AI 负责提交 Google（谷歌）和 Bing（必应）收录；收录有延迟，不用每天催。

其余查资料、写代码、做封面、提交、推送、请求收录，全部由 AI 完成。

> 老板已在 2026-12-14 授权：站内 SEO（搜索引擎优化）、git 提交推送、GSC/Bing 收录提交等日常推广操作可主动执行，无需逐项请示。
> 但 **App 打包、构建、上传 App Store Connect（苹果开发者后台）、提审、删除文件** 仍必须等老板明确说“可以打包 / 可以发”。

---

## 1. 角色分工

| 环节 | 老板 | AI |
|---|---|---|
| 选题与关键词 | 拍板、给方向 | 给候选、查搜索意图、判断竞争度 |
| 事实与数字 | 重大口径确认 | 只采用官方来源，标注来源和更新日期 |
| 写正文、做封面、改代码 | 不参与 | 全部完成并本地自查 |
| 上线推送 | 说“可以发”后执行 | 提交、推送、线上验证 |
| 收录提交 | 可亲自查看 | GSC（谷歌搜索控制台）/ Bing（必应站长工具）操作并记录 |
| 对外发帖（Reddit/X） | 明确说“可以发”才发 | 养号期只准备草稿，不擅自公开带链接推广 |

---

## 2. 选题与关键词

1. 优先选**美国用户真实会搜、且和某款 App 强相关**的常青问题（evergreen topic，长期有搜索量的选题）。
2. 每篇只主攻一个主关键词，标题、H1（一级标题）、前 100 词、URL（网址）、FAQ（常见问题）自然覆盖相关词，不堆砌。
3. 选题必须能落到具体产品的真实功能上；**不能承诺产品没有的功能**（例如当前网页只有营销页、没有在线计算器，文章就不能写“在网页上直接算”）。
4. 选题候选要给老板结构化对比：关键词、搜索意图（信息/比较/计算）、对应 App、难度与风险，由老板定。

---

## 3. 事实核查红线（最高优先级）

1. 税务、社保、工资、税率、政策类数字，**只认官方来源**：
   - IRS（美国国税局）：https://www.irs.gov/ （如 Publication 15-T 预扣税表）
   - SSA（美国社保署）：https://www.ssa.gov/ （社保工资基数）
   - 各州税务局官网（州税、地方税）。
2. 二手博客、其他 AI 的回答只能当线索，不能当依据；引用时在文章末尾给官方链接和“核实日期”。
3. 数字必须能复算：示例工资、发薪次数、税额要在正文或表格里展示计算过程。
4. 不编造下载量、评分、用户数、收入、排名；没有核实就不写。
5. App Store（苹果应用商店）链接用真实 Apple ID；未上架产品只能用邮件通知按钮（mailto），不得写成“已上架”。
6. 每篇税务/财务文章必须有免责声明：仅供信息参考，不构成税务/财务建议，具体以官方和专业人士为准。
7. 政策数字有年度时效（如社保基数每年更新），在 `交接.md` 待办里登记“下次更新时间”。

---

## 4. 制作一篇文章（AI 执行）

### 4.1 目录与命名

- 文章目录：`blog/<英文小写连字符 slug>/index.html`
  - 例：`blog/biweekly-vs-semimonthly-pay/index.html`
- 封面：`assets/blog/<同一个 slug>.webp`
- 原始大图归档：`_process/assets-source/blog/<slug>-source`（不提交 git）

### 4.2 封面规格

- 尺寸 **1200×630**（OG 分享图标准比例 1.91:1），格式 **WebP**，控制在约 50KB 内。
- 风格沿用全站：品牌青 `#00A898`、深青 `#006B5A`、近黑 `#333333`、白底；极简、无水印、无 AI 标记。
- 生成后用 Python/Pillow 居中裁剪缩放并导出 WebP；脚本放 `_process/make_cover_<slug>.py`。

### 4.3 HTML 必备结构（复制最近一篇文章改，不要从零写）

参考模板：`blog/biweekly-vs-semimonthly-pay/index.html`

`<head>` 内必须有：

- `<html lang="en">`、`<meta charset>`、viewport（移动端适配）
- `<title>`：主关键词 + 品牌，建议 50–60 字符
- `<meta name="description">`：建议 140–160 字符，含主关键词和点击理由
- `<link rel="canonical">`：自指完整网址（避免重复内容）
- `theme-color`、Open Graph（社交分享）`og:title/description/url/image/type`、Twitter Card
- favicon、apple-touch-icon、manifest、`assets/site.css`

正文必须有：

- 唯一 H1；H2/H3 层级清晰，不跳级
- 示例数字、表格或计算块、必要的提示框（callout）
- FAQ（常见问题）区块，问题用问句、答案简洁
- 内链：至少链到 1 篇相关文章 + 对应产品页；产品页再反向链回本文
- 结尾 CTA（行动号召）：真实 App Store 链接（US Paycheck 的 Apple ID 为 `6820450654`）
- 官方来源链接 + 核实日期 + 免责声明

### 4.4 结构化数据 JSON-LD（三块，放在页面里）

1. `Article`（文章：标题、摘要、封面、发布/修改日期、作者 Organization）
2. `FAQPage`（常见问题，问题与答案要和正文一致）
3. `BreadcrumbList`（面包屑：Home / Blog / 当前文章）

JSON-LD 必须是合法 JSON，且 FAQ 内容与页面可见文字一致（Google 会比对，不一致可能被判违规）。

---

## 5. 同步更新清单（漏一项都算没做完）

每发一篇文章，以下文件都要改：

1. **`blog/index.html`（博客列表页）**
   - 置顶新卡片：封面、标题、摘要、日期、链接；
   - 更新该页 `description` 和 OG 图。
2. **`sitemap.xml`（网站地图）**
   - 新增一条 `<url>`，`<lastmod>` 用发布日期；
   - 同时把 `blog/` 列表页的 `lastmod` 更新为同一天；
   - 确认 `<loc>` 与实际路径完全一致。
3. **`llms.txt`（给大模型读的站点摘要）**
   - 在 `## Blog` 段加一行：标题 + 链接 + 一句话摘要。
4. **`交接.md`（项目交接记录）**
   - “修改日志”加一行：日期、改动点、提交 hash；
   - 提交后把真实 hash 回填，再补一次提交；
   - 有待办（如年度数字更新、Bing 提交）写进“待办”。
5. 若文章改动了某个产品页（如新增内链、更新文案），同步更新该产品页在 `sitemap.xml` 的 `lastmod`。

> 根目录只放定稿；临时脚本、原图、校验产物一律放 `_process/`，不要放进项目根。

---

## 6. 本地校验（提交前必须全过）

可复制 `_process/validate_blog_biweekly.py` 改成当前文章的校验脚本，至少检查：

1. 三个 JSON-LD 块都能被 `json.loads` 解析，且 `@type` 正确；
2. 页面里所有相对链接、图片、CSS/JS 文件在本地真实存在；
3. `sitemap.xml` 是合法 XML，URL 数量与文件一致，`lastmod` 日期合法；
4. 文章关键数字（工资、税率、基数、日期）与官方来源一致；
5. 没有误加 `noindex`（禁止收录标签）或 `nofollow`（禁止跟踪链接），除非是有意为之；
6. canonical、og:url、sitemap 里的域名统一为 `https://wodedaima261103.github.io/onesolve/`。

校验不通过不提交。

---

## 7. 提交与推送（PowerShell 7，Windows）

仓库根目录：`H:\极简工具矩阵`
远程：`https://github.com/wodedaima261103/onesolve.git`
本机代理：`http://127.0.0.1:7890`（直连会 Connection reset）

```powershell
# 1) 先看状态，确认只暂存本次目标文件（根目录有大量未跟踪 png，禁止 git add .）
git -C "H:\极简工具矩阵" status --short

# 2) 只 add 本次明确改动的文件，例如：
git -C "H:\极简工具矩阵" add `
  "blog/<slug>/index.html" `
  "assets/blog/<slug>.webp" `
  "blog/index.html" `
  "sitemap.xml" `
  "llms.txt" `
  "交接.md"

# 3) 提交（中文提交信息）
git -C "H:\极简工具矩阵" commit -m "Add <slug> SEO guide; update blog index, sitemap, llms.txt"

# 4) 走代理推送
git -C "H:\极简工具矩阵" -c http.proxy=http://127.0.0.1:7890 push origin main
```

提交后把 hash 回填到 `交接.md`，再提交一次（如 `docs: record publish commit hash`）并推送。

---

## 8. 线上验证

GitHub Pages 部署通常有 1–3 分钟延迟。推送后用浏览器或命令轮询，直到全部返回 200：

- 文章页：`https://wodedaima261103.github.io/onesolve/blog/<slug>/`
- 封面图、博客列表页、`sitemap.xml`
- 核对线上 `<title>`、canonical、JSON-LD 已更新。

PowerShell 示例：

```powershell
(Invoke-WebRequest -Uri "https://wodedaima261103.github.io/onesolve/blog/<slug>/" -UseBasicParsing).StatusCode
```

---

## 9. 提交搜索引擎收录

### 9.1 Google Search Console（GSC，谷歌搜索控制台）

资源（网址前缀）：`https://wodedaima261103.github.io/onesolve/`

对**每篇新文章、博客列表页、改动较大的产品页、首页**执行：

1. 打开 GSC，顶部搜索框粘贴完整 URL，回车；
2. 等待“网址检查”完成（约 10–20 秒）；
3. 点击“请求编入索引”（已收录时按钮显示“再次提交请求”）；
4. 出现“已请求编入索引”即完成，关闭弹窗。

提交 sitemap（网站地图）：

1. 左侧“站点地图”；
2. 输入 `sitemap.xml`，点“提交”；
3. 提示“已成功提交站点地图”即可。旧的“无法抓取”记录多为首次提交撞上部署窗口的历史状态，**不必删除**。

注意：

- “请求编入索引”只是加速抓取，**不保证当天收录**；新站通常数天到数周。
- GSC 每日请求有配额（Google 未公开精确数字，经验约每天 10 次上下）。优先给首页、新文章、改动大的页面；其余 URL 由 sitemap 自动发现，不必逐条点。
- “已编入索引”只代表进入 Google 数据库，**不等于有排名或流量**；排名靠内容质量、外链和长期运营。
- 通用搜索里 `site:` 查不到，不能作为“未收录”的权威结论；权威状态只看 GSC。

### 9.2 Bing 收录：IndexNow 自动推送（首选）+ 后台手动提交（备选）

Bing 后台地址：https://www.bing.com/webmasters

- sitemap 已于 2026-12-09 提交并显示 Success。
- 2026-12-14 起启用 **IndexNow（微软等支持的即时推送协议）**：新文章发布后用脚本把 URL 直接 POST（提交）给 Bing，不依赖 Bing 网页后台。当天后台在代理下持续白屏、手动提交结果无法确认，故改用此通道。
- 密钥文件：仓库根目录 `8969ae7568854a56ba41b30110eccea8.txt`（内容为 32 位 key），**禁止删除或改名**；本地备份在 `_process/indexnow_key.txt`。
- 端点：`https://api.indexnow.org/indexnow`（备用 `https://www.bing.com/indexnow`）。成功返回 `202 Accepted`（已接收、等待异步抓取），**202 不等于已收录**；`403` 多为 key 文件未上线或不可访问，`422` 为 URL 与 host 不符，`429` 为触发配额。
- 每次可提交 sitemap 全部 URL（单次最多 10000 条）；新文章发布后重跑即可。重复提交同一 URL 无惩罚，但也不会改变抓取优先级。
- 可复用 PowerShell（经代理，自动读取 sitemap 与 key）：

```powershell
$proxy='http://127.0.0.1:7890'; $root='H:\极简工具矩阵'
$key=(Get-Content "$root\_process\indexnow_key.txt" -Raw).Trim()
$base='https://wodedaima261103.github.io/onesolve'
$urls=@(([xml](Get-Content "$root\sitemap.xml" -Raw)).urlset.url.loc)
$body=[ordered]@{ host='wodedaima261103.github.io'; key=$key; keyLocation="$base/$key.txt"; urlList=$urls } | ConvertTo-Json -Depth 5
Invoke-WebRequest 'https://api.indexnow.org/indexnow' -Method Post -ContentType 'application/json; charset=utf-8' -Body $body -Proxy $proxy -UseBasicParsing
```

- 后台手动方式（备选）：左侧“URL Submission / 提交网址”→ 粘贴 URL → 提交。若页面白屏或控件不渲染，不要反复点击，改用上面的 IndexNow。
- 必应收录通常比 Google 快，但同样不保证即时。

### 9.3 收录异常的判断

- sitemap 持续多日“无法抓取”：先确认线上 `sitemap.xml` 返回 200、`robots.txt` 允许抓取，再看是否部署窗口或 GSC 资源选错。
- 文章长期“未编入索引”（如超过 2–3 周）：排查是否误加 noindex、是否被 robots 屏蔽、是否与已有页面高度重复、是否缺少外链。
- 出现“已抓取 - 尚未编入索引”：通常是内容质量/重复度/新站信任度问题，靠持续更新和外链改善，不要反复点请求。

---

## 10. 发布后的观察节奏

- **发布当天**：完成 GSC 请求编入索引 + IndexNow 推送（见 9.2），记录到交接文档。
- **第 3–7 天**：在 GSC“网页索引编制”报告看是否已收录、有无抓取错误。
- **第 2–4 周**：看 GSC 效果报告里的展示量、点击量、平均排名；展示量上升说明标题/摘要开始被展示，点击低再优化 title 和 description。
- **每月**：检查一次文章中的官方数字是否过期（尤其社保基数、税率、年度政策）。
- 不因为短期没流量就频繁改标题、删文章；Google 对频繁改动会重新评估。

---

## 11. 红线与禁止事项

1. **禁止删除或改名** `googledf6b406b84db6ce8.html`（GSC 验证文件）、`BingSiteAuth.xml`（必应验证文件）和 `8969ae7568854a56ba41b30110eccea8.txt`（IndexNow 密钥文件），否则站长平台所有权或即时推送验证失效。
2. **禁止 `git add .` / `git add -A`**：根目录有大量无关未跟踪图片，只 add 本次明确文件。
3. 打包、构建、上传 App Store Connect、提审、发布、删除/覆盖文件，必须等老板明确说“可以打包 / 可以发”；本 SOP 中的文档提交、git 推送、GSC/Bing 收录提交属于已授权的日常推广操作。
4. Reddit、X（原 Twitter）等公开社媒的发帖、评论、私信，必须老板明确授权后才执行；新号养号期（注册时间短、Karma 低）不发带链接推广，避免被自动审核删帖或封号。
5. 全站 `canonical`、`og:url`、`sitemap.xml`、`robots.txt` 中的域名统一；若将来换域名，这四处必须同步修改，并在 GSC 做地址变更。
6. 项目根只放定稿；草稿、原图、临时脚本、校验材料放 `_process/`；失效文件移动到归档目录，不直接删除。
7. 文档和回复中，英文术语后紧跟中文释义（例：sitemap（网站地图））。
8. 客观记录，不夸大收录和流量效果；有风险直接说明。

---

## 12. 附录：关键信息（2026-12-14）

### 12.1 地址与账号

- 官网：https://wodedaima261103.github.io/onesolve/
- GSC 资源：`https://wodedaima261103.github.io/onesolve/`
- Bing Webmaster Tools：https://www.bing.com/webmasters
- 仓库：`https://github.com/wodedaima261103/onesolve.git`
- 推送代理：`http://127.0.0.1:7890`
- 联系邮箱：onesolve@foxmail.com

### 12.2 已发布文章

| 文章 | URL | 发布 | GSC | Bing |
|---|---|---|---|---|
| Gross Pay vs. Net Pay | `/blog/gross-pay-vs-net-pay/` | 2026-12-10 | 2026-12-14 已请求（当时显示未编入） | 2026-12-14 IndexNow 已推送（202） |
| Biweekly vs. Semimonthly Pay | `/blog/biweekly-vs-semimonthly-pay/` | 2026-12-14 | 2026-12-14 已请求（显示已编入） | 2026-12-14 IndexNow 已推送（202） |
| Why a Missed Day Shouldn't Break Your Habit Streak | `/blog/adhd-habit-tracker-missed-day/` | 2026-12-14 | 2026-12-14 已请求 | 2026-12-14 IndexNow 已推送（202） |
| How to Start a Habit With Just 1–2 Small Steps | `/blog/start-habit-with-small-steps/` | 2026-12-14 | 2026-12-15 晚已请求（弹窗“已请求编入索引”，加入优先抓取队列） | 2026-12-15 IndexNow 全量 22 条返回 200 |
| Rest Days Are Not Failure: Building a Flexible Routine | `/blog/rest-days-not-failure/` | 2026-12-15 | 2026-12-15 晚已请求（检查时显示“尚未收录”，请求后弹窗“已请求编入索引”） | 2026-12-15 IndexNow 全量 22 条返回 200 |
| The Ivy Lee Method: Why Six Tasks a Day Beat a Long To-Do List（RockSort 首推首篇） | `/blog/ivy-lee-method/` | 2026-12-15 | 2026-12-20 已请求（检查显示“尚未收录”，弹窗“已请求编入索引”，加入优先抓取队列） | 2026-12-15 IndexNow 全量 23 条返回 200；2026-12-20 全量 30 条返回 200 |
| The Eisenhower Matrix Meets the Ivy Lee Method: A Year–Month–Day Plan（RockSort 第二篇，含两方法结合卖点） | `/blog/eisenhower-matrix/` | 2026-12-16 | 2026-12-20 已请求（检查显示“尚未收录”，弹窗“已请求编入索引”，加入优先抓取队列） | 2026-12-15 晚 IndexNow 全量 24 条返回 200；2026-12-20 全量 30 条返回 200 |
| Do the Hardest Task First: What the Frog and the Big Rocks Really Mean（RockSort 第三篇） | `/blog/hardest-task-first/` | 2026-12-16 | 待补（与 R1/R2 同批，配额重置后请求） | 2026-12-16 IndexNow 全量 25 条返回 200 |
| How to Plan Tomorrow's Six Tasks Tonight（RockSort 第六篇，明日计划） | `/blog/plan-tomorrow-tonight/` | 2026-12-18 | 2026-12-18 已请求（加入优先抓取队列） | 2026-12-18 IndexNow 全量 29 条返回 200 |
| Is RockSort a Habit Tracker? Here's What It Actually Does（RockSort 第十四篇，清单≠习惯追踪器） | `/blog/rocksort-vs-habit-tracker/` | 2026-12-18 | 2026-12-18 已请求（加入优先抓取队列） | 2026-12-18 IndexNow 全量 29 条返回 200 |
| How Much Tax Is Taken Out of a Paycheck?（US Paycheck U3 第三篇，含 FICA 7.65%、2026/2027 社保基数、W-4 预扣与 6 万美元实例） | `/blog/how-much-tax-taken-out/` | 2026-12-20 | 2026-12-20 已请求（检查显示“尚未收录”，实测后弹窗“已请求编入索引”，加入优先抓取队列） | 2026-12-20 IndexNow 全量 31 条返回 200 |

### 12.3 产品页与 App Store ID

- US Paycheck（薪资税计算）：Apple ID `6820450654`，bundle `com.uspaycheck.app`，Pro 一次性 $3.99；网页只有营销页，**无在线计算器**。
- Seeora（习惯打卡）：Apple ID `6816858218`，bundle `com.seeora.app`。
- RockSort：Apple ID `6813386783`，bundle `com.rocksort.app`，2026-12-15 过审；官网已接通用商店链接 `https://apps.apple.com/app/id6813386783`。2026-12-16 经代理多区查询：美/港/台/日/英/加/澳/新已上架（美区 release 2026-12-14，下载免费），中国区未上架；真机购买链路待验。价格（月 $3.99／年 $29.99／终身 $69.99）以 ASC 为准；老板口头称“首周免费”，但月/年两商品 introductory offer 与 RevenueCat 同步未逐商品核实，核实前不写固定试用。
- Jotlet / Echora：仍在审，页面用 mailto 通知按钮，不得宣称已上架。

### 12.4 已知待办

1. **2027 年 1 月**：更新 gross-pay 文章的社保工资基数为 **$192,300**（SSA 已于 2026-10 公布；2026 年为 $184,500），改完重新提交 GSC/Bing。
2. Bing：2026-12-14 推送 20 条（202 Accepted）；2026-12-15 S2/S3 上线后重推 sitemap 全部 22 个 URL，`api.indexnow.org` 与 `www.bing.com/indexnow` 均返回 200（已接收，不等于收录）。后续在 Bing 后台“URL 检查 / 网站地图”确认抓取与收录状态即可，无需重复手动提交。
3. Seeora 推广：单独制定选题与落地页优化（见推广计划）。
4. 若将来购买独立域名：负责 301 重定向、GSC 地址变更、canonical/og/sitemap/robots 全局替换；域名所有权必须在老板本人账号并开启自动续费。
5. **GSC 手动请求配额（2026-12-15 晚）**：当日已成功请求 S2、S3、`/rocksort/`（均弹“已请求编入索引”）；随后请求 `/blog/` 时 GSC 提示“抱歉，我们无法处理这项请求，因为您今天已经超出了每日配额。请明天再尝试提交此网址”。故 `/blog/`、`/seeora/` 顺延至 2026-12-16 配额重置后优先补；sitemap 已含全部 URL、IndexNow 已全量推送，Bing 侧不受影响。注意 GSC 配额为账号/资源级，新站每日可请求次数可能更少，次日先补这两个，再按改动幅度决定其他页面。
6. **2026-12-16 GSC 待补清单（上午尝试后更新）**：昨日配额今日已重置（未再出现“超出每日配额”），但①`/blog/`、②`/seeora/` 网址检查均显示“网页已编入索引”，点击“请求编入索引”后均弹 **“提交您的索引编制请求时出现了问题。请稍后重试。”**（GSC 提交接口临时错误，非配额、非登录；是否实际进入优先队列无法确认，未重复点击）。③R1 `/blog/ivy-lee-method/`、④R2 `/blog/eisenhower-matrix/` 本次尚未尝试。待 GSC 提交接口恢复后按 ①→②→③→④ 顺序补；若仍报同样错误则顺延并记录，不反复重试。sitemap 24 条与 IndexNow（R1/R2 发布时均 200）已覆盖，Bing 侧与 Google 自动发现不受影响。
7. **产品事实口径（2026-12-16 修正）**：RockSort 的 Pro（付费版）权益以 `H:\rocksort\src\lib\i18n.ts` 的 `payBenefit*` 为准，现为**晚间复盘（Evening review）、明日计划（Plan tomorrow）、月度六件（Monthly 6）、年度六件（Yearly 6）、数据备份/导出/导入**；**分享成果自 2026-10-31 起为免费功能**，不得列为付费权益。全站与推广文档中旧的「weekly review and sharing（周复盘与分享）」表述已全部纠正；**今后写文一律不得出现“周复盘”**。
6. **2026-12-16 GSC 待补清单（按优先级）**：①`/blog/`（列表页，已两次顺延）；②`/blog/ivy-lee-method/`（R1 新发，首推产品首篇）；③`/seeora/`（已顺延一次）。若配额不足，先做 ①②，`/seeora/` 顺延；R2 发布后同理只请求新文章 + 列表页。
8. **2026-12-20 GSC 补请求结果**：R1 `/blog/ivy-lee-method/`、R2 `/blog/eisenhower-matrix/` 检查均显示“尚未收录”，点“请求编入索引”后均弹“已请求编入索引”，加入优先抓取队列；本次未触配额、无接口临时错误，表格已回填。①`/blog/`、③`/seeora/` 仍维持 2026-12-16 接口临时错误记录（是否实际入队未确认），后续在 GSC“网页索引编制”报告复查即可，不反复点击。
9. **2026-12-20 GSC 报告现状（数据日期 2026/12/14）**：资源概览显示“11 个网页已编入索引 / 1 个网页未编入索引”，`/blog/` 与 `/seeora/` 已不在“未收录”之列，可反证 12-16 的接口报错请求实际已生效。GSC 报表有 6 天延迟，12-15 之后的 3 篇新文章（plan-tomorrow-tonight、rocksort-vs-habit-tracker、how-much-tax-taken-out）尚未体现在该数字里，属正常现象。**操作提示**：GSC 网址检查页不能用 `inspect?...&id=<URL>` 拼 URL 打开（404），必须走“网址检查”搜索框；该搜索框 `set_value` 会被 React（前端框架）清空，须先 click 聚焦再 `typeText`；“请求编入索引”会先跑 1–2 分钟实测，期间不重复点击。
