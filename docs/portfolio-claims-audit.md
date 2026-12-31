# 展示仓库 README 审计 · 2026-12-31

本次复核共 45 项，属实 38 项、历史需修正 4 项、无法验证 3 项。初审为 35／3／7。首轮复核后为 37／4／4。本轮再核四项，匿名可见范围已证实，另三项仍缺证据。表中「需修正」按旧版宣称累计，四项均已在候选分支修正文案，未合入 main。

每行按一项可独立判断的宣称计数。属实表示所列代码、文件或画面支持该范围，无法验证不等于错误。本轮只读查看公开仓库页和远程文件，未重跑应用、模型、测试或 Actions。三份 README 均没有宣称自动化测试通过数。链接按 Markdown 与 HTML 引用计，含重复项，不含代码块和本地服务示例。共 39 处，其中 5 张 PNG 已逐张解码，3 张 SVG 只查文件结构。匿名访问仅验证下列仓库列表，不保证站外页面或未来可用性。

## [cottioverlook · 3fc53102](https://github.com/cottioverlook/cottioverlook/tree/3fc5310283a609b2cda14b807242b658d145bc0f/README.md)

属实 9 项，需修正 0 项，无法验证 1 项。主页项目链接实际指向各仓 main。

| 宣称 | 证据与边界 | 结论 |
|---|---|---|
| AI 搜索和全栈应用是代表作 | 下列两仓的 FastAPI、Vue 和 Java 订单链路均有实现 | 属实 |
| RAG 示例分阶段显示来源、回答与引用审计 | 搜索仓 services/synthesis.py 的 stage、sources、token 事件与 demo-rag.png | 属实 |
| 点击 [1] 可对照原文 | StreamingAnswer.vue 从 sources 取 URL 生成链接；编号有效不代表语义正确 | 属实 |
| 酒店未付取消、付款后退款 | 旅行仓 OrderServiceV1.cancelOrder 与 UserCenter.vue 的状态映射，见 cancelled.png、refund.png | 属实 |
| 搜索技术组 Python、FastAPI、SQLite、RAG | backend/pyproject.toml、app/config.py、services/synthesis.py | 属实 |
| 旅行技术组 Java、Spring Boot、MyBatis、MySQL | ctrip_backend_0.1/pom.xml、application.properties | 属实 |
| Vue 3、TypeScript、JavaScript | 两仓前端 package.json、frontend/src/App.vue、ctrip-clone/src/api/order.js | 属实 |
| 横幅、两个项目及六个源码或评测入口 | assets/banner.svg 有完整 SVG 根节点；两仓可读，六条 blob/main 路径按实际 main 逐一读取成功 | 属实 |
| 公开仓库页对匿名访客可见范围 | 未登录访问[仓库列表](https://github.com/cottioverlook?tab=repositories)，页面显示 Sign in、Sign up 和 Repositories 3。me1ody-ai-search、cottioverlook、JavaWeb-Travel-Project 均标为 Public，与三仓元数据相符。 | 属实 |
| 个人学习经历及三项探索的进度 | 3fc53102 的 README 是自述。搜索仓 reranker.py 和 docs/evaluation_report.md 支持检索评测实践，未证明个人学籍及全部探索进度。 | 无法验证 |

## [me1ody-ai-search · 0302a166](https://github.com/cottioverlook/me1ody-ai-search/tree/0302a166fca4d1aed9ebd925071d24a7190c1f71/README.md)

属实 14 项，需修正 2 项，无法验证 1 项。后端模块简称相对 [backend/app](https://github.com/cottioverlook/me1ody-ai-search/tree/0302a166fca4d1aed9ebd925071d24a7190c1f71/backend/app)，前端组件在 frontend/src/components。

| 宣称 | 证据与边界 | 结论 |
|---|---|---|
| FastAPI、Vue、SQLite、Python 3.11+ | backend/pyproject.toml、app/main.py、app/config.py、frontend/package.json | 属实 |
| 在线检索和生成需 Tavily、DeepSeek | routers/search.py 非 Demo 分支检查两项配置；未调用在线服务 | 属实 |
| Demo 预置来源和回答，不走两项付费 API | services/demo.py 的 pick_demo_sources 和 DemoDeepseekService，routers/search.py 按模式选实现 | 属实 |
| 清洗、去跟踪参数、域名限流 | services/source_processing.py 的 utm_ 规则及 DOMAIN_LIMIT=2，限制的是结果条数 | 属实 |
| 向量检索与可选重排 | services/vector_store.py、reranker.py、routers/search.py；加载失败可跳过精排，阶段标签不保证模型已执行 | 属实 |
| 流式事件、编号跳转、追问及保存 | services/synthesis.py、StreamingAnswer.vue、save_turn；核对语义仍需读原文 | 属实 |
| 没有可靠来源提前返回 | synthesis.py 发提示、保存、发 done 后返回，与 Mermaid 分支相符 | 属实 |
| 五组固定样例 | backend/evals/demo_cases.json 与 sample_predictions.json 各 5 项，docs/evaluation_report.md 定义指标；不是五项单测或线上准确率 | 属实 |
| 历史只向持有签名 Cookie 的浏览器开放 | utils/user_context.py 和 routers/history.py 限制私有列表及详情，但 GET /api/share/{share_id} 按分享 ID 读取，不校验原浏览器 | 需修正 |
| 本地端口及健康、就绪接口 | README 指定 5173、8000；frontend/vite.config.ts 代理，routers/search.py 注册 /api/health，main.py 注册 /api/ready | 属实 |
| Compose 的 8080、8000、双卷和 hash 默认值 | compose.yaml、backend/Dockerfile、requirements.docker.txt；本地 embeddings.py 默认 sentence_transformers，Demo 强制 hash | 属实 |
| 验收入口及评测材料 | pyproject.toml 的 dev 依赖、backend/scripts/evaluate_demo.py、前端 build 脚本；README 没有宣称通过数 | 属实 |
| Render Blueprint 与 Docker 7860 入口 | render.yaml 的 docker/static 两服务、根 Dockerfile 暴露 7860；两个部署说明及 interview_guide.md 可读 | 属实 |
| 无银行卡即可上线 | 个人新建 Docker Space 需 PRO，个人 PRO 需信用卡。免 CPU 小时费不能推出免绑卡。见下方官方依据与修订记录。 | 需修正 |
| 截图展示 RAG 问题、两条来源、编号和审计 | 解码 docs/screenshots/demo-rag.png，画面有 Demo 标记、[1]、[2] 和引用通过；耗时不能外推 | 属实 |
| 截图的日期、Windows、Chromium 156、端口与运行参数 | 0302a166 的 demo-rag.png 与本地 rag.png 相同。verify.py、ai2.log、frontend2.log 支持 Demo/hash 与 8000/5173，未记录该次浏览器进程的版本。 | 无法验证 |
| README 的文件、锚点和跨仓入口 | 15 处引用含重复源码链接；文件可取，flow.svg 结构完整，#docker-compose 对应标题，旅行仓可读 | 属实 |

## [JavaWeb-Travel-Project · def491db](https://github.com/cottioverlook/JavaWeb-Travel-Project/tree/def491db31eb5f37c37788c70b6419802f2e895f/README.md)

属实 15 项，需修正 2 项，无法验证 1 项。前端路径相对 ctrip-clone，后端类见 [Java 包](https://github.com/cottioverlook/JavaWeb-Travel-Project/tree/def491db31eb5f37c37788c70b6419802f2e895f/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/)。

| 宣称 | 证据与边界 | 结论 |
|---|---|---|
| Vue 3、Spring Boot、MyBatis、MySQL、Java 8 编译目标 | ctrip-clone/package.json、后端 pom.xml 与 application.properties | 属实 |
| 酒店、机票、火车票、景点和用户中心入口 | src/router/index.js 的四类 List 路由、UserCenter.vue、tests/tickets.cjs；不代表实时库存 | 属实 |
| 请求绑定当前账号并写入订单 | src/api/order.js、OrderController 从请求取 userId、OrderServiceV1 调用 OrderMapper.createOrder | 属实 |
| 仅字段缺省时生成 UUID 并设 Pending | OrderServiceV1.createOrder 无条件 setId 和 setStatus，然后插入 | 需修正 |
| 订单查询、付款、取消和重复取消拒绝 | OrderController 的 GET /api/orders/{id}、POST pay 和 cancel，OrderServiceV1 按用户、原状态处理 | 属实 |
| 待付取消为 Cancelled、已付取消为 Refunded | cancelOrder、UserCenter.vue 与状态图一致；Paid 对应已完成 | 属实 |
| 本地模拟付款，无真实资金结算 | Pay.vue 默认 wechat 走 payOrder；支付宝另走 /alipay/pay，AlipayController 受开关控制 | 属实 |
| 初始化、种子和模拟开关 | DatabaseInitializer、application.properties 的 SEED_DEMO_DATA、MOCK_PAYMENT_ENABLED，需独立空库 | 属实 |
| 前端 Node.js 20.19+ | package-lock.json 的 Vite engines 为 ^20.19.0 或 >=22.12.0，宽泛表述包括不支持的版本 | 需修正 |
| Vite 代理及验证命令 | vite.config.js 代理 /api 和 /alipay 到 8080；mvnw.cmd、TicketPaymentTests.java、前端 build 脚本存在，未写测试通过数 | 属实 |
| 凭据配置与资料更新范围 | application.properties 支持 DB_URL、DB_USERNAME、DB_PASSWORD、JWT_SECRET；UserController 只从资料请求取 name 和 avatarUrl，使用环境变量是运维要求 | 属实 |
| 全站没有公开忘记密码接口 | 限定本仓 Spring MVC 后端。0dd0dcb0 的 11 个控制器均无公开找回映射，WebConfig 的公开认证路径仅注册和登录，AuthController 修改密码需旧密码，LoginInterceptor 拒绝缺失令牌。 | 属实 |
| 旧 SHA-512 登录成功后迁移 BCrypt | utils/PasswordUtils.java 与 service/AuthServiceV1.java 的 matches、needsRehash 和密码更新路径 | 属实 |
| 四种房型及豪华套房取消截图 | 逐图解码 selection.png 和 cancelled.png，可见四行预订按钮、豪华套房已取消 | 属实 |
| 标准间已完成、申请退款及已退款截图 | paid.png 与 refund.png 的房型、金额及状态与图注相符，订单编号区域已遮挡 | 属实 |
| 两图属于同一订单，刷新后状态保持 | c41f4e08 的 paid.png、refund.png 与本地同名图一致。verified.log 的支付、取消、前后两次卡片编号相同。取消后订单列表重取两次，末次仍为已退款。刷新指重新读取订单，不推断具体按键。 | 属实 |
| 截图时间、操作系统、浏览器版本、数据库和端口 | c41f4e08 四图匹配 12 月 28 日原件，verify.py、boot2.log、ctrip-clone2.log 支持本地 MySQL 与 8080/5174。未能把浏览器版本绑定到截图进程。 | 无法验证 |
| README 文件、目录、锚点和关联项目 | 14 处引用；源码文件、截图与 flow.svg 可取，views/ 有对应组件，#本地运行 对应标题，搜索仓可读 | 属实 |

## 修订清单

勾选项仅表示已修正 refactor/portfolio 文案，未合并到 main。

- [x] 搜索项目已明确分享链接访问不要求原会话 Cookie。 [c4c86a76](https://github.com/cottioverlook/me1ody-ai-search/commit/c4c86a7616283d0417a89d049d5eb52493bce8cc)
- [x] [55dc433a](https://github.com/cottioverlook/me1ody-ai-search/commit/55dc433a40eb5291ac998207b8c13993ae38a447) 修正 README 与 docs/free_deployment_no_card.md 的个人账号免卡表述。依据 [Spaces 创建条件](https://huggingface.co/docs/hub/spaces-overview) 和 [个人 PRO 计费](https://huggingface.co/docs/hub/billing)。
- [x] 旅行项目已明确创建订单时服务端统一生成 UUID 并设为 Pending。 [0dd0dcb0](https://github.com/cottioverlook/JavaWeb-Travel-Project/commit/0dd0dcb0fd957178f47fb4dc95026630345242f2)
- [x] 旅行项目前端已按 Vite 锁文件限定 Node.js 版本。 [0dd0dcb0](https://github.com/cottioverlook/JavaWeb-Travel-Project/commit/0dd0dcb0fd957178f47fb4dc95026630345242f2)
- [ ] 保留历史截图，未来如需补证浏览器版本，采集与截图同一次执行的版本记录。

## 前次复核依据与范围

- 截图校验使用本地 verify1228 留存文件的 Git blob ID 与远程文件对照。搜索 demo-rag 为 dd2974a9，旅行 selection、cancelled、paid、refund 分别为 1c85cc12、90c95282、61719531、308cdc43。两仓 docs/pre-merge-checklist.md 提供历史说明。机器安装的浏览器版本不能单独证明截图时的版本。仅本地核对日志，不上传订单标识、凭据或原始日志。
- 旅行仓在 main 2b227770 检索控制器及密码重置相关标识，再核对分支差异和候选代码。检查 controller 下 Auth、User、Order、Alipay、AlipayNotify、Attraction、Flight、Hotel、Location、Review、Train 各控制器及拦截配置。结论限所审版本的应用路由，不覆盖站外服务。
- 按提交查 push 与 pull_request，未见两个截图提交及复核前候选头的相关运行。搜索 main cad1216b 的 [CI #28](https://github.com/cottioverlook/me1ody-ai-search/actions/runs/52123392158) 后端失败，旅行 main 2b227770 的 [CI #30](https://github.com/cottioverlook/JavaWeb-Travel-Project/actions/runs/52123397095) 成功。两次均没有截图采集步骤，不能替代历史环境记录。

## 四项公开证据复查 · 2026-12-31

以下为原表四行的补充依据，不重复计数。未引用新的非公开材料。

1. **匿名可见范围已证实。** 从主页候选版本 `3fc53102` 的 README 取得目标地址，在未登录页面核对列表，结果见上表。只证明本次访问时的三个公开条目，不表示候选 README 已发布。无需补证。
2. **个人学习与三项探索仍无法完整验证。** 主页以自述和问题表达兴趣，并未宣称完成实验。[重排实现](https://github.com/cottioverlook/me1ody-ai-search/blob/ec25dc625f73e62da446b6d49d1dc66db9ae535e/backend/app/services/reranker.py)与[五类离线评测](https://github.com/cottioverlook/me1ody-ai-search/blob/ec25dc625f73e62da446b6d49d1dc66db9ae535e/docs/evaluation_report.md)支持检索实践，不能独立证明个人学习经历、多模态冲突处理及记忆撤回进度。若希望将进度作为事实展示，请 Silva 提供可公开的课程作品链接、带日期的实验记录或对应提交。仅保留兴趣描述无需提交个人证件。
3. **AI Search 截图环境仍无法验证。** [0302a166](https://github.com/cottioverlook/me1ody-ai-search/commit/0302a166fca4d1aed9ebd925071d24a7190c1f71) 的提交日期为 12 月 28 日。预合并清单指向 `7d270f33`，当前 routers/search.py 在 Demo 模式选择 hash。提交日期和代码默认行为不能证明截图时的进程。若有，请 Silva 提供与 demo-rag.png 对应的原始脱敏日志，包含截图时间、系统、浏览器版本、5173/8000 端口及 Demo/hash 配置。
4. **JavaWeb 截图环境仍无法验证。** [c41f4e08](https://github.com/cottioverlook/JavaWeb-Travel-Project/commit/c41f4e08bfefb58504e5cde7ec940f614d604515) 同日提交四张图，预合并清单标注后端 `7182505c`。订单状态的证据不证明拍摄环境。请 Silva 如有留存，提供同次截图脚本输出或录屏，关联四张图、时间、系统、浏览器版本、5174/8080 和独立 MySQL 演示库标识，不含连接串和账号数据。

两仓原始 PNG 共五张，逐文件解析只见 IHDR、IDAT、IEND，未见时间或软件信息。按截图提交和本次候选头（搜索 `ec25dc62`、旅行 `0dd0dcb0`）查询 push、pull_request 和 workflow_dispatch，未返回关联运行。历史 #28 和 #30 的任务步骤未提供同次截图证据。若原记录不存在，保留未验证；重新采集只能证明新环境。
