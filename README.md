![cotti · AI Search & Full-stack Engineering](assets/banner.svg)

# 你好，我是 cotti

我在学计算机科学，喜欢把问题做成能亲手试的应用。最近在做 **AI 搜索与全栈开发**。我尤其关心读者能不能沿着引用，找到支持回答的原文。

## 代表项目

<table>
<tr><td width="100%">
<h3><a href="https://github.com/cottioverlook/me1ody-ai-search">Me1ody AI Search</a></h3>
<p><strong>回答里的引用，真的支持这句话吗？</strong></p>
<p>在搜索框里问「RAG 为什么要先检索再生成？」，再点开回答里的 <code>[1]</code>。对照来源卡片和原文，就能检查证据支持了哪些结论。项目把检索、重排、流式回答和引用检查分开展示，方便定位问题。</p>
<p><a href="https://github.com/cottioverlook/me1ody-ai-search/blob/main/backend/app/services/synthesis.py">回答生成</a>　·　<a href="https://github.com/cottioverlook/me1ody-ai-search/blob/main/backend/evals/demo_cases.json">评测样例</a>　·　<a href="https://github.com/cottioverlook/me1ody-ai-search/blob/main/docs/evaluation_report.md">评测报告</a></p>
</td></tr>
</table>

<table>
<tr><td width="100%">
<h3><a href="https://github.com/cottioverlook/JavaWeb-Travel-Project">JavaWeb Travel Project</a></h3>
<p><strong>同样是取消订单，为什么会有两种结果？</strong></p>
<p>在旅行预订系统的本地演示里，分别提交两笔酒店订单。一笔在付款前取消，显示「已取消」。另一笔模拟付款后再取消，显示「已退款」。从页面请求追到数据库，可以看到订单状态如何决定处理结果。</p>
<p><a href="https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip-clone/src/api/order.js">前端请求</a>　·　<a href="https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/service/OrderServiceV1.java">订单服务</a>　·　<a href="https://github.com/cottioverlook/JavaWeb-Travel-Project/blob/main/ctrip_backend_0.1/src/main/java/top/potatohub/ctrip/backend/mapper/OrderMapper.java">数据访问</a></p>
</td></tr>
</table>

## 项目中用到的技术

**智能搜索**　`Python` `FastAPI` `RAG` `SQLite`<br>
**旅行预订**　`Java` `Spring Boot` `MyBatis` `MySQL`<br>
**前端交互**　`Vue 3` `TypeScript` `JavaScript`

## 正在探索

- **检索评测**　固定一组问题，换一种重排方法，有用的证据会更靠前吗？
- **多模态智能体**　当视觉线索和用户的话冲突时，什么时候应该忽略视觉信息？
- **长期记忆**　用户撤回一条偏好后，如何验证它不再影响回答？

[浏览我的公开仓库 →](https://github.com/cottioverlook?tab=repositories)
