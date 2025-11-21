# 測驗範圍確認 - Microservice API Design

## 📋 測驗資訊

### 主題
**Microservice API Design** - 微服務中 API 設計的原則、模式與實踐

### 目標族群
- **定位**: 資深開發者/架構師候選人
- **要求**: 
  - 具備 microservice 開發經驗
  - 理解 API 設計原理與最佳實踐
  - 能夠指導他人與改善流程

---

## 📚 確認測驗主題摘要

根據檢索內容，以下為 Microservice API Design 的核心知識項目：

### 1. **API 設計基礎** (High Priority)
- OOP 對應規則：類別介面/方法翻譯為 API（路徑模式 /api/{class}/[{id}]:{method}）
- 狀態機驅動設計：先找出狀態、轉移、觸發行為，再決定 API
- 封裝與狀態不可直改：狀態只能由定義好的操作改變，禁止呼叫端直接 CRUD 狀態欄位

### 2. **Contract First/Mock First 設計** (High Priority)
- 先定義合約與可呼叫的 Mock，使前後端/測試/文件並行開發
- OpenAPI（同步操作）+ AsyncAPI（事件驅動）規格化
- 持續維運與版本治理

### 3. **安全性設計** (High Priority)
- 從設計開始：角色/Scope/操作三者對齊定義最小權限與邊界
- 定義 Entity/Action/Authorize/Event 四分面規格
- 避免 Gateway 粒度過粗，需從 API 層級細化授權

### 4. **狀態轉移與原子性** (High Priority)
- 狀態轉移須具原子性（悲觀/樂觀鎖）
- 避免競態導致不一致
- FSM 規則機械化驗證

### 5. **API 規格與實作範例** (Medium Priority)
- Entity/Action/Authorize/Event 模型完整描述 API 規格與責任
- 角色與 Scope 設計：從角色職責推導 Scope，避免過粗
- API Gateway 的核心職能：轉發、聚合、快取、認證/授權、日誌
- SDK 封裝降低使用門檻，提升整合體驗一致性

### 6. **事件與非同步設計** (Medium Priority)
- 事件類型/Payload/Subscribe 定義
- Webhook 或 MQ 訂閱實作
- action-executing/executed/state-changed 等事件時機

### 7. **微服務化策略** (Medium Priority)
- 漸進式拆分：先內嵌 → 共用函式庫 → 獨立服務
- 模組化到服務化的演進
- 降低改動風險與成本

### 8. **跨服務通訊與一致性** (Medium Priority)
- 同步 REST + 非同步 MQ 混合
- Service Discovery 機制
- 2PC 或補償性交易

### 9. **資料設計與隱私** (Medium Priority)
- NoSQL 心態設計 Entity：以資源為中心，避免過度正規化
- 安全資料取用範式：提供遮蔽資料/統計資料接口，僅取最小必要資訊

---

## ✅ 確認清單

請勾選以下項目以確認測驗主題與範圍：

### 主題確認
- [X] ✓ API 設計基礎與 OOP 對應
- [X] ✓ 狀態機驅動的 API 設計
- [X] ✓ Contract First 與 Mock First 模式
- [ ] ✓ 安全性設計（認證、授權、權限邊界）
- [ ] ✓ API 規格化（OpenAPI/AsyncAPI）
- [ ] ✓ 事件驅動與非同步通訊
- [ ] ✓ Service Discovery 與 API Gateway
- [ ] ✓ 微服務化策略與漸進重構

### 測驗方法與目標
- [X] ✓ **選擇題**: 快速篩選對基礎概念的理解（約 40%）
- [X] ✓ **簡答題**: 確認設計思路與決策依據（約 40%）
- [X] ✓ **實作題**: 評估實戰能力（API 設計與規格化）（約 20%）

### 測驗規模
請選擇測驗規模：
- [ ] **輕量**: 10 選擇題 + 2 簡答題 + 1 實作題（30 分鐘）
- [X] **標準**: 15 選擇題 + 3 簡答題 + 1 實作題（60 分鐘）
- [ ] **深度**: 20 選擇題 + 4 簡答題 + 2 實作題（90 分鐘）

---

## 📝 下一步

待確認完上述清單後，進行以下步驟：

1. **確認完成** → 執行 B. 測驗前準備 (prepare)
   - 從 FAQ 挑選 top 30 QA
   - 從深度文章挑選 top 10 片段
   - 從解決方案挑選 top 5 實作案例

2. **收集素材** → 執行 C. 考題生成 (generate)
   - 考題（不含答案）
   - 考題+答案（參考與面試官用）
   - 評分標準
   - 答案券分析指引

3. **後續評估** → 執行 D/E. 測驗與評估

---

**建立時間**: 2025-11-21
**狀態**: ⏳ 等待使用者確認
