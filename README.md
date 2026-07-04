# 数据库系统课程资料

本仓库用于整理《数据库系统》课程的课件、实验说明、项目报告与期末复习资料，方便按章节学习、完成实验和考前复习。

## 目录结构

```text
.
├── PPT/        # 课程课件，按章节和主题编号
├── lab/        # 实验说明与实验相关材料
└── reports/    # 课程设计/实验报告、ER 图、展示材料等
```

## 课件资料

`PPT/` 目录下的课件大致按课程顺序组织：

| 文件 | 内容 |
| --- | --- |
| `1_intro.pdf`, `1_overview.pdf` | 数据库系统概述 |
| `2_ER.pdf` | ER 模型 |
| `3_relational_model_a.pdf` | 关系模型基础 |
| `4_relational_model_b.pdf`, `5_relational_model_c.pdf` | 关系模型、关系代数与 SQL 相关内容 |
| `6_relation-index-view.pdf` | 关系、索引与视图 |
| `7_normal-form.pdf` | 函数依赖与范式 |
| `8_data_access_a.pdf` - `11_data_access_d.pdf` | 数据存储、索引、缓冲池与数据访问 |
| `12_query_eval_a.pdf`, `13_query_eval_b.pdf` | 查询处理与查询执行算法 |
| `14_query_opt.pdf` | 查询优化 |
| `15_oltp.pdf`, `16_oltp-2.pdf` | 事务处理、并发控制与恢复 |
| `17_warehouse.pdf` | 数据仓库与 OLAP |
| `18_distributed_db.pdf` | 并行与分布式数据库 |

## 实验资料

`lab/` 目录包含课程实验说明与配套文档：

- `Lab2_Web编程介绍-26.pdf`
- `lab2_db_app_programming.pdf`
- `lab2_db_app.pdf`
- `lab3_db_impl.pdf`
- `Lab3：AIMDB.pdf`

实验项目代码参考仓库：<https://github.com/dz-netizen/m12306>

> 如果需要运行实验代码，请优先参考实验仓库中的 README、依赖说明和启动方式；本仓库主要保存课程资料与报告。

## 报告与展示材料

`reports/` 目录包含课程项目相关产物：

- `第一版设计报告.pdf`
- `第二版设计报告.pdf`
- `report.pdf`
- `er.png`
- `aimdb.pptx`

## 期末复习资料

可参考以下 Notion 复习指导资料（可能需要相应访问权限）：

- [期末复习 1-3](https://app.notion.com/p/1-3-38cb046543ce808e8e9de57a8fc9a9e2)：数据库概述、ER 模型、关系模型、关系代数、SQL、完整性约束、范式等。
- [期末复习 4-6](https://app.notion.com/p/4-6-38eb046543ce804e94eac38885ec927b)：数据存储、缓冲池、索引、查询处理、连接算法、查询优化等。
- [期末复习 7-9](https://app.notion.com/p/7-9-390b046543ce8054984bcd0ad8a8e175)：事务处理、并发控制、崩溃恢复、数据仓库、并行与分布式数据库等。

建议复习顺序：

1. 先按 `PPT/` 中的章节顺序过一遍概念和算法。
2. 对照三份 Notion 复习指导整理重点公式、判断题易错点和算法流程。
3. 结合 `lab/` 与实验项目代码回顾数据库应用开发和数据库实现相关内容。
4. 最后查看 `reports/` 中的项目报告，复盘设计思路、ER 模型和系统实现。

## 使用建议

- 课前/平时：按课件编号阅读，并将实验说明与对应课件主题关联起来。
- 实验阶段：以 `lab/` 中的实验文档为任务说明，以外部实验代码仓库为实现参考。
- 复习阶段：以 Notion 复习资料为提纲，用课件补充定义、公式、例题和算法细节。

## 说明

本仓库仅用于课程学习资料归档。资料版权归原课程、教师或相关作者所有，请勿用于课程学习以外的用途。
