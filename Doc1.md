## 匯出當前Azure中所有資源清單

由於當前許多MOLP、PAYG的使用者需要將資源遷移至CSP時，均會需要針對現有資源評估是否支援「跨訂閱遷移」，

因此以下步驟提供使用者針對「跨訂閱遷移評估」時，可透過匯出Azure現有的Resource清單，以加入進行評估作業。

--------------------------------

Step 1. 登入Azure Portal後，選擇當前訂用帳戶 – 

![GITHUB](https://github.com/MarkChang-Core/Query-Azure-Resource-For-Migration-Assessment/blob/main/image/image1.jpg)<br>

Step 2. 點擊當前需要移轉的訂用帳戶 – 

![GITHUB](https://github.com/MarkChang-Core/Query-Azure-Resource-For-Migration-Assessment/blob/main/image/image2.jpg)<br>

Step 3. 選擇導覽列中的 設定(Setting) > 資源(Resource)，並選擇上方的「建立查詢(Open query)」 – 

![GITHUB](https://github.com/MarkChang-Core/Query-Azure-Resource-For-Migration-Assessment/blob/main/image/image3.jpg)<br>

Step 4. 於Query KQL指令中輸以下指令，並執行 執行查詢(Run query) –

```
Resources
| where subscriptionId =~ "your subscription account ID"   // 限定查詢的訂用帳戶
| extend img = properties.storageProfile.imageReference             // 暫存：VM 建立時使用的映像檔資訊
| extend diskPlan = properties.purchasePlan                         // 暫存：磁碟上的 Marketplace 購買方案
| project
    type,              // 資源類型（例如 microsoft.compute/virtualmachines）
    name,              // 資源名稱
    resourceGroup,     // 所屬資源群組
    location,          // 所在區域（例如 eastus、westus2）
    kind,              // 資源子類別（例如儲存體帳戶的 StorageV2；很多資源沒有這個值）
    skuName  = tostring(sku.name),   // SKU 名稱（例如磁碟 Premium_LRS、公用 IP Standard）
    skuTier  = tostring(sku.tier),   // SKU 層級（例如 Standard、Premium）
    // ── 購買方案：VM 看 plan，磁碟看 properties.purchasePlan ──
    planPublisher = coalesce(tostring(plan.publisher), tostring(diskPlan.publisher)),  // 方案發行商
    planProduct   = coalesce(tostring(plan.product),   tostring(diskPlan.product)),    // 方案產品（對應 Marketplace 的 offer）
    planName      = coalesce(tostring(plan.name),      tostring(diskPlan.name)),       // 方案名稱（對應 Marketplace 的 SKU）
    HasPlan  = iff(isnotempty(plan) or isnotempty(diskPlan), "True", "False"),      // 是否綁定購買方案：True＝有、False＝沒有
    // ── 以下只有 VM 會有值，其他資源為空白 ──
    vmSize       = tostring(properties.hardwareProfile.vmSize),           // VM 規格（例如 Standard_D4s_v5）
    osType       = tostring(properties.storageProfile.osDisk.osType),     // 作業系統類型：Windows／Linux
    securityType = tostring(properties.securityProfile.securityType),     // 安全性類型：TrustedLaunch（受信任啟動）、ConfidentialVM（機密 VM）；空白＝標準
    priority     = tostring(properties.priority),                         // 優先順序：Spot＝Spot VM；Regular 或空白＝一般 VM
    imgPublisher = tostring(img.publisher),      // 映像檔發行商（例如 MicrosoftWindowsServer）
    imgOffer     = tostring(img.offer),          // 映像檔產品（例如 WindowsServer）
    imgSku       = tostring(img.sku),            // 映像檔 SKU（例如 2022-datacenter-azure-edition）
    imgVersion   = tostring(img.exactVersion),   // 映像檔實際版本號
    tags                                         // 資源標籤（JSON 格式）
| order by HasPlan desc, type asc, name asc      // 排序：有購買方案的排前面，再依類型、名稱排序
```

※ 其中 subscriptionId 請更換為當前之訂用帳戶ID <br>
※ Query過程中，若畫面凍結無法繼續時，請重新整理後，再次輸入以下指令<br>

![GITHUB](https://github.com/MarkChang-Core/Query-Azure-Resource-For-Migration-Assessment/blob/main/image/image4.jpg)<br>

Step 5. 完成Query後，請將「格式化結果(Formatted results)」切換為「關閉(off)」後，點選「下載為CSV(Download as CSV)」 -

![GITHUB](https://github.com/MarkChang-Core/Query-Azure-Resource-For-Migration-Assessment/blob/main/image/image5.jpg)<br>

最後，將匯出之 .csv 檔案提供給予CSP，即可協助進行資源跨訂閱遷移的評估，當然也可以透過Microsoft提供的[移動資源清單](https://docs.microsoft.com/zh-tw/azure/azure-resource-manager/management/move-support-resources)進行評估。
