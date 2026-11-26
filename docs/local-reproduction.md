# TaxiAgent 本地复现与个人贡献

TaxiAgent 是 [ZhuofanWu 的开源项目](https://github.com/ZhuofanWu/TaxiAgent)。我在自己的 Fork 中搭建了运行环境，验证订单和客服流程，并针对复现中遇到的 Agent 问题做了两处调整。[查看我的代码提交](https://github.com/ATTTTTIAN/TaxiAgent/commit/606375b12702a1bebf66c8b2309eec71e2427d10)

## 我完成的工作

| 问题 | 我的处理 | 验证结果 |
| --- | --- | --- |
| 百炼分类调用报模型不存在，尝试另一模型后出现地址错误 | 将分类模型调整为 qwen-plus | 自然语言打车请求被路由到 ORDER 并进入工具流程 |
| 用户确认后，Agent 再次询问是否确认 | 补充下单提示词，说明恢复时 notifyUser 的工具返回值就是用户反馈，明确同意且无需修改时继续创建 | 一次本地测试中观察到创建订单工具调用，随后查到新订单，预估价与确认摘要一致 |
| 导入客服知识库时报 MySQL 缺表 | 从应用日志定位缺表，按初始化脚本补建问答及映射表，再导入测试问答 | 客服请求进入 SUPPORT，触发知识库检索，回答与导入规则一致 |

我在 Windows 运行 Spring Boot 和 MySQL，在 Ubuntu 运行 Redis、MongoDB 和 Elasticsearch，通过 SSH 本地转发联调。用 PowerShell 验证了验证码注册、登录、估价、建单和订单查询，并观察到无人接单的测试单由待接单变为系统取消。通过接口事件、应用日志和数据库记录交叉确认结果。

Agent 下单验证覆盖一次确认后成功创建订单。客服检索验证覆盖一条规则问答。
