# AI 六格故事漫畫創作生成器｜旗艦版 V2.0
碧玲のAI生活研究室（正式 Logo 原檔未取得，使用文字署名）

## 免費模式：GitHub Pages
1. 登入 GitHub，New repository（新增儲存庫），名稱 ai-comic-generator，Public（公開），建立。
2. 解壓縮專案。最簡單做法：在儲存庫按 Add file → Upload files（新增檔案→上傳檔案），上傳 index.html、README.md，按 Commit changes（提交變更）。
3. Settings（設定）→ Pages（網頁）→ Build and deployment（建置及部署）→ Source（來源）選 Deploy from a branch（由分支部署），Branch 選 main、/(root)，Save（儲存）。
4. Pages 顯示正式網址後開啟；預期 https://piling5480-debug.github.io/ai-comic-generator/ 。
5. 若改用 Actions 自動部署，需完整上傳 .github/workflows/pages.yml（隱藏資料夾可用 Git 上傳，或逐檔 Add file → Create new file），Pages 的 Source 改 GitHub Actions。Actions 頁籤可檢查執行狀態。

## 選用付費 AI：教師個人使用
GitHub Pages 不執行後端。將完整專案放入 GitHub，再從 Vercel 匯入同一儲存庫，Framework Preset 選 Other。設定環境變數 OPENAI_API_KEY（只在 Vercel）、TEACHER_CODE（自行設定至少24字元的高強度隨機通行碼）、ALLOWED_ORIGIN（例如 https://piling5480-debug.github.io，無尾端斜線）。可選 TEXT_MODEL、IMAGE_MODEL。重新部署後，在生成器 AI 連線設定輸入 Vercel 根網址及教師通行碼。API 金鑰不可貼入網頁、GitHub、學生對話或截圖。通行碼僅供教師個人使用，不應發給全班；正式多人服務須另加個別身分驗證、分散式用量限制、預算與稽核。本版沒有伺服器端配額控制，不宜公開分享通行碼。模型可用性、費用與 Vercel 時限需依帳戶驗證。

## 使用與限制
免費模式以 ChatGPT 複製貼上完成各階段；本機推薦為隨機選項，不是模型推論。角色及分鏡可編輯，品質檢查由使用者確認。付費模式可請求文字與整張漫畫；並非逐格遮罩編輯，重新生成可能改動其他格。API 圖片原生尺寸 1536×1024（3:2），不保證精準 16:9 或繁中正確。可匯入圖片、逐格手動檢查、複製修正指令。收藏只保存文字、同一瀏覽器的 localStorage，不同步、圖片需另存；清除瀏覽資料可能遺失。請勿輸入學生個資。正式 Logo 未附，圖片預留區。尚未實際測試付費 API 或遠端部署。
