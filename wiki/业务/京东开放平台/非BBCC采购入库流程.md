---
title: 京东非BBCC采购入库流程
created: 2026-04-20
tags: [电商, 京东, 供应链, 采购管理, API, 自营]
---

# 京东非BBCC采购入库流程

## 核心概念

非BBCC模式是京东自营供应商直接向京东仓库送货入库的传统模式。

## 流程图

```
采购单生成 → 采购回告 → ASN单(可选) → 入库预约 → 送货入库
```

## 单据状态流转

| 阶段 | 状态 |
|------|------|
| 采购建单 | 新订单 |
| 采购单审核 | 等待经理/总监/质控审核 |
| 供应商回告 | 待确认 / 供应商驳回 |
| 创建ASN单 | 待发货确认 |
| 采购单下传 | 下传中 / 下传失败 |
| 采购入库 | 等待签收 → 等待入库 → 部分收货 → 已完成 |

## 核心能力

| 能力 | API |
|------|-----|
| 采购单查询 | GET /purchase-orders |
| 采购回告 | PATCH /purchase-orders/{id} |
| ASN创建 | POST /purchase-orders/{id}/asn-purchases |
| ASN删除 | DELETE /purchase-orders/{id}/asn-purchases/{asnId} |
| 序列号维护 | POST /purchase-orders/{id}/serial-nos |
| 入库预约 | POST /inbound-appointments |
| 预约取消 | PATCH /inbound-appointments/batch |
| 效期属性 | POST /inbound-appointments/{id}/attributes |

## 关键规则

- 回告只可一次，回告数量≤原采购数量
- ASN单全部数量需与采购单一致
- 入库预约数量必须与采购数量一致
- 一次最多10个采购单号预约

## 来源

- [非BBCC采购入库流程](sources/articles/jd-非BBCC采购入库流程.md)
