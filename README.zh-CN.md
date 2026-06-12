<p align="center">
  <img src="./public/logo.svg" width="96" height="96" alt="StickerCraft logo" />
</p>

<h1 align="center">StickerCraft AI</h1>

<p align="center">
  一個自帶 API Key 的多語言貼紙素材工作流，用來把提示詞變成可用的 PNG 貼紙概念圖。
</p>

<p align="center">
  <a href="./README.md">English</a>
  ·
  <a href="#快速開始">快速開始</a>
  ·
  <a href="#api-配置">API 配置</a>
  ·
  <a href="#貼紙素材工作流">貼紙素材工作流</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-Nano%20Banana-FF6B00" />
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-GPT%20Image-111827" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
</p>

<p align="center">
  <a href="https://world.guantou.site/">
    <img src="https://world.guantou.site/badge.svg?theme=dark&accent=red&lang=zh&size=sm" alt="GuanTou Lab" />
  </a>
</p>

<p align="center">
  <img src="./docs/images/showcase.png" alt="StickerCraft AI 介面截圖" />
</p>

## 專案介紹

StickerCraft AI 是一個基於 React + Vite 的貼紙生成工具，最初由 Google AI Studio 原型開發而來。它可以把自然語言提示詞轉換成多種風格的貼紙素材，並支援參考圖、批次提示詞、貼紙白邊、透明背景處理、文字貼紙、三檢視設定圖、自定義風格、相簿管理和 ZIP 下載。

專案完全在瀏覽器中執行，支援在頁面內配置 API provider、API key、endpoint、圖片模型和文本模型。它可以使用 Gemini/Nano Banana 模型、GPT 圖片模型，也可以接入符合對應 API 格式的中轉站。

## 功能特性

- 文本生成貼紙：一行一個提示詞，可批次生成。
- 多風格預設：經典卡通、Q 版、3D、畫素、水彩、動漫、塗鴉等。
- 自定義風格：可手寫風格描述，也可上傳參考圖讓模型分析視覺風格。
- 參考圖生成：上傳圖片作為生成參考。
- 貼紙控制：比例、數量、白邊、面部表情、三檢視、文字與背景色。
- 透明 PNG 工作流：關閉背景時，先生成受控純色背景，再從畫布邊緣移除連通背景。
- 相簿素材狀態標籤：顯示透明 PNG、保留背景、白邊、文字、參考圖、上傳素材等狀態。
- 執行時 API 配置：支援 Gemini 或 GPT/OpenAI-compatible 圖片與文本模型。
- 模型名稱可自定義，適合中轉站模型名不同的場景。
- 瀏覽器儲存：API 配置儲存在 localStorage；生成相簿素材儲存在瀏覽器本地儲存中。
- 多語言介面：English、中文、Español、Français、Deutsch、日本語、한국어、Português。

## 貼紙素材工作流

StickerCraft 針對圖片生成之後的真實使用步驟設計：

1. 每行輸入一個提示詞，批次生成。
2. 選擇風格預設，或用文字/參考圖建立自定義風格。
3. 選擇輸出透明貼紙素材，或保留可見背景。
4. 生成居中的貼紙風格 PNG。
5. 在相簿裡檢查素材狀態。
6. 下載單張 PNG，或選擇多張後打包 ZIP 下載。

### 真透明 PNG vs 假棋盤格

很多圖片模型會畫出看起來像透明背景的棋盤格，但那只是畫素圖案，不是真正的 alpha 通道。StickerCraft 不會宣稱模型本身永遠能返回完美透明背景。預設透明工作流會要求模型生成在純色背景上，然後移除從畫布邊緣連通進去的背景。

這個方法適合輪廓清晰的貼紙/圖示素材。複雜發光、頭髮、煙霧、玻璃、半透明陰影或很小的內部孔洞，仍然建議在列印或商用前人工檢查，必要時再用專業 alpha matting 工具修邊。

### 列印和切割說明

StickerCraft 生成的是 PNG 貼紙素材。它不是列印履約服務、向量切線編輯器，也不會做版權/IP 稽核。

如果要放進 Cricut、Procreate、Canva、Redbubble、Printful 或其他下游工具，可以把 StickerCraft 當成“概念圖 + PNG 素材”這一步。後續仍可能需要 flatten 圖層、新增 offset、檢查切割邊界、轉成向量路徑，或按廠商要求準備 DPI/CMYK 檔案。

## API 配置

開啟應用後，點選右上角的 `API 配置` 入口，選擇並配置當前 provider。

| 配置項 | 說明 | Gemini 預設值 | GPT 預設值 |
| --- | --- | --- | --- |
| API provider | 當前使用的圖片/文本服務 | Gemini | GPT / OpenAI |
| API Key | Provider API Key 或中轉站提供的 Key | 從 Google AI Studio 獲取 | 從 OpenAI 或相容服務獲取 |
| Endpoint | API 基礎端點 | `https://generativelanguage.googleapis.com/` | `https://api.openai.com/v1/` |
| 圖片生成模型 | 用於生成貼紙圖片 | `gemini-3.1-flash-image-preview` | `gpt-image-2` |
| 文本模型 | 用於風格分析和提示詞生成 | `gemini-3-pro-preview` | `gpt-5.4-mini` |

推薦圖片模型：

- Nano Banana 2：`gemini-3.1-flash-image-preview`
- Nano Banana Pro：`gemini-3-pro-image-preview`
- Nano Banana：`gemini-2.5-flash-image`
- GPT Image 2：`gpt-image-2`
- 自定義模型名稱：適合模型名被中轉站改寫的情況

對於 Gemini Endpoint，如果已經帶有版本號，例如 `https://example.com/v1beta`，專案會自動識別版本；如果只填寫基礎域名，則預設使用 `v1beta`。

> 安全提示：這個專案是純前端應用，API Key 會儲存在瀏覽器 localStorage，並由瀏覽器直接請求對應 API。適合個人本地使用。若要公開部署，建議增加後端代理、鑑權、額度控制和防濫用策略。

## 快速開始

### 環境要求

- Node.js 18+
- npm
- Gemini API Key、OpenAI API Key，或相容中轉站 Key

### 安裝依賴

```bash
npm install
```

### 啟動開發伺服器

```bash
npm run dev
```

預設開發地址：

```text
http://localhost:3000
```

首次開啟頁面後，進入右上角 `API 配置` 彈窗填寫 provider、API Key、Endpoint、圖片模型和文本模型。儲存後即可生成貼紙。

### 可選：使用環境變數作為預設 Key

你可以建立 `.env.local`，讓本地開發時自動填入預設 API Key：

```bash
GEMINI_API_KEY=your_gemini_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

頁面配置優先使用 localStorage。即使設定了 `.env.local`，使用者仍然可以在頁面彈窗裡覆蓋 provider、API Key、Endpoint、圖片模型和文本模型。

## 構建

```bash
npm run build
```

構建產物輸出到 `dist/`。

本地預覽構建結果：

```bash
npm run preview
```

## 專案結構

```text
.
├── App.tsx                         # 應用主佈局、相簿狀態、生成流程
├── components/
│   ├── ControlPanel.tsx            # 提示詞、風格、模型和生成配置
│   ├── GeneratedGrid.tsx           # 相簿、素材狀態、選擇、上傳、ZIP 下載
│   ├── Header.tsx                  # Logo、語言選單、API 配置彈窗
│   └── StickerCard.tsx             # 單張貼紙卡片和素材標籤
├── contexts/
│   └── LanguageContext.tsx         # 多語言狀態
├── docs/
│   └── images/                     # README 展示圖
├── public/
│   └── logo.svg                    # 應用 Logo 和 favicon
├── services/
│   ├── apiConfig.ts                # API provider 配置、Endpoint 解析、模型建議
│   ├── geminiService.ts            # 圖片生成、風格分析、提示詞生成
│   └── storageService.ts           # 相簿和自定義風格的瀏覽器儲存
├── constants.ts                    # 預設、翻譯、比例、字型、顏色
├── types.ts                        # 共享型別
├── index.html                      # Vite HTML 入口
└── index.tsx                       # React 掛載入口
```

## 使用建議

- 使用 Gemini 生成普通貼紙時，優先使用 Nano Banana 2：`gemini-3.1-flash-image-preview`。
- 需要專業資產、複雜指令、文字渲染或 4K 尺寸時，可以使用 Nano Banana Pro，或支援所需尺寸的 GPT Image 模型。
- 需要更低延遲的 Gemini 生成時，可以使用 Nano Banana：`gemini-2.5-flash-image`。
- 風格分析和提示詞生成需要為當前 provider 配置文本模型。
- 使用中轉站時，確保 Endpoint 相容當前 provider 預期的請求/響應格式。
- 如果生成按鈕不可用，檢查提示詞是否為空，以及模型名稱是否已填寫。

## 常見問題

### StickerCraft 可以生成真正透明的 PNG 嗎？

StickerCraft 會匯出 PNG 檔案。預設情況下，關閉背景開關時會走透明背景工作流：先生成在受控純色背景上，再從邊緣移除連通背景。

這比單純要求模型“透明背景”更可靠，但不保證每一張圖都能得到完美 alpha。列印使用前仍建議檢查複雜邊緣。

### 為什麼 AI 工具有時會出現假的棋盤格？

棋盤格可能只是圖片畫素的一部分，而不是真透明。如果模型把棋盤格畫進圖片裡，這一塊就沒有真正的 alpha 通道。StickerCraft 預設流程會盡量避免依賴“讓模型畫透明背景”的提示詞。

### 可以用於 Cricut 或 POD 列印嗎？

可以作為源 PNG 素材使用，但仍需要檢查下游工具要求。Cricut 可能需要 flatten 後的 print-then-cut 圖片和乾淨的外輪廓 offset；列印廠商可能要求特定 DPI、出血、切線或顏色設定。

### 為什麼配置了自定義 Endpoint 還是請求失敗？

Endpoint 必須匹配當前 provider。Gemini 生成使用 Gemini-compatible `generateContent` 請求；GPT 生成使用 OpenAI-compatible image endpoints。只支援 OpenAI Chat Completions 的中轉站不能直接用於 Gemini 圖片生成。

### 自定義模型為什麼沒有 2K/4K 解析度選項？

StickerCraft 會對官方模型或看起來支援圖片尺寸的模型名開放解析度控制。最終是否支援取決於實際 provider 和 endpoint。

### API Key 存在哪裡？

儲存在瀏覽器 localStorage 的 `stickerCraft_apiSettings` 中。舊版 Gemini-only 的 `stickerCraft_geminiSettings` 會自動遷移。清空瀏覽器站點資料或點選配置彈窗裡的 reset 可清除已儲存配置。

### 可以直接部署到公網嗎？

可以，但不建議把個人 API Key 放在前端給公網使用者使用。公開共享前建議增加後端代理、鑑權、額度控制、防濫用和日誌記錄。

### StickerCraft 不負責什麼？

StickerCraft 不提供列印履約、商用版權稽核、商標檢查、保證可用的向量切線、CMYK 轉換，也不保證每一種複雜邊緣都能完美摳圖。

## 貢獻

歡迎提交 issue 和 pull request。適合優先完善的方向包括：

- 更完整的多語言翻譯和風格名本地化。
- 更多貼紙風格預設。
- 適合公開部署的後端代理。
- 生成配置的匯入和匯出。
- 更細的透明 PNG 邊緣清理控制。
