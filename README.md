# VR Puzzle：鑰匙 + 拉桿開門

VR 課程作業。使用 Unity 和 XR Interaction Toolkit 做的小型解謎場景：
**先把鑰匙插進插槽，再拉下拉桿，門就會打開。**

## 環境需求

| 項目 | 版本 |
|---|---|
| Unity Editor | **2023.2.22f1**（請勿用 Unity 6 開啟，會把專案升級） |
| XR Interaction Toolkit | 2.5.4（含 Starter Assets、XR Device Simulator 範例） |
| OpenXR Plugin | 1.10.0 |
| 渲染管線 | Built-in Render Pipeline |

## 檔案說明

```
vrClassActivity/
├── 1133516_1129.unitypackage   ← Week 11：鑰匙 + 拉桿開門
├── 1133516_1203.unitypackage   ← Week 13：歡迎面板、對話系統、NPC
└── TheNewProject/              ← 完整 Unity 專案
    ├── Assets/
    │   ├── Week11/
    │   │   ├── Week11.unity    ← 主要場景
    │   │   └── Materials/      ← 牆、門、地板、拉桿、鑰匙的材質
    │   ├── XRI/LeverDoorTrigger.cs  ← 拉桿開門程式
    │   ├── Sounds/             ← 開門、關門、拉桿音效
    │   ├── Scenes/SampleScene.unity ← 早期練習場景
    │   └── Samples/            ← XR Interaction Toolkit 範例
    ├── Packages/
    └── ProjectSettings/
```

`Library`、`Temp`、`Logs` 等是 Unity 自動產生的資料夾，沒有上傳。第一次開啟專案時 Unity 會自己重建。

## 如何開啟

1. 下載 repo（**Code → Download ZIP**，或 `git clone`）
2. 打開 Unity Hub → **Add → Add project from disk**，選擇 `TheNewProject` 資料夾
3. 編輯器版本選 **2023.2.22f1**
4. 等 Unity 重建完成（第一次約需數分鐘）
5. 在 Project 視窗打開 `Assets/Week11/Week11.unity`，按 **Play**

如果只想要場景內容，也可以在自己的專案中用 **Assets → Import Package → Custom Package** 匯入 `1133516_1129.unitypackage`。

## 玩法

1. 拿起底座上的**黃色鑰匙**
2. 把鑰匙放進半空中的**插槽**（黃色小球），鑰匙會吸附上去
3. 抓住**拉桿**，把離牆較遠的一端往下壓，門打開
4. 把拉桿放回原位後再壓一次，門會關上
5. 拔出鑰匙後，拉桿就無法再開關門

### 沒有 VR 頭盔時（XR Device Simulator）

| 動作 | 按鍵 |
|---|---|
| 移動 | W / A / S / D（Q、E 上下） |
| 轉動視角 | 滑鼠 |
| 切換控制頭盔／手把 | Tab |
| 切換左右手把 | T / Y |
| 抓取（Grip） | 按住 G |

## 運作方式

### 物件

| 物件 | 主要元件 | 功能 |
|---|---|---|
| Key | XR Grab Interactable、Rigidbody | 可以抓取的鑰匙 |
| KeySocket | XR Socket Interactor、Sphere Collider（Is Trigger） | 鑰匙插槽 |
| Lever | XR Grab Interactable、Rigidbody、Hinge Joint、LeverDoorTrigger | 拉桿 |
| DoorHinge / Door | Audio Source | 門的轉軸（DoorHinge）和門板（Door） |

### 鑰匙如何啟動拉桿

`LeverDoorTrigger` 一開始是**停用**的。KeySocket 的事件會控制它：

- **Select Entered**（鑰匙插入）→ `LeverDoorTrigger.enabled = true`
- **Select Exited**（鑰匙拔出）→ `LeverDoorTrigger.enabled = false`

所以拉桿隨時都能抓，但只有插著鑰匙時才會開關門。

### 拉桿如何開門（`LeverDoorTrigger.cs`）

- 每一幀讀取 Hinge Joint 的角度（`leverHinge.angle`）
- 角度小於 `openTriggerAngle`（-5°）時，切換門的開／關：門繞 Y 軸轉 `doorOpenAngle`（120°），並播放開門或關門音效
- 拉桿要回到 `resetAngle`（-2°）以上才會解鎖，避免一次拉動重複觸發
- 拉桿轉動時會播放拉桿音效

### 拉桿的物理設定

| 設定 | 值 | 原因 |
|---|---|---|
| Hinge Joint Axis | (0, 0, 1) | 拉桿繞 Z 軸上下轉動 |
| Hinge Joint Limits | -45° ～ 0° | 只能往下壓 |
| Rigidbody Freeze Position | 全部不勾 | 拉桿繞一端轉動時中心會移動，鎖住位置會讓拉桿轉不動 |
| Rigidbody Freeze Rotation | X、Y | 只允許繞 Z 軸轉 |
| Use Gravity | 關閉 | 避免拉桿自己掉下來觸發開門 |

## Week 13：UI 與 NPC 對話

在 `Assets/Week13/Week13.unity` 加入三個部分（以 `1133516_1203.unitypackage` 提供）：

| 部分 | 物件 | 說明 |
|---|---|---|
| 歡迎面板 | WelcomeCanvas | XR UI Canvas，顯示玩法說明，按 **Got it!** 關閉 |
| 對話系統 | DialogueCanvas + `DialogueManager.cs` | 說話者名稱、逐字打出的對話、Next / Close 按鈕 |
| NPC | NPC（Mixamo 角色） | `NPC_Animator`：Idle ⇄ Talking，用 `IsTalking` 參數切換 |

### 互動方式

- 玩家走到 NPC **2 公尺內**，才會出現 **Talk to the Guide** 按鈕
- 按下後對話框打開、NPC 播放 Talking 動畫，文字逐字顯示
- 文字還在打時按 Next 會直接顯示整句；最後一句按 **Close** 關閉，NPC 回到 Idle
- 對話中走遠，對話會自動關閉

`.unitypackage` 檔案約 84 MB，超過 GitHub 網頁上傳的 25 MB 上限，所以用 `git push` 上傳。

## Week 14：在電腦上玩（Windows 版）

專案可以輸出成 Windows 遊戲，不需要頭盔，用鍵盤滑鼠操作：

| 設定 | 值 |
|---|---|
| Scenes In Build | `Assets/Week13/Week13.unity` |
| XR Plug-in Management（PC 分頁） | 不勾選 OpenXR |
| XR Interaction Toolkit | 勾選 Use XR Device Simulator in scenes，取消 Instantiate In Editor Only |
| Product Name | SYSTEM PUZZLE VR |
| 視窗 | Windowed，1280 × 720 |

輸出位置是專案資料夾裡的 `Build Windows/`（沒有上傳）。要給別人玩時，請壓縮**整個資料夾**，只傳 `.exe` 無法執行。

| 動作 | 按鍵 |
|---|---|
| 轉動視角 | 按住滑鼠右鍵移動 |
| 移動 | W / A / S / D |
| 切換頭部／手把 | Tab |
| 點按鈕（Got it!、Talk to the Guide、Next） | 滑鼠左鍵 |
| 抓鑰匙、拉拉桿 | 按住 G |
| 關閉遊戲 | Alt + F4 |

## 常見問題

- **打開專案出現 Package Manager Error**：大多是用了 Unity 6 開啟。請改用 2023.2.22f1，不要在檔案總管直接雙擊 `.unity` 檔。
- **插了鑰匙、拉了拉桿，門還是不開**：在 Play 模式選 Lever，確認 `Lever Door Trigger` 有打勾，並確認 Rigidbody 沒有勾選 Freeze Position。
- **材質變成粉紅色**：專案使用 Built-in Render Pipeline，材質是 Standard shader，請勿切換到 URP。
