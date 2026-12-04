---
title: "明明已經登入，為什麼還能看到別家公司的資料？從 RBAC、BOLA 到 PostgreSQL Row-Level Security"
date: 2026-12-04
slug: tenant-isolation-row-level-security
seo_title: "PostgreSQL RLS 是什麼？從 RBAC 與 BOLA 看懂多租戶資料隔離"
description: "透過企業 SaaS 訂單案例，理解身分驗證、授權、RBAC、BOLA 與 PostgreSQL RLS，分析多租戶資訊安全與管理取捨。"
categories: [MIS, Computer Science, Database, Information Security]
tags: [PostgreSQL, RLS, RBAC, BOLA, SaaS, Multi-tenancy, CIA]
---

# 明明已經登入，為什麼還能看到別家公司的資料？從 RBAC、BOLA 到 PostgreSQL Row-Level Security

## 1. 登入成功，不代表有權限存取所有資料

假設一家 SaaS 公司提供企業訂單管理系統，讓不同企業共同使用同一套應用程式與資料庫。A 公司可以查看自己的訂單，B 公司也可以查看自己的訂單。然而，如果系統沒有正確檢查資料的所屬企業，即使使用者已經合法登入，仍可能取得其他公司的營業資料。這時候，系統缺少的不是身分驗證，而是適當的授權控制。

先備知識：SQL、關聯式資料庫、Client-Server 架構與 CIA Triad。

## 2. Authentication 與 Authorization 的差別

| 比較項目 | Authentication | Authorization |
| --- | --- | --- |
| 中文 | 身分驗證 | 授權 |
| 核心問題 | 你是誰？ | 你可以做什麼？ |
| 常見機制 | 密碼、MFA | RBAC、ABAC、ACL |
| 生活案例 | 確認員工身分 | 判斷能否進入財務室 |

企業資訊系統就像一棟辦公大樓。員工識別證可以證明你是公司員工，但不代表你能進入所有部門。登入成功只是安全控制的其中一個環節。

## 3. RBAC 為什麼可能不夠？

RBAC（Role-Based Access Control，角色型存取控制）根據使用者角色分配權限。例如企業將使用者分成管理員、業務人員及一般員工。然而，A 公司與 B 公司的業務人員可能擁有相同角色，卻不應該看到彼此的訂單。因此，除了角色之外，還需要考慮資料所屬的組織。RBAC 也可透過租戶範圍內的角色設計達成隔離，並非 RBAC 本身必然不安全。

```mermaid
flowchart TD
    A[A 公司員工：Sales] --> C[授權與資料隔離：角色及租戶身分]
    B[B 公司員工：Sales] --> C
    C -->|A 公司請求| D[A 公司訂單]
    C -->|B 公司請求| E[B 公司訂單]
```

## 4. 什麼是 BOLA？

BOLA（Broken Object Level Authorization，物件層級授權失效）是 OWASP API Security Top 10 2023 所列出的 API 安全風險之一。當 API 接收物件識別碼時，後端必須確認使用者是否有權對該物件執行指定操作。單純確認使用者已登入，或使用難以猜測的 UUID，都不能取代授權檢查。

對企業而言，這類問題可能造成客戶資料外洩、營業秘密曝光，甚至未經授權的資料修改。

## 5. PostgreSQL Row-Level Security 如何改善問題？

一般 SQL 可以透過 WHERE 條件限制查詢範圍：

```sql
SELECT * FROM orders WHERE tenant_id = 'company_a';
```

然而，當系統擁有大量 API 與查詢程式時，開發者可能忘記加入必要條件。RLS 可以在資料庫層級建立資料列存取政策，提供額外的防禦機制。

以下採用每個租戶對應一個資料庫角色的簡化教學設計：

```sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    tenant_id TEXT NOT NULL,
    amount NUMERIC(10, 2)
);

CREATE ROLE company_a;
CREATE ROLE company_b;

GRANT SELECT, INSERT, UPDATE
ON orders TO company_a, company_b;

ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation
ON orders
TO company_a, company_b
USING (tenant_id = current_user::text)
WITH CHECK (tenant_id = current_user::text);
```

在此設計中，以 company_a 角色執行沒有租戶條件的 SELECT * FROM orders，RLS 政策仍會限制可見資料。角色預設為 NOLOGIN，測試需由具備適當角色切換權限的帳號執行 SET ROLE；正式環境不得讓不可信使用者任意切換租戶角色。

此為教學範例，尚未執行測試，不代表完整的正式 SaaS 安全架構。

| 條件 | 功能 |
| --- | --- |
| USING | 控制既有資料列是否可見或可被操作 |
| WITH CHECK | 驗證新增或更新後的資料列是否符合政策 |

例如 A 公司可以修改自己的訂單，但不能將該訂單的租戶欄位任意改成 B 公司。兩種條件分別控制不同階段的資料存取與變更。

## 6. 企業應該如何選擇資料隔離架構？

| 架構 | 隔離方式 | 一般維護成本 | 特性 |
| --- | --- | --- | --- |
| 共用資料表＋RLS | 邏輯隔離 | 較低 | 集中管理、政策設計重要 |
| 每租戶獨立 Schema | Schema 層級 | 中等 | 資料結構分離 |
| 每租戶獨立資料庫 | 資料庫層級 | 較高 | 可提供更獨立的管理邊界 |

實際安全程度仍取決於帳號權限、部署方式、網路架構與管理流程，不能單憑架構名稱判斷。

RLS 也不是萬能的。PostgreSQL 的 Superuser 與具有 BYPASSRLS 權限的角色可以略過政策，資料表擁有者通常也不受 RLS 限制，除非啟用 FORCE ROW LEVEL SECURITY（仍不限制 Superuser 或 BYPASSRLS 角色）。因此正式環境仍需要最小權限原則、應用程式授權檢查、權限測試及安全稽核。

## 7. MIS 管理觀點：如何衡量資訊安全效益？

導入存取控制不只是資訊部門的技術工作，也涉及企業治理、法令遵循、風險管理與內部控制。

| 管理構面 | 可衡量指標 |
| --- | --- |
| 機密性 | 未授權讀取測試阻擋率 |
| 完整性 | 未授權修改測試阻擋率 |
| 內部控制 | 權限審查完成率 |
| 營運效率 | 新租戶建立所需時間 |
| 成本效益 | 每租戶維護成本 |
| 風險管理 | 權限異常偵測及處理時間 |

阻擋率可定義為成功阻擋的未授權測試案例數除以全部未授權測試案例數。另應測量合法操作成功率，以免過度限制正常業務。企業應評估安全機制是否真正降低風險，而不是只確認已安裝某項安全功能。

## 8. 考研自測題

某 SaaS 企業讓不同客戶共同使用同一個資料庫。系統已經實施 RBAC，但仍發生跨企業資料外洩。請說明可能原因，提出改善機制，並分析管理效益與限制。

**參考答案：** RBAC 主要根據角色分配權限，但不同企業的使用者可能擁有相同角色，因此未限定租戶範圍的角色不足以判斷資料歸屬。企業應在 API 層加入物件層級授權檢查，並透過 RLS 建立資料列存取政策，形成多層防禦。管理效益包括降低資料外洩風險、提升機密性與完整性，以及改善內部控制。但仍需考慮政策維護成本、特權帳號管理及查詢效能。

答題架構：需求與痛點 → 技術機制 → 管理效益 → 風險與配套。

## 9. 結論

資訊安全不只是防止外部人員登入系統，也必須防止合法使用者取得不應存取的資料。RBAC、物件層級授權與 Row-Level Security 分別提供不同層次的控制能力。企業應依據資料敏感程度、系統規模、維護成本與法令要求，建立適當的多層防禦架構。從 CS 的 SQL 權限控制，到 MIS 的資訊治理與營運風險分析，這正是資訊管理領域的重要整合能力。

## References

- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL — CREATE POLICY](https://www.postgresql.org/docs/current/sql-createpolicy.html)
- [OWASP — API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)

## 書審作品集規劃（提案／待驗證）

**作品名稱：** 多租戶企業資訊系統之資料隔離與存取控制：以 PostgreSQL Row-Level Security 為例。

針對多租戶資訊系統可能發生跨企業資料外洩的問題，提出角色授權與資料列層級安全性整合設計，規劃以 PostgreSQL 驗證查詢、修改及新增資料的隔離效果，並分析維護成本與資訊治理效益，呈現資料庫設計、資安風險及企業管理整合能力。

### 預期驗證矩陣（非實測）

| 測試情境 | 無 RLS | 有 RLS |
| --- | --- | --- |
| 查詢自己的訂單 | 允許 | 允許 |
| 查詢其他租戶訂單 | 允許 | 阻擋 |
| 修改其他租戶訂單 | 允許 | 阻擋 |
| 新增其他租戶訂單 | 允許 | 阻擋 |
| 將訂單轉至其他租戶 | 允許 | 阻擋 |

假設兩組具有相同基本 SQL 權限、使用不重複的主鍵，且沒有其他應用層限制。阻擋可能表現為零筆結果、零筆更新或政策違反錯誤。

1. 在本機 PostgreSQL 建立兩組虛構租戶及合成訂單，授予相同基本 SQL 權限。
2. 以一般角色測試未啟用 RLS 時的資料存取範圍。
3. 啟用 RLS 並重複相同測試；各案例使用獨立交易並重設測試資料。
4. 額外驗證資料表擁有者與一般角色的權限差異。
5. 保存 SQL 腳本、預期結果、實際輸出、測試紀錄及版本資訊。

目前尚未執行實驗，沒有實測數據，也不代表使用者已親自完成實作。代表作適合度暫評中高：與計概、資料庫及 MIS 資訊安全關聯高，基本驗證只需本機 PostgreSQL。建議放在自主學習與專業作品集——資料庫與資訊安全，待完成驗證後再作為實證作品。

