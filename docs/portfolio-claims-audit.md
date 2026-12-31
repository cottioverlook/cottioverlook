# 展示仓库 README 审计 · 2026-12-31

原始快照共核对 45 项，其中属实 35 项、需修正 3 项、无法验证 7 项。旧表将 JavaWeb 的订单连续性和截图环境合为一行，现拆分计数，两项均未验证。下表保留原始快照的判断，后续修正见文末。

每行按一项可独立判断的宣称计数。属实表示所列代码、文件或画面支持该范围，无法验证不等于错误。本轮只读静态审计，未重跑应用、模型、测试或浏览器渲染。三份 README 均没有宣称自动化测试通过数。链接按 Markdown 与 HTML 引用计，含重复项，不含代码块和本地服务示例。共 39 处，其中 5 张 PNG 已逐张解码，3 张 SVG 只查文件结构。未验证匿名访问、站外跳转后的页面或未来可用性。

## [cottioverlook · 3fc53102](https://github.com/cottioverlook/cottioverlook/tree/3fc5310283a609b2cda14b807242b658d145bc0f/README.md)

属实 8 项，需修正 0 项，无法验证 2 项。主页项目链接实际指向各仓 main。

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
| 公开仓库页对匿名访客可见范围 | 账号仓库页链接指向 cottioverlook，授权读取不能证明匿名视角；合并后无痕窗口查看 | 无法验证 |
| 个人学习经历及三项探索的进度 | 自述和研究问题，未提供学籍、视觉或记忆实验材料；保留探索语气，不写成成果 | 无法验证 |

## [me1ody-ai-search · 0302a166](https://github.com/cottioverlook/me1ody-ai-search/tree/0302a166fca4d1aed9ebd925071d24a7190c1f71/README.md)

属实 14 项，需修正 1 项，无法验证 2 项。后端模块简称相对 [backend/app](https://github.com/cottioverlook/me1ody-ai-search/tree/0302a166fca4d1aed9ebd925071d24a7190c1f71/backend/app)，前端组件在 frontend/src/components。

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
| 无银行卡即可上线 | docs/free_deployment_no_card.md 只是操作路线，未验证当前账号、地区及风控要求 | 无法验证 |
| 截图展示 RAG 问题、两条来源、编号和审计 | 解码 docs/screenshots/demo-rag.png，画面有 Demo 标记、[1]、[2] 和引用通过；耗时不能外推 | 属实 |
| 截图的日期、Windows、Chromium 156、端口与运行参数 | PNG 可证明画面，不能独立证明拍摄环境或当时环境变量 | 无法验证 |
| README 的文件、锚点和跨仓入口 | 15 处引用含重复源码链接；文件可取，flow.svg 结构完整，#docker-compose 对应标题，旅行仓可读 | 属实 |

## [JavaWeb-Travel-Project · def491db](https://github.com/cottioverlook/JavaWeb-Travel-Project/tree/def491db31eb5f37c37788c70b6419802f2e895f/README.md)

属实 13 项，需修正 2 项，无法验证 3 项。前端路径相对 ctrip-clone，后端类见 [Java 包](https://github.com/cottioverlook/JavaWeb-Travel-Project/tree/def491db31eb5f37c37788c70b6419802f2e895f/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/)。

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
| 全站没有公开忘记密码接口 | AuthController 有登录、注册、退出和原密码修改，所查控制器未见找回入口；未做全路由枚举 | 无法验证 |
| 旧 SHA-512 登录成功后迁移 BCrypt | utils/PasswordUtils.java 与 service/AuthServiceV1.java 的 matches、needsRehash 和密码更新路径 | 属实 |
| 四种房型及豪华套房取消截图 | 逐图解码 selection.png 和 cancelled.png，可见四行预订按钮、豪华套房已取消 | 属实 |
| 标准间已完成、申请退款及已退款截图 | paid.png 与 refund.png 的房型、金额及状态与图注相符，订单编号区域已遮挡 | 属实 |
| 两图属于同一订单，刷新后状态保持 | 订单号已遮挡，静态图不能证明操作顺序或刷新结果，需隔离库重放 | 无法验证 |
| 截图时间、操作系统、浏览器版本、数据库和端口 | 画面不能独立证明拍摄时间和运行环境 | 无法验证 |
| README 文件、目录、锚点和关联项目 | 14 处引用；源码文件、截图与 flow.svg 可取，views/ 有对应组件，#本地运行 对应标题，搜索仓可读 | 属实 |

## 修订清单

勾选项仅表示已修正 refactor/portfolio 文案，未合并到 main。

- [x] 搜索项目已明确分享链接访问不要求原会话 Cookie。 [c4c86a76](https://github.com/cottioverlook/me1ody-ai-search/commit/c4c86a7616283d0417a89d049d5eb52493bce8cc)
- [ ] 搜索项目「无银行卡上线」建议改为「可选托管路径，账号验证及绑卡条件以平台实际提示为准」。Demo 的 hash 向量与可选精排分开说明，避免读者把截图中的阶段耗时当成真实模型指标。
- [x] 旅行项目已明确创建订单时服务端统一生成 UUID 并设为 Pending。 [0dd0dcb0](https://github.com/cottioverlook/JavaWeb-Travel-Project/commit/0dd0dcb0fd957178f47fb4dc95026630345242f2)
- [x] 旅行项目前端已按 Vite 锁文件限定 Node.js 版本。 [0dd0dcb0](https://github.com/cottioverlook/JavaWeb-Travel-Project/commit/0dd0dcb0fd957178f47fb4dc95026630345242f2)
- [ ] 保留截图的历史说明，若需证明同单流转，用隔离库复测并只记录匿名订单代号。主页无需改写研究兴趣。
