## 1、概述
将 perceval 获取到的 issue/PR/repo 数据进行分析并存储到 ElasticSearch 中。

- GiteeOcean 把从 perceval 拿回来的 JSON items 传到 ES（即为 raw index)。
- GiteeEnrich 负责对原始数据进行提取、分析，并存到 ES （即为 enriched index）。

 <br />**涉及组件：grimoirelab-elk**<br />**代码地址：**[https://github.com/X-lab2017/grimoirelab-elk-gitee](https://github.com/X-lab2017/grimoirelab-elk-gitee)

## 2、核心业务点

1. 对 perceval 传过来的 issue/PR/repo 数据的各个字段进行分析
1. 完成 onion study。

## 3、目前工作进展

- [x] 完成 GiteeOcean 
- [x] 完成 GiteeEnrich ，对 issue/PR/repo 数据的各个字段进行简单抽取分析
- [x] 完成onion study
- [ ] 添加单元测试
