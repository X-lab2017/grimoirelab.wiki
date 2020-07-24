## 概述

`grimoirelab-sigils` 用于定义预配置好的 `Kibana Dashboard` ，例如最终生成哪些看板，每个看板包含的图表样式及数据来源等。

关于 `grimoirelab-sigils` 的介绍可参考：
- https://github.com/chaoss/grimoirelab-sigils/
- https://chaoss.github.io/grimoirelab-sigils/
 
`grimoirelab-sigils-gitee` 为 `Gitee` 所定义的 `Dashboard` 与 `GitHub` 大致相同，包含 `Issue`, `PR`, `Repo` 等各维度的统计信息.

代码地址：https://github.com/X-lab2017/grimoirelab-sigils

## 核心功能

定义以下 `Dashboard`:

- Gitee Issues
  - Overview
  - Gitee Issues Backlog
  - Gitee Issues Efficiency
  - Gitee Issues Timing
- Gitee PRs
  - Overview
  - Gitee PRs Backlog
  - Gitee PRs Efficiency
  - Gitee PRs Timing
- Gitee Pepos
  - Overview

以上各个 `Dashboard` 的介绍可参考 https://chaoss.github.io/grimoirelab-sigils/ 中对于 `GitHub` 相关 `Dashboard`的介绍。

详细配置内容可参考 https://github.com/X-lab2017/grimoirelab-sigils/tree/master/json 目录下对应 `json` 文件内容。