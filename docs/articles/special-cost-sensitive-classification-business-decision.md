---
title: "AI 模型準確率高達 99%，為什麼企業仍可能做出錯誤決策？"
date: 2026-12-11
slug: cost-sensitive-classification-business-decision
seo_title: "AI 準確率高就好嗎？混淆矩陣、Precision、Recall 與企業決策成本"
description: "透過信用卡詐欺辨識案例，理解分類指標、分類門檻與企業決策成本。"
categories: [MIS, Artificial Intelligence, Data Analytics]
tags: [Machine Learning, Confusion Matrix, Precision, Recall, Cost-Sensitive Learning, DSS]
---

# AI 模型準確率高達 99%，為什麼企業仍可能做出錯誤決策？

## 1. 從信用卡交易風險開始

假設一家銀行希望利用人工智慧辨識異常信用卡交易。在一萬筆交易中，只有一百筆是真正的詐欺交易。如果模型將所有交易都判定為正常，仍可得到 99% 的 Accuracy（準確率），然而真正的詐欺交易一筆都沒有被辨識出來。當資料類別分布不均衡時，只看 Accuracy 可能造成嚴重的決策偏差。

先備知識：監督式學習、二元分類、基本機率與企業決策支援系統。

## 2. Confusion Matrix：混淆矩陣

以詐欺交易為正類：

| 實際情況 | 預測詐欺 | 預測正常 |
| --- | ---: | ---: |
| 實際詐欺 | TP：80 | FN：20 |
| 實際正常 | FP：120 | TN：9780 |

以上是人工設定的教學數據，不是銀行實際交易紀錄或模型實測結果。

TP 表示成功辨識詐欺；TN 表示正確辨識正常交易；FP 表示將正常交易誤判為詐欺；FN 表示漏掉真正的詐欺交易。對銀行而言，FP 可能增加人工審查工作量及顧客交易受阻的機會，而 FN 可能造成財務損失。

## 3. Accuracy、Precision、Recall 與 F1-score

| 指標 | 公式 | 本例結果 |
| --- | --- | ---: |
| Accuracy | (TP+TN)/全部樣本 | 98.6% |
| Precision | TP/(TP+FP) | 40% |
| Recall | TP/(TP+FN) | 80% |
| F1-score | 2PR/(P+R) | 53.33% |

Precision 關注被判定為詐欺的交易中有多少是真的詐欺；Recall 關注所有真正的詐欺交易中有多少成功被找出來。可以把 Precision 想成警報的可信程度，把 Recall 想成警報的涵蓋能力。

F1-score 是 Precision 與 Recall 的調和平均數，能同時反映兩項指標，但不直接代表企業財務效益。此模型 Accuracy 比全部判定正常的模型更低，卻能找出八成詐欺交易。

## 4. Classification Threshold：分類門檻

許多分類模型會輸出正類預測分數，企業再透過 Threshold 決定是否將交易標記為高風險。例如分數大於或等於 0.5 時送交審查，但 0.5 並不是所有情境下的最佳門檻。

對固定分數而言，降低門檻會使 Recall 提高或維持，也可能增加 False Positive；提高門檻可能減少誤報，卻漏掉更多真正的詐欺交易。因此模型訓練與決策門檻選擇應視為兩項不同工作。預測分數也不一定是經過良好校準的真實機率。

## 5. 從模型評估轉向企業成本分析

假設每漏掉一筆詐欺交易成本為 5000 元，每誤報一筆正常交易成本為 100 元。簡化錯誤成本函數：

Total Cost = 5000 × FN + 100 × FP

| 指標 | 全部判定正常 | 模型 A | 模型 B |
| --- | ---: | ---: | ---: |
| TP | 0 | 80 | 95 |
| FN | 100 | 20 | 5 |
| FP | 0 | 120 | 500 |
| TN | 9900 | 9780 | 9400 |
| Accuracy | 99% | 98.6% | 94.95% |
| Recall | 0% | 80% | 95% |
| 錯誤成本（元） | 500000 | 112000 | 75000 |

以上是教學假設與算術推導，並非模型訓練或實驗結果。模型 B 的 Accuracy 最低，但在指定成本假設下，錯誤成本反而最低。如果人工審查部門沒有足夠人力處理 595 筆警報，或者誤報會造成更高顧客流失成本，就必須重新評估門檻與模型。此成本函數未包含正確分類成本、審查成本及交易金額差異，正式決策需另行估計。

## 6. MIS 管理觀點：AI 導入不只是追求模型分數

| 管理構面 | 可衡量指標 |
| --- | --- |
| 財務效益 | 預期錯誤成本、避免損失金額 |
| 營運效率 | 人工審查量、平均處理時間 |
| 顧客關係 | 正常交易誤報率、申訴量 |
| 風險管理 | 詐欺漏報率、模型漂移 |
| 資訊治理 | 決策紀錄、模型版本及責任分工 |

企業還需考慮資料分布改變、模型公平性、個人資料保護與人工覆核機制。例如低風險交易直接放行、中風險交易交由人工審查、高風險交易進行額外身分驗證，而不是讓 AI 直接決定所有交易結果。

CS 負責建立分類模型與評估方法，MIS 則將模型輸出轉換成符合企業目標、資源限制與治理要求的決策流程。

## 7. 考研自測題

某企業利用 AI 辨識異常交易，測試結果為 TP=90、FP=30、FN=10、TN=870。請計算 Accuracy、Precision、Recall 與 F1-score，並說明為什麼不能單憑 Accuracy 決定是否導入模型。

**參考答案：** Accuracy=960/1000=96%；Precision=90/120=75%；Recall=90/100=90%；F1-score=81.82%。

Accuracy 無法完整呈現不同錯誤類型的管理成本。企業應依漏報損失、誤報成本、人工審查容量及業務風險選擇適當門檻，並透過獨立測試資料驗證效益。

答題架構：名詞定義 → 指標計算 → 企業應用 → 風險與配套。

## 8. 結論

AI 模型的價值不只是提高準確率，而是協助企業做出更有效且可控制風險的決策。混淆矩陣讓管理者了解錯誤類型，Precision 與 Recall 呈現分類取捨，成本函數則將技術指標連結到企業營運效益。值得導入的模型應在統計表現、管理成本、營運限制與資訊治理之間取得適當平衡。

## References（官方文件，尚未即時連線複核）

- [Scikit-learn — Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Scikit-learn — Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html)
- [Google Machine Learning Crash Course — Classification](https://developers.google.com/machine-learning/crash-course/classification)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## 書審作品集規劃（提案／待驗證）

**作品名稱：** 從模型準確率到企業決策成本：以成本敏感分類分析金融交易風險。

針對不平衡交易資料可能使模型準確率失真的問題，提出混淆矩陣與成本敏感分類分析方法，規劃比較不同分類門檻下的漏報、誤報及營運成本，並納入人工審查容量限制，以可重現實驗呈現機器學習、量化分析與企業決策整合能力。

使用 Python、Pandas、Scikit-learn 與 Matplotlib，產生一萬筆合成交易資料，約 1% 為正類，固定亂數種子建立 Logistic Regression 模型。

1. 分層切分訓練集、驗證集及測試集。
2. 在訓練集建立模型。
3. 在驗證集比較不同門檻的 Precision、Recall、F1-score 與錯誤成本。
4. 設定不同誤報及漏報成本比例，進行敏感度分析。
5. 加入人工審查容量限制，選擇符合限制的候選門檻。
6. 固定門檻後，以獨立測試集進行最終評估，避免利用測試資料反覆調整模型。

圖表構想：分類門檻與錯誤成本曲線、Precision-Recall Curve、混淆矩陣。保存程式、套件版本、亂數種子、資料切分方式、原始 CSV、測試結果及圖表。

實驗尚未執行；文章數字均為教學案例，不代表真實金融資料或模型效能，也不代表使用者已親自完成實作。建議列為書審自主學習與專業作品集的優先候選，完成實驗後再作為實證代表作。

## 發布限制

目標檔案已檢查；完整跨平台查重及來源即時複核尚未完成，尚無法確認是否與既有文章重複。
