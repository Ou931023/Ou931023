---
title: "訂單明明成立，為什麼倉庫沒有收到通知？從 Transactional Outbox 看懂企業系統一致性"
date: 2026-11-27
description: "透過電商訂單與倉儲案例，理解 Dual Write、Transactional Outbox、ACID、冪等消費者與企業營運風險。"
categories: [MIS, Computer Science, Database]
tags: [Transactional Outbox, ACID, Microservices, Event-Driven Architecture, ERP, Data Consistency]
slug: transactional-outbox-event-delivery
---

# 訂單明明成立，為什麼倉庫沒有收到通知？從 Transactional Outbox 看懂企業系統一致性

## 1. 從企業資訊系統的問題開始

想像一家電商企業，顧客完成訂單後，系統需要通知倉庫準備出貨，並讓財務系統建立交易紀錄。某天，訂單成功寫入資料庫，顧客收到成功畫面，但倉庫沒有收到通知。問題可能不是資料庫故障，而是交易提交後、事件傳送前發生網路中斷或程式異常。這是典型的 Dual Write Problem（雙重寫入問題）。

先備知識：資料庫 Transaction、ACID、API 與 Client-Server 架構。

## 2. Dual Write Problem

訂單服務需要寫入資料庫並傳送出貨事件。即使第一項操作符合 ACID，也不代表第二項操作會一起成功，因為資料庫交易與外部訊息系統通常不屬於同一個本地交易範圍。反過來先傳送事件，也可能讓倉庫收到尚未成立的訂單通知。

## 3. Transactional Outbox

核心概念是先把需要傳送的事件可靠地保存，再由獨立程序傳送。訂單資料與待傳送事件在同一筆資料庫交易中寫入；若交易失敗，兩者一起回滾。若訊息系統暫時不可用，已提交的事件仍可等待後續處理。

流程示意：

    訂單服務
        ↓
    本地交易：Orders + Outbox
        ↓ Commit
    Background Worker → Message Broker
                              ↓
                       倉儲／財務系統

背景程序可採輪詢或變更資料擷取（CDC）。事件最終送達仍依賴可靠的傳送、重試與故障復原機制，並非單靠 Outbox 表就能保證。

## 4. SQL 教學示意

```sql
BEGIN;
INSERT INTO orders (id, status)
VALUES (1001, 'created');

INSERT INTO outbox (event_id, event_type, order_id, status)
VALUES ('evt-1001', 'OrderCreated', 1001, 'pending');
COMMIT;
```

假設兩張資料表已存在。第二項 INSERT 若失敗，應回滾整筆交易。若兩項成功，背景程序可讀取待傳送事件並交給訊息系統。此範例尚未執行，不包含完整併發鎖定、重試及事件清理。

## 5. Outbox 能保證只處理一次嗎？

不能。背景程序可能成功傳送事件，卻在更新 Outbox 狀態之前中斷，重新啟動後再次傳送同一事件。因此需要 Idempotent Consumer（冪等消費者），以唯一事件識別碼辨識重複事件，並將防重紀錄與業務資料更新置於同一筆本地交易。若涉及外部副作用，仍需額外保護。

| 機制 | 主要解決問題 |
| --- | --- |
| ACID | 本地交易正確性 |
| Transactional Outbox | 業務資料與事件意圖的原子性保存 |
| Retry | 暫時性傳送失敗 |
| Idempotent Consumer | 重複事件造成的業務副作用 |
| Eventual Consistency | 跨系統資料經後續處理逐步達成一致 |

## 6. MIS 管理觀點

ERP、SCM、CRM 等系統往往負責不同業務流程。技術上需要處理資料交換、事件重送及異常復原；管理上則需評估跨部門資訊落差造成的營運損失。

| 管理構面 | 可觀察指標 |
| --- | --- |
| 營運效率 | 訂單至倉儲通知時間 |
| 資訊品質 | 訂單與出貨資料不一致率 |
| 內部控制 | 重複出貨或漏出貨數量 |
| 系統可靠性 | 待傳送事件數量與等待時間 |
| 成本效益 | 維護與異常處理成本 |

Outbox 需要額外資料表、背景程序、監控、事件保存及清理政策。管理者應根據業務重要性、可接受延遲與異常成本決定是否導入。對低風險通知而言，簡單重試可能已足夠；對重要交易流程則應評估更可靠的事件保存及對帳機制。

## 7. 考研自測題

某企業採用微服務架構，訂單與倉儲系統各有資料庫。即使訂單系統符合 ACID，仍可能出現訂單成立但未通知倉庫的問題。請說明成因，並提出兩項改善機制及限制。

**參考答案：** ACID 的保障範圍通常限於本地交易，無法自動涵蓋外部訊息傳送，因此可能發生 Dual Write Problem。第一，導入 Transactional Outbox，將訂單及待傳送事件放在同一筆交易中，降低事件遺失風險。第二，導入 Idempotent Consumer，利用事件識別碼避免重複處理造成業務副作用。限制包括非同步延遲、額外儲存與監控成本，以及事件順序、永久性錯誤及異常復原。

答題架構：問題成因 → 技術機制 → 管理效益 → 限制與取捨。

## 8. 結論

資料庫交易成功，不代表整個企業流程已成功完成。Transactional Outbox 將原本可能遺失的事件傳送工作轉化成可保存、可重試、可監控的工作。資訊管理與計算機科學的整合，不只在於理解技術，更在於解釋技術如何支援企業流程的可靠性。

## References

- [AWS Prescriptive Guidance — Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Microsoft Azure — Transactional Outbox pattern](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-outbox-cosmos)
- [PostgreSQL — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)

## 書審作品集規劃（提案／待驗證）

作品名稱：從漏出貨風險到可靠事件傳遞：以 Transactional Outbox 驗證跨系統資料一致性。

針對訂單成立卻未通知倉儲的跨系統一致性問題，提出交易式發件匣與冪等消費者設計。規劃以故障注入比較事件遺失、重複處理及復原時間，並保留交易紀錄與測試證據，呈現資料庫技術、企業流程整合及營運風險分析能力。實驗尚待驗證。

使用 Node.js、PostgreSQL 與本地訊息佇列，比較 A：直接雙重寫入、B：Outbox、C：Outbox + 冪等消費者。模擬資料庫提交後程序中斷、訊息傳送後程序中斷及重複事件送達。保留 SQL Schema、測試腳本、故障注入紀錄、事件 ID、資料庫查詢結果及統計圖表。建議呈現三組事件遺失率、重複業務效果及復原時間的比較圖。

本實驗尚未執行，沒有實測數據，也不代表使用者已親自完成實作。代表作適合度暫評中高，建議放在自主學習與專業作品集，待完成驗證後與 Idempotency Key 文章整合。

## SEO

- SEO 標題：Transactional Outbox 是什麼？從雙重寫入看懂企業系統一致性
- Slug：transactional-outbox-event-delivery
- 摘要：透過電商訂單與倉儲案例，理解 Dual Write、Transactional Outbox、ACID、冪等消費者與企業營運風險。
