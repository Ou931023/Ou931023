---
title: "兩筆交易都成功，為什麼企業規則仍被破壞？從 Write Skew 到 PostgreSQL Serializable"
date: 2027-01-01
slug: write-skew-transaction-isolation
seo_title: "Write Skew 是什麼？PostgreSQL 交易隔離與企業資料一致性"
description: "以值班排程案例理解 MVCC、Snapshot Isolation、Write Skew、Serializable 與企業內部控制。"
categories: [MIS, Computer Science, Database]
tags: [ACID, MVCC, Write Skew, Serializable, PostgreSQL, Concurrency]
---

# 兩筆交易都成功，為什麼企業規則仍被破壞？從 Write Skew 到 PostgreSQL Serializable

## 1. 從值班排程開始

假設企業資訊中心規定每個時段至少一名工程師值班。甲、乙原本都在值班，兩人同時申請離開，各自查到有兩名值班人員，於是分別將自己的狀態改為離線。兩筆交易修改不同資料列，都可能成功，最後卻無人值班。

這不是單純的程式當機，而是併發交易破壞了跨資料列的業務規則。先備知識：SQL、ACID、交易、Race Condition。

## 2. ACID 與 MVCC

Atomicity（原子性）要求交易的資料變更整體成功或撤銷；Consistency（一致性）要求交易維持適用的完整性規則；Isolation（隔離性）處理交易之間的干擾；Durability（持久性）關注已提交結果的保存。資料庫不會自動理解未宣告的企業規則。

MVCC（多版本併發控制）讓不同交易依可見性規則讀取資料版本，減少讀寫互相等待的需求。但讀到一致的快照不代表多筆交易的合併結果必然正確。

## 3. Write Skew：不同資料列也會衝突

| 步驟 | 交易 A | 交易 B |
| --- | --- | --- |
| 1 | 讀到兩人值班 | 讀到兩人值班 |
| 2 | 甲改為離線 | 乙改為離線 |
| 3 | 提交 | 提交 |
| 結果 | 無人值班 | 違反規則 |

此為假設交錯順序。在 PostgreSQL Repeatable Read 下，兩筆交易可依同一初始狀態作出決策，卻更新不同資料列。這類寫入偏斜（Write Skew）不同於 Lost Update（遺失更新）：後者通常涉及同一資料的更新被覆蓋，前者則涉及讀取與寫入之間的相依性。

```mermaid
flowchart LR
 A["A 讀取甲、乙"] --> C["A 更新甲"]
 B["B 讀取甲、乙"] --> D["B 更新乙"]
 C --> E["兩筆提交：無人值班"]
 D --> E
```

若依序執行，第二人應讀到只剩一人值班並拒絕離開，因此上述結果不符合任何合法的序列執行順序。

## 4. 隔離等級的考研重點

以下為 PostgreSQL 行為，而非所有 DBMS 的通用保證。

| 隔離等級 | Dirty Read | Nonrepeatable Read | Phantom Read | Serialization Anomaly |
| --- | --- | --- | --- | --- |
| Read Uncommitted | 無 | 可能 | 可能 | 可能 |
| Read Committed | 無 | 可能 | 可能 | 可能 |
| Repeatable Read | 無 | 無 | 無 | 可能 |
| Serializable | 無 | 無 | 無 | 無 |

PostgreSQL 將 Read Uncommitted 視同 Read Committed；其 Repeatable Read 也防止幻讀，但仍可能發生序列化異常。SQL 標準的最低保證與個別資料庫實作須分開理解。

Serializable 不代表所有交易真的逐筆執行，而是成功提交的結果必須能以某個序列順序解釋。PostgreSQL 使用 Serializable Snapshot Isolation（SSI）監測讀寫相依性，必要時中止交易。應用程式收到 SQLSTATE 40001 時，應重新執行整筆交易，包括業務條件檢查，而非只重送最後一個 UPDATE。

## 5. SQL 驗證提案／待驗證

建立合成值班資料：

```sql
CREATE TABLE duty (
  id integer PRIMARY KEY,
  on_call boolean NOT NULL
);
INSERT INTO duty VALUES (1, true), (2, true);
```

開啟兩個 psql 連線，各自執行：

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM duty WHERE on_call;
```

確認兩邊均讀到 2，再分別執行 A 的 UPDATE duty SET on_call=false WHERE id=1; 與 B 的 UPDATE duty SET on_call=false WHERE id=2;，最後各自 COMMIT。預期兩筆提交後剩餘人數為 0。

重設兩筆資料為 true，將兩邊隔離等級改為 SERIALIZABLE，重複相同交錯操作。預期至少一筆交易因序列化衝突而失敗，成功提交的結果仍有一人值班。重試失敗交易時必須重新讀取人數，若只剩一人則不得離開。上述為依官方文件推導的預期結果，尚未實際執行。

## 6. MIS 決策：如何選擇控制策略？

| 策略 | 優點 | 代價 |
| --- | --- | --- |
| Serializable | 保護複雜交易的序列一致性 | 衝突重試與監測成本 |
| 共用守門資料列鎖 | 集中協調同一業務範圍 | 熱點、等待與鎖競爭 |
| 重新設計資料模型 | 將規則轉化為可直接約束的資料結構 | 遷移與維護成本 |

若採守門鎖，可在 Read Committed 下先鎖定同一時段的守門資料列，再以後續語句重新檢查值班人數；所有修改路徑都須遵守協定。只鎖自己的資料列不足以保護跨列規則。

企業可用規則違反率、成功交易吞吐量、P95 延遲、重試率與人工修復成本衡量策略。假設每萬次申請出現 20 次違規，每次人工修復成本 300 元，則直接修復成本為 6,000 元；若改善後違規為零但增加 1,500 元處理成本，假設其他條件不變，淨節省為 4,500 元。這是教學算例，非企業實測。涉及安全或法規的硬性規則不應只依金錢成本決定是否遵守。

## 7. 自測題

兩個交易各讀到同一部門尚有兩名值班人員，分別修改不同員工狀態，最後均提交。請問這是 Lost Update 還是 Write Skew？如何改善？

答案：Write Skew。兩筆交易並未覆蓋同一資料列，而是依過時的共同條件修改不同資料列，破壞跨列規則。可採 Serializable 並完整重試交易，或設計共同守門鎖與重新檢查流程。單純提高至 PostgreSQL Repeatable Read 不足以排除此異常。

## 8. 結論

企業資訊系統的資料正確性不只是每筆 SQL 成功，更包括多筆交易合併後仍符合業務規則。CS 的隔離等級、快照與相依性分析，能支援 MIS 的內部控制、風險管理及營運成本決策。

## References

- [PostgreSQL 15 — Transaction Isolation](https://www.postgresql.org/docs/15/transaction-iso.html)
- [PostgreSQL 15 — SET TRANSACTION](https://www.postgresql.org/docs/15/sql-set-transaction.html)

## 書審作品集（提案／待驗證）

作品名稱：企業值班排程的併發一致性與內部控制：以 PostgreSQL Write Skew 為例。

針對併發交易可能破壞企業跨資料列規則的問題，設計值班排程與雙連線交易案例，規劃比較不同隔離等級及守門鎖策略的規則違反率、重試成本與延遲，以可重現的驗證流程呈現資料庫設計、系統分析與企業內部控制能力。

先用雙連線重現固定交錯，再以 Python 多連線及同步屏障測試三種策略；每輪重設資料、記錄提交與失敗 SQLSTATE、最終值班人數、重試次數及端到端延遲。保存 SQL、程式、PostgreSQL 版本、原始日誌、CSV 及圖表。建議圖表為各策略違規率與 P95 延遲的比較。尚未執行，無實測成果。建議放在自主學習與專業作品集，完成驗證後列為代表作候選。

## 查重與品質限制

GitHub 搜尋 write skew、transaction isolation、serializable 均未返回結果，目標路徑回傳 404。Notion 指定資料庫搜尋 Write Skew 返回相關 OS 文章，其中 Race Condition／Mutex／Semaphore 與本篇相近，但本篇聚焦跨列資料庫交易異常。WordPress 連接器回報網站停用。尚無法確認是否與既有文章重複。採獨立專題、不使用 Day 編號。官方文件已查閱，算例已核對；SQL 尚未實測，本文不代表使用者親自完成實驗。
