# cottioverlook 合并前检查

**待 Silva 决定是否合并。** [查看完整差异](https://github.com/cottioverlook/cottioverlook/compare/main...refactor/portfolio) · [查看分支说明](../README.md)

## 合并范围与风险

- [README.md](../README.md) 用两张单列卡片展示搜索与预订项目，按用途分组技术标签，并保留源码、评测和仓库列表入口。
- [新版横幅](../assets/banner.svg) 用原文高亮和引用编号展示搜索项目的设计思路。它是示意图。
- [展示配置清单](profile-settings.md) 只提供操作步骤，Silva 必须另外确认设置变更。

**风险**　合并后公开个人主页会展示新版 README。跨仓库链接跟随两个项目的 main，改名或移动源码会使链接失效。

## 已验证的展示效果

- [x] 在 GitHub 浅色预览中检查 `0f5a7bf1` 的 README。横幅正常加载，两个仓库、六个源码或评测入口和公开仓库列表均已打开。
- [x] 本地 Chromium 在 375 和 880 像素宽度下分别预览深色与浅色布局，未发现横向溢出。

## 项目运行画面

截图保留在对应项目中，主页只展示项目入口。以下链接固定到实测版本，方便对照。

- [Me1ody 本地 Demo](https://github.com/cottioverlook/me1ody-ai-search/blob/0302a166fca4d1aed9ebd925071d24a7190c1f71/docs/screenshots/demo-rag.png) 展示预置回答、两条来源与引用检查结果。
- [Travel 本地演示](https://github.com/cottioverlook/JavaWeb-Travel-Project/tree/c41f4e08bfefb58504e5cde7ec940f614d604515/docs/screenshots) 包含选房、直接取消、模拟支付完成和退款四张截图。订单号已遮挡。

## 合并决定

- [ ] 确认个人介绍和研究方向可以公开。

- [ ] 对照基线 `6c96db3657`，确认差异仅包含上述文件和本清单。若 main 已更新，重新检查完整差异和冲突。
- [ ] 查看 CI 结果，未执行的测试按未验证记录。选择合并、暂缓或退回修改。
- [ ] 获批后如用 PR 合并，建议 squash 为一个文档提交并记录合并后的 SHA。合并前无需改动 main。

## 发布后复核

- [ ] 用未登录窗口查看个人主页 Overview，核对横幅、卡片和仓库入口。另用 GitHub 原生深色主题及真实手机检查文字对比度、换行和链接可点区域。

## 回滚

未合并时关闭 PR 或保留分支即可。合并后在已合并 PR 上选择 **Revert**，核对反向差异后通过新 PR 恢复。若按钮不可用，从最新 main 建立回滚分支，对 squash 提交执行 `git revert <实际提交SHA>`，对双亲合并提交先确认第一父提交为原 main，再用 `git revert -m 1 <合并SHA>`。提交回滚 PR，复核 README 和资源引用，保留后续无关修改。不要强推。
