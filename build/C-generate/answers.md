# C-1. 考題答案與評分指引

## 第一部分：選擇題答案

### 基礎題組答案

| 題號 | 答案 | 題目概要 | 知識點 | 常見誤解 |
|------|------|---------|--------|----------|
| Q1 | C | 微服務核心特性 | 異質性與獨立部署 | 誤認為需要統一技術棧 |
| Q2 | A | OOP 映射 | API 資源與類別 | 混淆狀態與資源概念 |
| Q3 | A | API/SDK 邊界 | 外部合約 vs 實作 | 認為二者相同 |
| Q4 | B | 跨服務認證 | JWT Token 安全模式 | 依賴網路層安全 |

---

### 中級題組答案

| 題號 | 答案 | 題目概要 | 知識點 | 常見誤解 |
|------|------|---------|--------|----------|
| Q5 | B | FSM 在 API 的作用 | 狀態轉移清晰性 | 混淆性能優化 |
| Q6 | B | 四面向規格 Authorize | Role/Scope 定義 | 混淆身份驗證層 |
| Q7 | B | FSM 並行控制 | 原子性與狀態一致 | 認為需要完全同步 |
| Q8 | B | Repository + FSM | 封裝與狀態一致性 | 認為完全消除風險 |

---

### 進階題組答案

| 題號 | 答案 | 題目概要 | 知識點 | 常見誤解 |
|------|------|---------|--------|----------|
| Q9 | B | API First 優勢 | 合約優先設計 | 混淆容器優化 |
| Q10 | C | Service Discovery | API 設計與基礎設施 | 認為無關 |

---

## 第二部分：簡答題評分指引

### S1: 狀態機設計 - 評分細則

**完美答案範例**（10 分）：

**狀態定義**：
- Empty (空購物車)
- Active (活躍購物車，有商品)
- Checkout (結帳中)
- Completed (已完成)
- Abandoned (已放棄)

**有效轉移**：
- Empty → Active (加入商品)
- Active → Active (修改商品數量)
- Active → Checkout (開始結帳)
- Checkout → Completed (支付成功)
- Checkout → Active (取消結帳)
- Active → Abandoned (超時)

**不允許的轉移與理由**：
- Completed → Active：已完成的訂單不能再修改
- Completed → Abandoned：已完成的訂單應該保留記錄
- Empty → Checkout：空購物車無法結帳

**評分細則**：

| 分數 | 標準 |
|------|------|
| 10 分 | 狀態至少 5 個，轉移至少 6 個，理由充分且完整 |
| 8-9 分 | 狀態 4 個，轉移 5 個，理由清晰但不完整 |
| 6-7 分 | 狀態 3 個，轉移 4 個，基本合理但理由不足 |
| 4-5 分 | 狀態 3 個，轉移 4 個，但有邏輯誤差 |
| 2-3 分 | 狀態或轉移不完整，明顯邏輯問題 |
| 0-1 分 | 幾乎沒有有效內容 |

---

### S2: API 安全設計 - 評分細則

**完美答案範例**（10 分）：

**Authorize 層**：
```
只有以下角色可以取消訂單：
1. 訂單所有者 (Scope: order:cancel:own)
2. 訂單服務的 Admin (Scope: order:cancel:all)
3. Customer Service 代理 (Scope: order:cancel:on_behalf)

每個操作需要驗證:
- 使用者身份 (JWT Token 中的 Sub)
- 訂單所有權 (取消人 ID = 訂單建立者 ID)
- 操作權限 (Scope 檢查)
```

**Event 設計**：
```
取消訂單後應該發出以下事件:
1. OrderCancelled (訂單服務內部)
   - 通知: 訂單狀態更新
   - Subscribers: 報表系統、審計日誌

2. PaymentRefundRequired (支付服務)
   - 觸發退款流程
   - 包含: OrderId, Amount, Reason

3. InventoryReleased (庫存服務)
   - 釋放預留的庫存
   - 包含: OrderId, Items[]

4. UserNotified (會員服務)
   - 通知會員取消完成
   - 包含: UserId, OrderId, CancelReason
```

**服務交互**：
```
同步操作:
1. 驗證訂單存在且可以取消 (訂單服務)
2. 檢查支付狀態 (與支付服務同步確認)

異步操作:
1. 發布 OrderCancelled 事件
2. 支付服務訂閱事件，執行退款
3. 庫存服務訂閱事件，釋放庫存
4. 會員服務訂閱事件，發送通知

失敗回滾:
- 如果支付退款失敗，發布 RefundFailed 事件
- 訂單保持為「取消中」狀態
- 系統管理員介入
```

**評分細則**：

| 項目 | 3 分 | 2 分 | 1 分 | 0 分 |
|-----|------|------|------|------|
| Authorize | 3 個以上 Role/Scope，驗證邏輯完整 | 2 個 Role，邏輯基本 | 1 個 Role 或邏輯不完整 | 沒有或完全錯誤 |
| Event | 4+ 個事件，考慮跨服務影響 | 3 個事件，基本考慮 | 1-2 個事件或邏輯不當 | 沒有或完全錯誤 |
| 交互 | 同步+非同步，考慮失敗 | 同步或非同步，基本完整 | 單向或邏輯不完整 | 沒有或完全錯誤 |
| 安全 | 考慮權限驗證、所有權檢查、事件順序 | 考慮權限或所有權 | 只有基本考慮 | 沒有安全考量 |

---

### S3: 微服務分解策略 - 評分細則

**完美答案範例**（10 分）：

**服務邊界**：
```
推薦分解:

1. Order Service
   - 職責: 訂單建立、查詢、狀態管理
   - 為什麼: 核心業務流程，獨立的生命週期
   - 依賴: User, Inventory, Payment

2. Inventory Service
   - 職責: 庫存查詢、預留、扣減
   - 為什麼: 與訂單邏輯正交，可獨立擴展
   - 依賴: Product 資料 (可共享或獨立)

3. User Management Service
   - 職責: 會員信息、身份驗證、授權
   - 為什麼: 跨多個服務的共享需求
   - 依賴: 無

4. Payment Service
   - 職責: 支付處理、交易記錄、退款
   - 為什麼: 涉及財務，需要嚴格的事務性
   - 依賴: User, Order

5. Reporting & Analytics Service (分離)
   - 職責: 報表生成、資料分析
   - 為什麼: 非同步需求，不影響核心業務
   - 依賴: 所有服務的事件流
   - 部署: 可以獨立部署，無影響

為什麼不合併:
- Order + Inventory: 雖然相關，但獨立擴展性更好
- User + Payment: 雖然都涉及安全，但職責不同
- Reporting + 其他: 分析是異步需求，合併會拖累主流程
```

**通訊方式**：
```
同步 (REST/gRPC):
- Order → User (驗證使用者)
- Order → Inventory (檢查庫存)
- Order → Payment (查詢支付狀態)

非同步 (事件驅動):
- Order 發布 OrderCreated → Inventory 監聽並預留
- Payment 發布 PaymentCompleted → Order 監聽更新狀態
- Order 發布 OrderCompleted → Reporting 監聽並累積
- 所有服務發布事件 → Reporting 監聽

優勢:
- 同步用於需要即時反饋的操作
- 非同步用於最終一致性和解耦
- Reporting 完全非同步，不影響主流程
```

**評分細則**：

| 項目 | 3 分 | 2 分 | 1 分 | 0 分 |
|-----|------|------|------|------|
| 邊界 | 4+ 個服務，業務責任清晰 | 3 個服務，基本正確 | 2 個服務或邏輯欠佳 | <2 個或完全錯誤 |
| 通訊 | 同步+非同步混搭，合理 | 只有一種或基本合理 | 邏輯有疑慮 | 完全錯誤 |
| 分析 | 充分說明分合理由 | 基本說明 | 簡述原因 | 沒有說明 |
| 考量 | 考慮擴展性、部署獨立性 | 考慮其中一項 | 沒有明確考慮 | 沒有考慮 |

---

## 第三部分：設計題評分指引

### D1: 會員狀態機 - 評分細則

**狀態定義 (4 分)**

✅ 完美回答：
```
狀態:
1. Free (初始態)
   - 描述: 新註冊會員，無付費享受
   - 可用功能: 有限內容訪問

2. Premium (付費態)
   - 描述: 按月或按年付費會員
   - 可用功能: 全部內容訪問

3. VIP (高級態)
   - 描述: 付費額度達到特定金額
   - 可用功能: 全部內容 + 優先支持

4. Paused (暫停態)
   - 描述: 會員主動或因逾期暫停
   - 可用功能: 只讀訪問

5. Cancelled (終止態)
   - 描述: 會員取消，不可逆
   - 可用功能: 無 (歷史數據保留)
```

評分標準：
- 4 分: 5+ 狀態，描述清晰，初始/終止態明確
- 3 分: 4-5 狀態，描述基本
- 2 分: 3-4 狀態，描述不完整
- 1 分: <3 狀態或描述不清
- 0 分: 沒有或完全錯誤

---

**四面向規格 - 升級會員 (5 分)**

✅ 完美回答：
```
Entity (實體):
- 會員帳戶 (Account)
  - 欄位: UserId, CurrentTier, UpgradeDate, Balance
  - 版本: Account v2.1

Action (操作):
- UpgradeMembership
  - 輸入: UserId, TargetTier, PaymentMethod
  - 輸出: NewMembership, EffectiveDate
  - 前置條件: Current Tier < Target Tier
  - 冪等性: UpgradeTxnId 確保重試安全

Authorize (授權):
- Role.Subscriber: 自己升級自己的會籍
  - Scope: membership:upgrade:own
  - 驗證: JWT sub == UserId

- Role.Admin: 管理員協助升級
  - Scope: membership:upgrade:any
  - 驗證: Admin role in token

- 不允許: 已 Cancelled 的會員升級

Event (事件):
- MembershipUpgradeRequested
  - 發布者: MembershipService
  - 消費者: BillingService, NotificationService, AnalyticsService
  - 內容: UserId, OldTier, NewTier, UpgradeDate

- PaymentProcessed
  - 來自: PaymentService
  - 影響: 訂單確認升級

- MembershipUpgradeCompleted
  - 發布者: MembershipService
  - 消費者: UserService (更新 Profile), ReportingService
  - 內容: UserId, NewTier, EffectiveDate, BenefitsStartDate
```

評分標準：
- 5 分: 4 個面向完整，邏輯一致，有細節
- 4 分: 4 個面向完整，基本一致
- 3 分: 4 個面向基本，缺少細節
- 2 分: 3 個面向或邏輯有疑慮
- 1 分: <3 個或邏輯不清
- 0 分: 沒有或完全錯誤

---

**並行控制與安全 (5 分)**

✅ 完美回答：
```
重複升級防止:
- 使用 UpgradeTxnId (交易 ID) 去重
- 檢查 LastUpgradeTime，如果相同 TxnId 則返回之前的結果
- 資料庫唯一索引: UNIQUE(UserId, UpgradeTxnId, Timestamp)

同時操作處理:
- 同時升級和暫停: 升級優先 (PreCondition: Current != Paused)
- 同時升級多個等級: 使用分散式鎖 (Redis 或 DB 鎖)
  - 鎖粒度: UserId 級別
  - 超時: 5 秒
  - 重試: 最多 3 次

API 冪等性:
- GET /members/{id}/upgrade: 查詢升級狀態
- POST /members/{id}/upgrade (Idempotent-Key header)
  - 如果相同 Key，返回之前的結果
  - 如果不同 Key，執行新升級

並行事務:
- 狀態轉移必須原子性
- 使用事務：
  BEGIN;
    UPDATE members SET tier = NEW_TIER WHERE id = UserId;
    INSERT INTO upgrade_history (...);
  COMMIT;

安全驗證層級:
1. 身份驗證 (Authentication): JWT Token 驗證
2. 授權檢查 (Authorization): Scope 檢查
3. 業務邏輯驗證: 前置條件檢查
4. 資料一致性: 樂觀鎖或版本號
```

評分標準：
- 5 分: 重複防止、並行控制、冪等性、安全 都有完整方案
- 4 分: 4 項中 3 項完整
- 3 分: 4 項中 2 項完整
- 2 分: 4 項中 1 項或方案不完善
- 1 分: 只有基本想法
- 0 分: 沒有或完全錯誤

---

**跨服務集成 (3 分)**

✅ 完美回答：
```
需要通知的服務:
1. BillingService: 計費調整
2. NotificationService: 傳送升級確認
3. UserService: 更新會員資料
4. AnalyticsService: 記錄升級事件
5. ReportingService: 累積升級統計

事件驅動 vs 同步呼叫:

同步 (REST/gRPC):
- MembershipService → PaymentService: 驗證支付額度
- 理由: 需要即時反饋，失敗要立即通知

非同步 (事件):
- MembershipService 發布 MembershipUpgraded
  - BillingService 訂閱: 調整账單
  - NotificationService 訂閱: 發送通知
  - AnalyticsService 訂閱: 記錄事件
  - 理由: 這些操作相對獨立，異步更高效

失敗回滾:
場景 1: 支付失敗
- 狀態保持 Free
- 返回支付失敗 + 重試連結

場景 2: 升級成功但 NotificationService 失敗
- 升級已完成，notification 可重試
- 使用 Event Sourcing 或死信隊列

場景 3: 併發升級和暫停
- 升級鎖定會員，暫停請求失敗並返回
```

評分標準：
- 3 分: 列出 4+ 服務，事件驅動和同步混搭合理，回滾策略清晰
- 2 分: 列出 3+ 服務，基本區分，回滾策略有提到
- 1 分: 列出 2+ 服務或區分不清
- 0 分: 沒有或完全錯誤

---

**程式碼架構 (3 分)**

✅ 完美回答：
```
Repository Pattern 實現:

public class MembershipRepository {
  public async Task<Member> GetMemberAsync(string userId) { }
  
  public async Task<bool> TryUpgradeAsync(
    string userId, 
    MemberTier newTier,
    string txnId) {
    
    using (var tx = await _db.BeginTransactionAsync()) {
      var member = await _db.Members
        .Where(m => m.UserId == userId)
        .ForUpdate()  // 分散式鎖
        .FirstAsync();
      
      // 檢查前置條件
      if (member.Status == MemberStatus.Cancelled) return false;
      if (member.Tier >= newTier) return false;
      
      // 更新狀態
      member.Tier = newTier;
      member.UpgradedAt = DateTime.UtcNow;
      
      // 記錄審計
      await _auditLog.LogAsync(new UpgradeRecord {
        UserId = userId,
        OldTier = ...,
        NewTier = newTier,
        TxnId = txnId
      });
      
      await tx.CommitAsync();
      return true;
    }
  }
}

使用 ForUpdate() 鎖確保原子性
```

**設計決策與理由**：
```
決策 1: 使用事件驅動非同步升級通知
- 理由: 提高系統解耦性，提升整體吞吐量
- 代價: 最終一致性，需要死信隊列處理

決策 2: 使用 UpgradeTxnId 去重而非分散式 ID
- 理由: 簡單、可靠，不依賴外部服務
- 代價: 需要應用層配合

決策 3: 分散式鎖粒度為 UserId 而非全局
- 理由: 允許多個使用者並行升級，只序列化單一使用者的操作
- 代價: 需要更細粒度的鎖管理
```

評分標準：
- 3 分: Repository Pattern 清晰，至少 2 個決策有充分理由
- 2 分: Repository Pattern 基本正確，1 個決策有理由
- 1 分: Repository Pattern 不清楚或決策缺乏理由
- 0 分: 沒有或完全錯誤
```

---

## 版本紀錄

- **建立時間**: 2025-11-22
- **狀態**: C-1 答案與評分指引完成
- **包含**: 選擇題答案、簡答題細則、設計題完整評分
- **下一步**: 生成「面試官用分析報表」和「考生學習反饋」

