# cro<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>市政府道路巡檢系統｜靜態斑馬線危險度評估平台</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Noto+Serif+TC:wght@400;600;700;900&display=swap"
    rel="stylesheet"
  />
  <script src="https://cdn.jsdelivr.net/npm/onnxruntime-web/dist/ort.min.js"></script>
  <style>
    :root {
      --paper: #f8f7f3;
      --sheet: #ffffff;
      --ink: #141414;
      --ink-soft: #4a4a4a;
      --ink-muted: #706d66;
      --rule: #dcd8ce;
      --rule-strong: #141414;
      --accent: #c62828;
      --accent-tint: #fdf2f2;
      --grid-line: rgba(20, 20, 20, 0.045);

      /* 固定風險分級色彩（配白字） */
      --risk-low: #2e7d32;
      --risk-med: #ef6c00;
      --risk-high: #c62828;
      --risk-unknown: #616161;
      --box-green: #00ff00;

      --font-serif: "Noto Serif TC", "Songti TC", "PMingLiU", "Times New Roman", Georgia, serif;
      --font-mono: "IBM Plex Mono", "SFMono-Regular", Consolas, "Liberation Mono", monospace;

      --max-w: 1080px;
      --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--paper);
      color: var(--ink);
      font-family: var(--font-serif);
      line-height: 1.75;
      -webkit-font-smoothing: antialiased;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background-color: var(--paper);
      background-image:
        linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px);
      background-size: 24px 24px;
      color: var(--ink);
    }

    /* 捲動進度紅線 */
    .scroll-progress {
      position: fixed;
      top: 0;
      left: 0;
      width: 0%;
      height: 3px;
      background: var(--accent);
      z-index: 1000;
      transition: width 0.08s linear;
    }

    /* 導覽列 */
    .site-header {
      position: sticky;
      top: 0;
      z-index: 900;
      background: rgba(248, 247, 243, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1.5px solid var(--rule-strong);
    }

    .nav-inner {
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 0.75rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.7rem;
      text-decoration: none;
      color: var(--ink);
    }

    .hanko-seal {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 32px;
      height: 32px;
      border: 1.8px solid var(--accent);
      color: var(--accent);
      font-size: 0.72rem;
      font-weight: 900;
      line-height: 1.05;
      letter-spacing: 0.05em;
      writing-mode: vertical-rl;
      background: var(--sheet);
      flex-shrink: 0;
      transition: transform 0.35s var(--ease-out), background-color 0.3s ease;
    }

    .brand:hover .hanko-seal {
      transform: rotate(-4deg) scale(1.05);
      background: var(--accent-tint);
    }

    .brand-title {
      font-size: 1.02rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      display: block;
      line-height: 1.25;
    }

    .brand-sub {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      color: var(--ink-muted);
      letter-spacing: 0.08em;
      display: block;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 1.15rem;
      flex-wrap: wrap;
    }

    .nav-links a {
      position: relative;
      text-decoration: none;
      color: var(--ink-soft);
      font-size: 0.88rem;
      font-weight: 600;
      padding: 0.2rem 0;
      transition: color 0.25s ease;
    }

    .nav-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -2px;
      width: 0;
      height: 1.5px;
      background: var(--accent);
      transition: width 0.3s var(--ease-out);
    }

    .nav-links a:hover {
      color: var(--ink);
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    .nav-links a.nav-cta {
      background: var(--ink);
      color: var(--sheet);
      padding: 0.38rem 0.85rem;
      border: 1px solid var(--ink);
      transition: background-color 0.25s ease, color 0.25s ease, transform 0.25s var(--ease-out);
    }

    .nav-links a.nav-cta::after {
      display: none;
    }

    .nav-links a.nav-cta:hover {
      background: var(--accent);
      border-color: var(--accent);
      color: var(--sheet);
      transform: translateY(-1px);
    }

    /* 主容器 */
    main {
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 2rem 1.25rem 4.5rem;
    }

    /* 文具紙張頁首卡片（Hero） */
    .hero-sheet {
      position: relative;
      background: var(--sheet);
      border: 1.5px solid var(--rule-strong);
      box-shadow: 6px 6px 0 rgba(20, 20, 20, 0.08);
      padding: 2.5rem 2.5rem 2.25rem;
      margin-bottom: 3rem;
      overflow: hidden;
    }

    /* 左側筆記本紅線 */
    .hero-sheet::before {
      content: "";
      position: absolute;
      top: 0;
      bottom: 0;
      left: 18px;
      width: 1px;
      background: rgba(198, 40, 40, 0.28);
      pointer-events: none;
    }

    .hero-meta-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
      padding-bottom: 0.85rem;
      margin-bottom: 1.6rem;
      border-bottom: 1px solid var(--rule);
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: var(--ink-muted);
      letter-spacing: 0.06em;
    }

    .hero-tag {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      color: var(--accent);
      font-weight: 600;
    }

    .hero-tag::before {
      content: "";
      width: 7px;
      height: 7px;
      background: var(--accent);
      display: inline-block;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 220px;
      gap: 2rem;
      align-items: center;
    }

    .hero-kicker {
      font-size: 0.86rem;
      font-weight: 700;
      color: var(--accent);
      letter-spacing: 0.14em;
      margin: 0 0 0.45rem;
    }

    .hero-title {
      font-size: clamp(1.75rem, 3.6vw, 2.55rem);
      font-weight: 900;
      line-height: 1.28;
      letter-spacing: 0.03em;
      margin: 0 0 1rem;
      color: var(--ink);
    }

    .hero-lead {
      font-size: 1.02rem;
      color: var(--ink-soft);
      margin: 0 0 1.65rem;
      max-width: 60ch;
    }

    .hero-actions {
      display: flex;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      background: var(--ink);
      color: var(--sheet);
      text-decoration: none;
      font-weight: 700;
      font-size: 0.95rem;
      padding: 0.78rem 1.45rem;
      border: 1.5px solid var(--ink);
      letter-spacing: 0.06em;
      transition: transform 0.28s var(--ease-out), box-shadow 0.28s var(--ease-out), background-color 0.25s ease, border-color 0.25s ease;
    }

    .btn-primary:hover {
      background: var(--accent);
      border-color: var(--accent);
      transform: translate(-2px, -2px);
      box-shadow: 4px 4px 0 var(--ink);
    }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      background: transparent;
      color: var(--ink);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.9rem;
      padding: 0.76rem 1.2rem;
      border: 1px solid var(--rule-strong);
      transition: background-color 0.25s ease, transform 0.25s var(--ease-out);
    }

    .btn-secondary:hover {
      background: var(--paper);
      transform: translateY(-1px);
    }

    /* 吉祥物卡片（日系線條繪巡檢員） */
    .mascot-card {
      border: 1px dashed var(--rule-strong);
      background: var(--paper);
      padding: 1rem 0.9rem 0.85rem;
      text-align: center;
      position: relative;
    }

    .mascot-card::after {
      content: "FIG. 00";
      position: absolute;
      top: 6px;
      right: 8px;
      font-family: var(--font-mono);
      font-size: 0.62rem;
      color: var(--ink-muted);
    }

    .mascot-svg {
      width: 132px;
      height: 132px;
      display: block;
      margin: 0 auto 0.45rem;
      animation: mascotFloat 4.6s ease-in-out infinite;
    }

    .mascot-caption {
      font-size: 0.76rem;
      color: var(--ink-soft);
      margin: 0;
      line-height: 1.45;
    }

    .mascot-caption strong {
      color: var(--ink);
      display: block;
      font-size: 0.8rem;
    }

    /* 通用章節樣式 */
    .doc-section {
      margin-bottom: 3.25rem;
      scroll-margin-top: 84px;
    }

    .section-head {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 1rem;
      border-bottom: 1.5px solid var(--rule-strong);
      padding-bottom: 0.6rem;
      margin-bottom: 1.4rem;
      flex-wrap: wrap;
    }

    .section-title-wrap {
      display: flex;
      align-items: baseline;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .section-index {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--sheet);
      background: var(--accent);
      padding: 0.14rem 0.48rem;
      letter-spacing: 0.06em;
    }

    .section-head h2 {
      margin: 0;
      font-size: clamp(1.28rem, 2.4vw, 1.58rem);
      font-weight: 900;
      letter-spacing: 0.04em;
    }

    .section-note {
      font-family: var(--font-mono);
      font-size: 0.75rem;
      color: var(--ink-muted);
    }

    /* 卡片格線 */
    .card-grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1rem;
    }

    .card-grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.1rem;
    }

    .card-grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1.1rem;
    }

    .paper-card {
      background: var(--sheet);
      border: 1px solid var(--rule);
      border-top: 2.5px solid var(--ink);
      padding: 1.25rem 1.2rem;
      transition: transform 0.3s var(--ease-out), box-shadow 0.3s var(--ease-out), border-top-color 0.25s ease;
    }

    .paper-card:hover {
      transform: translate(-2px, -3px);
      box-shadow: 4px 4px 0 var(--ink);
      border-top-color: var(--accent);
    }

    .card-num {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      color: var(--accent);
      font-weight: 600;
      margin-bottom: 0.35rem;
      display: block;
    }

    .paper-card h3 {
      margin: 0 0 0.5rem;
      font-size: 1.04rem;
      font-weight: 700;
      color: var(--ink);
    }

    .paper-card p {
      margin: 0;
      font-size: 0.9rem;
      color: var(--ink-soft);
    }

    /* 圖例條 */
    .legend-bar {
      margin-top: 1.15rem;
      background: var(--sheet);
      border: 1px solid var(--rule);
      border-left: 4px solid var(--accent);
      padding: 0.85rem 1.1rem;
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.85rem 1.5rem;
      font-size: 0.88rem;
      color: var(--ink-soft);
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      color: var(--ink);
      font-weight: 600;
    }

    .swatch-box {
      width: 18px;
      height: 14px;
      border: 2.5px solid var(--box-green);
      background: #141414;
      display: inline-block;
      flex-shrink: 0;
    }

    .swatch-label {
      font-family: var(--font-mono);
      font-size: 0.76rem;
      background: var(--box-green);
      color: #000000;
      font-weight: 700;
      padding: 0.08rem 0.4rem;
    }

    /* 學術表格 */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      background: var(--sheet);
      border: 1px solid var(--rule);
    }

    table.academic-table,
    table.detail {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
      text-align: left;
    }

    table.academic-table thead th,
    table.detail thead th {
      background: var(--paper);
      color: var(--ink);
      font-weight: 700;
      border-bottom: 1.5px solid var(--rule-strong);
      padding: 0.78rem 0.95rem;
      white-space: nowrap;
    }

    table.academic-table tbody td,
    table.detail tbody td {
      padding: 0.75rem 0.95rem;
      border-bottom: 1px solid var(--rule);
      vertical-align: top;
      color: var(--ink-soft);
    }

    table.academic-table tbody tr:last-child td,
    table.detail tbody tr:last-child td {
      border-bottom: none;
    }

    table.academic-table tbody tr:hover,
    table.detail tbody tr:hover {
      background: #fcfbf8;
    }

    .col-strong {
      color: var(--ink) !important;
      font-weight: 700;
      white-space: nowrap;
    }

    .mono {
      font-family: var(--font-mono);
      font-size: 0.84rem;
    }

    /* 風險分級標籤（固定色配白字） */
    .badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.22rem 0.72rem;
      font-size: 0.86rem;
      font-weight: 700;
      color: #ffffff;
      letter-spacing: 0.06em;
      border-radius: 2px;
      line-height: 1.35;
    }

    .badge-low { background-color: var(--risk-low); }
    .badge-med { background-color: var(--risk-med); }
    .badge-high { background-color: var(--risk-high); }
    .badge-unknown { background-color: var(--risk-unknown); }

    .risk-scale-strip {
      margin-top: 1.15rem;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.75rem;
    }

    .risk-scale-item {
      background: var(--sheet);
      border: 1px solid var(--rule);
      padding: 0.85rem 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .risk-scale-item span.desc {
      font-size: 0.83rem;
      color: var(--ink-soft);
    }

    .footnote-box {
      margin-top: 0.9rem;
      font-size: 0.83rem;
      color: var(--ink-muted);
      padding: 0.65rem 0.9rem;
      background: var(--paper);
      border: 1px dashed var(--rule-strong);
    }

    /* 尚未支援區塊 */
    .limit-sheet {
      background: var(--sheet);
      border: 1px solid var(--rule-strong);
      border-left: 4px solid var(--ink);
      padding: 1.35rem 1.4rem;
    }

    .limit-list {
      margin: 0.65rem 0 0.85rem;
      padding-left: 1.25rem;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.45rem 1.5rem;
      font-size: 0.92rem;
      color: var(--ink-soft);
    }

    .limit-list li strong {
      color: var(--ink);
    }

    /* 教學流程步驟 */
    .pipeline-flow {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1rem;
      position: relative;
    }

    .pipeline-step {
      background: var(--sheet);
      border: 1px solid var(--rule);
      padding: 1.15rem 1rem;
      position: relative;
      transition: transform 0.28s var(--ease-out), border-color 0.25s ease;
    }

    .pipeline-step:hover {
      transform: translateY(-3px);
      border-color: var(--ink);
    }

    .step-badge {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--accent);
      border-bottom: 1px solid var(--rule);
      padding-bottom: 0.35rem;
      margin-bottom: 0.55rem;
      display: flex;
      justify-content: space-between;
    }

    .pipeline-step h3 {
      margin: 0 0 0.4rem;
      font-size: 0.98rem;
      font-weight: 700;
    }

    .pipeline-step p {
      margin: 0;
      font-size: 0.85rem;
      color: var(--ink-soft);
    }

    /* 實作測試區 */
    .workbench {
      background: var(--sheet);
      border: 1.5px solid var(--rule-strong);
      box-shadow: 6px 6px 0 rgba(20, 20, 20, 0.08);
      padding: 1.8rem 1.75rem 2rem;
    }

    .workbench-top {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 1.25rem;
      align-items: center;
      padding-bottom: 1.25rem;
      margin-bottom: 1.25rem;
      border-bottom: 1px solid var(--rule);
    }

    .shooting-tip {
      background: var(--accent-tint);
      border: 1px solid rgba(198, 40, 40, 0.35);
      border-left: 4px solid var(--accent);
      padding: 0.85rem 1rem;
      font-size: 0.9rem;
      color: var(--ink);
    }

    .shooting-tip strong {
      color: var(--accent);
      display: block;
      margin-bottom: 0.2rem;
      font-size: 0.92rem;
    }

    .test-mascot {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      background: var(--paper);
      border: 1px dashed var(--rule-strong);
      padding: 0.55rem 0.85rem;
    }

    .test-mascot svg {
      width: 56px;
      height: 56px;
      flex-shrink: 0;
    }

    .test-mascot-text {
      font-size: 0.78rem;
      color: var(--ink-soft);
      line-height: 1.45;
      max-width: 170px;
    }

    .test-mascot-text strong {
      color: var(--ink);
      display: block;
    }

    /* 上傳控制區 */
    .upload-panel {
      background: var(--paper);
      border: 1.5px dashed var(--rule-strong);
      padding: 1.25rem 1.25rem;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      margin-bottom: 1rem;
      transition: border-color 0.25s ease, background-color 0.25s ease;
    }

    .upload-panel:hover {
      border-color: var(--accent);
    }

    .upload-label {
      font-weight: 700;
      font-size: 0.96rem;
      color: var(--ink);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .upload-label::before {
      content: "FILE";
      font-family: var(--font-mono);
      font-size: 0.68rem;
      background: var(--ink);
      color: var(--sheet);
      padding: 0.1rem 0.42rem;
    }

    #imageInput {
      font-family: var(--font-serif);
      font-size: 0.92rem;
      color: var(--ink);
      background: var(--sheet);
      border: 1px solid var(--rule-strong);
      padding: 0.55rem 0.7rem;
      width: 100%;
      cursor: pointer;
    }

    #imageInput:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      background: #efede8;
    }

    #imageInput::file-selector-button {
      font-family: var(--font-serif);
      font-weight: 700;
      background: var(--ink);
      color: var(--sheet);
      border: none;
      padding: 0.45rem 0.95rem;
      margin-right: 0.9rem;
      cursor: pointer;
      transition: background-color 0.2s ease;
    }

    #imageInput:not(:disabled)::file-selector-button:hover {
      background: var(--accent);
    }

    #imageInput:disabled::file-selector-button {
      background: #7a7770;
      cursor: not-allowed;
    }

    /* 狀態列 */
    .status-bar {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      padding: 0.75rem 1rem;
      border: 1px solid var(--rule);
      background: var(--paper);
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--ink);
      margin-bottom: 1.25rem;
      transition: border-color 0.25s ease, background-color 0.25s ease;
    }

    .status-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--ink-muted);
      flex-shrink: 0;
    }

    .status-bar[data-state="loading"] .status-dot {
      background: var(--accent);
      animation: statusPulse 1.2s ease-in-out infinite;
    }

    .status-bar[data-state="ready"] .status-dot {
      background: var(--risk-low);
    }

    .status-bar[data-state="error"] {
      border-color: var(--accent);
      background: var(--accent-tint);
      color: var(--accent);
    }

    .status-bar[data-state="error"] .status-dot {
      background: var(--accent);
    }

    /* 畫面區 */
    .canvas-stage {
      position: relative;
      background: #1a1a1a;
      border: 1.5px solid var(--rule-strong);
      min-height: 240px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .canvas-placeholder {
      padding: 2.5rem 1.25rem;
      text-align: center;
      color: #c7c4bc;
      font-size: 0.9rem;
    }

    .canvas-placeholder span {
      display: block;
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: #8f8c84;
      margin-top: 0.35rem;
    }

    #outputCanvas {
      display: none;
      max-width: 100%;
      height: auto;
      margin: 0 auto;
    }

    #outputCanvas.has-image {
      display: block;
    }

    /* 推論掃描線動態 */
    .scan-overlay {
      position: absolute;
      inset: 0;
      pointer-events: none;
      opacity: 0;
      background: linear-gradient(
        to bottom,
        transparent 0%,
        rgba(198, 40, 40, 0.16) 48%,
        rgba(198, 40, 40, 0.75) 50%,
        rgba(198, 40, 40, 0.16) 52%,
        transparent 100%
      );
      background-size: 100% 36%;
      background-repeat: no-repeat;
      transition: opacity 0.25s ease;
    }

    .canvas-stage.is-scanning .scan-overlay {
      opacity: 1;
      animation: scanSweep 1.35s linear infinite;
    }

    /* 評估報告（預設隱藏） */
    #report {
      margin-top: 1.75rem;
      background: var(--sheet);
      border: 2px solid var(--rule-strong);
      padding: 1.65rem 1.6rem 1.45rem;
      position: relative;
    }

    #report[hidden] {
      display: none !important;
    }

    #report.report-reveal {
      animation: reportSlideIn 0.55s var(--ease-out) both;
    }

    .report-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 1rem;
      border-bottom: 2px solid var(--rule-strong);
      padding-bottom: 0.85rem;
      margin-bottom: 1.35rem;
      flex-wrap: wrap;
    }

    .report-header h3 {
      margin: 0;
      font-size: 1.3rem;
      font-weight: 900;
      letter-spacing: 0.05em;
    }

    .report-doc-code {
      font-family: var(--font-mono);
      font-size: 0.74rem;
      color: var(--ink-muted);
      margin-top: 0.25rem;
    }

    .report-stamp {
      border: 2px solid var(--accent);
      color: var(--accent);
      font-size: 0.76rem;
      font-weight: 900;
      padding: 0.2rem 0.55rem;
      letter-spacing: 0.12em;
      transform: rotate(-3deg);
      animation: stampPop 0.45s var(--ease-out) 0.15s both;
    }

    .report-summary-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      margin-bottom: 1.35rem;
    }

    .report-field {
      border: 1px solid var(--rule);
      background: var(--paper);
      padding: 0.95rem 1.05rem;
    }

    .report-field-label {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--ink-muted);
      letter-spacing: 0.08em;
      margin-bottom: 0.4rem;
      display: block;
    }

    #reportTargets {
      font-size: 0.95rem;
      color: var(--ink);
      line-height: 1.6;
    }

    #reportLevel {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.7rem;
      font-size: 0.98rem;
      color: var(--ink);
    }

    .score-readout {
      font-family: var(--font-mono);
      font-weight: 600;
      color: var(--ink);
    }

    .report-block {
      margin-bottom: 1.35rem;
    }

    .report-block-title {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--ink);
      margin: 0 0 0.6rem;
      padding-left: 0.6rem;
      border-left: 3px solid var(--accent);
    }

    #reportAdvice ul {
      margin: 0;
      padding: 0.9rem 1.1rem 0.9rem 2rem;
      background: var(--paper);
      border: 1px solid var(--rule);
      font-size: 0.92rem;
      color: var(--ink);
    }

    #reportAdvice li + li {
      margin-top: 0.55rem;
    }

    .report-disclaimer {
      margin-top: 1.25rem;
      padding-top: 0.85rem;
      border-top: 1px dashed var(--rule-strong);
      font-size: 0.81rem;
      color: var(--ink-muted);
      line-height: 1.65;
    }

    /* 頁尾 */
    .site-footer {
      border-top: 1.5px solid var(--rule-strong);
      background: var(--sheet);
      padding: 1.85rem 1.25rem;
      font-size: 0.84rem;
      color: var(--ink-muted);
    }

    .footer-inner {
      max-width: var(--max-w);
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .footer-inner strong {
      color: var(--ink);
      display: block;
      margin-bottom: 0.25rem;
      font-size: 0.92rem;
    }

    /* 捲動進場動態 */
    .reveal {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.65s var(--ease-out), transform 0.65s var(--ease-out);
    }

    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes mascotFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-5px); }
    }

    @keyframes statusPulse {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.35); opacity: 0.45; }
    }

    @keyframes scanSweep {
      0% { background-position: 0 -40%; }
      100% { background-position: 0 140%; }
    }

    @keyframes reportSlideIn {
      0% { opacity: 0; transform: translateY(16px); }
      100% { opacity: 1; transform: translateY(0); }
    }

    @keyframes stampPop {
      0% { opacity: 0; transform: scale(1.55) rotate(-10deg); }
      100% { opacity: 1; transform: scale(1) rotate(-3deg); }
    }

    /* 響應式版面 */
    @media (max-width: 920px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }

      .mascot-card {
        max-width: 240px;
      }

      .card-grid-4,
      .pipeline-flow,
      .risk-scale-strip {
        grid-template-columns: repeat(2, 1fr);
      }

      .card-grid-3 {
        grid-template-columns: 1fr;
      }

      .workbench-top {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 640px) {
      .hero-sheet {
        padding: 1.5rem 1.25rem 1.5rem 1.6rem;
      }

      .hero-sheet::before {
        left: 10px;
      }

      .workbench {
        padding: 1.25rem 1rem 1.4rem;
      }

      .card-grid-4,
      .card-grid-2,
      .pipeline-flow,
      .risk-scale-strip,
      .report-summary-grid,
      .limit-list {
        grid-template-columns: 1fr;
      }

      .nav-links {
        gap: 0.75rem;
      }

      #report {
        padding: 1.2rem 1rem;
      }
    }

    /* 支援使用者偏好減少動態 */
    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }

      *,
      *::before,
      *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }

      .reveal {
        opacity: 1;
        transform: none;
      }
    }
  </style>
</head>
<body>
  <div class="scroll-progress" id="scrollProgress" aria-hidden="true"></div>

  <!-- 1. 導覽列 -->
  <header class="site-header">
    <div class="nav-inner">
      <a class="brand" href="#top">
        <span class="hanko-seal" aria-hidden="true">巡檢</span>
        <span>
          <span class="brand-title">市政府道路巡檢系統</span>
          <span class="brand-sub">MUNICIPAL CROSSWALK INSPECTION // YOLO26N</span>
        </span>
      </a>
      <nav class="nav-links" aria-label="主導覽選單">
        <a href="#capabilities">辨識能力</a>
        <a href="#criteria">評估標準</a>
        <a href="#scenarios">風險場景</a>
        <a href="#architecture">架構與特色</a>
        <a href="#test-area" class="nav-cta">前往實作測試</a>
      </nav>
    </div>
  </header>

  <main id="top">
    <!-- 首頁大標 -->
    <section class="hero-sheet reveal">
      <div class="hero-meta-bar">
        <span class="hero-tag">市政府工務局道路設施巡檢科・靜態影像分析終端</span>
        <span>DOC. NO. MRIS-CW-26N｜LOCAL ONNX RUNTIME</span>
      </div>
      <div class="hero-grid">
        <div>
          <p class="hero-kicker">STATIC ROADWAY HAZARD ASSESSMENT</p>
          <h1 class="hero-title">斑馬線靜態道路硬體<br />危險度評估報告系統</h1>
          <p class="hero-lead">
            本系統於瀏覽器本機端執行 Ultralytics YOLO26n ONNX 模型，針對上傳之街景照片進行斑馬線標定、原圖像素清晰度與能見度分析，以及駕駛視角空間幾何判讀，產出結構化靜態道路硬體危險度評估報告。
          </p>
          <div class="hero-actions">
            <a href="#test-area" class="btn-primary">開始上傳影像巡檢 ↓</a>
            <a href="#criteria" class="btn-secondary">查閱五項評分標準</a>
          </div>
        </div>

        <!-- 內嵌 SVG 日系文具風巡檢員吉祥物 -->
        <aside class="mascot-card" aria-label="道路巡檢員插畫">
          <svg class="mascot-svg" viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="市政府道路巡檢員線條插畫">
            <!-- 底部紙張陰影 -->
            <ellipse cx="70" cy="126" rx="38" ry="6" fill="#E6E3DA" />
            <!-- 安全帽 -->
            <path d="M38 56C38 36 52 24 70 24C88 24 102 36 102 56H38Z" fill="#FFFFFF" stroke="#141414" stroke-width="2.4" stroke-linejoin="round" />
            <rect x="64" y="24" width="12" height="22" fill="#C62828" stroke="#141414" stroke-width="1.8" />
            <path d="M32 56H108" stroke="#141414" stroke-width="3" stroke-linecap="round" />
            <!-- 頭部 -->
            <rect x="44" y="56" width="52" height="34" rx="14" fill="#FFFFFF" stroke="#141414" stroke-width="2.4" />
            <!-- 眼鏡與表情 -->
            <circle cx="59" cy="72" r="6.5" stroke="#141414" stroke-width="2" fill="#FAF9F5" />
            <circle cx="81" cy="72" r="6.5" stroke="#141414" stroke-width="2" fill="#FAF9F5" />
            <line x1="65.5" y1="72" x2="74.5" y2="72" stroke="#141414" stroke-width="2" />
            <circle cx="59" cy="72" r="2" fill="#141414" />
            <circle cx="81" cy="72" r="2" fill="#141414" />
            <path d="M65 82C67.5 84.5 72.5 84.5 75 82" stroke="#141414" stroke-width="2" stroke-linecap="round" />
            <!-- 身體制服 -->
            <path d="M46 92H94L100 122H40L46 92Z" fill="#FFFFFF" stroke="#141414" stroke-width="2.4" stroke-linejoin="round" />
            <line x1="70" y1="92" x2="70" y2="122" stroke="#141414" stroke-width="1.8" />
            <!-- 紅領帶 / 巡檢識別條 -->
            <polygon points="70,94 66,102 70,112 74,102" fill="#C62828" />
            <!-- 手持紀錄夾 -->
            <rect x="88" y="96" width="26" height="28" rx="2" fill="#F8F7F3" stroke="#141414" stroke-width="2.2" />
            <rect x="95" y="93" width="12" height="5" rx="1" fill="#C62828" stroke="#141414" stroke-width="1.5" />
            <line x1="93" y1="105" x2="109" y2="105" stroke="#141414" stroke-width="1.6" />
            <line x1="93" y1="111" x2="109" y2="111" stroke="#141414" stroke-width="1.6" />
            <line x1="93" y1="117" x2="104" y2="117" stroke="#C62828" stroke-width="1.8" />
          </svg>
          <p class="mascot-caption">
            <strong>路檢員・巡檢紀錄員</strong>
            專注靜態標線判讀與客觀量化檢核
          </p>
        </aside>
      </div>
    </section>

    <!-- 2. 核心 AI 辨識能力 -->
    <section id="capabilities" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">01</span>
          <h2>核心 AI 辨識能力</h2>
        </div>
        <span class="section-note">CORE CAPABILITIES</span>
      </div>

      <div class="card-grid-4">
        <article class="paper-card">
          <span class="card-num">CAP. 01</span>
          <h3>斑馬線偵測</h3>
          <p>透過 Ultralytics YOLO26n 模型搭配等比例 Letterbox 前處理與單類別 NMS，於靜態街景影像中精準標定斑馬線位置與信心分數。</p>
        </article>
        <article class="paper-card">
          <span class="card-num">CAP. 02</span>
          <h3>標線狀態分析</h3>
          <p>直接自原始影像裁切最高信心斑馬線區域，計算灰階第 90 與第 10 百分位對比值及平均亮度，量化標線磨損與能見度條件。</p>
        </article>
        <article class="paper-card">
          <span class="card-num">CAP. 03</span>
          <h3>駕駛視角空間評估</h3>
          <p>結合邊緣裁切比例、底邊距畫面下緣比例與框體高度佔比，檢核標線完整度及駕駛視角下之視線盲區與空間壓迫風險。</p>
        </article>
        <article class="paper-card">
          <span class="card-num">CAP. 04</span>
          <h3>風險分級報告</h3>
          <p>加總五項靜態指標得分（0～7 分），輸出低、中、高風險或無法評估等級，並針對有得分項目條列對應巡檢改善建議。</p>
        </article>
      </div>

      <div class="legend-bar" aria-label="畫框顏色圖例">
        <span class="legend-item">
          <span class="swatch-box" aria-hidden="true"></span>
          綠框 <span class="mono">#00FF00</span>：斑馬線（crosswalk）偵測範圍
        </span>
        <span class="legend-item">
          <span class="swatch-label">crosswalk 92.4%</span>
          標籤百分比：模型判別為斑馬線之信心程度（低於 40% 將過濾不顯示）
        </span>
      </div>
    </section>

    <!-- 3. 評估標準 -->
    <section id="criteria" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">02</span>
          <h2>評估標準與評分門檻</h2>
        </div>
        <span class="section-note">SCORING RUBRIC (0–7 PTS)</span>
      </div>

      <div class="table-wrap">
        <table class="academic-table">
          <thead>
            <tr>
              <th>評估指標</th>
              <th>配分範圍</th>
              <th>計算方式（取自原圖最高信心斑馬線 ROI，最長邊縮至 256px）</th>
              <th>門檻與計分規則（暫定值）</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td class="col-strong">1. 標線清晰度</td>
              <td class="mono">0 ~ 2 分</td>
              <td>框內轉灰階（0.299R + 0.587G + 0.114B）後，以 256 格直方圖求第 90 百分位減第 10 百分位之對比值。</td>
              <td><span class="mono">≥ 80</span> → 0 分；<span class="mono">50 ~ 80</span> → 1 分；<span class="mono">&lt; 50</span> → 2 分</td>
            </tr>
            <tr>
              <td class="col-strong">2. 框內能見度</td>
              <td class="mono">0 ~ 2 分</td>
              <td>計算裁切框內所有像素之平均灰階值，評估過暗或過曝程度。</td>
              <td><span class="mono">70 ~ 200</span> → 0 分；<span class="mono">40 ~ 70</span> 或 <span class="mono">200 ~ 230</span> → 1 分；<span class="mono">&lt; 40</span> 或 <span class="mono">&gt; 230</span> → 2 分</td>
            </tr>
            <tr>
              <td class="col-strong">3. 完整度</td>
              <td class="mono">0 ~ 1 分</td>
              <td>檢查斑馬線框左、右、上、下四側距離影像邊緣是否小於影像對應寬／高之 2%，並記錄貼近側別。</td>
              <td>任一側距離 <span class="mono">&lt; 2%</span> → 1 分；其餘 → 0 分</td>
            </tr>
            <tr>
              <td class="col-strong">4. 視線盲區<br /><span class="mono">（限駕駛視角）</span></td>
              <td class="mono">0 ~ 1 分</td>
              <td>底邊距離比例 = <span class="mono">(圖高 − (y + h)) / 圖高</span>，衡量斑馬線是否過於貼近車頭下緣。</td>
              <td>比例 <span class="mono">&lt; 0.18</span>（18%）→ 1 分；其餘 → 0 分</td>
            </tr>
            <tr>
              <td class="col-strong">5. 空間壓迫<br /><span class="mono">（限駕駛視角）</span></td>
              <td class="mono">0 ~ 1 分</td>
              <td>高度佔比 = <span class="mono">h / 圖高</span>，衡量斑馬線於畫面垂直方向之佔幅是否過大。</td>
              <td>比例 <span class="mono">&gt; 0.25</span>（25%）→ 1 分；其餘 → 0 分</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="risk-scale-strip" aria-label="總分風險分級">
        <div class="risk-scale-item">
          <div><span class="badge badge-low">低風險</span></div>
          <span class="mono">總分 ≤ 1 分</span>
          <span class="desc">標線清晰度、亮度與幾何條件大致良好。</span>
        </div>
        <div class="risk-scale-item">
          <div><span class="badge badge-med">中風險</span></div>
          <span class="mono">總分 2 ~ 3 分</span>
          <span class="desc">具局部磨損、光線異常或視角偏移，建議安排複檢。</span>
        </div>
        <div class="risk-scale-item">
          <div><span class="badge badge-high">高風險</span></div>
          <span class="mono">總分 ≥ 4 分</span>
          <span class="desc">多項靜態硬體或視角指標亮紅燈，建議優先現場勘查。</span>
        </div>
        <div class="risk-scale-item">
          <div><span class="badge badge-unknown">無法評估</span></div>
          <span class="mono">未偵測到斑馬線</span>
          <span class="desc">畫面中無符合信心門檻（≥ 0.4）之斑馬線目標。</span>
        </div>
      </div>

      <p class="footnote-box">
        註：上述所有門檻數值均為教學示範與初步篩檢之暫定值，並統一宣告於本頁程式碼最上方常數區；多條斑馬線並存時，系統固定以信心程度最高者作為分析基準。
      </p>
    </section>

    <!-- 4. 交通風險與辨識場景 -->
    <section id="scenarios" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">03</span>
          <h2>交通風險與辨識場景對照</h2>
        </div>
        <span class="section-note">RISK SCENARIO MATRIX</span>
      </div>

      <div class="table-wrap">
        <table class="academic-table">
          <thead>
            <tr>
              <th>風險類別</th>
              <th>辨識場景</th>
              <th>偵測方式與結果</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td class="col-strong">標線褪色或磨損</td>
              <td>路口斑馬線白漆剝落、污漬覆蓋或與柏油路面反差過低。</td>
              <td>擷取原圖框內灰階直方圖，計算 P90 − P10 對比；介於 50～80 得 1 分，低於 50 得 2 分並建議勘查補漆。</td>
            </tr>
            <tr>
              <td class="col-strong">光線過暗或過曝</td>
              <td>夜間照明不足、高架橋陰影覆蓋，或正午強光反光、鏡頭逆光過曝。</td>
              <td>計算框內平均灰階；40～70 或 200～230 得 1 分，&lt; 40 或 &gt; 230 得 2 分並提示檢視照明或重新取景。</td>
            </tr>
            <tr>
              <td class="col-strong">斑馬線被切掉或遮住</td>
              <td>鏡頭構圖偏斜、距離過近導致標線貼邊裁切，或局部被畫面邊緣截斷。</td>
              <td>判定框體四側距影像邊緣是否小於對應尺寸 2%；符合即得 1 分，同時標記貼近之邊緣方位（左／右／上／下）。</td>
            </tr>
            <tr>
              <td class="col-strong">視線盲區</td>
              <td>行車記錄器水平前拍視角下，斑馬線極度貼近畫面最底端（靠近車頭死角）。</td>
              <td>計算底邊距離比例 <span class="mono">(圖高 − (y + h)) / 圖高</span>；小於 0.18 得 1 分，提示駕駛提早減速留意車前盲區。</td>
            </tr>
            <tr>
              <td class="col-strong">空間壓迫</td>
              <td>拍攝距離過近，斑馬線於畫面垂直方向佔幅過大，緩衝視距不足。</td>
              <td>計算高度佔比 <span class="mono">h / 圖高</span>；大於 0.25 得 1 分，提示加大行車安全預警距離或調整取景距離。</td>
            </tr>
            <tr>
              <td class="col-strong">綜合分級</td>
              <td>單一路口同時存在磨損、暗部、貼邊或視角距離不佳等多重因素。</td>
              <td>加總五項得分（0～7 分），輸出低風險（≤ 1）、中風險（2～3）或高風險（≥ 4）色標與對應建議清單。</td>
            </tr>
            <tr>
              <td class="col-strong">未偵測到斑馬線</td>
              <td>標線已嚴重磨損消失、遭障礙物完全遮擋、畫面模糊或未涵蓋路口標線。</td>
              <td>模型無任何類別 0 候選框達 0.4 信心門檻，報告顯示灰色「無法評估」並建議現場確認標線或重拍清晰照片。</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- 5. 尚未支援說明 -->
    <section id="limitations" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">04</span>
          <h2>系統尚未支援範圍說明</h2>
        </div>
        <span class="section-note">SCOPE BOUNDARIES</span>
      </div>

      <div class="limit-sheet">
        <p style="margin: 0; font-size: 0.94rem; color: var(--ink);">
          為維持巡檢報告之嚴謹性與模型能力透明，本系統目前僅針對單一靜態硬體類別 <strong>crosswalk（斑馬線）</strong> 進行偵測與像素／幾何分析，<strong>尚未支援</strong>下列交通物件與動態行為判斷：
        </p>
        <ul class="limit-list">
          <li><strong>紅綠燈號誌與燈號顏色辨識</strong>（無法判斷紅燈、綠燈或倒數秒數）</li>
          <li><strong>行人與各類車輛偵測</strong>（不包含人、車、車牌或車種統計）</li>
          <li><strong>未禮讓行人違規判定</strong>（屬多物件時序動態行為）</li>
          <li><strong>違規停車與併排停車偵測</strong>（需結合禁停標線與停留時間）</li>
          <li><strong>機車未戴安全帽等行為類違規</strong>（需額外人物與裝備細分類別）</li>
          <li><strong>即時串流影像追蹤</strong>（本頁面僅提供單張靜態照片本機推論）</li>
        </ul>
        <p style="margin: 0; font-size: 0.86rem; color: var(--ink-muted);">
          上述進階項目均須另外蒐集標註資料、新增訓練類別與設計行為邏輯規則，重新訓練模型後始得納入支援。
        </p>
      </div>
    </section>

    <!-- 6. 教學與架構 -->
    <section id="architecture" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">05</span>
          <h2>模型訓練教學與系統架構</h2>
        </div>
        <span class="section-note">END-TO-END WORKFLOW</span>
      </div>

      <div class="pipeline-flow">
        <article class="pipeline-step">
          <div class="step-badge"><span>STEP 01</span><span>DATA</span></div>
          <h3>Roboflow 資料標註</h3>
          <p>蒐集多元路口街景影像，於 Roboflow 標註 <span class="mono">crosswalk</span>（類別 0）邊界框，完成資料擴增並匯出 YOLO 格式資料集。</p>
        </article>
        <article class="pipeline-step">
          <div class="step-badge"><span>STEP 02</span><span>TRAIN</span></div>
          <h3>Google Colab 訓練 YOLO</h3>
          <p>於 Colab GPU 環境載入 Ultralytics YOLO26n 架構進行訓練與驗證，調整迭代次數與輸入解析度（640×640）。</p>
        </article>
        <article class="pipeline-step">
          <div class="step-badge"><span>STEP 03</span><span>EXPORT</span></div>
          <h3>匯出轉換 ONNX</h3>
          <p>將最佳權重轉檔為 <span class="mono">best.onnx</span>（輸入 <span class="mono">images [1,3,640,640]</span>、輸出通道在前格式），與本網頁置於同一目錄。</p>
        </article>
        <article class="pipeline-step">
          <div class="step-badge"><span>STEP 04</span><span>INFER</span></div>
          <h3>瀏覽器前端推論</h3>
          <p>透過 ONNX Runtime Web 在地端執行推論、座標還原、單類別 NMS、原圖像素分析並即時產出危險度評估報告。</p>
        </article>
      </div>

      <p class="footnote-box">
        開發與教學調整提示：本檔 <code>&lt;script&gt;</code> 最上方集中定義了信心門檻（<code>CONF_THRESHOLD</code>）、NMS IoU 門檻（<code>IOU_THRESHOLD</code>）與五項指標評分常數，教學或實務測試時可直接修改常數以微調判定靈敏度。
      </p>
    </section>

    <!-- 7. 技術特色 -->
    <section id="features" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">06</span>
          <h2>系統技術特色</h2>
        </div>
        <span class="section-note">TECHNICAL HIGHLIGHTS</span>
      </div>

      <div class="card-grid-3">
        <article class="paper-card">
          <span class="card-num">TECH. 01</span>
          <h3>純地端推論（照片不上傳）</h3>
          <p>所有影像解碼、前處理與神經網路推論均透過 ONNX Runtime Web 於使用者瀏覽器內執行，巡檢照片完全不傳送至外部伺服器，確保公務影像隱私與離線部署彈性。</p>
        </article>
        <article class="paper-card">
          <span class="card-num">TECH. 02</span>
          <h3>YOLO 空間標定</h3>
          <p>嚴格採用等比例 Letterbox（灰底 <span class="mono">rgb(114,114,114)</span>）避免影像拉伸變形，輸出維度由張量動態讀取，搭配座標還原與 IoU 0.45 單類別 NMS 濾除重疊框。</p>
        </article>
        <article class="paper-card">
          <span class="card-num">TECH. 03</span>
          <h3>像素分析與評分決策引擎</h3>
          <p>直接從未畫框之原始影像裁切 ROI 並縮放至最長邊 256 像素，透過 256 格灰階直方圖與幾何比例規則，將視覺狀況轉化為可追蹤、可重現的量化評分報告。</p>
        </article>
      </div>
    </section>

    <!-- 8. 實作測試區 -->
    <section id="test-area" class="doc-section reveal">
      <div class="section-head">
        <div class="section-title-wrap">
          <span class="section-index">07</span>
          <h2>實作巡檢測試區</h2>
        </div>
        <span class="section-note">INTERACTIVE INSPECTION BENCH</span>
      </div>

      <div class="workbench">
        <div class="workbench-top">
          <div>
            <div class="shooting-tip">
              <strong>拍攝視角與取景提示</strong>
              請用行車記錄器視角，鏡頭朝前水平拍攝，盡量讓路口斑馬線完整入鏡並避免過度俯拍或側拍，以確保「視線盲區」與「空間壓迫」兩項指標具參考價值。
            </div>
            <div class="legend-bar" style="margin-top: 0.75rem;">
              <span class="legend-item">
                <span class="swatch-box" aria-hidden="true"></span>
                綠色框線 <span class="mono">#00FF00</span>：斑馬線（crosswalk）
              </span>
              <span class="legend-item">
                <span class="swatch-label">crosswalk XX.X%</span>
                顯示模型信心百分比（門檻 ≥ 40%）
              </span>
            </div>
          </div>

          <div class="test-mascot" aria-label="巡檢測試提示角色">
            <svg viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="路檢員圖示">
              <circle cx="40" cy="40" r="36" fill="#FFFFFF" stroke="#141414" stroke-width="2" />
              <path d="M22 36C22 25 30 18 40 18C50 18 58 25 58 36H22Z" fill="#FFFFFF" stroke="#141414" stroke-width="2" />
              <rect x="37" y="18" width="6" height="12" fill="#C62828" stroke="#141414" stroke-width="1.4" />
              <line x1="18" y1="36" x2="62" y2="36" stroke="#141414" stroke-width="2.2" stroke-linecap="round" />
              <rect x="26" y="36" width="28" height="20" rx="8" fill="#FAF9F5" stroke="#141414" stroke-width="2" />
              <circle cx="34" cy="45" r="2.2" fill="#141414" />
              <circle cx="46" cy="45" r="2.2" fill="#141414" />
              <path d="M36 51C38 53 42 53 44 51" stroke="#C62828" stroke-width="1.8" stroke-linecap="round" />
              <path d="M26 60H54" stroke="#141414" stroke-width="2" stroke-linecap="round" />
            </svg>
            <div class="test-mascot-text">
              <strong>本機巡檢就緒</strong>
              上傳後將於本機完成標定與五項指標演算。
            </div>
          </div>
        </div>

        <div class="upload-panel">
          <label class="upload-label" for="imageInput">選擇街景照片（JPG / PNG / WebP）</label>
          <input type="file" id="imageInput" accept="image/*" disabled />
        </div>

        <div class="status-bar" id="statusWrap" data-state="loading" role="status" aria-live="polite">
          <span class="status-dot" aria-hidden="true"></span>
          <span id="status">正在載入 YOLO26n 模型（./best.onnx），載入完成前暫停上傳……</span>
        </div>

        <div class="canvas-stage" id="canvasStage">
          <div class="canvas-placeholder" id="canvasPlaceholder">
            尚未載入巡檢影像 — 請於模型就緒後上傳路口街景照片
            <span>CANVAS STANDBY // OUTPUT RESOLUTION MATCHES ORIGINAL IMAGE</span>
          </div>
          <canvas id="outputCanvas"></canvas>
          <div class="scan-overlay" aria-hidden="true"></div>
        </div>

        <!-- 評估報告外框（預設隱藏） -->
        <section id="report" hidden aria-label="靜態道路硬體危險度評估報告">
          <div class="report-header">
            <div>
              <h3>靜態道路硬體危險度評估報告</h3>
              <div class="report-doc-code" id="reportTimestamp">市政府道路巡檢系統・單張影像量化檢核表</div>
            </div>
            <div class="report-stamp" aria-hidden="true">巡檢核定</div>
          </div>

          <div class="report-summary-grid">
            <div class="report-field">
              <span class="report-field-label">辨識目標</span>
              <div id="reportTargets"></div>
            </div>
            <div class="report-field">
              <span class="report-field-label">風險等級</span>
              <div id="reportLevel"></div>
            </div>
          </div>

          <div class="report-block">
            <h4 class="report-block-title">指標明細</h4>
            <div class="table-wrap" id="reportDetail"></div>
          </div>

          <div class="report-block" style="margin-bottom: 0;">
            <h4 class="report-block-title">系統建議</h4>
            <div id="reportAdvice"></div>
          </div>

          <p class="report-disclaimer">
            備註：視線盲區與空間壓迫限駕駛視角（行車記錄器、鏡頭朝前水平拍攝）；門檻為教學示範用，僅供初步參考，不能取代現場勘查。
          </p>
        </section>
      </div>
    </section>
  </main>

  <!-- 9. 頁尾 -->
  <footer class="site-footer">
    <div class="footer-inner">
      <div>
        <strong>市政府道路巡檢系統｜靜態斑馬線危險度評估平台</strong>
        <span>純前端瀏覽器地端推論（ONNX Runtime Web + Ultralytics YOLO26n），影像資料不上傳雲端。</span>
      </div>
      <div class="mono">
        MODEL: ./best.onnx｜CLASS 0: crosswalk｜THRESHOLD: CONF 0.40 / IOU 0.45
      </div>
    </div>
  </footer>

  <script>
    // =========================================================================
    // 程式最上方常數定義區（所有推論與評估門檻皆集中於此，與頁面說明完全一致）
    // =========================================================================
    const MODEL_PATH = './best.onnx';
    const MODEL_INPUT_NAME = 'images';
    const MODEL_INPUT_SIZE = 640;
    const TARGET_CLASS_ID = 0;
    const TARGET_CLASS_NAME = 'crosswalk';

    // 後處理門檻
    const CONF_THRESHOLD = 0.4;
    const IOU_THRESHOLD = 0.45;

    // 畫框視覺常數
    const BOX_COLOR = '#00FF00';
    const LETTERBOX_PAD_RGB = 'rgb(114, 114, 114)';

    // 像素分析 ROI 縮放上限
    const ROI_MAX_SIDE = 256;

    // 1. 標線清晰度（P90 - P10 灰階對比，0~2 分）
    const CLARITY_LOW_RISK_MIN = 80;     // >= 80 -> 0 分
    const CLARITY_MED_RISK_MIN = 50;     // 50 ~ 80 -> 1 分；< 50 -> 2 分

    // 2. 框內能見度（平均灰階，0~2 分）
    const VISIBILITY_GOOD_MIN = 70;      // 70 ~ 200 -> 0 分
    const VISIBILITY_GOOD_MAX = 200;
    const VISIBILITY_WARN_MIN = 40;      // 40 ~ 70 或 200 ~ 230 -> 1 分
    const VISIBILITY_WARN_MAX = 230;     // < 40 或 > 230 -> 2 分

    // 3. 完整度（任一側距影像邊緣比例，0~1 分）
    const EDGE_MARGIN_RATIO = 0.02;      // < 2% -> 1 分

    // 4. 視線盲區（底邊距離佔圖高比例，限駕駛視角，0~1 分）
    const BLIND_SPOT_BOTTOM_RATIO = 0.18; // < 0.18 -> 1 分

    // 5. 空間壓迫（框高佔圖高比例，限駕駛視角，0~1 分）
    const PRESSURE_HEIGHT_RATIO = 0.25;   // > 0.25 -> 1 分

    // 風險等級總分門檻（總分 0 ~ 7）
    const RISK_LOW_MAX = 1;              // <= 1 低風險
    const RISK_MED_MAX = 3;              // 2 ~ 3 中風險；>= 4 高風險

    const RISK_STYLES = {
      low:     { label: '低風險', color: '#2e7d32' },
      med:     { label: '中風險', color: '#ef6c00' },
      high:    { label: '高風險', color: '#c62828' },
      unknown: { label: '無法評估', color: '#616161' }
    };

    // =========================================================================
    // DOM 元素參照（保留必要 8 個 ID）
    // =========================================================================
    const imageInput = document.getElementById('imageInput');
    const statusEl = document.getElementById('status');
    const statusWrap = document.getElementById('statusWrap');
    const outputCanvas = document.getElementById('outputCanvas');
    const canvasStage = document.getElementById('canvasStage');
    const canvasPlaceholder = document.getElementById('canvasPlaceholder');
    const reportEl = document.getElementById('report');
    const reportTargetsEl = document.getElementById('reportTargets');
    const reportLevelEl = document.getElementById('reportLevel');
    const reportDetailEl = document.getElementById('reportDetail');
    const reportAdviceEl = document.getElementById('reportAdvice');
    const reportTimestampEl = document.getElementById('reportTimestamp');

    let session = null;

    // 狀態文字更新 helper
    function setStatus(message, state = 'ready') {
      statusEl.textContent = message;
      statusWrap.setAttribute('data-state', state);
    }

    // =========================================================================
    // 1. 頁面載入時載入 ONNX 模型
    // =========================================================================
    async function initModel() {
      imageInput.disabled = true;
      setStatus(`正在載入 YOLO26n 模型（${MODEL_PATH}），載入完成前暫停上傳……`, 'loading');

      try {
        if (typeof ort === 'undefined') {
          throw new Error('找不到 ONNX Runtime Web（ort），請確認網路連線後重新整理頁面。');
        }
        session = await ort.InferenceSession.create(MODEL_PATH, {
          executionProviders: ['wasm']
        });
        imageInput.disabled = false;
        setStatus('模型載入完成，請上傳街景照片以執行道路斑馬線危險度評估。', 'ready');
      } catch (err) {
        console.error('模型載入失敗：', err);
        imageInput.disabled = true;
        setStatus(
          `模型載入失敗：${err.message || err}（請確認 ${MODEL_PATH} 與 index.html 位於同一層，並透過本機或網頁伺服器開啟）`,
          'error'
        );
      }
    }

    // =========================================================================
    // 2. 前處理：Letterbox 等比例縮放 + 補灰邊 + CHW 正規化 (0~1)
    // =========================================================================
    function preprocessLetterbox(img) {
      const origW = img.naturalWidth;
      const origH = img.naturalHeight;
      const scale = Math.min(MODEL_INPUT_SIZE / origW, MODEL_INPUT_SIZE / origH);
      const resizedW = origW * scale;
      const resizedH = origH * scale;
      const padX = (MODEL_INPUT_SIZE - resizedW) / 2;
      const padY = (MODEL_INPUT_SIZE - resizedH) / 2;

      const prepCanvas = document.createElement('canvas');
      prepCanvas.width = MODEL_INPUT_SIZE;
      prepCanvas.height = MODEL_INPUT_SIZE;
      const ctx = prepCanvas.getContext('2d', { willReadFrequently: true });

      // 補灰色背景 rgb(114, 114, 114)，絕不直接拉伸原圖
      ctx.fillStyle = LETTERBOX_PAD_RGB;
      ctx.fillRect(0, 0, MODEL_INPUT_SIZE, MODEL_INPUT_SIZE);
      ctx.drawImage(img, padX, padY, resizedW, resizedH);

      const imageData = ctx.getImageData(0, 0, MODEL_INPUT_SIZE, MODEL_INPUT_SIZE).data;
      const pixelCount = MODEL_INPUT_SIZE * MODEL_INPUT_SIZE;
      const floatData = new Float32Array(3 * pixelCount);

      // RGB、數值 0~1、通道順序 CHW（先全部 R，再 G，再 B）
      for (let i = 0; i < pixelCount; i++) {
        const rgbaIdx = i * 4;
        floatData[i] = imageData[rgbaIdx] / 255.0;
        floatData[pixelCount + i] = imageData[rgbaIdx + 1] / 255.0;
        floatData[2 * pixelCount + i] = imageData[rgbaIdx + 2] / 255.0;
      }

      const tensor = new ort.Tensor('float32', floatData, [1, 3, MODEL_INPUT_SIZE, MODEL_INPUT_SIZE]);
      return { tensor, scale, padX, padY, origW, origH };
    }

    // =========================================================================
    // 3. 後處理：從 output.dims 讀取維度、座標還原與單一類別 NMS
    // =========================================================================
    function computeIoU(a, b) {
      const ix1 = Math.max(a.x1, b.x1);
      const iy1 = Math.max(a.y1, b.y1);
      const ix2 = Math.min(a.x2, b.x2);
      const iy2 = Math.min(a.y2, b.y2);
      const interW = Math.max(0, ix2 - ix1);
      const interH = Math.max(0, iy2 - iy1);
      const interArea = interW * interH;
      if (interArea <= 0) return 0;

      const areaA = (a.x2 - a.x1) * (a.y2 - a.y1);
      const areaB = (b.x2 - b.x1) * (b.y2 - b.y1);
      const unionArea = areaA + areaB - interArea;
      return unionArea > 0 ? interArea / unionArea : 0;
    }

    function singleClassNMS(boxes, iouThreshold) {
      const sorted = [...boxes].sort((a, b) => b.score - a.score);
      const kept = [];

      while (sorted.length > 0) {
        const best = sorted.shift();
        kept.push(best);
        for (let i = sorted.length - 1; i >= 0; i--) {
          if (computeIoU(best, sorted[i]) > iouThreshold) {
            sorted.splice(i, 1);
          }
        }
      }
      return kept;
    }

    function postprocessOutput(outputTensor, meta) {
      const dims = outputTensor.dims; // 例如 [1, 5, 8400]
      if (!dims || dims.length < 3) {
        throw new Error(`非預期的模型輸出維度：${JSON.stringify(dims)}`);
      }

      const numChannels = dims[1];
      const numBoxes = dims[2];
      const numClasses = numChannels - 4;
      if (numClasses <= TARGET_CLASS_ID) {
        throw new Error(`模型輸出類別數不足（dims=${JSON.stringify(dims)}）`);
      }

      const data = outputTensor.data;
      const { scale, padX, padY, origW, origH } = meta;
      const candidates = [];

      for (let i = 0; i < numBoxes; i++) {
        // 僅取類別 0（crosswalk）分數，分數已是 0~1，不套 sigmoid
        const score = data[(4 + TARGET_CLASS_ID) * numBoxes + i];
        if (score < CONF_THRESHOLD) continue;

        const cx = data[0 * numBoxes + i];
        const cy = data[1 * numBoxes + i];
        const w = data[2 * numBoxes + i];
        const h = data[3 * numBoxes + i];

        // 座標還原並限制在原圖範圍內
        let x1 = (cx - w / 2 - padX) / scale;
        let y1 = (cy - h / 2 - padY) / scale;
        let x2 = (cx + w / 2 - padX) / scale;
        let y2 = (cy + h / 2 - padY) / scale;

        x1 = Math.max(0, Math.min(origW, x1));
        y1 = Math.max(0, Math.min(origH, y1));
        x2 = Math.max(0, Math.min(origW, x2));
        y2 = Math.max(0, Math.min(origH, y2));

        if (x2 > x1 && y2 > y1) {
          candidates.push({ x1, y1, x2, y2, score });
        }
      }

      return singleClassNMS(candidates, IOU_THRESHOLD);
    }

    // =========================================================================
    // 4. 畫框：於 outputCanvas 繪製原圖、綠色邊界框與動態縮放標籤
    // =========================================================================
    function drawDetections(img, boxes) {
      const W = img.naturalWidth;
      const H = img.naturalHeight;

      outputCanvas.width = W;
      outputCanvas.height = H;
      outputCanvas.classList.add('has-image');
      canvasPlaceholder.style.display = 'none';

      const ctx = outputCanvas.getContext('2d');
      ctx.clearRect(0, 0, W, H);
      ctx.drawImage(img, 0, 0, W, H);

      const baseDim = Math.max(W, H);
      const lineWidth = Math.max(2, Math.round(baseDim * 0.004));
      const fontSize = Math.max(14, Math.round(baseDim * 0.022));
      const padH = Math.max(6, Math.round(fontSize * 0.35));
      const padV = Math.max(3, Math.round(fontSize * 0.22));

      ctx.font = `700 ${fontSize}px "IBM Plex Mono", "Noto Serif TC", sans-serif`;
      ctx.textBaseline = 'top';

      for (const box of boxes) {
        const bw = box.x2 - box.x1;
        const bh = box.y2 - box.y1;

        ctx.strokeStyle = BOX_COLOR;
        ctx.lineWidth = lineWidth;
        ctx.strokeRect(box.x1, box.y1, bw, bh);

        const label = `${TARGET_CLASS_NAME} ${(box.score * 100).toFixed(1)}%`;
        const textWidth = ctx.measureText(label).width;
        const labelW = textWidth + padH * 2;
        const labelH = fontSize + padV * 2;

        let labelX = box.x1;
        if (labelX + labelW > W) {
          labelX = Math.max(0, W - labelW);
        }
        let labelY = box.y1 - labelH;
        if (labelY < 0) {
          labelY = box.y1;
        }

        ctx.fillStyle = BOX_COLOR;
        ctx.fillRect(labelX, labelY, labelW, labelH);

        ctx.fillStyle = '#000000';
        ctx.fillText(label, labelX + padH, labelY + padV);
      }
    }

    // =========================================================================
    // 5. 像素與幾何評估引擎（嚴格自「原圖」裁切 ROI，不從畫框畫面取值）
    // =========================================================================
    function analyzeCrosswalk(origImg, topBox) {
      const imgW = origImg.naturalWidth;
      const imgH = origImg.naturalHeight;

      const sx = topBox.x1;
      const sy = topBox.y1;
      const sw = Math.max(1, topBox.x2 - topBox.x1);
      const sh = Math.max(1, topBox.y2 - topBox.y1);

      // 裁出後縮小到最長邊 256 像素再計算
      const roiScale = Math.min(1, ROI_MAX_SIDE / Math.max(sw, sh));
      const roiW = Math.max(1, Math.round(sw * roiScale));
      const roiH = Math.max(1, Math.round(sh * roiScale));

      const roiCanvas = document.createElement('canvas');
      roiCanvas.width = roiW;
      roiCanvas.height = roiH;
      const roiCtx = roiCanvas.getContext('2d', { willReadFrequently: true });
      roiCtx.drawImage(origImg, sx, sy, sw, sh, 0, 0, roiW, roiH);

      const pixels = roiCtx.getImageData(0, 0, roiW, roiH).data;
      const totalPixels = roiW * roiH;
      const hist = new Uint32Array(256);
      let graySum = 0;

      for (let i = 0; i < totalPixels; i++) {
        const idx = i * 4;
        const r = pixels[idx];
        const g = pixels[idx + 1];
        const b = pixels[idx + 2];
        const gray = 0.299 * r + 0.587 * g + 0.114 * b;
        graySum += gray;

        const bin = Math.max(0, Math.min(255, Math.round(gray)));
        hist[bin]++;
      }

      // 以 256 格直方圖計算第 10 與第 90 百分位
      const p10Target = totalPixels * 0.1;
      const p90Target = totalPixels * 0.9;
      let cumulative = 0;
      let p10 = 0;
      let p90 = 255;
      let foundP10 = false;

      for (let bin = 0; bin < 256; bin++) {
        cumulative += hist[bin];
        if (!foundP10 && cumulative >= p10Target) {
          p10 = bin;
          foundP10 = true;
        }
        if (cumulative >= p90Target) {
          p90 = bin;
          break;
        }
      }

      // 指標 1：標線清晰度（0~2 分）
      const contrast = p90 - p10;
      let clarityScore = 0;
      if (contrast >= CLARITY_LOW_RISK_MIN) {
        clarityScore = 0;
      } else if (contrast >= CLARITY_MED_RISK_MIN) {
        clarityScore = 1;
      } else {
        clarityScore = 2;
      }

      // 指標 2：框內能見度（0~2 分）
      const meanGray = graySum / totalPixels;
      let visibilityScore = 0;
      let visibilityState = '適中';
      if (meanGray >= VISIBILITY_GOOD_MIN && meanGray <= VISIBILITY_GOOD_MAX) {
        visibilityScore = 0;
        visibilityState = '適中';
      } else if (
        (meanGray >= VISIBILITY_WARN_MIN && meanGray < VISIBILITY_GOOD_MIN) ||
        (meanGray > VISIBILITY_GOOD_MAX && meanGray <= VISIBILITY_WARN_MAX)
      ) {
        visibilityScore = 1;
        visibilityState = meanGray < VISIBILITY_GOOD_MIN ? '偏暗' : '偏亮';
      } else {
        visibilityScore = 2;
        visibilityState = meanGray < VISIBILITY_WARN_MIN ? '過暗' : '過曝';
      }

      // 指標 3：完整度（0~1 分）
      const touchedSides = [];
      if (topBox.x1 < imgW * EDGE_MARGIN_RATIO) touchedSides.push('左側');
      if (imgW - topBox.x2 < imgW * EDGE_MARGIN_RATIO) touchedSides.push('右側');
      if (topBox.y1 < imgH * EDGE_MARGIN_RATIO) touchedSides.push('上側');
      if (imgH - topBox.y2 < imgH * EDGE_MARGIN_RATIO) touchedSides.push('下側');
      const completenessScore = touchedSides.length > 0 ? 1 : 0;

      // 指標 4：視線盲區（0~1 分，限駕駛視角）
      const bottomDistRatio = (imgH - topBox.y2) / imgH;
      const blindSpotScore = bottomDistRatio < BLIND_SPOT_BOTTOM_RATIO ? 1 : 0;

      // 指標 5：空間壓迫（0~1 分，限駕駛視角）
      const heightRatio = (topBox.y2 - topBox.y1) / imgH;
      const pressureScore = heightRatio > PRESSURE_HEIGHT_RATIO ? 1 : 0;

      const totalScore =
        clarityScore + visibilityScore + completenessScore + blindSpotScore + pressureScore;

      let riskKey = 'low';
      if (totalScore <= RISK_LOW_MAX) {
        riskKey = 'low';
      } else if (totalScore <= RISK_MED_MAX) {
        riskKey = 'med';
      } else {
        riskKey = 'high';
      }

      return {
        p10,
        p90,
        contrast,
        clarityScore,
        meanGray,
        visibilityScore,
        visibilityState,
        touchedSides,
        completenessScore,
        bottomDistRatio,
        blindSpotScore,
        heightRatio,
        pressureScore,
        totalScore,
        risk: RISK_STYLES[riskKey]
      };
    }

    // =========================================================================
    // 6. 產生並顯示評估報告
    // =========================================================================
    function renderReport(origImg, boxes) {
      const nowStr = new Date().toLocaleString('zh-TW', { hour12: false });
      reportTimestampEl.textContent = `市政府道路巡檢系統・檢核時間 ${nowStr}`;

      if (boxes.length === 0) {
        const unknown = RISK_STYLES.unknown;

        reportTargetsEl.innerHTML = '共偵測到 <strong>0</strong> 處斑馬線（無符合信心門檻 ≥ 40% 之目標）';
        reportLevelEl.innerHTML = `
          <span class="badge" style="background-color: ${unknown.color};">${unknown.label}</span>
          <span class="score-readout">未偵測到斑馬線，無法計分</span>
        `;

        reportDetailEl.innerHTML = `
          <table class="detail">
            <thead>
              <tr>
                <th>評估指標</th>
                <th>實際數值</th>
                <th>得分</th>
              </tr>
            </thead>
            <tbody>
              <tr><td class="col-strong">標線清晰度</td><td>—（無斑馬線框）</td><td class="mono">— / 2</td></tr>
              <tr><td class="col-strong">框內能見度</td><td>—（無斑馬線框）</td><td class="mono">— / 2</td></tr>
              <tr><td class="col-strong">完整度</td><td>—（無斑馬線框）</td><td class="mono">— / 1</td></tr>
              <tr><td class="col-strong">視線盲區（限駕駛視角）</td><td>—（無斑馬線框）</td><td class="mono">— / 1</td></tr>
              <tr><td class="col-strong">空間壓迫（限駕駛視角）</td><td>—（無斑馬線框）</td><td class="mono">— / 1</td></tr>
            </tbody>
          </table>
        `;

        reportAdviceEl.innerHTML = `
          <ul>
            <li><strong>確認標線現況：</strong>影像中未檢出斑馬線，請確認該路口標線是否已嚴重磨損、褪色，或遭前方車輛與障礙物遮擋。</li>
            <li><strong>建議重新取景：</strong>請更換光線均勻、對焦清晰且完整涵蓋路口斑馬線範圍的行車記錄器水平視角照片，重新上傳評估。</li>
          </ul>
        `;
      } else {
        // 多條斑馬線時以信心最高者分析（NMS 已由高至低排序）
        const topBox = boxes[0];
        const analysis = analyzeCrosswalk(origImg, topBox);
        const topConfPct = (topBox.score * 100).toFixed(1);

        reportTargetsEl.innerHTML =
          boxes.length > 1
            ? `共偵測到 <strong>${boxes.length}</strong> 處斑馬線（以最高信心者進行分析），最高信心 <strong>${topConfPct}%</strong>`
            : `共偵測到 <strong>1</strong> 處斑馬線（以最高信心者進行分析），最高信心 <strong>${topConfPct}%</strong>`;

        reportLevelEl.innerHTML = `
          <span class="badge" style="background-color: ${analysis.risk.color};">${analysis.risk.label}</span>
          <span class="score-readout">總分 ${analysis.totalScore} / 7</span>
        `;

        const sideText =
          analysis.touchedSides.length > 0
            ? `貼近${analysis.touchedSides.join('、')}（< 2%）`
            : '四側皆未貼邊（完整入鏡）';

        reportDetailEl.innerHTML = `
          <table class="detail">
            <thead>
              <tr>
                <th>評估指標</th>
                <th>實際數值</th>
                <th>得分</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="col-strong">標線清晰度</td>
                <td>對比 ${analysis.contrast}（P90 ${analysis.p90} − P10 ${analysis.p10}）</td>
                <td class="mono">${analysis.clarityScore} / 2</td>
              </tr>
              <tr>
                <td class="col-strong">框內能見度</td>
                <td>平均灰階 ${analysis.meanGray.toFixed(1)}（${analysis.visibilityState}）</td>
                <td class="mono">${analysis.visibilityScore} / 2</td>
              </tr>
              <tr>
                <td class="col-strong">完整度</td>
                <td>${sideText}</td>
                <td class="mono">${analysis.completenessScore} / 1</td>
              </tr>
              <tr>
                <td class="col-strong">視線盲區（限駕駛視角）</td>
                <td>底邊距離 ${(analysis.bottomDistRatio * 100).toFixed(1)}%（門檻 &lt; 18%）</td>
                <td class="mono">${analysis.blindSpotScore} / 1</td>
              </tr>
              <tr>
                <td class="col-strong">空間壓迫（限駕駛視角）</td>
                <td>高度佔比 ${(analysis.heightRatio * 100).toFixed(1)}%（門檻 &gt; 25%）</td>
                <td class="mono">${analysis.pressureScore} / 1</td>
              </tr>
            </tbody>
          </table>
        `;

        // 系統建議：僅針對有得分之項目各列一條具體建議
        const adviceItems = [];

        if (analysis.clarityScore > 0) {
          adviceItems.push(
            `<li><strong>標線清晰度（${analysis.clarityScore} 分）：</strong>框內灰階對比僅 ${analysis.contrast}，顯示標線與鋪面反差不足，可能已有褪色或磨損，建議安排現場勘查並評估重新補漆。</li>`
          );
        }

        if (analysis.visibilityScore > 0) {
          if (analysis.meanGray < VISIBILITY_GOOD_MIN) {
            adviceItems.push(
              `<li><strong>框內能見度（${analysis.visibilityScore} 分）：</strong>框內平均灰階為 ${analysis.meanGray.toFixed(1)}（${analysis.visibilityState}），路口環境光線不足或受陰影影響，建議檢視夜間路燈照明配置並於日間複檢。</li>`
            );
          } else {
            adviceItems.push(
              `<li><strong>框內能見度（${analysis.visibilityScore} 分）：</strong>框內平均灰階達 ${analysis.meanGray.toFixed(1)}（${analysis.visibilityState}），可能受強光直射、逆光或路面反光影響辨識，建議調整拍攝角度複檢。</li>`
            );
          }
        }

        if (analysis.completenessScore > 0) {
          adviceItems.push(
            `<li><strong>完整度（${analysis.completenessScore} 分）：</strong>斑馬線框貼近影像${analysis.touchedSides.join('、')}（距邊緣小於 2%），標線可能遭畫面裁切或遮擋，建議調整距離使斑馬線完整入鏡後再行評估。</li>`
          );
        }

        if (analysis.blindSpotScore > 0) {
          adviceItems.push(
            `<li><strong>視線盲區（${analysis.blindSpotScore} 分）：</strong>斑馬線底邊距畫面下緣僅 ${(analysis.bottomDistRatio * 100).toFixed(1)}%（低於 18%），以駕駛視角而言已逼近車頭視線盲區，行經路口請提前減速並留意車前死角。</li>`
          );
        }

        if (analysis.pressureScore > 0) {
          adviceItems.push(
            `<li><strong>空間壓迫（${analysis.pressureScore} 分）：</strong>斑馬線高度佔畫面 ${(analysis.heightRatio * 100).toFixed(1)}%（高於 25%），代表距離標線過近且空間壓迫感偏高，建議預留更充裕煞停距離或退後取景複檢。</li>`
          );
        }

        if (adviceItems.length === 0) {
          adviceItems.push(
            '<li><strong>標線狀態良好：</strong>五項靜態評估指標皆為 0 分，目前標線清晰度、能見度與空間條件皆在基準範圍內；惟實際通過路口仍須留意號誌、往來車況與行人動態。</li>'
          );
        }

        reportAdviceEl.innerHTML = `<ul>${adviceItems.join('')}</ul>`;
      }

      // 顯示報告並套用進場動畫
      reportEl.hidden = false;
      reportEl.classList.remove('report-reveal');
      void reportEl.offsetWidth;
      reportEl.classList.add('report-reveal');
    }

    // =========================================================================
    // 7. 圖片載入與完整推論流程（含 try/catch 與 object URL 釋放）
    // =========================================================================
    function loadImageFromUrl(url) {
      return new Promise((resolve, reject) => {
        const img = new Image();
        img.onload = () => resolve(img);
        img.onerror = () => reject(new Error('圖片解碼失敗，請確認檔案為有效影像格式。'));
        img.src = url;
      });
    }

    imageInput.addEventListener('change', async (event) => {
      const file = event.target.files && event.target.files[0];
      if (!file) return;

      if (!session) {
        setStatus('模型尚未載入完成，無法執行辨識。', 'error');
        return;
      }

      // 開始新的辨識前先隱藏舊報告
      reportEl.hidden = true;
      canvasStage.classList.add('is-scanning');
      setStatus(`正在分析影像「${file.name}」，請稍候……`, 'loading');

      const objectUrl = URL.createObjectURL(file);

      try {
        const img = await loadImageFromUrl(objectUrl);

        // 1) Letterbox 前處理
        const prep = preprocessLetterbox(img);

        // 2) ONNX 推論
        const feeds = { [MODEL_INPUT_NAME]: prep.tensor };
        const results = await session.run(feeds);
        const firstKey = Object.keys(results)[0];
        if (!firstKey) {
          throw new Error('模型推論未回傳任何輸出張量。');
        }

        // 3) 後處理與單一類別 NMS
        const boxes = postprocessOutput(results[firstKey], prep);

        // 4) 繪製畫面與框線
        drawDetections(img, boxes);

        // 5) 以原圖進行像素分析並渲染評估報告
        renderReport(img, boxes);

        // 6) 更新狀態文字顯示斑馬線偵測數量
        if (boxes.length > 0) {
          setStatus(`辨識完成：共偵測到 ${boxes.length} 處斑馬線（crosswalk），已產生評估報告。`, 'ready');
        } else {
          setStatus('辨識完成：共偵測到 0 處斑馬線（未達信心門檻或畫面無標線）。', 'ready');
        }
      } catch (err) {
        console.error('推論流程發生錯誤：', err);
        reportEl.hidden = true;
        setStatus(`推論失敗：${err.message || err}`, 'error');
      } finally {
        // 推論完成後務必釋放 object URL
        URL.revokeObjectURL(objectUrl);
        canvasStage.classList.remove('is-scanning');
      }
    });

    // =========================================================================
    // 8. 動態效果：捲動進度條 & 章節進場觀察器（遵循 prefers-reduced-motion）
    // =========================================================================
    (function initMotion() {
      const progressBar = document.getElementById('scrollProgress');
      const reveals = document.querySelectorAll('.reveal');
      const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      window.addEventListener(
        'scroll',
        () => {
          const docHeight = document.documentElement.scrollHeight - window.innerHeight;
          const pct = docHeight > 0 ? Math.min(100, (window.scrollY / docHeight) * 100) : 0;
          progressBar.style.width = `${pct}%`;
        },
        { passive: true }
      );

      if (prefersReduced || !('IntersectionObserver' in window)) {
        reveals.forEach((el) => el.classList.add('is-visible'));
        return;
      }

      const observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add('is-visible');
              observer.unobserve(entry.target);
            }
          });
        },
        { threshold: 0.1 }
      );

      reveals.forEach((el) => observer.observe(el));
    })();

    // 啟動模型載入
    window.addEventListener('DOMContentLoaded', initModel);
  </script>
</body>
</html>
