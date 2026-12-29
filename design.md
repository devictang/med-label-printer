# med-label-printer — design.md

> 更新：2026-12-28（由 README + package.json 整理；有錯請 Victor 指正）。

## 1. 目的
香港藥房／診所藥物標籤列印系統：在 A4 標籤紙上生成多格藥物標籤 PDF。

## 2. 架構
- 前端：React + TypeScript + Vite + Tailwind CSS v4 + React Router v6 + React Icons。
- PDF：`jsPDF` + `@react-pdf/renderer`。
- 後端：**Supabase**（藥物製品資料庫）；治癒／藥房資料存瀏覽器 localStorage。
- 部署：Vite build（靜態；Supabase env vars `VITE_SUPABASE_URL`／`VITE_SUPABASE_ANON_KEY`）。
- `supabase/schema.sql`：資料表 + seed。

## 3. 功能
- 標籤生成：A4 多格 PDF；格式 10／14／21／24／30／40 格。
- 每張標籤：病人姓名、配發日期（今日）、藥房／醫生名同地址、牌子名＋通用名、單位劑量、用法用量、注意事項、香港註冊編號。
- 智能填充：入 Generic Name 自動填預設用法／注意事項。
- 批量列印：一次過多位病人。

## 4. Supabase 現況（2026-12-29 核對 `supabase/schema.sql`）
- 表：`public.drugs`、`public.warning_templates`（建表 + seed）。
- 兩張表都 `ENABLE ROW LEVEL SECURITY`，但 policy 係 **anon allow-all**（`Allow anon read/insert/update/delete`，`USING (true)`／`WITH CHECK (true)`）→ 任何 client（包括公開網頁）用 anon key 可以改藥庫。⚠️ 已記錄風險，未改（收緊要同時決定改用 Auth 或 Edge Function 寫入，唔可以單改 RLS）。
- 部署：Vercel project `med-label-printer`（`.vercel/project.json` `prj_PLeRKoW55U36d399qtDQM7Nb2x90`），live https://medlabels.oyx.app（HTTP 200）。

## 5. Key decisions
- 藥房資料唔上 DB，只存 localStorage（私隱）。
- 藥物資料庫用 Supabase（`supabase/schema.sql` 建表）。
- 2026-12-28：加 design.md + design-gate。

## 6. Open questions / TODO
- 冇未記錄項；淨低 RLS anon allow-all 風險（見 §4）待決定方案。
