# 折扣計算的抽象化設計 - 考題與答案

**職位**：資深後端工程師  
**適用對象**：求職者事後參考、面試官對答案評估

---

## 第一部分：選擇題（10 題，每題 5 分）

### 1. 以下哪個選項最準確地描述抽象化（Abstraction）在折扣系統中的作用？

**正確答案**：B

**選項說明**：
- A. 錯誤。隱藏細節的目的不是使系統變得「簡單」，而是讓外部只依賴介面
- **B. 正確。**抽象化的核心是隱藏細節、提取重點，讓主流程只依賴介面
- C. 錯誤。這是分類設計，不是抽象化的定義
- D. 錯誤。性能優化不是抽象化的主要目標

**解釋**：
抽象化在折扣系統中的作用是建立穩定介面邊界。購物車不需要理解各規則的計算過程，只需調用 RuleBase 介面取得折扣結果。這使得新增或修改規則時，主流程保持不變。

**重點提示**：
- 抽象化 ≠ 簡化，而是邊界明確化
- 核心價值：穩定外部依賴、隔離內部變動

---

### 2. 在 RuleBase 抽象化設計中，良好介面的核心價值是什麼？

**正確答案**：B

**選項說明**：
- A. 錯誤。提供過多上下文反而增加耦合
- **B. 正確。**定義最小必要契約，使規則可替換
- C. 錯誤。性能是另一個考量，不是介面設計的核心
- D. 錯誤。參數數量統一並非必要條件

**解釋**：
RuleBase.Process(CartContext) 介面定義了「購物車輸入 → 折扣列表輸出」的最小契約。這個契約足夠穩定，能支持各種差異巨大的規則實作（第二件折、滿額折、配對折等），同時允許實作在內部演算法、資料結構上自由變動。

**重點提示**：
- 最小必要契約：輸入足以描述上下文，輸出清晰表達結果
- 接口穩定性決定外部穩定性

---

### 3. 抽象化與封裝在折扣系統中的關係為何？

**正確答案**：B

**選項說明**：
- A. 錯誤。兩者有區別：抽象化是目標，封裝是手段
- **B. 正確。**抽象化目標，封裝手段
- C. 錯誤。二者各自獨立，同時使用不是必須條件
- D. 錯誤。兩者都是架構設計的橫切面

**解釋**：
- **抽象化**：目標是「隱藏細節，暴露重點」
- **封裝**：手段是「用訪問控制、模組邊界將細節鎖定」

在折扣系統中，RuleBase 通過封裝（private 演算法、protected 中介資料）來實現抽象化目標（只暴露 Process 介面）。

**重點提示**：
- 抽象化 = 設計哲學
- 封裝 = 實現工具
- 兩者配合才能落地

---

### 4. 繼承和多型在折扣系統中如何支持抽象化的目標？

**正確答案**：B

**選項說明**：
- A. 錯誤。繼承不是用來複製代碼的
- **B. 正確。**繼承一般化，多型統一呼叫方式
- C. 錯誤。物件導向語言以外也有類似概念
- D. 錯誤。多型無法消除所有設計缺陷

**解釋**：
- **繼承**：所有規則從 RuleBase 衍生，共享 Process 簽名與中介資料（Priority, ExclusiveTag）
- **多型**：CheckoutProcess 以 RuleBase 型別操作規則集合，無需分辨具體類別

這使得新增規則只需繼承 RuleBase、實作 Process，主流程代碼零改動。

**重點提示**：
- 繼承 = 共通性的一般化
- 多型 = 一致呼叫方式
- 兩者合力支撐可插拔架構

---

### 5. ADT（抽象資料型別）與本文折扣系統設計的關聯是什麼？

**正確答案**：B

**選項說明**：
- A. 錯誤。ADT 與系統設計密切相關
- **B. 正確。**RuleBase 與 CartContext 都是 ADT 實踐
- C. 錯誤。ADT 是通用概念，物件導向語言也廣泛使用
- D. 錯誤。ADT 與資料庫設計沒有直接關係

**解釋**：
ADT 思想是「以抽象方法規範資料操作」：
- **RuleBase**：抽象方法 Process(CartContext) 規範如何輸入輸出
- **CartContext**：抽象方法 GetItems()、GetAppliedDiscounts() 等規範購物車狀態查詢
- **Discount**：抽象方法定義折扣結果的結構

**重點提示**：
- ADT 強調「方法」而非「資料」
- 本系統中，介面和類別都是 ADT 的實踐

---

### 6. 在折扣系統設計中，真正應該被隱藏的「細節」不包括以下哪項？

**正確答案**：C

**選項說明**：
- A. 應該隱藏。規則內部演算法屬於實作細節
- B. 應該隱藏。排他邏輯與權重順序屬於規則策略
- **C. 不應該隱藏。** CheckoutProcess 需要知道規則接收 CartContext 作為輸入
- D. 應該隱藏。資料結構選擇屬於性能優化細節

**解釋**：
好的介面應該讓使用者明確知道：
- **輸入是什麼**：CartContext（購物籃狀態）
- **輸出是什麼**：IEnumerable<Discount>（折扣列表）

但規則內部如何迭代商品、如何分組排序，這些細節應該隱藏。

**重點提示**：
- 隱藏細節的目的是讓使用者只關注「做什麼」，不關注「怎麼做」
- 介面簽名本身是公開的契約，不是細節

---

### 7. 為什麼不能用簡單的參數化（歸納法）來解決折扣問題？

**正確答案**：C

**選項說明**：
- A. 錯誤。參數化不會影響性能
- B. 錯誤。參數化可以支持多線程
- **C. 正確。** 無法應對未知變種，導致維護爆炸
- D. 錯誤。參數化可用於任何開發領域

**解釋**：
歸納法的思想是「從既知規則歸類模板」：
```
if (rule1) apply discount1;
else if (rule2) apply discount2;
...
```

問題在於：
- 新規則不符合模板 → 需要新的 if 分支
- 規則間有衝突 → 需要額外的旗標與嵌套邏輯
- 優先順序變化 → 需要重新排序所有分支
- 結果：旗標滿天飛、維護成本爆炸

抽象化方案（多型 + 介面）則允許每個規則獨立實作，無需改動主流程。

**重點提示**：
- 參數化適合已知變體、變化規律明確的場景
- 面對未知變種、變化無常的場景，需要抽象化設計

---

### 8. RuleBase 的核心價值不包括以下哪項？

**正確答案**：C

**選項說明**：
- A. 包括。RuleBase 定義 Process 簽名與中介資料
- B. 包括。RuleBase 攜帶 Priority、ExclusiveTag 等
- **C. 不包括。** 無法保證性能相同，性能取決於規則內部實作
- D. 包括。CheckoutProcess 只需依賴 RuleBase 型別

**解釋**：
RuleBase 的價值在於「架構穩定性與擴充性」，不是「性能保證」。不同規則的性能差異可能很大（如線性 vs 指數演算法），但只要介面一致，就能無縫替換。

如果有性能要求，應通過測試、監控、演算法優化來解決，而非通過介面保證。

**重點提示**：
- RuleBase 是架構工具，不是性能保證工具
- 設計與性能是分離的考量

---

### 9. 為什麼需要 Discount 物件而不是直接返回折扣金額？

**正確答案**：B

**選項說明**：
- A. 錯誤。「物件導向要求」是泛泛之詞，沒有解釋真實價值
- **B. 正確。** Discount 物件支持透明度、稽核與報表
- C. 錯誤。增加複雜度不是設計目標
- D. 錯誤。稅金計算與 Discount 物件無關

**解釋**：
Discount 物件包含：
- **Rule**：來源規則（便於追蹤哪個規則產生折扣）
- **Products**：命中的商品（便於收據列示、稽核驗證）
- **Amount**：折扣金額

這些資訊支持：
- **運營透明**：收據能清楚列示每項優惠及其對應商品
- **稽核容易**：財務可追蹤每筆折扣的來源與細節
- **除錯便利**：問題排查時可快速定位規則與商品
- **報表分析**：統計各規則的使用率、效果等

簡單返回金額會喪失所有這些信息。

**重點提示**：
- 資料結構設計應考慮下游用途（收據、報表、稽核）
- 透明度與可審計性在金融系統中至關重要

---

### 10. 超市折扣的多樣性（如衛生紙、葡萄、雞蛋塊等）說明了什麼？

**正確答案**：B

**選項說明**：
- A. 錯誤。多樣性正說明 if-else 方案無法勝任
- **B. 正確。** 需要統一介面應對多樣性
- C. 錯誤。折扣是零售業的核心機制
- D. 錯誤。系統完全可以管理，只要設計得當

**解釋**：
超市折扣的多樣性例子：
- **衛生紙(6入便宜100元)**：買滿數量就優惠，是「數量折」
- **葡萄(單粒23/4粒88)**：特定組合優惠，是「組合折」
- **雞蛋塊(145特價/第二件5折)**：特價加上第二件折，是「複合折」
- **飲品滿額折扣**：籃級滿額優惠，是「籃折」
- **跨類別配套**：不同商品搭配優惠，是「配套折」

每種折扣的匹配條件與計算邏輯都不同。若用列舉式 if-else，代碼會爆炸。正確做法是：
1. 定義統一介面（RuleBase）
2. 各規則獨立實作
3. 主流程無差別執行所有規則

**重點提示**：
- 多樣性 = 用抽象化的信號
- 抽象化 = 應對多樣性的方案

---

## 第二部分：簡答題

### 1. 規則層級設計與分組依據（15 分）

**問題**：根據案例中的「滿件折扣」與「配對折扣」，分析它們各自屬於哪一層級、資料範圍是什麼、為什麼應該分開實作而不能統一參數化？

**參考答案**（評卷官對照）：

#### 層級判斷：

- **滿件折扣**（如 BuyMoreBoxes）：**商品層規則**
  - 作用範圍：單一商品或商品集合
  - 條件：檢查商品數量是否超過閾值
  - 結果：直接計算該商品的折扣金額
  - 例：購買衛生紙 ≥6 盒，每盒便宜 X 元

- **配對折扣**（如 Pairing）：**籃級規則**
  - 作用範圍：整籃購物車
  - 條件：檢查是否同時購買了配對商品
  - 結果：對兩個商品都施加折扣，涉及商品間的關聯性
  - 例：購買飲品 + 薯片，兩個都打折

#### 資料範圍差異：

| 維度 | 滿件折扣 | 配對折扣 |
|-----|---------|---------|
| 輸入 | 單商品或其集合 | 整籃購物車 |
| 匹配邏輯 | 數量比較 | 商品組合關係 |
| 結果範圍 | 1 個商品 | 2+ 個商品 |
| 排序需求 | 可選 | 必需（找出配對組合） |
| 聚合需求 | 無 | 有（商品配對聚合） |

#### 為什麼不能統一參數化：

1. **算法差異性**：
   - 滿件折：簡單數值比較 `quantity >= threshold`
   - 配對折：圖論或集合聯合 `for each A in basket { for each B in basket { if matches(A, B) } }`

2. **資料結構選擇**：
   - 滿件折：線性遍歷商品
   - 配對折：需要嵌套遍歷或建構配對矩陣，涉及複雜度選擇

3. **排他邏輯不同**：
   - 滿件折：商品被折扣後，可能被其他規則再折
   - 配對折：配對成功的商品不應被其他配對規則重複計算

4. **參數化的代價**：
   ```
   // 硬編碼兩種規則於同一類別
   if (ruleType == "QuantityBased") {
       foreach (product in items) {
           if (product.quantity >= params["threshold"]) apply discount;
       }
   } else if (ruleType == "Pairing") {
       for (int i = 0; i < items.Count; i++) {
           for (int j = i+1; j < items.Count; j++) {
               if (matches(items[i], items[j])) apply discount to both;
           }
       }
   }
   ```
   - 代碼冗長、邏輯混亂
   - 新增第三種層級規則時，參數無法適應
   - 測試困難：各分支獨立單測，難以組織

5. **分開實作的優勢**：
   ```csharp
   public abstract class RuleBase {
       public abstract IEnumerable<Discount> Process(CartContext cart);
   }
   
   public class BuyMoreBoxes : RuleBase {
       public override IEnumerable<Discount> Process(CartContext cart) {
           // 只處理單商品邏輯
       }
   }
   
   public class Pairing : RuleBase {
       public override IEnumerable<Discount> Process(CartContext cart) {
           // 只處理配對邏輯
       }
   }
   ```
   - 各規則專注於自己的邏輯
   - 測試簡潔：各規則單獨 mock 與驗證
   - 擴充容易：新規則無需修改既有代碼
   - 維護清晰：改動一個規則不影響他人

---

### 2. 階層式抽象設計與擴充能力（18 分）

**問題**：請設計一個簡單的折扣規則層級體系，包含至少 2 層中層分類，並舉例說明 3 種具體規則應落在哪一層，以及為什麼？

**參考答案**（評卷官對照）：

#### 層級體系設計：

```
┌─ RuleBase (頂層抽象)
│
├─ SingleProductRule (中層分類 1：商品層規則)
│  ├─ BuyMoreBoxes（買滿 N 件打折）
│  ├─ SpecialPrice（特價標記）
│  └─ SecondItemDiscount（第二件折）
│
├─ CartAggregateRule (中層分類 2：籃級聚合規則)
│  ├─ TotalAmountDiscount（滿額折扣）
│  ├─ Pairing（配對折）
│  └─ CrossCategoryBundle（跨類別配套）
│
└─ ContextualRule (中層分類 3：上下文規則，可選)
   ├─ MembershipBonus（會員等級加成）
   └─ LimitedTimePromotion（限時搶購）
```

#### 中層分類定義：

**1. SingleProductRule**
```csharp
public abstract class SingleProductRule : RuleBase {
    protected virtual decimal CalculateDiscount(Product product) {
        // 各規則實作單個商品的折扣邏輯
    }
    
    public override IEnumerable<Discount> Process(CartContext cart) {
        var discounts = new List<Discount>();
        foreach (var product in cart.PurchasedItems) {
            var amount = CalculateDiscount(product);
            if (amount > 0) {
                discounts.Add(new Discount { 
                    Rule = this.GetType().Name,
                    Products = new[] { product },
                    Amount = amount 
                });
            }
        }
        return discounts;
    }
}
```

**2. CartAggregateRule**
```csharp
public abstract class CartAggregateRule : RuleBase {
    protected virtual bool IsEligible(CartContext cart) {
        // 籃級條件檢查
    }
    
    protected abstract IEnumerable<Discount> CalculateDiscounts(CartContext cart);
    
    public override IEnumerable<Discount> Process(CartContext cart) {
        if (IsEligible(cart)) {
            return CalculateDiscounts(cart);
        }
        return Enumerable.Empty<Discount>();
    }
}
```

#### 三個具體規則的分類與理由：

**規則 1：BuyMoreBoxes（買滿 N 件打折）**
- **所屬層級**：SingleProductRule（商品層）
- **理由**：
  - 作用範圍：單個商品
  - 檢查邏輯：只需檢查該商品的購買數量
  - 計算方式：`discount = unit_price * quantity_discount_rate`
  - 無需涉及其他商品或籃級聚合
  - 例：衛生紙買 ≥6 盒，每盒便宜 $10

**規則 2：TotalAmountDiscount（滿額折扣）**
- **所屬層級**：CartAggregateRule（籃級）
- **理由**：
  - 作用範圍：整籃購物車
  - 檢查邏輯：需聚合所有商品金額後與閾值比較
  - 計算方式：`discount = basket_total * discount_rate if basket_total >= threshold`
  - 涉及籃級聚合與商品間相互依賴
  - 例：購物籃 ≥$599 打 89 折

**規則 3：Pairing（配對折）**
- **所屬層級**：CartAggregateRule（籃級）
- **理由**：
  - 作用範圍：整籃購物車
  - 檢查邏輯：需遍歷商品組合，找出滿足配對條件的商品對
  - 計算方式：複雜的商品對聚合與排列
  - 涉及商品間關係判定（購買了 A 也購買了 B）
  - 例：購買飲品 + 薯片，飲品和薯片都各打 8 折

#### 層級設計的優勢：

1. **職責清晰**：
   - SingleProductRule：只關心單商品邏輯
   - CartAggregateRule：只關心籃級聚合邏輯

2. **代碼複用**：
   - 多個單商品規則可複用 SingleProductRule 的遍歷邏輯
   - 多個籃級規則可複用 CartAggregateRule 的聚合框架

3. **易於擴充**：
   - 新增商品層規則：只需繼承 SingleProductRule，實作 CalculateDiscount
   - 新增籃級規則：只需繼承 CartAggregateRule，實作 IsEligible 與 CalculateDiscounts
   - 無需改動頂層 RuleBase 或主流程

4. **測試簡化**：
   - SingleProductRule：單個商品 mock 測試
   - CartAggregateRule：購物籃 mock 測試
   - 各中層規則的單測獨立組織，易於管理

---

### 3. 優先順序與排他邏輯的複雜性（17 分）

**問題**：假設有「滿599元89折」與「第二件5折」兩個規則並行。若購物籃為「商品A(300元) x2 + 商品B(200元)」：

1. 分別計算兩個規則的折扣結果
2. 若同時套用會發生什麼問題？
3. 提出三種解決方案，並評估各自的優缺點

**參考答案**（評卷官對照）：

#### 1. 兩個規則的折扣計算：

**規則 1：滿599元89折**
- 籃級總額：A × 2 + B = 300 × 2 + 200 = 800 元
- 條件判定：800 ≥ 599 → 成立
- 折扣計算：800 × (1 - 0.89) = 800 × 0.11 = **88 元**
- 適用範圍：整籃（A 與 B 都享受折扣）

**規則 2：第二件5折**
- 適用對象：商品 A（購買 2 件）
- 條件判定：A 的購買量 ≥ 2 → 成立
- 折扣計算：第二件以 50% 價格計算，折扣額 = 300 × (1 - 0.5) = 300 × 0.5 = **150 元**
- 適用範圍：僅商品 A 的第二件

#### 2. 同時套用的問題：

**問題 1：雙重折扣（ Double Discount）**
- 商品 A 的兩件都既符合「滿額折」又符合「第二件折」
- 同時套用結果：88 + 150 = **238 元總折扣**
- 顧客視角：結帳應付 = 800 - 238 = 562 元
- 問題：是否允許一個商品同時命中多個規則？

**問題 2：折扣公平性**
- 商品 B 只符合「滿額折」部分折扣：88 × (200 / 800) ≈ 22 元
- 商品 A 符合兩個規則，獲得更多折扣優惠
- 營運視角：是否意圖鼓勵購買 A，還是無意中的漏洞？

**問題 3：優先順序不明**
- 規則執行順序決定結果：
  - 先執行「滿額折」，再執行「第二件折」 → 兩個都生效
  - 先執行「第二件折」，再執行「滿額折」 → 依然兩個都生效
- 無清晰的排他邏輯指導

#### 3. 三種解決方案與評估：

**方案 1：優先順序 + 排他標記（ExclusiveTag）**

```csharp
// 定義規則
public class TotalDiscount89 : RuleBase {
    public Priority = 1;  // 優先執行
    public ExclusiveTag = "discount_exclusive";
}

public class SecondItemDiscount : RuleBase {
    public Priority = 2;  // 後執行
    public ExclusiveTag = "discount_exclusive";  // 同 Tag 時互斥
}

// 主流程邏輯
public CalculationResult Checkout(Cart cart) {
    var activeRules = rules.OrderBy(r => r.Priority);
    var appliedDiscounts = new List<Discount>();
    var exclusiveTagsUsed = new HashSet<string>();
    
    foreach (var rule in activeRules) {
        if (rule.ExclusiveTag != null && exclusiveTagsUsed.Contains(rule.ExclusiveTag)) {
            continue;  // 跳過，因為該 tag 已被另一個規則使用
        }
        
        var discount = rule.Process(cart);
        if (discount.Any()) {
            appliedDiscounts.AddRange(discount);
            if (rule.ExclusiveTag != null) {
                exclusiveTagsUsed.Add(rule.ExclusiveTag);
            }
        }
    }
    
    return new CalculationResult {
        FinalPrice = cart.TotalPrice - appliedDiscounts.Sum(d => d.Amount),
        AppliedDiscounts = appliedDiscounts
    };
}
```

**結果**：
- 規則 1 (Priority 1)：滿額折 88 元 ✓
- 規則 2 (Priority 2)：因為 ExclusiveTag 已被規則 1 使用，跳過 ✗
- **最終折扣：88 元，結帳 712 元**

**優點**：
- 邏輯清晰：優先順序與排他性明確
- 配置靈活：可通過設定調整優先順序與 Tag 組合
- 控制精細：運營可決定哪些規則互斥

**缺點**：
- 配置複雜：需要事先規劃 ExclusiveTag 與優先順序
- 靈活性限制：同 Tag 的規則完全互斥，無法同時套用但限制折扣額度
- 維護成本：新增規則時需確保 Tag 配置不衝突

---

**方案 2：最大折扣策略（Best Discount）**

```csharp
public CalculationResult Checkout(Cart cart) {
    var possibleOutcomes = new List<CalculationResult>();
    
    // 計算各個規則單獨套用的結果
    foreach (var rule in rules) {
        var discount = rule.Process(cart);
        possibleOutcomes.Add(new CalculationResult {
            FinalPrice = cart.TotalPrice - discount.Sum(d => d.Amount),
            AppliedDiscounts = new[] { discount }
        });
    }
    
    // 計算所有規則組合的結果
    for (int i = 0; i < rules.Count; i++) {
        for (int j = i+1; j < rules.Count; j++) {
            var discount1 = rules[i].Process(cart);
            var discount2 = rules[j].Process(cart);
            possibleOutcomes.Add(new CalculationResult {
                FinalPrice = cart.TotalPrice - (discount1.Sum(d => d.Amount) + discount2.Sum(d => d.Amount)),
                AppliedDiscounts = discount1.Concat(discount2)
            });
        }
    }
    
    // 返回結帳價格最低的方案（顧客最優）
    return possibleOutcomes.OrderBy(r => r.FinalPrice).First();
}
```

**結果**：
- 只套用「滿額折」：712 元（折 88）
- 只套用「第二件折」：650 元（折 150）
- 同時套用：562 元（折 238）← **最優**
- **最終選擇：同時套用，結帳 562 元**

**優點**：
- 顧客最優：自動選擇對顧客最有利的方案
- 無配置：無需手動設定優先順序與互斥規則
- 靈活應變：新增規則時自動納入組合計算

**缺點**：
- 計算成本高：規則數量 N 時，需計算 2^N 個組合
- 運營不可預測：無法事先知道會套用哪些規則
- 折扣過度：可能導致意外的過度折扣（如例中 238 元）
- 財務風險：難以控制平均折扣率

---

**方案 3：分層累加 + 金額上限（Tiered Stacking with Cap）**

```csharp
public CalculationResult Checkout(Cart cart) {
    var appliedDiscounts = new List<Discount>();
    var maxTotalDiscount = cart.TotalPrice * 0.2m;  // 限制最大折扣為原價 20%
    var currentTotalDiscount = 0m;
    
    // 按優先順序執行規則，累加折扣但遵守上限
    foreach (var rule in rules.OrderBy(r => r.Priority)) {
        var discount = rule.Process(cart);
        var discountAmount = discount.Sum(d => d.Amount);
        
        if (currentTotalDiscount + discountAmount <= maxTotalDiscount) {
            appliedDiscounts.AddRange(discount);
            currentTotalDiscount += discountAmount;
        } else {
            // 部分納入，直到達到上限
            var remainingCap = maxTotalDiscount - currentTotalDiscount;
            var proportionalDiscount = discountAmount > 0 ? 
                discount.Select(d => new Discount { 
                    Rule = d.Rule,
                    Products = d.Products,
                    Amount = d.Amount * (remainingCap / discountAmount)
                }) : Enumerable.Empty<Discount>();
            
            appliedDiscounts.AddRange(proportionalDiscount);
            currentTotalDiscount = maxTotalDiscount;
            break;  // 達到上限，停止處理後續規則
        }
    }
    
    return new CalculationResult {
        FinalPrice = cart.TotalPrice - currentTotalDiscount,
        AppliedDiscounts = appliedDiscounts
    };
}
```

**結果**：
- 原價：800 元
- 最大折扣上限：800 × 0.2 = 160 元
- 規則 1（Priority 1）：88 元 ✓
- 規則 2（Priority 2）：150 元，但只能用 160 - 88 = 72 元 (部分)
- **最終折扣：88 + 72 = 160 元，結帳 640 元**

**優點**：
- 可預測性：折扣率上限明確（例中 20%）
- 多規則支持：允許多規則累加，但控制總額
- 運營友善：易於規劃平均折扣率與利潤率

**缺點**：
- 規則設計複雜：需要決定上限值與分配策略
- 顧客體驗：部分規則只能部分套用，可能引起困惑
- 計算邏輯複雜：分配邏輯（proportional？equal？first-come-first-served？）需仔細設計

---

#### 方案對比表：

| 維度 | 方案 1：優先順序 + 排他 | 方案 2：最大折扣 | 方案 3：分層累加 + 上限 |
|-----|----------------------|-----------------|---------------------|
| **邏輯清晰度** | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **配置複雜度** | 高 | 無 | 中 |
| **計算成本** | 低 | 高（指數) | 中 |
| **顧客友善度** | 中 | 高 | 中 |
| **運營可控性** | ⭐⭐⭐⭐ | 低 | ⭐⭐⭐ |
| **適用場景** | 政策明確、規則衝突少 | 規則數少、追求最優 | 規則多、需要可控 |

#### 推薦方案：

對於零售折扣系統，**推薦方案 1（優先順序 + 排他標記）**：
- 折扣政策在運營層面通常是預定義的（而非實時優化的）
- 需要可預測性與可控性（財務對帳、報表分析）
- 系統需要清晰的規則執行順序，便於除錯與溝通
- 排他標記使得運營人員可通過配置文件快速調整策略，無需修改代碼

---

## 評卷建議

### 選擇題評分：
- 每題 5 分，共 50 分
- 全對得分，無部分給分

### 簡答題評分：
參考上述評分標準，關鍵看：
1. **概念理解**：是否正確理解層級設計、優先順序、排他邏輯等
2. **應用能力**：能否將概念應用到具體案例，舉例得當
3. **深度分析**：是否思考了多方面（性能、維護、擴充、風險），論證充分

### 常見誤區：
- 混淆 SingleProductRule 與 CartAggregateRule：前者作用於商品，後者作用於籃級
- 低估「同時套用」的折扣額度：容易遺漏疊加效應
- 忽視優先順序的重要性：認為規則執行順序無關緊要
- 方案設計不夠完整：只提方案名稱，未說明優缺點

---

**資訊來源**：[安德魯的部落格 - 架構面試題 #4](https://columns.chicken-house.net/2020/03/10/interview-abstraction/)
