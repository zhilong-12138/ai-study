# 京东自营采购管理场景方案

> 来源：/Users/monkeyjon/Downloads/jd业务模式.md
> 适用业务：自营
> 适用对象：自研商家、软件服务商

## 文档概述

本文档介绍自营入仓模式的供应商，通过开放平台接口进行采购入库的流程及方案。采购入库是供应链场景核心能力模块。

---

# 非BBCC业务模式

## 一、基础概念

| 名词 | 解释 |
|------|------|
| 采购单 | PO/PurchaseOrder，京东向供应商出具的采购书面凭证 |
| ASN | Advanced Shipping Notice，预先发货通知，对采购单进行拆分分批次送货 |
| 采购回告 | 供应商针对采购单反馈可发货数量等信息 |
| 入库预约单 | 供应商送货入库前向京东仓库提交的预约通知单 |
| 效期批属性 | 商品批次的有效期相关信息，用于库存管理 |

## 二、采购入库流程

### 流程步骤

1. **采购单生成** → 供应商选择是否需要回告
2. **采购回告** → 供应商确认送货数量
3. **ASN单创建（可选）** → 按实际业务对采购单拆单分批入库
4. **入库预约** → 约定时间送货到库房
5. **送货入库** → 完成采购入库

### 单据状态流转

| 阶段 | 状态 | 说明 |
|------|------|------|
| 采购建单 | 新订单 | 手工单需提交审批，自动单自动流转 |
| 采购单审核 | 等待经理/总监/质控审核 | 京东内部审核流程 |
| 供应商回告 | 待确认 / 供应商驳回 | 待确认需回告，驳回则数量为0 |
| 创建ASN单 | 待发货确认 | 回告后进入ASN模式 |
| 采购单下传 | 下传中 / 下传失败 | 下传给库房收货 |
| 采购入库 | 等待签收 → 等待入库 → 部分收货 → 已完成 | 入库各阶段 |

## 三、实施方案

### 3.1 采购管理

#### 采购单查询
- **API**: `GET sp-chain/v0/purchase-orders`
- **范围**: 供应商简码范围内，近一年创建
- **限制**: 时间跨度<90天，每次最多50个采购单号，每次最多10个SKU

#### 采购单回告
- **API**: `PATCH sp-chain/v0/purchase-orders/{purchaseOrderId}`
- **说明**:
  - 订单状态为"待确认"时进行回告
  - 只可回告一次
  - 回告数量≤原采购数量

#### ASN单
- **API**:
  - 创建: `POST sp-chain/v0/purchase-orders/{purchaseOrderId}/asn-purchases`
  - 删除: `DELETE sp-chain/v0/purchase-orders/{purchaseOrderId}/asn-purchases/{asnPurchaseId}`
- **规则**:
  - 状态为"待发货确认"或"部分收货"时可创建
  - 一个采购单可创建多个ASN单
  - 全部ASN单数量需与采购单一致

#### 序列号维护
- **API**: `POST sp-chain/v0/purchase-orders/{purchaseOrderId}/serial-nos`
- **说明**:
  - 京东收货前需传递商品序列号
  - 状态为"等待签收"或"等待入库"时可维护
  - 已维护序列号不允许重复

### 3.2 入库预约

#### 创建入库预约单
- **API**: `POST sp-chain/v0/inbound-appointments`
- **规则**:
  - 采购单状态为【等待入库】【部分收货】【等待签收】时可预约
  - 预约数量必须与采购数量一致
  - 一次最多支持10个采购单号

#### 取消预约
- **API**: `PATCH sp-chain/v0/inbound-appointments/batch`
- **规则**:
  - 只有已预约状态支持取消
  - 一次最多50个采购单号

#### 效期批属性下发
- **API**: `POST sp-chain/v0/inbound-appointments/{appointmentId}/attributes`
- **规则**:
  - 必须预约成功后才可下发
  - 可多次下发，以最新为准

## 四、接口列表

| 接口 | 路径 |
|------|------|
| 查询采购单列表 | GET sp-chain/v0/purchase-orders |
| 查询采购单详情 | GET sp-chain/v0/purchase-orders/{purchaseOrderId} |
| 提交采购单回告 | PATCH sp-chain/v0/purchase-orders/{purchaseOrderId} |
| 创建ASN采购单 | POST sp-chain/v0/purchase-orders/{purchaseOrderId}/asn-purchases |
| 删除ASN采购单 | DELETE sp-chain/v0/purchase-orders/{purchaseOrderId}/asn-purchases/{asnPurchaseId} |
| 提交采购序列号清单 | POST sp-chain/v0/purchase-orders/{purchaseOrderId}/serial-nos |
| 创建入库预约单 | POST sp-chain/v0/inbound-appointments |
| 入库预约单取消 | PATCH sp-chain/v0/inbound-appointments/batch |
| 入库预约状态查询 | GET sp-chain/v0/inbound-appointments |
| 效期批属性下发仓库 | POST sp-chain/v0/inbound-appointments/{appointmentId}/attributes |

## 五、常见FAQ

**Q1: VC采购订单，什么情况下状态为【已完成】？**

收货数量=采购数量时，仓库收货完成会发起整单验收完成。

**Q2: VC的ASN单，什么情况下状态为【已关单】？**

ASN单未收货且成功关单情况下变更，包括：①到达自动关单天数 ②采控手工发起关单。

**Q3: ASN数量为10，实收数量为0，ASN单状态是否可以【已完成】？**

可以，需要仓库对ASN单发起收货且收货数量为0。

---

# BBCC业务模式

## 一、BBCC介绍

京东BBCC是一套覆盖全渠道销售的一体化供应链解决方案：

| 类型 | 说明 |
|------|------|
| C仓C网 | 服务终端消费者，负责生产消费者订单包裹 |
| B仓B网 | 供应商发货地提供上门揽收、仓储、运输服务 |

**核心价值**：
- 解决商家送仓难、成本高问题
- 支持POP仓、外平台仓供货
- 实现全渠道一盘货管理

## 二、基础概念

| 名词 | 解释 |
|------|------|
| B仓调拨 | 商家送货到B仓存储，京东按需补货到C仓 |
| B仓越库 | 商家送货到B仓，不存储直接转运到C仓 |
| 供应商自送 | 商家直接送货到京东C仓 |
| 入仓方案 | BBCC模式下供应商给C仓供货的送仓方式组合 |
| 需求单 | PR/PurchaseRequirement，商家给B仓送货的单据 |
| ASNPR需求单 | 需求单的ASN拆分，用于二越模式 |

## 三、B仓存调模式

### 业务流程

```
商家送至B仓存储 → 京东按需补货到C仓 → C仓服务消费者
```

### 需求单状态

| 阶段 | 状态 | 说明 |
|------|------|------|
| 需求建单 | 新订单 | 初始状态 |
| 需求单审核 | 待审核 / 审核不通过 | 京东内部审核 |
| 供应商回告 | 待确认 / 供应商驳回 | B调拨默认需要回告 |
| ASN创建 | 待发货确认 / 待下传 | ASN模式 |
| 需求单下传 | 下传中 / 下传失败 | 下传给库房 |
| 需求单入库 | 等待签收 → 部分收货 → 已完成 | 入库各阶段 |

## 四、回告规则

| 业务模式 | 单据类型 | 是否需要回告 | 回告方式 |
|----------|----------|--------------|----------|
| BBCC模式 | 需求单 | 默认需要回告 | 按需求单维度 |
| 非BBCC模式 | 采购单 | 根据配置 | 回告量 |
| BBCC模式 | 6-B调拨 | 否（特殊除外） | - |
| BBCC模式 | 7-B商家库存不足 | 默认需要，可选 | 履约方式获取 |
| BBCC模式 | 12-重试建单 | 默认需要，可选 | 回告数量 |

## 五、涉及接口

### C采购单
- 查询采购单列表
- 查询采购单详情
- 采购单履约方式获取
- 采购单回告

### B需求单
- 查询需求单列表
- 查询需求单详情
- 需求单履约方式获取
- 需求单回告
