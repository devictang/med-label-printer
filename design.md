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

## 4. Key decisions
- 藥房資料唔上 DB，只存 localStorage（私隱）。
- 藥物資料庫用 Supabase（`supabase/schema.sql` 建表）。
- 2026-12-28：加 design.md + design-gate。

## 5. Open questions / TODO
- Supabase RLS 政策現況（未記錄）。
- 部署方式未記錄（Vercel？）。
