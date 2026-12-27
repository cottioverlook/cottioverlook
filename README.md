![Cotti · AI applications and full-stack engineering](assets/banner.svg)

# 你好，我是 cotti

我在学计算机科学，喜欢把一个技术问题做成可以亲手试的应用。最近最想搞清楚的是，**AI 给出答案后，读者怎样判断它有没有依据？**

I build AI search and full-stack applications, with a focus on retrieval, source attribution and reproducible evaluation.

## 从一个问题开始

### 01　[Me1ody AI Search](https://github.com/cottioverlook/me1ody-ai-search)　·　引用真的支持回答吗？

试着问「RAG 是什么，为什么适合 AI 搜索？」。先找到回答里的 `[1]`，再打开对应来源，看看原文支持的是整句话，还是其中一部分。项目把检索、重排、流式回答和引用检查分开展示，方便追踪问题出在哪一步。

[阅读搜索流程](https://github.com/cottioverlook/me1ody-ai-search/blob/main/backend/app/services/synthesis.py)　／　[查看五组评测问题](https://github.com/cottioverlook/me1ody-ai-search/blob/main/backend/evals/demo_cases.json)　／　[阅读评测结果](https://github.com/cottioverlook/me1ody-ai-search/blob/main/docs/evaluation_report.md)

`Python`　`FastAPI`　`Vue`　`RAG`　`SQLite`

### 02　[JavaWeb Travel Project](https://github.com/cottioverlook/JavaWeb-Travel-Project)　·　为什么同一个取消按钮有两种结果？

在本地演示环境里，比较两笔酒店订单。直接取消待付款订单，状态变为已取消。模拟付款后再取消，状态变为已退款。沿着这条路径可以看到前端请求、用户身份、业务规则和数据库更新如何配合。

[前端请求](https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip-clone/src/api/order.js)　／　[订单服务](https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/service/OrderServiceV1.java)　／　[数据访问](https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/mapper/OrderMapper.java)

`Java`　`Spring Boot`　`MyBatis`　`MySQL`　`Vue 3`

## 还在探索

- **检索评测**　固定同一组问题，改变重排方式，观察有效证据是否更靠前。
- **多模态智能体**　当视觉线索与用户的话冲突时，系统该在什么时候忽略视觉信息？
- **长期记忆**　用户撤回一条偏好后，如何验证它不再参与后续回答？

[浏览我的公开仓库 →](https://github.com/cottioverlook/cottioverlook?tab=repositories)
