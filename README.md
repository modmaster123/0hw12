# Gemini Gem 實戰操作手冊與提示詞劇本（Prompts Playbook）

本手冊對應 [gem_instructions.md](./gem_instructions.md) 的「暖杏 Risograph 森林手繪風」視覺規範，提供從建立 **Gemini Gem**、產出基準參考圖、實測 v1 風格漂移（Style Drift），到穩定輸出三件跨用途／跨比例作品與糾偏微調的完整複製貼上指令。

---

## 快速總覽：五色與主角核心鎖定參數

在所有步驟中，確保以下鎖定元素維持完全一致：
- **Gem 名稱**：`暖杏 Risograph 森林手繪風插畫師`
- **五色 Risograph 調色盤**：
  - `#F6EFE2` 暖杏再生紙底色（背景與留白邊距）
  - `#D96B43` 陶土暖杏橘（主色／米栗毛色）
  - `#2B5B57` 深松針藍綠（主對比色／米栗格紋圍巾）
  - `#E5AE49` 芥末琥珀黃（點綴亮色／米栗針織貝雷帽）
  - `#262422` 暖炭黑墨線（手繪輪廓線、邊框與英文手寫文字）
- **固定吉祥物「米栗（Mili）」**：二頭身圓潤可愛小紅狐狸（`#D96B43` 橘紅毛色、`#F6EFE2` 暖杏奶油色雙頰與蓬鬆尾巴尖端、溫柔黑點眼與微笑），**永遠戴著芥末黃針織貝雷帽（`#E5AE49`）與深松針綠格紋／條紋圍巾（`#2B5B57`）**。

---

## Step 0：建立 Gemini Gem 並貼入 v2 定案版指示

1. 開啟 Google Gemini 網頁版，於左側選單點選 **「探索 Gem（Explore Gems）」→「+ 新增 Gem（New Gem）」**。
2. 在 **名稱（Name）** 欄位填入：
   ```text
   暖杏 Risograph 森林手繪風插畫師
   ```
3. 打開 [gem_instructions.md](./gem_instructions.md)，完整複製 **「v2（定案鎖定版 / Locked Production Gemini Gem Instructions）」** 程式碼區塊內的 Markdown 內容，貼入 Gem 的 **「專案指示（Instructions）」** 欄位。
4. 先按下儲存（待 Step 1 產出 `style_reference.png` 後，再回來上傳至知識庫）。

---

## Step 1：產出風格與角色參考圖（`images/style_reference.png`，16:9）

先在一般的 Gemini 圖像生成對話中（或先使用尚未掛載參考圖的 Gem），產出一張高精準度的「角色與風格設定參考表（Character & Style Reference Sheet）」，審核無誤後下載並存為 `images/style_reference.png`。

### 繁體中文提示詞（直接貼給 Gemini）

```text
請生成一張 16:9 橫式的「暖杏 Risograph 森林手繪風」角色與風格設定參考表（Character & Style Reference Sheet）。
背景為帶有細微再生紙纖維顆粒的暖杏奶油色紙張（#F6EFE2），四周保留均勻紙張留白，內側加上一道細緻的手繪暖炭黑（#262422）單線外框。
畫風必須是平面 2D 社論插畫（flat 2D editorial illustration），具備 Risograph 孔版印刷油墨顆粒、細微網點（halftone dots）、輕微 1–2px 套色錯位，以及暖炭黑色鉛筆手繪輪廓線。嚴禁 3D 渲染、立體寫實光影、光滑塑膠質感、純黑 #000000 或純白 #FFFFFF。
畫面左側與中央展示主角小狐狸「MILI THE FOX」的兩個固定姿勢（正面站姿＋側面坐著看書或捧茶杯姿勢）：二頭身圓潤可愛小紅狐狸，陶土暖杏橘（#D96B43）毛色，暖杏奶油色（#F6EFE2）雙頰、胸口與蓬鬆尾巴尖端，溫柔黑點小眼睛與微笑，頭上永遠戴著芥末黃針織貝雷帽（#E5AE49），脖子圍著深松針綠格紋圍巾（#2B5B57）。
畫面右側整齊排列 5 個圓形或方塊狀的 Risograph 印刷色票，並用粗體手寫英文清楚標註色碼：#F6EFE2、#D96B43、#2B5B57、#E5AE49、#262422，上方標題寫「MILI THE FOX · STYLE SHEET」。
```

### 英文鎖定提示詞（備用／高精準度直出用）

```text
16:9 horizontal Character & Style Reference Sheet in Warm Apricot Risograph Woodland Illustration style. Background is warm cream recycled paper (#F6EFE2) with subtle organic paper fiber grain, even outer paper margins, and a thin hand-drawn warm charcoal (#262422) single-line inner border frame. Flat 2D editorial illustration with visible Risograph soy-ink grain, subtle halftone dots, slight 1-2px risograph color misregistration, and warm charcoal (#262422) colored-pencil hand-drawn outlines. Strictly flat 2D print aesthetic; NO 3D rendering, NO glossy shading, NO photorealism, NO pure #000000 black, NO pure #FFFFFF white, NO neon or cyan-purple gradients.
On the left and center, show the mascot "MILI THE FOX" in two poses (front standing pose and cozy side reading pose): a chubby 2-head-tall cute red fox with terracotta orange fur (#D96B43), warm cream cheeks, chest tuft, and fluffy tail tip (#F6EFE2), gentle dot eyes and warm smile, ALWAYS wearing a mustard ochre knitted beret (#E5AE49) and a deep pine teal plaid/striped neck scarf (#2B5B57).
On the right, display 5 neat Risograph ink swatches clearly labeled with bold hand-lettered hex codes: #F6EFE2, #D96B43, #2B5B57, #E5AE49, #262422. Top bold hand-lettered English header: "MILI THE FOX · STYLE SHEET".
```

### 上傳至 Gem 知識庫（Knowledge）步驟

1. 確認生成的圖片符合五色限制、米栗戴著芥末黃貝雷帽與深松針綠格紋圍巾，將圖片下載並命名為 `style_reference.png`，放入本專案 `images/` 資料夾。
2. 回到 **「暖杏 Risograph 森林手繪風插畫師」** 的 Gem 編輯頁面。
3. 在 **「知識（Knowledge）」** 區塊點選 **「新增檔案（Add files）」**，上傳 `images/style_reference.png` 後按 **「更新／儲存（Save）」**。
4. 自此之後，每次在該 Gem 中開啟新對話生成作品時，AI 都會同時參照 `v2 專案指示` 與 `style_reference.png`。

---

## Step 2（加分實測）：以 v1 寬鬆指示產出風格偏移對照圖（`images/v1_drift_example.png`，3:4）

為了保留作業加分項所需的「Style Drift（風格偏移）前後對照實證」，請**另開一個空白一般對話（或暫時貼入 `gem_instructions.md` 中的 v1 初版寬鬆設定）**，不要上傳 `style_reference.png`，也不要加入任何 Hex 色碼、Risograph 材質或貝雷帽／圍巾限制，直接貼入以下寬鬆提示詞並下載存為 `images/v1_drift_example.png`：

```text
請幫我畫一張 3:4 直式的「秋日森林讀書夜（Autumn Forest Reading Night）」活動海報，使用溫暖可愛的手繪童話風格。
主角是一隻可愛的小狐狸在森林裡看書，周圍有秋天的樹葉與溫馨的燈光，整體色調溫馨自然、氣氛夢幻柔和。
海報上請加上英文標題 "FOREST READING NIGHT" 與副標題 "OCT 18 · 18:00"。
```

> 預期觀察到的偏移現象：未鎖定規格時，模型通常會自由發揮出漸層水彩／3D 厚塗光影、過於飽和的橘紫夜色或純白高光、寫實長身比例的狐狸（且未戴貝雷帽與格紋圍巾），以及缺乏固定紙張留白邊框。

---

## Step 3：以 v2 鎖定版 Gem 產出三件跨用途正式作品

進入已設定好 **v2 專案指示 ＋ `style_reference.png` 知識庫** 的 Gemini Gem「暖杏 Risograph 森林手繪風插畫師」，依序輸入以下三組**「Gem 結構化輸入指令」**；若模型需要更明確的繪圖提示，亦可搭配下方的**「備用完整英文鎖定提示詞」**。

---

### 作品一：`images/work1_poster.png`（3:4 直式活動海報）

- **主題**：秋日森林讀書夜活動海報（Autumn Forest Reading Night）
- **畫面文字**：主標 `FOREST READING NIGHT`／副標 `OCT 18 · 18:00`

#### Gem 結構化輸入指令（推薦直接貼入已鎖定的 Gem）

```text
【用途】活動海報（Poster）
【比例】3:4 直式
【主題場景】秋日森林讀書夜：請延續 style_reference.png 的畫風與五色 Risograph 配色，讓戴著芥末黃針織貝雷帽與深松針綠格紋圍巾的米栗（Mili），抱著一本精裝書坐在苔蘚樹樁旁，身旁放著一盞發出暖黃微光的復古提燈，周圍點綴 2 棵簡約深松針綠松樹與幾片落下的秋葉，保留充足暖杏紙張呼吸空間與手繪邊框。
【簡短英文標題文案】上方粗體手寫英文主標 "FOREST READING NIGHT"，下方副標 "OCT 18 · 18:00"。
```

#### 備用完整英文鎖定提示詞

```text
Vertical 3:4 event poster in Warm Apricot Risograph Woodland Illustration style, strictly matching the attached style_reference.png. Warm cream recycled paper background (#F6EFE2) with subtle paper grain, even outer paper margins, and a thin hand-drawn warm charcoal (#262422) single-line inner border frame. Flat 2D editorial illustration with Risograph ink grain, subtle halftone dots, slight 1-2px color misregistration, and #262422 colored-pencil outlines. Strictly 5 colors only: #F6EFE2, #D96B43, #2B5B57, #E5AE49, #262422. NO 3D rendering, NO glossy shading, NO pure black #000000 or pure white #FFFFFF.
Scene with 3-4 clean focal elements and generous breathing room: Mili the chubby 2-head-tall red fox (#D96B43 fur, #F6EFE2 cream cheeks and fluffy tail tip, gentle dot eyes and smile, ALWAYS wearing mustard ochre knitted beret #E5AE49 and deep pine teal plaid scarf #2B5B57) sitting cozily beside a small tree stump reading an open hardcover book, a glowing mustard yellow (#E5AE49) vintage lantern beside Mili, and two minimalist pine trees (#2B5B57) with a few drifting terracotta (#D96B43) autumn leaves.
Top bold hand-lettered English title in #262422: "FOREST READING NIGHT". Bottom clean hand-lettered subtitle: "OCT 18 · 18:00".
```

---

### 作品二：`images/work2_study_card.png`（1:1 方形學習圖卡）

- **主題**：番茄鐘專注法學習圖卡（Pomodoro Focus Method）
- **畫面文字**：主標 `POMODORO METHOD`／三步驟 `01 FOCUS 25M`、`02 BREAK 5M`、`03 REPEAT`

#### Gem 結構化輸入指令（推薦直接貼入已鎖定的 Gem）

```text
【用途】學習圖卡（Study Card）
【比例】1:1 方形
【主題場景】番茄鐘專注法知識圖卡：請延續 style_reference.png 的畫風與五色 Risograph 配色，畫面置中上方或左側為戴著芥末黃針織貝雷帽與深松針綠格紋圍巾的米栗（Mili），書桌旁放著一顆陶土橘色番茄計時器與一杯熱茶；畫面下方或右側以簡潔的 3 個圓角框／步驟徽章呈現學習節奏，構圖清爽不擁擠，保留四周暖杏紙張留白與手繪邊框。
【簡短英文標題文案】頂部粗體手寫英文主標 "POMODORO METHOD"，三個步驟標籤依序寫 "01 FOCUS 25M"、"02 BREAK 5M"、"03 REPEAT"。
```

#### 備用完整英文鎖定提示詞

```text
Square 1:1 educational study card in Warm Apricot Risograph Woodland Illustration style, strictly matching the attached style_reference.png. Warm cream recycled paper background (#F6EFE2) with subtle paper grain, even outer paper margins, and a thin hand-drawn warm charcoal (#262422) single-line inner border frame. Flat 2D editorial illustration with Risograph ink grain, subtle halftone dots, slight 1-2px color misregistration, and #262422 colored-pencil outlines. Strictly 5 colors only: #F6EFE2, #D96B43, #2B5B57, #E5AE49, #262422. NO 3D rendering, NO glossy shading, NO pure black #000000 or pure white #FFFFFF.
Clean balanced layout with 3-4 focal elements: top bold hand-lettered English title "POMODORO METHOD" in #262422; center-left features Mili the chubby 2-head-tall red fox (#D96B43 fur, #F6EFE2 cream cheeks and fluffy tail tip, gentle dot eyes and smile, ALWAYS wearing mustard ochre knitted beret #E5AE49 and deep pine teal plaid scarf #2B5B57) focused at a wooden desk with a terracotta tomato timer (#D96B43) and a deep pine teal (#2B5B57) teacup; clean structured badges on the right/bottom showing three neat hand-lettered steps: "01 FOCUS 25M", "02 BREAK 5M", "03 REPEAT".
```

---

### 作品三：`images/work3_cover.png`（16:9 橫式 Podcast／專欄封面）

- **主題**：晨間咖啡慢活 Podcast／專欄封面（Slow-Living Morning Coffee）
- **畫面文字**：主標 `MORNING COFFEE FM`／副標 `EP.12 · SLOW START`

#### Gem 結構化輸入指令（推薦直接貼入已鎖定的 Gem）

```text
【用途】Podcast／專欄封面（Podcast & Column Cover）
【比例】16:9 橫式
【主題場景】晨間咖啡慢活時光：請延續 style_reference.png 的畫風與五色 Risograph 配色，採用左圖右文（或右圖左文）的橫幅均衡構圖。戴著芥末黃針織貝雷帽與深松針綠格紋圍巾的米栗（Mili）坐在窗邊木桌前，雙手捧著深松針綠馬克杯享受晨間咖啡，桌上放著一台復古手沖壺或小收音機，窗外可見簡約松針剪影與暖黃晨光斜影，保持四周暖杏紙張留白與手繪邊框。
【簡短英文標題文案】留白文字區放入粗體手寫英文主標 "MORNING COFFEE FM"，下方副標 "EP.12 · SLOW START"。
```

#### 備用完整英文鎖定提示詞

```text
Wide 16:9 horizontal Podcast & column cover in Warm Apricot Risograph Woodland Illustration style, strictly matching the attached style_reference.png. Warm cream recycled paper background (#F6EFE2) with subtle paper grain, even outer paper margins, and a thin hand-drawn warm charcoal (#262422) single-line inner border frame. Flat 2D editorial illustration with Risograph ink grain, subtle halftone dots, slight 1-2px color misregistration, and #262422 colored-pencil outlines. Strictly 5 colors only: #F6EFE2, #D96B43, #2B5B57, #E5AE49, #262422. NO 3D rendering, NO glossy shading, NO pure black #000000 or pure white #FFFFFF.
Balanced horizontal composition: on the left side, Mili the chubby 2-head-tall red fox (#D96B43 fur, #F6EFE2 cream cheeks and fluffy tail tip, gentle dot eyes and smile, ALWAYS wearing mustard ochre knitted beret #E5AE49 and deep pine teal plaid scarf #2B5B57) sitting cozily at a quiet morning table holding a deep pine teal mug (#2B5B57) with rising steam, a small pour-over coffee pot (#D96B43) and minimalist pine leaves (#2B5B57) by a sunlit window with warm mustard (#E5AE49) morning rays. On the right side, generous open #F6EFE2 breathing space with bold hand-lettered English title "MORNING COFFEE FM" in #262422 and subtitle "EP.12 · SLOW START" in #D96B43.
```

---

## Step 4：實戰「一鍵糾偏修正指令」（對話微調用）

即使設定了完善的 `v2` 指示，單次生成仍偶爾會出現局部偏差。當發現畫面有局部跑掉時，直接在同一個 Gem 對話中貼上對應的一句修正指令即可重新校正：

1. **情況一：色票偏移（出現純黑、純白、藍紫色或霓虹高飽和色）**
   ```text
   請重新生成這張圖，嚴格將全圖色彩限制在五色 Risograph 色票內（#F6EFE2 暖杏紙底、#D96B43 陶土橘、#2B5B57 深松針綠、#E5AE49 芥末黃、#262422 暖炭黑），完全移除純白反光、純黑陰影與任何藍紫或霓虹色調。
   ```

2. **情況二：出現 3D 立體渲染、厚塗油畫或光滑塑膠質感**
   ```text
   請重新生成這張圖，改為完全平面的 2D Risograph 孔版印刷社論插畫（flat 2D editorial illustration），強化油墨顆粒、細微網點（halftone dots）與 #262422 色鉛筆手繪線條，徹底去除任何 3D 立體光影、厚塗筆觸或塑膠光滑感。
   ```

3. **情況三：米栗造型跑掉（漏掉芥末黃貝雷帽或深松針綠格紋圍巾、比例變太寫實）**
   ```text
   請重新生成這張圖，並嚴格對齊知識庫 style_reference.png 中的米栗（Mili）外觀：維持圓潤可愛的二頭身比例與黑點微笑臉，務必讓牠戴著「芥末黃針織貝雷帽（#E5AE49）」並圍著「深松針綠格紋圍巾（#2B5B57）」，不可省略或更換款式。
   ```

4. **情況四：四周紙張留白／手繪邊框消失，或英文標題拼字錯誤**
   ```text
   請重新生成這張圖，補回四周均勻的 #F6EFE2 暖杏再生紙留白邊距與內側細緻的 #262422 手繪單線外框；同時修正畫面中的英文標題拼字，確保每個字母清晰、粗體手寫且完全拼寫正確。
   ```
