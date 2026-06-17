# 基于 Dify 的国际物流 SOP 助手

## 1. 项目定位

这是一个在原有 `DHL 年报 30 页 RAG` 基础上升级而来的国际物流 SOP 辅助项目。

项目目标不是做一个大而全的知识库，而是做一个小而深、能在面试中稳定展示的国际物流场景原型：

- 保留复杂企业 PDF RAG 能力
- 新增真实官方资料驱动的 SOP 知识层
- 支持国际物流运营/客服对“怎么做”类问题进行检索和处理建议生成

当前项目采用双层知识结构：

1. 背景知识层
   - 知识源：DHL Group 2024 Annual Report 30 页样本
   - 用途：企业背景、业务板块、指标说明、复杂文档 RAG 展示

2. SOP 知识层
   - 知识源：DHL / FedEx / FAA 官方公开资料
   - 用途：清关资料预审、锂电池接单合规、运营回复模板、升级条件判断

## 2. 真实资料来源

本项目只使用真实可查的官方公开资料，不伪造企业内部制度，不伪造企业真实订单。

核心来源：

1. DHL 官方：Customs services
   - <https://www.dhl.com/discover/en-us/ship-with-dhl/services/customs-services>

2. FedEx 官方：How to Ship Wet, Dry, and Lithium Batteries
   - <https://www.fedex.com/en-us/shipping/how-to-ship-batteries.html>

3. FAA 官方：PackSafe - Batteries
   - <https://www.faa.gov/hazmat/packsafe/batteries>

4. DHL 官方年报 PDF
   - <https://reporting-hub.group.dhl.com/ecomaXL/files/DHL-Group-2024-Annual-Report.pdf>

## 3. 业务场景

本次升级只聚焦两个高频场景：

### 场景一：清关资料 / 单证预审

典型问题：

- 国际非文件货件通常先核查哪些资料
- 缺商业发票时怎么处理
- 什么时候可能涉及出口申报
- 什么情况下会进入保税或超期仓储
- 客户催当天出运时如何回复更稳妥

### 场景二：锂电池 / 限制品接单合规

典型问题：

- 带锂电池设备能不能接单
- 需要先补问哪些信息
- 哪些情况下要升级危险品/合规专员
- 包装、防短路、标签需要核查什么
- 如何给客户生成合规说明话术

## 4. Dify 中的设计思路

应用角色从“文档问答”升级为“运营 / 客服 SOP 助手”。

固定输出结构：

1. 当前判断
2. 还缺哪些信息
3. 建议处理步骤
4. 是否需要升级人工 / 合规专员
5. 给客户的回复模板
6. 依据来源

回答原则：

- 信息不足时不得直接下结论
- 优先补问关键字段
- 区分“可处理 / 补资料后处理 / 需要升级 / 不能直接承诺”
- 输出必须保留来源依据
- 回答语气偏运营/客服使用

## 5. 知识组织结构

SOP 层知识分为两类：

1. 官方规则摘要块
   - 按主题整理官方规则
   - 回答“依据是什么”

2. 结构化 SOP 卡
   - 场景名称
   - 触发条件
   - 适用范围
   - 必要补问信息
   - 核查步骤
   - 升级条件
   - 禁止直接承诺的情况
   - 客户回复模板
   - 官方依据来源

## 6. 当前亮点

- 使用真实官方资料，不是虚构文档
- 保留原有复杂 PDF RAG 亮点
- 从“知识检索”升级到“步骤建议 + 升级判断 + 客户话术”
- 体量可控，适合短期内打磨成面试作品集

## 7. 运行成果

当前已完成的关键落地结果：

- 已将 `dify-logistics-sop-knowledge-pack-cn.md` 上传至现有 Dify 知识库
- 上传后知识库文档状态为 `可用`
- 已将工作流中的 LLM 节点从“年报 RAG 助手”切换为“物流 SOP 助手”提示词方向

运行截图：

1. 知识库文档列表截图
   - 证明 `dify-logistics-sop-knowledge-pack-cn.md` 已成功入库并可用

![Dify 知识库上传成功截图](./assets/dify-kb-upload-success.png)

2. 工作流节点截图
   - 证明 LLM 节点的 SYSTEM 提示词已切换至 SOP 助手版本

![Dify 工作流 SOP 节点截图](./assets/dify-workflow-sop-node.png)

## 8. 当前边界

- 这是公开规则驱动的 SOP 原型，不是企业内部真实作业手册
- 当前只覆盖两个高频场景，不覆盖完整国际物流全流程
- 目前更偏接单预审与合规辅助，不替代企业内部 SOP 系统
