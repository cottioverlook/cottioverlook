# Silva 的 GitHub 展示决策单

2027-01-01 · 待确认。合并、个人设置、部署各自独立，未选项保持原样。

## 1　三个展示仓库是否合并

候选均为 `refactor/portfolio`。三个合并基点都等于各自的 main，当前均可快进，无内容冲突。建议按下表顺序处理。

| 仓库 | main → 候选 | 领先 / 落后 | 建议 |
|---|---|---:|---|
| me1ody-ai-search | `cad1216b` → `ec25dc62` | 6 / 0 | 暂缓。已补异步依赖，候选头未查到 push 或 PR 运行。建议先批准仅开 PR 验证，CI 通过再合。 |
| JavaWeb-Travel-Project | `2b227770` → `0dd0dcb0` | 5 / 0 | 条件合并。涉及模拟支付和订单状态，先核对隔离库的取消、退票和重复操作记录。 |
| cottioverlook | `6c96db36` → `3fc53102` | 4 / 0 | 建议最后合并，让主页链接先有对应的项目说明。 |

执行时重新核对分支头。[旧执行单](merge-runbook.md)中两个项目的候选 SHA 已过期，不能直接照抄。文档分支不在合并范围内。

## 2　主页设置可分别选 A、B 或保持原样

**推荐 A**，用 AI 搜索展示检索和引用核对，再用旅行预订展示全栈开发。B 适合优先展示后端和业务流程。Topics 仅补缺项，保留其他标签与置顶。

| 项目 | A · AI 搜索优先 | B · 全栈优先 |
|---|---|---|
| Bio | I build AI search and full-stack apps. Exploring retrieval, citation quality and multimodal agents. | I build full-stack apps with Vue, Spring Boot and FastAPI, from travel booking to AI search. |
| 置顶 | me1ody-ai-search → JavaWeb-Travel-Project | JavaWeb-Travel-Project → me1ody-ai-search |
| 搜索 Topics | rag, ai-search, fastapi, vue, deepseek, information-retrieval | python, fastapi, vue, typescript, sqlite |
| 旅行 Topics | spring-boot, mybatis, mysql, vue3, booking-system | java, spring-boot, mybatis, mysql, vue3, order-management |

## 3　开封项目是否部署

**建议暂不部署。** 若要提供在线体验，先确认月预算上限、目标地区、谁负责备份恢复，再从 [托管选项](kaifeng-hosting-options.md) 中选单机 VPS 或 Render 付费服务加持久盘。选型不等于批准开通服务。

## 4　仍缺的三项证据

[45 项审计](portfolio-claims-audit.md)中 38 项属实、4 项历史错误已在候选分支修正、3 项仍无法验证。以下材料均可选择不补，保留未验证标记。

- **学习与探索**　可公开的课程作品，以及检索评测、多模态冲突处理、记忆撤回的带日期实验记录或提交。仅陈述兴趣无需证件。
- **AI Search 截图**　与原图对应的脱敏日志，包含时间、系统、浏览器版本、5173/8000 端口和 Demo/hash 配置。
- **JavaWeb 截图**　关联原四图的日志或录屏，包含时间、系统、浏览器版本、5174/8080 端口和独立演示库标识。隐去凭据和订单号。两仓重拍只能证明新环境。

**回复模板**　搜索〔仅开 PR / 合并 / 暂缓〕，旅行〔条件合并 / 合并 / 暂缓〕，主页〔最后合并 / 暂缓〕，Bio〔　〕，置顶〔　〕，搜索与旅行 Topics〔　/　〕，开封〔暂不部署 / 先选型〕，补证〔提供 / 保留未验证〕。

## 2027-01-01 · 远程复核记录

三仓 `refactor/portfolio` 与本页上表的 6 个 SHA 一致。GitHub Compare 的共同祖先均为各自 main，可快进，无内容冲突。以下为提交本记录前的快照。

| 仓库及分支 | main → 分支头 | 领先 / 落后 | README 静态核查 |
|---|---|---|---|
| cottioverlook · refactor/portfolio | 6c96db36 → 3fc53102 | 4 / 0 | 横幅、两个项目入口、六个 main 文件均可读。账号列表仅核对 URL。 |
| me1ody-ai-search · refactor/portfolio | cad1216b → ec25dc62 | 6 / 0 | 15/15，含流程图、Demo 截图和 Docker Compose 锚点 |
| JavaWeb-Travel-Project · refactor/portfolio | 2b227770 → 0dd0dcb0 | 5 / 0 | 14/14，含流程图、四张订单与房型截图、本地运行锚点 |
| cottioverlook · docs/portfolio-audit | 6c96db36 → 684b9c3e | 5 / 0 | 同样可快进，未合并。此记录另占一个文档提交。 |

39 处引用含重复项，38 处核对目标，1 处只核 URL。通过 GitHub 读取仓库首页文件、源码及目录内组件，对照标题、SVG 根元素和 PNG 签名。未做页面渲染或重新验证历史截图环境。本轮不重跑展示项目的测试、构建或 CI。三项未验证声明保持原判断。可快进仅说明当前 Git 历史关系，不代表批准合并。
