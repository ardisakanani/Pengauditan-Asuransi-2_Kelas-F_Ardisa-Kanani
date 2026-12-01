<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sistem Arsitektur Sampling Audit — Pengujian Rincian Saldo</title>

  <!-- Typography: IBM Plex Sans & IBM Plex Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&family=IBM+Plex+Sans:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

  <!-- Icons: Lucide Icons -->
  <script src="https://unpkg.com/lucide@1.43.0/dist/umd/lucide.min.js"></script>

  <style>
    :root {
      color-scheme: light dark;

      /* Carbon Design System Base Palette */
      --background: #0f1319;
      --surface-container-lowest: #090c10;
      --surface-container-low: #161b22;
      --surface-container: #1c222d;
      --surface-container-high: #242c3a;
      --surface-container-highest: #2d3748;

      /* Ink / Typography */
      --on-surface: #f0f3f6;
      --on-surface-variant: #9aa5b5;
      --on-surface-subtle: #6b778c;

      /* Borders & Rules */
      --outline: #384252;
      --outline-variant: #252d3a;

      /* Accents */
      --primary: #388bfd;
      --tertiary: #2ea043;
      --positive: #3fb950;
      --warning: #d29922;
      --error: #f85149;

      /* Typed Wire & Node Colors */
      --flow-plan: #388bfd;       /* Biru: Perencanaan & Strategi */
      --flow-select: #d29922;     /* Amber: Desain & Unit Sampel */
      --flow-test: #a371f7;       /* Ungu: Prosedur Pengujian */
      --flow-eval: #3fb950;       /* Hijau: Evaluasi & Putusan */
      --flow-alert: #f85149;      /* Merah: Deteksi Salah Saji & Risiko */
      --flow-cyan: #39c5cf;       /* Cyan: Model Matematis & MUS */

      /* Fonts */
      --font-headline: 'IBM Plex Sans', -apple-system, sans-serif;
      --font-body: 'IBM Plex Sans', -apple-system, sans-serif;
      --font-label: 'IBM Plex Mono', monospace;

      /* Spacing Scale */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2rem;
      --space-2xl: 3rem;

      --dur-micro: 120ms;
      --dur-short: 220ms;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      min-height: 100%;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: 15px;
      line-height: 1.5;
      overflow-x: clip;
      -webkit-font-smoothing: antialiased;
    }

    /* Scrollbars */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: var(--surface-container-lowest); }
    ::-webkit-scrollbar-thumb { background: var(--surface-container-highest); border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: var(--outline); }

    .app-shell {
      display: flex;
      flex-direction: column;
      min-height: 100vh;
      max-width: 1480px;
      margin: 0 auto;
      padding: 0 var(--space-md);
    }

    /* Header */
    .masthead {
      border-bottom: 1px solid var(--outline-variant);
      padding: var(--space-md) 0;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-md);
    }

    .brand-block { display: flex; flex-direction: column; gap: 2px; }
    .brand-tag {
      font-family: var(--font-label);
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .brand-tag .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background-color: var(--positive);
      box-shadow: 0 0 8px rgba(63, 185, 80, 0.6);
      display: inline-block;
    }

    .brand-title {
      font-family: var(--font-headline);
      font-size: 1.45rem;
      font-weight: 300;
      letter-spacing: -0.02em;
      color: var(--on-surface);
    }
    .brand-title strong { font-weight: 600; color: #ffffff; }
    .brand-desc { font-size: 0.85rem; color: var(--on-surface-variant); }

    /* KPIs */
    .kpi-deck { display: flex; flex-wrap: wrap; gap: var(--space-sm); align-items: center; }
    .kpi-chip {
      background: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      padding: 6px 12px;
      display: flex;
      flex-direction: column;
      min-width: 130px;
    }
    .kpi-chip .kpi-label {
      font-family: var(--font-label);
      font-size: 0.68rem;
      color: var(--on-surface-subtle);
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }
    .kpi-chip .kpi-val {
      font-family: var(--font-label);
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--on-surface);
    }

    /* Tabs */
    .tab-bar {
      display: flex;
      overflow-x: auto;
      border-bottom: 1px solid var(--outline-variant);
      background: var(--surface-container-lowest);
      margin-top: var(--space-sm);
    }

    .tab-btn {
      background: none;
      border: none;
      border-bottom: 2px solid transparent;
      padding: 12px 18px;
      font-family: var(--font-headline);
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--on-surface-variant);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      white-space: nowrap;
      transition: color var(--dur-micro) ease, border-color var(--dur-micro) ease;
    }
    .tab-btn:hover { color: var(--on-surface); background: var(--surface-container-low); }
    .tab-btn.active { color: #ffffff; border-bottom-color: var(--primary); background: var(--surface-container); }
    .tab-btn svg { width: 16px; height: 16px; stroke-width: 2; }

    .tab-content { display: none; padding: var(--space-lg) 0 var(--space-2xl) 0; }
    .tab-content.active { display: block; animation: fadeIn var(--dur-short) ease; }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .section-lead {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-bottom: var(--space-md);
      border-bottom: 1px solid var(--outline-variant);
      padding-bottom: var(--space-sm);
      flex-wrap: wrap;
      gap: var(--space-sm);
    }
    .section-heading {
      font-family: var(--font-headline);
      font-size: 1.25rem;
      font-weight: 600;
      color: #ffffff;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .section-sub { font-size: 0.85rem; color: var(--on-surface-variant); }

    .card {
      background: var(--surface-container);
      border: 1px solid var(--outline-variant);
      padding: var(--space-md);
      position: relative;
    }

    /* Diagram Styles */
    .diag-wrapper {
      display: grid;
      grid-template-columns: minmax(0, 1fr) 360px;
      gap: var(--space-md);
    }
    @media (max-width: 1080px) { .diag-wrapper { grid-template-columns: 1fr; } }

    .diag-canvas-panel {
      background: var(--surface-container-lowest);
      border: 1px solid var(--outline-variant);
      padding: var(--space-md);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }

    .diag-legend {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      font-size: 0.78rem;
      font-family: var(--font-label);
      background: var(--surface-container-low);
      padding: 8px 14px;
      border: 1px solid var(--outline-variant);
    }
    .legend-item { display: flex; align-items: center; gap: 6px; }
    .legend-color { width: 12px; height: 12px; border-radius: 2px; }

    /* SVG Schematic */
    .svg-schematic-container {
      background: var(--surface-container-lowest);
      border: 1px solid var(--outline-variant);
      padding: 12px;
      position: relative;
      overflow-x: auto;
    }
    .svg-schematic-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-family: var(--font-label);
      font-size: 0.75rem;
      color: var(--on-surface-subtle);
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    @keyframes dashFlow {
      from { stroke-dashoffset: 40; }
      to { stroke-dashoffset: 0; }
    }
    @keyframes dashFlowRev {
      from { stroke-dashoffset: 0; }
      to { stroke-dashoffset: 40; }
    }
    .flow-wire { stroke-dasharray: 6, 4; animation: dashFlow 3s linear infinite; }
    .flow-wire-rev { stroke-dasharray: 6, 4; animation: dashFlowRev 3s linear infinite; }

    .svg-node { cursor: pointer; transition: filter 0.15s ease; }
    .svg-node:hover rect { stroke-width: 1.5; stroke: var(--primary) !important; }

    /* Pipeline Phases */
    .phases-pipeline {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: var(--space-md);
    }
    @media (max-width: 860px) { .phases-pipeline { grid-template-columns: 1fr; } }

    .phase-column {
      background: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      display: flex;
      flex-direction: column;
    }
    .phase-header {
      padding: 10px 14px;
      border-bottom: 1px solid var(--outline-variant);
      font-family: var(--font-label);
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .phase-header.phase-1 { border-top: 3px solid var(--flow-plan); color: var(--flow-plan); }
    .phase-header.phase-2 { border-top: 3px solid var(--flow-test); color: var(--flow-test); }
    .phase-header.phase-3 { border-top: 3px solid var(--flow-eval); color: var(--flow-eval); }

    .phase-nodes { padding: var(--space-sm); display: flex; flex-direction: column; gap: var(--space-sm); flex: 1; }

    .wf-node {
      background: var(--surface-container);
      border: 1px solid var(--outline-variant);
      padding: 10px 12px;
      cursor: pointer;
      position: relative;
      transition: border-color var(--dur-micro) ease, background-color var(--dur-micro) ease, transform var(--dur-micro) ease;
    }
    .wf-node:hover {
      background: var(--surface-container-high);
      border-color: var(--primary);
      transform: translateY(-1px);
    }
    .wf-node.selected {
      border-color: var(--primary);
      background: var(--surface-container-high);
      box-shadow: 0 0 0 1px var(--primary);
    }

    .wf-node-head { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 4px; }
    .wf-node-step { font-family: var(--font-label); font-size: 0.72rem; color: var(--on-surface-subtle); font-weight: 600; }
    .wf-node-badge {
      font-family: var(--font-label);
      font-size: 0.65rem;
      padding: 1px 6px;
      border-radius: 2px;
      text-transform: uppercase;
      font-weight: 600;
    }
    .badge-plan { background: rgba(56, 139, 253, 0.15); color: #79c0ff; border: 1px solid rgba(56, 139, 253, 0.4); }
    .badge-select { background: rgba(210, 153, 34, 0.15); color: #e3b341; border: 1px solid rgba(210, 153, 34, 0.4); }
    .badge-test { background: rgba(163, 113, 247, 0.15); color: #d2a8ff; border: 1px solid rgba(163, 113, 247, 0.4); }
    .badge-eval { background: rgba(63, 185, 80, 0.15); color: #7ee787; border: 1px solid rgba(63, 185, 80, 0.4); }
    .badge-alert { background: rgba(248, 81, 73, 0.15); color: #ffa198; border: 1px solid rgba(248, 81, 73, 0.4); }

    .wf-node-title { font-family: var(--font-headline); font-size: 0.88rem; font-weight: 600; color: #ffffff; margin-bottom: 2px; }
    .wf-node-sub { font-size: 0.76rem; color: var(--on-surface-variant); line-height: 1.35; }
    .wf-node-footer {
      margin-top: 6px;
      padding-top: 6px;
      border-top: 1px dashed var(--outline-variant);
      display: flex;
      justify-content: space-between;
      font-family: var(--font-label);
      font-size: 0.68rem;
      color: var(--on-surface-subtle);
    }

    /* Inspector */
    .inspector-panel {
      background: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      display: flex;
      flex-direction: column;
    }
    .inspector-header { padding: var(--space-md); border-bottom: 1px solid var(--outline-variant); background: var(--surface-container); }
    .inspector-body { padding: var(--space-md); display: flex; flex-direction: column; gap: var(--space-md); overflow-y: auto; max-height: 720px; }
    .prop-group { display: flex; flex-direction: column; gap: 4px; }
    .prop-label { font-family: var(--font-label); font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.05em; color: var(--on-surface-subtle); }
    .prop-val { font-size: 0.88rem; color: var(--on-surface); line-height: 1.45; }
    .formula-callout {
      background: var(--surface-container-lowest);
      border-left: 3px solid var(--primary);
      padding: 10px 12px;
      font-family: var(--font-label);
      font-size: 0.84rem;
      color: #c8e1ff;
    }
    .audit-tip {
      background: rgba(210, 153, 34, 0.08);
      border: 1px solid rgba(210, 153, 34, 0.3);
      padding: 10px 12px;
      font-size: 0.82rem;
      color: #e3b341;
      display: flex;
      gap: 8px;
    }

    /* Grid utilities */
    .grid-2col { display: grid; grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr); gap: var(--space-md); }
    .grid-3col { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: var(--space-md); }
    @media (max-width: 992px) { .grid-2col, .grid-3col { grid-template-columns: 1fr; } }

    /* Form Controls */
    .form-group { display: flex; flex-direction: column; gap: 4px; margin-bottom: var(--space-sm); }
    .form-label {
      font-family: var(--font-label);
      font-size: 0.75rem;
      text-transform: uppercase;
      color: var(--on-surface-variant);
      letter-spacing: 0.05em;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .form-control, .form-select {
      background: var(--surface-container-lowest);
      border: 1px solid var(--outline);
      color: var(--on-surface);
      font-family: var(--font-label);
      font-size: 0.88rem;
      padding: 8px 10px;
      width: 100%;
      outline: none;
    }
    .form-control:focus, .form-select:focus { border-color: var(--primary); box-shadow: 0 0 0 1px var(--primary); }
    .form-range { width: 100%; accent-color: var(--primary); cursor: pointer; }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 16px;
      font-family: var(--font-headline);
      font-size: 0.85rem;
      font-weight: 500;
      border: 1px solid transparent;
      cursor: pointer;
      text-decoration: none;
    }
    .btn-primary { background: var(--primary); color: #ffffff; }
    .btn-primary:hover { background: #2b77e6; }
    .btn-secondary { background: var(--surface-container-high); border-color: var(--outline); color: var(--on-surface); }
    .btn-secondary:hover { background: var(--surface-container-highest); border-color: var(--on-surface-variant); }
    .btn-sm { padding: 4px 10px; font-size: 0.75rem; font-family: var(--font-label); }

    /* Tables */
    .data-table-container { overflow-x: auto; border: 1px solid var(--outline-variant); background: var(--surface-container-lowest); }
    .data-table { width: 100%; border-collapse: collapse; font-size: 0.82rem; text-align: left; }
    .data-table th {
      background: var(--surface-container-low);
      color: var(--on-surface-subtle);
      font-family: var(--font-label);
      font-weight: 600;
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: 8px 10px;
      border-bottom: 1px solid var(--outline-variant);
    }
    .data-table td { padding: 8px 10px; border-bottom: 1px solid var(--outline-variant); color: var(--on-surface); font-family: var(--font-label); }
    .data-table tr:hover td { background: var(--surface-container-low); }
    .text-right { text-align: right; }
    .text-center { text-align: center; }

    /* Verdicts */
    .verdict-box {
      border: 1px solid;
      padding: var(--space-md);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
      margin-top: var(--space-md);
    }
    .verdict-box.pass { background: rgba(46, 160, 67, 0.1); border-color: var(--positive); color: #7ee787; }
    .verdict-box.fail { background: rgba(248, 81, 73, 0.1); border-color: var(--error); color: #ffa198; }
    .verdict-title { font-family: var(--font-headline); font-size: 1.1rem; font-weight: 700; display: flex; align-items: center; gap: 8px; }

    /* Risk Matrix */
    .matrix-grid {
      display: grid;
      grid-template-columns: 140px 1fr 1fr;
      border: 1px solid var(--outline);
      background: var(--surface-container-lowest);
    }
    .matrix-cell { padding: var(--space-md); border-bottom: 1px solid var(--outline); border-right: 1px solid var(--outline); display: flex; flex-direction: column; gap: 6px; }
    .matrix-cell.head { background: var(--surface-container-low); font-family: var(--font-label); font-size: 0.78rem; font-weight: 600; color: var(--on-surface-variant); text-transform: uppercase; justify-content: center; }
    .matrix-cell.risk-aria { background: rgba(248, 81, 73, 0.08); border-left: 3px solid var(--error); }
    .matrix-cell.risk-arir { background: rgba(210, 153, 34, 0.08); border-left: 3px solid var(--warning); }
    .matrix-cell.correct { background: rgba(46, 160, 67, 0.08); border-left: 3px solid var(--positive); }

    /* Trace Terminal */
    .trace-console {
      background: #05070a;
      border: 1px solid var(--outline);
      font-family: var(--font-label);
      font-size: 0.8rem;
      height: 380px;
      overflow-y: auto;
      padding: var(--space-sm);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .trace-entry { display: flex; gap: 10px; line-height: 1.4; padding: 2px 4px; border-radius: 2px; }
    .trace-entry:hover { background: rgba(255, 255, 255, 0.05); }
    .trace-time { color: var(--on-surface-subtle); flex-shrink: 0; }
    .trace-badge { font-size: 0.68rem; padding: 0 4px; border-radius: 2px; flex-shrink: 0; }
    .trace-badge.info { background: #1f3554; color: #79c0ff; }
    .trace-badge.sample { background: #382400; color: #e3b341; }
    .trace-badge.error { background: #451010; color: #ffa198; }
    .trace-badge.ok { background: #0c3315; color: #7ee787; }
    .trace-msg { color: var(--on-surface); }

    .footer-bar {
      border-top: 1px solid var(--outline-variant);
      padding: var(--space-md) 0;
      margin-top: auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-md);
      font-family: var(--font-label);
      font-size: 0.78rem;
      color: var(--on-surface-subtle);
    }
  </style>
</head>
<body>

<div class="app-shell">
  <!-- Masthead -->
  <header class="masthead">
    <div class="brand-block">
      <div class="brand-tag">
        <span class="status-dot"></span>
        <span>MODUL AUDIT SISTEMIK &bull; ARENS 18TH ED. BAB 17</span>
      </div>
      <h1 class="brand-title">Arsitektur Sampling Audit: <strong>Pengujian Rincian Saldo</strong></h1>
      <p class="brand-desc">Kerangka Terintegrasi Uji Moneter, Model Risiko ARIA/ARIR, dan Generalisasi Misstatement Bound</p>
    </div>

    <div class="kpi-deck">
      <div class="kpi-chip">
        <span class="kpi-label">Model Risiko Audit</span>
        <span class="kpi-val">PDR = AAR/(IR&times;CR)</span>
      </div>
      <div class="kpi-chip">
        <span class="kpi-label">Standar Rujukan</span>
        <span class="kpi-val">SA 530 / SAS 142</span>
      </div>
      <div class="kpi-chip">
        <span class="kpi-label">Fokus Pengujian</span>
        <span class="kpi-val" style="color: var(--flow-plan);">Monetary ($ Nilai)</span>
      </div>
      <div class="kpi-chip">
        <span class="kpi-label">Status Mesin</span>
        <span class="kpi-val" style="color: var(--positive);">VERIFIED / RUNNING</span>
      </div>
    </div>
  </header>

  <!-- Navigation Tabs -->
  <nav class="tab-bar">
    <button class="tab-btn active" onclick="switchTab('tab-architecture')">
      <i data-lucide="network"></i>
      1. Arsitektur Alur Kerja (14 Langkah)
    </button>
    <button class="tab-btn" onclick="switchTab('tab-mus')">
      <i data-lucide="calculator"></i>
      2. Monetary Unit Sampling (MUS)
    </button>
    <button class="tab-btn" onclick="switchTab('tab-nonstat')">
      <i data-lucide="layers"></i>
      3. Sampling Nonstatistis &amp; Stratifikasi
    </button>
    <button class="tab-btn" onclick="switchTab('tab-variables')">
      <i data-lucide="trending-up"></i>
      4. Variables Sampling (Estimasi)
    </button>
    <button class="tab-btn" onclick="switchTab('tab-risk')">
      <i data-lucide="shield-alert"></i>
      5. Matriks Risiko ARIA &amp; ARIR
    </button>
    <button class="tab-btn" onclick="switchTab('tab-tracer')">
      <i data-lucide="terminal"></i>
      6. Konsol Trace &amp; Kertas Kerja
    </button>
  </nav>

  <!-- ========================================================================= -->
  <!-- TAB 1: ARSITEKTUR ALUR KERJA (14 LANGKAH TERINTEGRASI)                     -->
  <!-- ========================================================================= -->
  <main id="tab-architecture" class="tab-content active">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="git-merge" style="color: var(--primary);"></i>
          Topologi Pipeline: 14 Langkah Audit Sampling Pengujian Rincian Saldo
        </h2>
        <p class="section-sub">
          Struktur metodologi standar Arens et al. yang menghubungkan Fase Perencanaan, Pelaksanaan Pengujian, hingga Evaluasi Kelayakan Saldo Akun.
        </p>
      </div>
      <div class="legend-item">
        <span class="badge-plan wf-node-badge">Klik sembarang node untuk inspeksi detail teknis</span>
      </div>
    </div>

    <div class="diag-wrapper">
      <div class="diag-canvas-panel">
        <!-- Schema Legend -->
        <div class="diag-legend">
          <div class="legend-item">
            <span class="legend-color" style="background: var(--flow-plan);"></span>
            <span>Fase I: Perencanaan (Langkah 1–9)</span>
          </div>
          <div class="legend-item">
            <span class="legend-color" style="background: var(--flow-test);"></span>
            <span>Fase II: Seleksi &amp; Uji (Langkah 10–11)</span>
          </div>
          <div class="legend-item">
            <span class="legend-color" style="background: var(--flow-eval);"></span>
            <span>Fase III: Evaluasi &amp; Putusan (Langkah 12–14)</span>
          </div>
          <div class="legend-item">
            <span class="legend-color" style="background: var(--flow-alert);"></span>
            <span>Pemeriksaan Salah Saji Material</span>
          </div>
        </div>

        <!-- SVG Architecture Topology Diagram -->
        <div class="svg-schematic-container">
          <div class="svg-schematic-header">
            <span><i data-lucide="network" style="width: 14px; height: 14px; vertical-align: middle;"></i> Diagram Topologi Arsitektur Sampling &amp; Jalur Aliran Data</span>
            <span>Status: Aliran Wires Dinamis Aktif</span>
          </div>
          <svg viewBox="0 0 960 230" style="width: 100%; height: auto; display: block; font-family: var(--font-label);">
            <defs>
              <marker id="arrow-blue" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 8 5 L 0 9 z" fill="#388bfd"/>
              </marker>
              <marker id="arrow-amber" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 8 5 L 0 9 z" fill="#d29922"/>
              </marker>
              <marker id="arrow-purple" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 8 5 L 0 9 z" fill="#bc8cff"/>
              </marker>
              <marker id="arrow-green" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 8 5 L 0 9 z" fill="#3fb950"/>
              </marker>
              <marker id="arrow-red" viewBox="0 0 10 10" refX="6" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 8 5 L 0 9 z" fill="#f85149"/>
              </marker>
            </defs>

            <!-- GROUP 1: INPUT DATA & RISIKO -->
            <rect x="8" y="10" width="168" height="204" rx="3" fill="#161b22" stroke="#30363d" stroke-width="1"/>
            <text x="18" y="26" fill="#8b949e" font-size="10" font-weight="600">1. INPUT DATA &amp; RISIKO</text>
            
            <g class="svg-node" onclick="inspectNode(4)">
              <rect x="18" y="36" width="148" height="42" rx="2" fill="#0d1117" stroke="#388bfd" stroke-width="1"/>
              <text x="26" y="52" fill="#58a6ff" font-size="10" font-weight="600">Populasi Piutang Usaha</text>
              <text x="26" y="68" fill="#8b949e" font-size="9">N=40 Saldo &bull; Total $207.295</text>
            </g>

            <g class="svg-node" onclick="inspectNode(6)">
              <rect x="18" y="86" width="148" height="42" rx="2" fill="#0d1117" stroke="#388bfd" stroke-width="1"/>
              <text x="26" y="102" fill="#58a6ff" font-size="10" font-weight="600">Tolerable Misstatement (TM)</text>
              <text x="26" y="118" fill="#8b949e" font-size="9">Batas Materialitas: $15.000</text>
            </g>

            <g class="svg-node" onclick="inspectNode(7)">
              <rect x="18" y="136" width="148" height="68" rx="2" fill="#0d1117" stroke="#bc8cff" stroke-width="1"/>
              <text x="26" y="152" fill="#d2a8ff" font-size="10" font-weight="600">Model Risiko Audit</text>
              <text x="26" y="167" fill="#8b949e" font-size="8.5">PDR = AAR / (IR &times; CR)</text>
              <text x="26" y="181" fill="#8b949e" font-size="8.5">Tetapkan ARIA (mis. 5% / 10%)</text>
              <text x="26" y="195" fill="#58a6ff" font-size="8.5">&bull; Tentukan Faktor Keyakinan (R)</text>
            </g>

            <!-- GROUP 2: MESIN UKURAN SAMPEL -->
            <rect x="198" y="10" width="168" height="204" rx="3" fill="#161b22" stroke="#30363d" stroke-width="1"/>
            <text x="208" y="26" fill="#8b949e" font-size="10" font-weight="600">2. MESIN UKURAN SAMPEL</text>

            <g class="svg-node" onclick="inspectNode(9)">
              <rect x="208" y="36" width="148" height="74" rx="2" fill="#0d1117" stroke="#d29922" stroke-width="1"/>
              <text x="216" y="52" fill="#e3b341" font-size="10" font-weight="600">Formula Sampel AICPA</text>
              <text x="216" y="68" fill="#c9d1d9" font-size="9.5">n = (BV &times; Faktor R) / TM</text>
              <text x="216" y="83" fill="#8b949e" font-size="8.5">Pop. Bersih: $118.340</text>
              <text x="216" y="97" fill="#8b949e" font-size="8.5">Contoh: ($118k &times; 2) / $15k = 16</text>
            </g>

            <g class="svg-node" onclick="inspectNode(8)">
              <rect x="208" y="118" width="148" height="86" rx="2" fill="#0d1117" stroke="#30363d" stroke-width="1"/>
              <text x="216" y="134" fill="#c9d1d9" font-size="9.5" font-weight="600">Estimasi Salah Saji (EPER)</text>
              <text x="216" y="149" fill="#8b949e" font-size="8.5">Rasio EPER / TM</text>
              <text x="216" y="163" fill="#8b949e" font-size="8.5">Standar Deviasi Muka (&sigma;)</text>
              <text x="216" y="177" fill="#8b949e" font-size="8.5">Tolerable Overreliance</text>
              <text x="216" y="193" fill="#3fb950" font-size="8.5">&bull; Siap didistribusikan</text>
            </g>

            <!-- GROUP 3: METODOLOGI SAMPLING -->
            <rect x="388" y="10" width="186" height="204" rx="3" fill="#161b22" stroke="#30363d" stroke-width="1"/>
            <text x="398" y="26" fill="#8b949e" font-size="10" font-weight="600">3. CABANG METODOLOGI</text>

            <g class="svg-node" onclick="switchTab('tab-nonstat')">
              <rect x="398" y="36" width="166" height="48" rx="2" fill="#0d1117" stroke="#388bfd" stroke-width="1"/>
              <text x="406" y="52" fill="#58a6ff" font-size="9.5" font-weight="600">A. Nonstatistis Terstratifikasi</text>
              <text x="406" y="66" fill="#8b949e" font-size="8.5">Stratum 1 (> $15k) uji 100%</text>
              <text x="406" y="77" fill="#8b949e" font-size="8.5">Stratum 2 (9 item) &bull; Stratum 3 (7 item)</text>
            </g>

            <g class="svg-node" onclick="switchTab('tab-mus')">
              <rect x="398" y="90" width="166" height="54" rx="2" fill="#0d1117" stroke="#d29922" stroke-width="1"/>
              <text x="406" y="106" fill="#e3b341" font-size="9.5" font-weight="600">B. Monetary Unit Sampling (MUS)</text>
              <text x="406" y="120" fill="#8b949e" font-size="8.5">Unit Sampling: Dolar Individual</text>
              <text x="406" y="131" fill="#8b949e" font-size="8.5">Interval PPS = BV / n (Stratifikasi Otomatis)</text>
            </g>

            <g class="svg-node" onclick="switchTab('tab-variables')">
              <rect x="398" y="150" width="166" height="54" rx="2" fill="#0d1117" stroke="#bc8cff" stroke-width="1"/>
              <text x="406" y="166" fill="#d2a8ff" font-size="9.5" font-weight="600">C. Variables Sampling</text>
              <text x="406" y="180" fill="#8b949e" font-size="8.5">Estimasi Selisih, Rasio &amp; MPU</text>
              <text x="406" y="193" fill="#8b949e" font-size="8.5">Kurva Normal, ARIA + ARIR</text>
            </g>

            <!-- GROUP 4: EKSEKUSI PENGUJIAN -->
            <rect x="596" y="10" width="154" height="204" rx="3" fill="#161b22" stroke="#30363d" stroke-width="1"/>
            <text x="606" y="26" fill="#8b949e" font-size="10" font-weight="600">4. PELAKSANAAN AUDIT</text>

            <g class="svg-node" onclick="inspectNode(11)">
              <rect x="606" y="36" width="134" height="74" rx="2" fill="#0d1117" stroke="#388bfd" stroke-width="1"/>
              <text x="614" y="52" fill="#58a6ff" font-size="9.5" font-weight="600">Konfirmasi Piutang</text>
              <text x="614" y="67" fill="#8b949e" font-size="8.5">Kirim Permohonan Positif</text>
              <text x="614" y="80" fill="#8b949e" font-size="8.5">Rekonsiliasi Perbedaan Waktu</text>
              <text x="614" y="94" fill="#8b949e" font-size="8.5">Identifikasi Salah Saji Klien</text>
            </g>

            <g class="svg-node" onclick="inspectNode(11)">
              <rect x="606" y="118" width="134" height="86" rx="2" fill="#0d1117" stroke="#30363d" stroke-width="1"/>
              <text x="614" y="134" fill="#c9d1d9" font-size="9.5" font-weight="600">Prosedur Alternatif</text>
              <text x="614" y="149" fill="#8b949e" font-size="8.5">Untuk Non-Respons</text>
              <text x="614" y="163" fill="#8b949e" font-size="8.5">&bull; Cek Penerimaan Kas</text>
              <text x="614" y="177" fill="#8b949e" font-size="8.5">&bull; Cek Dokumen Kirim</text>
              <text x="614" y="191" fill="#8b949e" font-size="8.5">&bull; Cek Faktur &amp; Order</text>
            </g>

            <!-- GROUP 5: EVALUASI & PUTUSAN -->
            <rect x="772" y="10" width="180" height="204" rx="3" fill="#161b22" stroke="#30363d" stroke-width="1"/>
            <text x="782" y="26" fill="#8b949e" font-size="10" font-weight="600">5. EVALUASI &amp; GERBANG PUTUSAN</text>

            <g class="svg-node" onclick="inspectNode(12)">
              <rect x="782" y="36" width="160" height="48" rx="2" fill="#0d1117" stroke="#d29922" stroke-width="1"/>
              <text x="790" y="52" fill="#e3b341" font-size="9.5" font-weight="600">Proyeksi Salah Saji + Cadangan</text>
              <text x="790" y="66" fill="#8b949e" font-size="8.5">Point Estimate + Sampling Risk</text>
              <text x="790" y="77" fill="#8b949e" font-size="8.5">Upper Misstatement Bound (UMB)</text>
            </g>

            <g class="svg-node" onclick="inspectNode(14)">
              <polygon points="862,90 932,114 862,138 792,114" fill="#1f242c" stroke="#58a6ff" stroke-width="1"/>
              <text x="862" y="112" fill="#ffffff" font-size="9" font-weight="600" text-anchor="middle">Evaluasi Putusan</text>
              <text x="862" y="124" fill="#58a6ff" font-size="8.5" text-anchor="middle">UMB / Interval &le; TM?</text>
            </g>

            <g class="svg-node" onclick="inspectNode(14)">
              <!-- YES Path: Green -->
              <rect x="782" y="148" width="75" height="56" rx="2" fill="#0d1117" stroke="#3fb950" stroke-width="1"/>
              <text x="819" y="164" fill="#3fb950" font-size="9.5" font-weight="700" text-anchor="middle">YA (Lolos)</text>
              <text x="819" y="178" fill="#c9d1d9" font-size="8" text-anchor="middle">Saldo Diterima</text>
              <text x="819" y="192" fill="#8b949e" font-size="7.5" text-anchor="middle">Wajar Tanpa Modif</text>
            </g>

            <g class="svg-node" onclick="inspectNode(14)">
              <!-- NO Path: Red -->
              <rect x="867" y="148" width="75" height="56" rx="2" fill="#0d1117" stroke="#f85149" stroke-width="1"/>
              <text x="904" y="164" fill="#f85149" font-size="9.5" font-weight="700" text-anchor="middle">TIDAK (Tolak)</text>
              <text x="904" y="178" fill="#c9d1d9" font-size="8" text-anchor="middle">Saldo Ditolak</text>
              <text x="904" y="192" fill="#f85149" font-size="7.5" text-anchor="middle">&rarr; Jalur Loopback</text>
            </g>

            <!-- ANIMATED FLOW WIRES -->
            <path d="M 166 57 L 208 57" fill="none" stroke="#388bfd" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-blue)"/>
            <path d="M 166 170 L 208 160" fill="none" stroke="#bc8cff" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-purple)"/>

            <path d="M 356 73 L 375 73" fill="none" stroke="#d29922" stroke-width="1.5"/>
            <path d="M 375 73 L 375 60 L 398 60" fill="none" stroke="#388bfd" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-blue)"/>
            <path d="M 375 73 L 375 117 L 398 117" fill="none" stroke="#d29922" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-amber)"/>
            <path d="M 375 73 L 375 177 L 398 177" fill="none" stroke="#bc8cff" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-purple)"/>

            <path d="M 564 60 L 585 60 L 585 73 L 606 73" fill="none" stroke="#388bfd" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-blue)"/>
            <path d="M 564 117 L 585 117 L 585 73 L 606 73" fill="none" stroke="#d29922" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-amber)"/>
            <path d="M 564 177 L 585 177 L 585 161 L 606 161" fill="none" stroke="#bc8cff" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-purple)"/>

            <path d="M 740 73 L 760 73 L 760 60 L 782 60" fill="none" stroke="#d29922" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-amber)"/>
            <path d="M 740 161 L 760 161 L 760 60 L 782 60" fill="none" stroke="#388bfd" stroke-width="1.5" class="flow-wire" marker-end="url(#arrow-blue)"/>

            <path d="M 862 84 L 862 90" fill="none" stroke="#d29922" stroke-width="1.5"/>
            <path d="M 827 126 L 820 148" fill="none" stroke="#3fb950" stroke-width="1.5" marker-end="url(#arrow-green)"/>
            <path d="M 897 126 L 904 148" fill="none" stroke="#f85149" stroke-width="1.5" marker-end="url(#arrow-red)"/>

            <!-- Loopback Return Rail -->
            <path d="M 904 204 L 904 222 L 290 222 L 290 192" fill="none" stroke="#f85149" stroke-width="1.5" class="flow-wire-rev" marker-end="url(#arrow-red)"/>
            <text x="590" y="219" fill="#f85149" font-size="8.5" font-weight="600" text-anchor="middle">&larr; Jalur Loopback: Perluas Pengujian / Minta Koreksi Jurnal / Modifikasi Opini &larr;</text>
          </svg>
        </div>

        <!-- 3 Columns Pipeline Layout -->
        <div class="phases-pipeline">
          <!-- COLUMN 1: PHASE I -->
          <div class="phase-column">
            <div class="phase-header phase-1">
              <span>Fase I: Rencana Sampel</span>
              <span>Langkah 1–9</span>
            </div>
            <div class="phase-nodes">
              <div class="wf-node selected" id="node-1" onclick="inspectNode(1)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 01</span>
                  <span class="wf-node-badge badge-plan">Objektif</span>
                </div>
                <div class="wf-node-title">Nyatakan Tujuan Pengujian</div>
                <div class="wf-node-sub">Menilai apakah saldo akun (mis. Piutang) disajikan secara wajar tanpa salah saji material.</div>
                <div class="wf-node-footer"><span>Target: Moneter ($)</span><span>SA 330</span></div>
              </div>

              <div class="wf-node" id="node-2" onclick="inspectNode(2)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 02</span>
                  <span class="wf-node-badge badge-plan">Kriteria</span>
                </div>
                <div class="wf-node-title">Keberlakuan Sampling Audit</div>
                <div class="wf-node-sub">Menentukan apakah sampling relevan vs pengujian 100% atau analisis data otomatis (ADA).</div>
                <div class="wf-node-footer"><span>Cakupan &lt; 100%</span><span>Representatif</span></div>
              </div>

              <div class="wf-node" id="node-3" onclick="inspectNode(3)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 03</span>
                  <span class="wf-node-badge badge-alert">Moneter</span>
                </div>
                <div class="wf-node-title">Definisikan Kondisi Salah Saji</div>
                <div class="wf-node-sub">Perbedaan moneter nilai buku klien vs nilai audit terverifikasi independen.</div>
                <div class="wf-node-footer"><span>Over / Under</span><span>Selisih Riil</span></div>
              </div>

              <div class="wf-node" id="node-4" onclick="inspectNode(4)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 04</span>
                  <span class="wf-node-badge badge-plan">Populasi</span>
                </div>
                <div class="wf-node-title">Definisikan Populasi &amp; Stratifikasi</div>
                <div class="wf-node-sub">Total saldo buku populasi tercatat. Stratifikasi kelompok material untuk diaudit 100%.</div>
                <div class="wf-node-footer"><span>Total $207.295</span><span>Stratum 1 &gt; $15k</span></div>
              </div>

              <div class="wf-node" id="node-5" onclick="inspectNode(5)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 05</span>
                  <span class="wf-node-badge badge-select">Unit</span>
                </div>
                <div class="wf-node-title">Definisikan Unit Sampling</div>
                <div class="wf-node-sub">Item saldo pelanggan, nomor faktur, atau setiap $1 individual (pada MUS).</div>
                <div class="wf-node-footer"><span>Fisik vs Dolar</span><span>PPS Unit</span></div>
              </div>

              <div class="wf-node" id="node-6" onclick="inspectNode(6)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 06</span>
                  <span class="wf-node-badge badge-plan">Materialitas</span>
                </div>
                <div class="wf-node-title">Tentukan Tolerable Misstatement (TM)</div>
                <div class="wf-node-sub">Alokasi materialitas pelaksanaan ke saldo akun yang sedang diuji.</div>
                <div class="wf-node-footer"><span>Performance Mat.</span><span>Batas Toleransi</span></div>
              </div>

              <div class="wf-node" id="node-7" onclick="inspectNode(7)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 07</span>
                  <span class="wf-node-badge badge-alert">Risiko</span>
                </div>
                <div class="wf-node-title">Tetapkan ARIA (Risk of Inc. Accept)</div>
                <div class="wf-node-sub">Risiko menerima saldo wajar padahal salah saji material. Terkait terbalik dengan sampel.</div>
                <div class="wf-node-footer"><span>Keyakinan (CL)</span><span>5% / 10% / 14%</span></div>
              </div>

              <div class="wf-node" id="node-8" onclick="inspectNode(8)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 08</span>
                  <span class="wf-node-badge badge-plan">Ekspektasi</span>
                </div>
                <div class="wf-node-title">Estimasi Salah Saji Populasi</div>
                <div class="wf-node-sub">Ekspektasi awal salah saji berdasarkan audit tahun lalu atau evaluasi kontrol.</div>
                <div class="wf-node-footer"><span>Rasio EPER</span><span>Riwayat Audit</span></div>
              </div>

              <div class="wf-node" id="node-9" onclick="inspectNode(9)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 09</span>
                  <span class="wf-node-badge badge-select">Ukuran Sampel</span>
                </div>
                <div class="wf-node-title">Hitung Ukuran Sampel Awal (n)</div>
                <div class="wf-node-sub">Menggunakan formula AICPA, tabel faktor keyakinan MUS, atau rumus variabel.</div>
                <div class="wf-node-footer"><span>n = (BV &times; CF)/TM</span><span>Interval (I)</span></div>
              </div>
            </div>
          </div>

          <!-- COLUMN 2: PHASE II -->
          <div class="phase-column">
            <div class="phase-header phase-2">
              <span>Fase II: Seleksi &amp; Uji</span>
              <span>Langkah 10–11</span>
            </div>
            <div class="phase-nodes">
              <div class="wf-node" id="node-10" onclick="inspectNode(10)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 10</span>
                  <span class="wf-node-badge badge-select">Pemilihan</span>
                </div>
                <div class="wf-node-title">Pilih Sampel dari Populasi</div>
                <div class="wf-node-sub">Metode sistematis PPS (Probability Proportional to Size), acak, atau berstrata.</div>
                <div class="wf-node-footer"><span>Interval Sistematis</span><span>Random Start</span></div>
              </div>

              <div class="wf-node" id="node-11" onclick="inspectNode(11)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 11</span>
                  <span class="wf-node-badge badge-test">Pelaksanaan</span>
                </div>
                <div class="wf-node-title">Laksanakan Prosedur Audit</div>
                <div class="wf-node-sub">Kirim konfirmasi positif piutang atau laksanakan prosedur alternatif (kas masuk, bukti kirim).</div>
                <div class="wf-node-footer"><span>Konfirmasi</span><span>Cek Nilai Audit</span></div>
              </div>

              <div class="audit-tip" style="margin-top: auto;">
                <i data-lucide="arrow-right-circle" style="flex-shrink:0;"></i>
                <span>Data audit sampel ditabulasi untuk mengukur nilai buku vs nilai audit per item.</span>
              </div>
            </div>
          </div>

          <!-- COLUMN 3: PHASE III -->
          <div class="phase-column">
            <div class="phase-header phase-3">
              <span>Fase III: Evaluasi Hasil</span>
              <span>Langkah 12–14</span>
            </div>
            <div class="phase-nodes">
              <div class="wf-node" id="node-12" onclick="inspectNode(12)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 12</span>
                  <span class="wf-node-badge badge-eval">Proyeksi</span>
                </div>
                <div class="wf-node-title">Generalisasi Sampel ke Populasi</div>
                <div class="wf-node-sub">Hitung point estimate salah saji + cadangan sampling risk (Basic Precision + Incremental).</div>
                <div class="wf-node-footer"><span>Batas Atas</span><span>Upper Bound (UMB)</span></div>
              </div>

              <div class="wf-node" id="node-13" onclick="inspectNode(13)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 13</span>
                  <span class="wf-node-badge badge-alert">Kualitatif</span>
                </div>
                <div class="wf-node-title">Analisis Sifat Salah Saji</div>
                <div class="wf-node-sub">Selidiki akar penyebab: kekeliruan pembukuan (error), kelemahan kontrol, atau indikasi fraud.</div>
                <div class="wf-node-footer"><span>Root Cause</span><span>Implikasi Area Lain</span></div>
              </div>

              <div class="wf-node" id="node-14" onclick="inspectNode(14)">
                <div class="wf-node-head">
                  <span class="wf-node-step">LANGKAH 14</span>
                  <span class="wf-node-badge badge-eval">Putusan</span>
                </div>
                <div class="wf-node-title">Putuskan Keberterimaan Populasi</div>
                <div class="wf-node-sub">Bandingkan UMB / Interval Keyakinan terhadap TM. Tentukan apakah saldo wajar diterima.</div>
                <div class="wf-node-footer"><span>UMB &le; TM (Lolos)</span><span>UMB &gt; TM (Tolak)</span></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Node Detail Inspector Sidebar -->
      <aside class="inspector-panel" id="inspector-card">
        <div class="inspector-header">
          <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px;">
            <span class="wf-node-badge badge-plan" id="insp-badge">LANGKAH 01</span>
            <span style="font-family: var(--font-label); font-size: 0.72rem; color: var(--on-surface-subtle);" id="insp-fase">FASE I: RENCANA</span>
          </div>
          <h3 style="font-size: 1.05rem; font-weight: 600; color: #ffffff;" id="insp-title">Nyatakan Tujuan Pengujian Audit</h3>
        </div>

        <div class="inspector-body">
          <div class="prop-group">
            <span class="prop-label">Penjelasan Metodologis</span>
            <p class="prop-val" id="insp-desc">
              Tujuan audit sampling untuk pengujian rincian saldo selalu dinyatakan dalam konteks apakah saldo akun yang sedang diaudit (seperti Piutang Usaha) dinyatakan secara wajar bebas dari salah saji material.
            </p>
          </div>

          <div class="prop-group">
            <span class="prop-label">Formula / Aturan Matematis</span>
            <div class="formula-callout" id="insp-formula">
              Uji Moneter: Menilai Total Dolar ($) vs Tingkat Kejadian (%)
            </div>
          </div>

          <div class="prop-group">
            <span class="prop-label">Perbedaan dengan Pengujian Kontrol (Bab 15)</span>
            <p class="prop-val" id="insp-diff" style="font-size: 0.8rem; color: var(--on-surface-variant);">
              Pada Bab 15, sampling mengukur <em>exception rate</em> (tingkat deviasi kepatuhan kontrol). Di Bab 17, sampling mengukur <em>monetary misstatements</em> dalam satuan mata uang.
            </p>
          </div>

          <div class="prop-group">
            <span class="prop-label">Ilustrasi Kasus Praktik Arens</span>
            <div class="audit-tip" id="insp-case">
              <i data-lucide="file-text" style="flex-shrink: 0;"></i>
              <span id="insp-case-text">Kasus Hart Lumber &amp; Hillsburg Hardware: Auditor mengonfirmasi saldo piutang pelanggan untuk memverifikasi eksistensi dan akurasi nilai buku.</span>
            </div>
          </div>

          <div class="prop-group">
            <span class="prop-label">Tindakan Auditor</span>
            <p class="prop-val" id="insp-action" style="font-size: 0.82rem;">
              Auditor menyusun program kerja pengujian substantif dan mendokumentasikan saldo awal buku besar sebelum penarikan sampel.
            </p>
          </div>
        </div>
      </aside>
    </div>
  </main>

  <!-- ========================================================================= -->
  <!-- TAB 2: MONETARY UNIT SAMPLING (MUS) WORKBENCH & CALCULATOR                 -->
  <!-- ========================================================================= -->
  <section id="tab-mus" class="tab-content">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="dollar-sign" style="color: var(--flow-cyan);"></i>
          Mesin Kalkulasi Monetary Unit Sampling (MUS / PPS)
        </h2>
        <p class="section-sub">
          Metode statistik di mana setiap $1 adalah unit sampling individual dengan probabilitas pemilihan proporsional terhadap ukuran saldo akun (PPS).
        </p>
      </div>
      <div style="display: flex; gap: var(--space-xs);">
        <button class="btn btn-secondary btn-sm" onclick="loadMusPreset('rens_ex1')">Muat Kasus Buku (Tabel 17-5)</button>
        <button class="btn btn-secondary btn-sm" onclick="loadMusPreset('roynpower')">Muat Kasus Roynpower</button>
      </div>
    </div>

    <div class="grid-2col">
      <!-- Parameters Column -->
      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; margin-bottom: var(--space-sm); color: #ffffff; display: flex; align-items: center; gap: 6px;">
          <i data-lucide="sliders"></i> Parameter Perencanaan MUS
        </h3>

        <div class="form-group">
          <label class="form-label">
            <span>Nilai Buku Populasi Tercatat (BV)</span>
            <span id="mus-bv-display" style="color: var(--flow-cyan);">$207,295</span>
          </label>
          <input type="number" id="mus-bv-input" class="form-control" value="207295" step="1000" oninput="calculateMUS()">
        </div>

        <div class="form-group">
          <label class="form-label">
            <span>Tolerable Misstatement (TM)</span>
            <span id="mus-tm-display" style="color: var(--flow-plan);">$15,000</span>
          </label>
          <input type="number" id="mus-tm-input" class="form-control" value="15000" step="500" oninput="calculateMUS()">
        </div>

        <div class="grid-2col" style="gap: var(--space-sm);">
          <div class="form-group">
            <label class="form-label">ARIA (Tingkat Risiko)</label>
            <select id="mus-aria-select" class="form-select" onchange="calculateMUS()">
              <option value="0.05">5% (Tingkat Keyakinan 95%)</option>
              <option value="0.10" selected>10% (Tingkat Keyakinan 90%)</option>
              <option value="0.15">15% (Tingkat Keyakinan 85%)</option>
              <option value="0.20">20% (Tingkat Keyakinan 80%)</option>
            </select>
          </div>

          <div class="form-group">
            <label class="form-label">Ekspektasi Salah Saji ($)</label>
            <input type="number" id="mus-expected-input" class="form-control" value="0" step="500" oninput="calculateMUS()">
          </div>
        </div>

        <div class="grid-3col" style="margin-top: var(--space-md); gap: var(--space-xs);">
          <div class="kpi-chip">
            <span class="kpi-label">Faktor Keyakinan (CF)</span>
            <span class="kpi-val" id="mus-cf-val" style="color: var(--primary);">2.31</span>
          </div>
          <div class="kpi-chip">
            <span class="kpi-label">Ukuran Sampel (n)</span>
            <span class="kpi-val" id="mus-n-val" style="color: #ffffff;">32 Item</span>
          </div>
          <div class="kpi-chip">
            <span class="kpi-label">Interval Sampling (I)</span>
            <span class="kpi-val" id="mus-interval-val" style="color: var(--flow-cyan);">$6,478</span>
          </div>
        </div>

        <div class="formula-callout" style="margin-top: var(--space-md);">
          <div>Formula Ukuran Sampel MUS:</div>
          <div style="font-weight: 600; margin-top: 2px;">
            n = (Nilai Buku &times; Faktor Keyakinan) / Tolerable Misstatement
          </div>
          <div style="font-size: 0.72rem; color: var(--on-surface-subtle); margin-top: 4px;">
            Interval I = BV / n. Unit yang saldonya &ge; I otomatis terpilih untuk pengujian.
          </div>
        </div>
      </div>

      <!-- Findings & Bound Evaluation Column -->
      <div class="card">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--space-sm);">
          <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; display: flex; align-items: center; gap: 6px;">
            <i data-lucide="table"></i> Evaluasi Temuan Salah Saji Sampel
          </h3>
          <button class="btn btn-secondary btn-sm" onclick="addSampleFindingRow()">+ Tambah Temuan</button>
        </div>

        <p style="font-size: 0.78rem; color: var(--on-surface-variant); margin-bottom: var(--space-sm);">
          Masukkan sampel yang memiliki selisih antara Nilai Tercatat dan Nilai Audit untuk menghitung <em>Tainting Percentage</em>.
        </p>

        <div class="data-table-container">
          <table class="data-table" id="mus-findings-table">
            <thead>
              <tr>
                <th>Item #</th>
                <th>Nilai Buku ($)</th>
                <th>Nilai Audit ($)</th>
                <th>Salah Saji ($)</th>
                <th>Tainting (%)</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody id="mus-findings-tbody"></tbody>
          </table>
        </div>

        <div style="margin-top: var(--space-md); background: var(--surface-container-low); padding: var(--space-sm); border: 1px solid var(--outline-variant);">
          <div style="font-family: var(--font-label); font-size: 0.75rem; text-transform: uppercase; color: var(--on-surface-subtle); margin-bottom: 6px;">
            Rincian Batas Salah Saji Atas (Upper Misstatement Bound - UMB)
          </div>
          <div style="display: flex; flex-direction: column; gap: 4px; font-family: var(--font-label); font-size: 0.82rem;">
            <div style="display: flex; justify-content: space-between;">
              <span>1. Basic Precision (Cadangan Sampling Dasar):</span>
              <span id="mus-basic-precision-val" style="color: var(--flow-cyan); font-weight: 600;">$0</span>
            </div>
            <div style="display: flex; justify-content: space-between;">
              <span>2. Total Projected Misstatement (Proyeksi):</span>
              <span id="mus-projected-val" style="color: var(--warning); font-weight: 600;">$0</span>
            </div>
            <div style="display: flex; justify-content: space-between;">
              <span>3. Incremental Allowance for Sampling Risk:</span>
              <span id="mus-incremental-val" style="color: var(--flow-alert); font-weight: 600;">$0</span>
            </div>
            <div style="border-top: 1px solid var(--outline); padding-top: 6px; display: flex; justify-content: space-between; font-size: 0.95rem;">
              <span style="font-weight: 700; color: #ffffff;">Upper Misstatement Bound (UMB):</span>
              <span id="mus-total-bound-val" style="font-weight: 700; color: #ffffff;">$0</span>
            </div>
          </div>
        </div>

        <div id="mus-verdict-box" class="verdict-box pass">
          <div>
            <div class="verdict-title" id="mus-verdict-title">
              <i data-lucide="check-circle-2"></i>
              <span>POPULASI DITERIMA SEBAGAI WAJAR</span>
            </div>
            <p style="font-size: 0.8rem; margin-top: 2px;" id="mus-verdict-desc">
              Upper Misstatement Bound &le; Tolerable Misstatement.
            </p>
          </div>
          <div style="font-family: var(--font-label); font-size: 1.1rem; font-weight: 700;" id="mus-verdict-kpi">
            LOLOS
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================= -->
  <!-- TAB 3: SAMPLING NONSTATISTIS & STRATIFIKASI POPULASI                        -->
  <!-- ========================================================================= -->
  <section id="tab-nonstat" class="tab-content">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="layers" style="color: var(--flow-select);"></i>
          Sampling Nonstatistis Terstratifikasi
        </h2>
        <p class="section-sub">
          Model pembagian populasi 40 akun Piutang Usaha (Total $207.295) dari Tabel 17-1 Arens ke dalam strata materialitas.
        </p>
      </div>
      <div>
        <button class="btn btn-primary btn-sm" onclick="recalcNonstatistical()">Hitung Ulang Proyeksi</button>
      </div>
    </div>

    <div class="grid-2col">
      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="pie-chart"></i> Stratifikasi Populasi Piutang Usaha
        </h3>

        <div class="data-table-container">
          <table class="data-table">
            <thead>
              <tr>
                <th>Stratum</th>
                <th>Kriteria Batasan ($)</th>
                <th class="text-center">Jml Akun (N)</th>
                <th class="text-right">Total Dolar ($)</th>
                <th class="text-center">Pemeriksaan</th>
                <th class="text-center">Sampel (n)</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td style="color: var(--error); font-weight: 600;">Stratum 1</td>
                <td>&gt; $15,000 (Item Material)</td>
                <td class="text-center">3</td>
                <td class="text-right">$88,955</td>
                <td class="text-center"><span class="wf-node-badge badge-alert">100% Audit</span></td>
                <td class="text-center" style="font-weight: 600;">3</td>
              </tr>
              <tr>
                <td style="color: var(--warning); font-weight: 600;">Stratum 2</td>
                <td>$5,000 &ndash; $15,000</td>
                <td class="text-center">10</td>
                <td class="text-right">$71,235</td>
                <td class="text-center"><span class="wf-node-badge badge-select">Sampling</span></td>
                <td class="text-center">
                  <input type="number" id="nonstat-n2" class="form-control" style="width: 60px; padding: 2px 4px; text-align: center;" value="9" min="1" max="10" onchange="recalcNonstatistical()">
                </td>
              </tr>
              <tr>
                <td style="color: var(--primary); font-weight: 600;">Stratum 3</td>
                <td>&lt; $5,000</td>
                <td class="text-center">27</td>
                <td class="text-right">$47,105</td>
                <td class="text-center"><span class="wf-node-badge badge-plan">Sampling</span></td>
                <td class="text-center">
                  <input type="number" id="nonstat-n3" class="form-control" style="width: 60px; padding: 2px 4px; text-align: center;" value="7" min="1" max="27" onchange="recalcNonstatistical()">
                </td>
              </tr>
              <tr style="background: var(--surface-container-high); font-weight: 600;">
                <td colspan="2">TOTAL POPULASI TERCATAT</td>
                <td class="text-center">40</td>
                <td class="text-right">$207,295</td>
                <td class="text-center">&mdash;</td>
                <td class="text-center" id="nonstat-total-n">19</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="formula-callout" style="margin-top: var(--space-md);">
          <div>Formula Ukuran Sampel Nonstatistis (AICPA Guide):</div>
          <div style="font-weight: 600; margin-top: 2px;">
            n = [ (Populasi Buku &minus; Item Uji 100%) &times; Faktor Keyakinan ] / Tolerable Misstatement
          </div>
          <div style="font-size: 0.72rem; color: var(--on-surface-subtle); margin-top: 4px;">
            [ ($207.295 &minus; $88.955) &times; 2 ] / $15.000 = $118.340 &times; 2 / $15.000 = 15.8 &approx; 16 item sampel.
          </div>
        </div>
      </div>

      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="check-square"></i> Hasil Pengujian Sampel &amp; Point Estimate
        </h3>

        <div class="data-table-container">
          <table class="data-table">
            <thead>
              <tr>
                <th>Stratum</th>
                <th class="text-right">Nilai Tercatat ($)</th>
                <th class="text-right">Nilai Diaudit ($)</th>
                <th class="text-right">Salah Saji ($)</th>
                <th class="text-right">Proyeksi ($)</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Stratum 1 (100%)</td>
                <td class="text-right">$88,955</td>
                <td class="text-right">$91,695</td>
                <td class="text-right" style="color: var(--flow-eval);">$(2,740)</td>
                <td class="text-right" style="color: var(--flow-eval);">$(2,740)</td>
              </tr>
              <tr>
                <td>Stratum 2</td>
                <td class="text-right">$43,995</td>
                <td class="text-right">$43,024</td>
                <td class="text-right" style="color: var(--flow-alert);">$971</td>
                <td class="text-right" style="color: var(--flow-alert);" id="nonstat-proj-2">$1,572</td>
              </tr>
              <tr>
                <td>Stratum 3</td>
                <td class="text-right">$13,105</td>
                <td class="text-right">$10,947</td>
                <td class="text-right" style="color: var(--flow-alert);">$2,158</td>
                <td class="text-right" style="color: var(--flow-alert);" id="nonstat-proj-3">$7,757</td>
              </tr>
              <tr style="background: var(--surface-container-high); font-weight: 700;">
                <td colspan="3">TOTAL POINT ESTIMATE SALAH SAJI POPULASI</td>
                <td class="text-right">$389</td>
                <td class="text-right" style="color: #ffffff;" id="nonstat-total-proj">$6,589</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div style="margin-top: var(--space-md); padding: var(--space-sm); background: var(--surface-container-low); border: 1px solid var(--outline-variant);">
          <div style="font-size: 0.8rem; color: var(--on-surface-variant); line-height: 1.45;">
            <strong>Analisis Keputusan:</strong> Total proyeksi salah saji adalah <span id="nonstat-proj-text" style="color: var(--positive); font-weight: 600;">$6,589</span>, jauh di bawah TM ($15,000). Cadangan selisih ($8,411) memadai untuk menampung risiko sampling.
          </div>
        </div>

        <div class="verdict-box pass" style="margin-top: var(--space-md);">
          <div>
            <div class="verdict-title">
              <i data-lucide="check-circle-2"></i>
              <span>SALDO AKUN DAPAT DITERIMA</span>
            </div>
            <p style="font-size: 0.8rem;">Point estimate berada di bawah TM dan item material telah diisolasi pada stratum 1.</p>
          </div>
          <div style="font-family: var(--font-label); font-weight: 700;">OK</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================= -->
  <!-- TAB 4: VARIABLES SAMPLING                                                 -->
  <!-- ========================================================================= -->
  <section id="tab-variables" class="tab-content">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="trending-up" style="color: var(--flow-test);"></i>
          Sampling Variabel Klasik (Variables Statistical Sampling)
        </h2>
        <p class="section-sub">
          Didasarkan pada Central Limit Theorem (distribusi kurva normal). Mengestimasi interval keyakinan moneter saldo akun menggunakan metode Difference, Ratio, dan MPU.
        </p>
      </div>
      <div>
        <button class="btn btn-secondary btn-sm" onclick="loadHartLumberCase()">Muat Kasus Hart Lumber</button>
      </div>
    </div>

    <div class="grid-2col">
      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="settings"></i> Parameter Distribusi Variabel
        </h3>

        <div class="form-group">
          <label class="form-label">Metode Sampling Variabel</label>
          <select id="var-method-select" class="form-select" onchange="calculateVariables()">
            <option value="diff" selected>Difference Estimation (Estimasi Perbedaan)</option>
            <option value="ratio">Ratio Estimation (Estimasi Rasio)</option>
            <option value="mpu">Mean-per-Unit Estimation (MPU)</option>
          </select>
        </div>

        <div class="grid-2col" style="gap: var(--space-sm);">
          <div class="form-group">
            <label class="form-label">Total Populasi Item (N)</label>
            <input type="number" id="var-N-input" class="form-control" value="1000" oninput="calculateVariables()">
          </div>
          <div class="form-group">
            <label class="form-label">Ukuran Sampel (n)</label>
            <input type="number" id="var-n-input" class="form-control" value="100" oninput="calculateVariables()">
          </div>
        </div>

        <div class="grid-2col" style="gap: var(--space-sm);">
          <div class="form-group">
            <label class="form-label">Rata-rata Selisih Sampel (d&#772;)</label>
            <input type="number" id="var-dbar-input" class="form-control" value="9.04" step="0.1" oninput="calculateVariables()">
          </div>
          <div class="form-group">
            <label class="form-label">Standar Deviasi Sampel (S_d)</label>
            <input type="number" id="var-sd-input" class="form-control" value="65.85" step="0.5" oninput="calculateVariables()">
          </div>
        </div>

        <div class="grid-2col" style="gap: var(--space-sm);">
          <div class="form-group">
            <label class="form-label">Tolerable Misstatement (TM)</label>
            <input type="number" id="var-tm-input" class="form-control" value="25000" step="1000" oninput="calculateVariables()">
          </div>
          <div class="form-group">
            <label class="form-label">ARIA (Koefisien Z)</label>
            <select id="var-aria-select" class="form-select" onchange="calculateVariables()">
              <option value="1.28" selected>10% ARIA (Koefisien Z = 1.28 &bull; CL 80%)</option>
              <option value="1.64">5% ARIA (Koefisien Z = 1.64 &bull; CL 90%)</option>
              <option value="1.96">2.5% ARIA (Koefisien Z = 1.96 &bull; CL 95%)</option>
              <option value="2.58">0.5% ARIA (Koefisien Z = 2.58 &bull; CL 99%)</option>
            </select>
          </div>
        </div>

        <div class="formula-callout" style="margin-top: var(--space-sm);" id="var-formula-box">
          <div>Formula Computed Precision Interval (CPI):</div>
          <div style="font-weight: 600;">CPI = N &times; Z &times; (S_d / &radic;n)</div>
          <div style="font-size: 0.72rem; color: var(--on-surface-subtle); margin-top: 4px;">
            Point Estimate E&#770; = N &times; d&#772; &bull; UCL = E&#770; + CPI &bull; LCL = E&#770; &minus; CPI
          </div>
        </div>
      </div>

      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="bar-chart-2"></i> Hasil Estimasi &amp; Batas Keyakinan
        </h3>

        <div class="grid-3col" style="gap: var(--space-xs); margin-bottom: var(--space-md);">
          <div class="kpi-chip">
            <span class="kpi-label">Point Estimate (E&#770;)</span>
            <span class="kpi-val" id="var-pe-val" style="color: var(--primary);">$9,040</span>
          </div>
          <div class="kpi-chip">
            <span class="kpi-label">Precision Interval (CPI)</span>
            <span class="kpi-val" id="var-cpi-val" style="color: var(--warning);">&plusmn; $10,800</span>
          </div>
          <div class="kpi-chip">
            <span class="kpi-label">Tolerable Misstatement</span>
            <span class="kpi-val" id="var-tm-display" style="color: #ffffff;">$25,000</span>
          </div>
        </div>

        <div class="data-table-container">
          <table class="data-table">
            <thead>
              <tr>
                <th>Parameter Batas</th>
                <th class="text-right">Formula</th>
                <th class="text-right">Nilai Dolar ($)</th>
                <th class="text-center">Status vs TM</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Upper Confidence Limit (UCL)</td>
                <td class="text-right">E&#770; + CPI</td>
                <td class="text-right" style="color: var(--flow-alert); font-weight: 600;" id="var-ucl-val">$19,840</td>
                <td class="text-center"><span class="wf-node-badge badge-eval">&le; TM (Lolos)</span></td>
              </tr>
              <tr>
                <td>Lower Confidence Limit (LCL)</td>
                <td class="text-right">E&#770; &minus; CPI</td>
                <td class="text-right" style="color: var(--flow-cyan); font-weight: 600;" id="var-lcl-val">$(1,760)</td>
                <td class="text-center"><span class="wf-node-badge badge-eval">&le; TM (Lolos)</span></td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Bell Curve Visualization -->
        <div style="margin-top: var(--space-md); background: var(--surface-container-lowest); border: 1px solid var(--outline-variant); padding: var(--space-sm);">
          <div style="font-family: var(--font-label); font-size: 0.72rem; color: var(--on-surface-subtle); margin-bottom: 4px;">
            Distribusi Normal Rata-rata Sampel &amp; Interval Presisi
          </div>
          <svg viewBox="0 0 500 140" style="width: 100%; height: 130px; display: block;">
            <line x1="50" y1="110" x2="450" y2="110" stroke="#384252" stroke-width="1.5" />
            <line x1="250" y1="20" x2="250" y2="110" stroke="#388bfd" stroke-dasharray="3,3" />

            <path d="M 50 110 C 150 110, 180 30, 250 30 C 320 30, 350 110, 450 110" fill="none" stroke="#8b949e" stroke-width="2" />
            <path d="M 160 110 C 185 85, 210 32, 250 30 C 290 32, 315 85, 340 110 Z" fill="rgba(56, 139, 253, 0.15)" />

            <line x1="160" y1="35" x2="160" y2="110" stroke="#39c5cf" stroke-width="2" />
            <text x="160" y="125" fill="#39c5cf" font-size="10" font-family="'IBM Plex Mono'" text-anchor="middle">LCL: -$1.76k</text>

            <circle cx="250" cy="30" r="4" fill="#388bfd" />
            <text x="250" y="20" fill="#ffffff" font-size="11" font-family="'IBM Plex Mono'" font-weight="600" text-anchor="middle">E&#770;: $9,040</text>

            <line x1="340" y1="35" x2="340" y2="110" stroke="#f85149" stroke-width="2" />
            <text x="340" y="125" fill="#f85149" font-size="10" font-family="'IBM Plex Mono'" text-anchor="middle">UCL: $19.84k</text>

            <line x1="410" y1="20" x2="410" y2="110" stroke="#ffa198" stroke-width="1.5" stroke-dasharray="4,2" />
            <text x="410" y="15" fill="#ffa198" font-size="9" font-family="'IBM Plex Mono'" text-anchor="middle">TM: $25k</text>
          </svg>
        </div>

        <div class="verdict-box pass" id="var-verdict-box" style="margin-top: var(--space-sm);">
          <div>
            <div class="verdict-title">
              <i data-lucide="shield-check"></i>
              <span id="var-verdict-title">POPULASI DITERIMA SEBAGAI WAJAR</span>
            </div>
            <p style="font-size: 0.8rem;" id="var-verdict-desc">
              Batas atas keyakinan ($19,840) dan batas bawah ($(1,760)) berada dalam rentang toleransi ($25,000).
            </p>
          </div>
          <div style="font-family: var(--font-label); font-weight: 700;">DITERIMA</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================= -->
  <!-- TAB 5: MATRIKS RISIKO ARIA & ARIR                                          -->
  <!-- ========================================================================= -->
  <section id="tab-risk" class="tab-content">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="shield-alert" style="color: var(--flow-alert);"></i>
          Matriks Keputusan Risiko: ARIA vs. ARIR &amp; Audit Risk Model
        </h2>
        <p class="section-sub">
          Dua dimensi risiko sampling dalam pengujian rincian saldo: Risiko Efektivitas Audit (ARIA) vs Risiko Efisiensi Audit (ARIR).
        </p>
      </div>
    </div>

    <div class="grid-2col">
      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="grid"></i> Matriks Keputusan Audit vs Realitas Populasi
        </h3>

        <div class="matrix-grid">
          <div class="matrix-cell head">Keputusan Audit Aktual</div>
          <div class="matrix-cell head" style="color: #ffa198;">Populasi Sebenarnya Salah Saji Material</div>
          <div class="matrix-cell head" style="color: #7ee787;">Populasi Sebenarnya Tidak Salah Saji</div>

          <div class="matrix-cell head" style="text-align: left;">Menyimpulkan: Salah Saji Material (Tolak)</div>
          <div class="matrix-cell correct">
            <span style="font-weight: 600; color: var(--positive);">KESIMPULAN BENAR</span>
            <span style="font-size: 0.75rem; color: var(--on-surface-subtle);">Tidak ada risiko audit. Auditor mengusulkan jurnal koreksi.</span>
          </div>
          <div class="matrix-cell risk-arir">
            <span style="font-weight: 600; color: var(--warning);">RISIKO SALAH TOLAK (ARIR)</span>
            <span style="font-size: 0.75rem; color: var(--on-surface-variant);">Risiko Efisiensi: Memperluas sampel secara tidak perlu.</span>
          </div>

          <div class="matrix-cell head" style="text-align: left;">Menyimpulkan: Tidak Salah Saji (Terima)</div>
          <div class="matrix-cell risk-aria">
            <span style="font-weight: 700; color: var(--error);">RISIKO SALAH TERIMA (ARIA)</span>
            <span style="font-size: 0.75rem; color: #ffa198;">Risiko Efektivitas (KRITIS): Memberi opini WTP pada laporan yang salah saji.</span>
          </div>
          <div class="matrix-cell correct">
            <span style="font-weight: 600; color: var(--positive);">KESIMPULAN BENAR</span>
            <span style="font-size: 0.75rem; color: var(--on-surface-subtle);">Audit selesai secara efisien dan tepat sasaran.</span>
          </div>
        </div>

        <div class="audit-tip" style="margin-top: var(--space-md);">
          <i data-lucide="alert-triangle" style="flex-shrink: 0;"></i>
          <span>
            <strong>Catatan Kritis:</strong> ARIA adalah uji satu sisi (<em>one-tailed test</em>). Confidence Level dihitung: <code>CL = 1 &minus; (2 &times; ARIA)</code>. Jika ARIA = 10%, Confidence Level = 80%.
          </span>
        </div>
      </div>

      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="activity"></i> Simulator Dampak Model Risiko Audit terhadap ARIA
        </h3>

        <div class="form-group">
          <label class="form-label">
            <span>Acceptable Audit Risk (AAR)</span>
            <span id="arm-aar-val" style="color: var(--primary);">5%</span>
          </label>
          <input type="range" id="arm-aar-range" class="form-range" min="1" max="10" value="5" oninput="updateRiskModel()">
        </div>

        <div class="form-group">
          <label class="form-label">
            <span>Inherent Risk (IR)</span>
            <span id="arm-ir-val" style="color: var(--warning);">80%</span>
          </label>
          <input type="range" id="arm-ir-range" class="form-range" min="20" max="100" value="80" step="5" oninput="updateRiskModel()">
        </div>

        <div class="form-group">
          <label class="form-label">
            <span>Control Risk (CR - Hasil Pengujian Kontrol)</span>
            <span id="arm-cr-val" style="color: var(--flow-alert);">50%</span>
          </label>
          <input type="range" id="arm-cr-range" class="form-range" min="20" max="100" value="50" step="5" oninput="updateRiskModel()">
        </div>

        <div style="background: var(--surface-container-lowest); padding: var(--space-sm); border: 1px solid var(--outline); margin-top: var(--space-md);">
          <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px;">
            <span style="font-family: var(--font-label); font-size: 0.75rem; text-transform: uppercase; color: var(--on-surface-subtle);">
              Planned Detection Risk (PDR):
            </span>
            <span style="font-family: var(--font-label); font-size: 1.1rem; font-weight: 700; color: var(--flow-cyan);" id="arm-pdr-calc">
              12.5%
            </span>
          </div>

          <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px;">
            <span style="font-family: var(--font-label); font-size: 0.75rem; text-transform: uppercase; color: var(--on-surface-subtle);">
              Rekomendasi Penetapan ARIA:
            </span>
            <span style="font-family: var(--font-label); font-size: 0.95rem; font-weight: 600; color: #ffffff;" id="arm-aria-rec">
              Moderat (10% &ndash; 15%)
            </span>
          </div>

          <div style="display: flex; justify-content: space-between; align-items: center;">
            <span style="font-family: var(--font-label); font-size: 0.75rem; text-transform: uppercase; color: var(--on-surface-subtle);">
              Implikasi Beban Sampel:
            </span>
            <span class="wf-node-badge badge-select" id="arm-sample-burden">
              Sedang (Moderat)
            </span>
          </div>
        </div>

        <div style="margin-top: var(--space-md); font-size: 0.8rem; color: var(--on-surface-variant); line-height: 1.45;">
          <strong>Aturan Hubungan:</strong> Jika CR dinilai rendah (kontrol efektif), auditor dapat menetapkan ARIA lebih tinggi, yang memungkinkan <strong>pengurangan ukuran sampel</strong> dalam pengujian rincian saldo.
        </div>
      </div>
    </div>
  </section>

  <!-- ========================================================================= -->
  <!-- TAB 6: KONSOL LIVE TRACE & DOKUMENTASI KERTAS KERJA                        -->
  <!-- ========================================================================= -->
  <section id="tab-tracer" class="tab-content">
    <div class="section-lead">
      <div>
        <h2 class="section-heading">
          <i data-lucide="terminal" style="color: var(--primary);"></i>
          Konsol Eksekusi Sampel Audit &amp; Generator Kertas Kerja
        </h2>
        <p class="section-sub">
          Streaming simulasi pengiriman konfirmasi piutang, identifikasi penyimpangan, running misstatement calculation, dan ringkasan audit formal.
        </p>
      </div>
      <div style="display: flex; gap: var(--space-xs);">
        <button class="btn btn-primary btn-sm" id="btn-run-sim" onclick="toggleSimulation()">
          <i data-lucide="play"></i> Mulai Simulasi Audit
        </button>
        <button class="btn btn-secondary btn-sm" onclick="clearTraceLog()">Bersihkan Log</button>
        <button class="btn btn-secondary btn-sm" onclick="exportWorkingPaper()">
          <i data-lucide="download"></i> Ekspor Memo Audit
        </button>
      </div>
    </div>

    <div class="grid-2col">
      <div class="card">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--space-xs);">
          <span style="font-family: var(--font-label); font-size: 0.75rem; color: var(--on-surface-subtle); text-transform: uppercase;">
            Live Audit Stream
          </span>
          <span style="font-family: var(--font-label); font-size: 0.72rem; color: var(--positive);" id="sim-status-chip">
            IDLE / READY
          </span>
        </div>

        <div class="trace-console" id="trace-terminal">
          <div class="trace-entry">
            <span class="trace-time">00:00:01</span>
            <span class="trace-badge info">SYSTEM</span>
            <span class="trace-msg">Kernel Audit Sampling siap. Populasi $207,295 dimuat.</span>
          </div>
          <div class="trace-entry">
            <span class="trace-time">00:00:02</span>
            <span class="trace-badge info">PHASE_1</span>
            <span class="trace-msg">Tolerable misstatement: $15,000. ARIA: 10%.</span>
          </div>
          <div class="trace-entry">
            <span class="trace-time">00:00:03</span>
            <span class="trace-badge sample">SELECT</span>
            <span class="trace-msg">Interval sampling dihitung: $6,478. Memulai penarikan sampel sistematis...</span>
          </div>
        </div>
      </div>

      <div class="card">
        <h3 style="font-size: 0.95rem; font-weight: 600; color: #ffffff; margin-bottom: var(--space-sm); display: flex; align-items: center; gap: 6px;">
          <i data-lucide="file-check"></i> Kertas Kerja Audit: Memo Kesimpulan Sampling
        </h3>

        <div style="background: var(--surface-container-lowest); border: 1px solid var(--outline-variant); padding: var(--space-md); font-family: var(--font-label); font-size: 0.78rem; line-height: 1.5; color: var(--on-surface-variant); max-height: 380px; overflow-y: auto;">
          <div style="color: #ffffff; font-weight: 700; border-bottom: 1px solid var(--outline); padding-bottom: 4px; margin-bottom: 8px;">
            MEMORANDUM KESIMPULAN AUDIT SAMPLING &bull; PT HILLSBURG
          </div>
          <p><strong>Area Audit:</strong> Pengujian Rincian Saldo Piutang Usaha</p>
          <p><strong>Periode Penugasan:</strong> Tahun Buku Berakhir 31 Desember</p>
          <p><strong>Metodologi:</strong> Monetary Unit Sampling (MUS) &amp; Stratifikasi Nonstatistis</p>
          <br>
          <p><strong>1. Parameter Perencanaan:</strong></p>
          <p>&bull; Nilai Buku Populasi Tercatat: $207,295 (40 Akun Pelanggan)</p>
          <p>&bull; Materialitas Pelaksanaan (TM): $15,000</p>
          <p>&bull; Tingkat ARIA Ditentukan: 10% (Tingkat Keyakinan 90%)</p>
          <p>&bull; Interval Sampling (I): $6,478 &bull; Ukuran Sampel: 32 Dolar Unit</p>
          <br>
          <p><strong>2. Temuan dan Proyeksi Evaluasi:</strong></p>
          <p>&bull; Basic Precision: $14,964</p>
          <p>&bull; Proyeksi Salah Saji Sampel: Teridentifikasi di dalam batas toleransi</p>
          <p>&bull; Batas Salah Saji Atas (UMB): Di bawah batas $15,000</p>
          <br>
          <p><strong>3. Opini Auditor:</strong></p>
          <p style="color: var(--positive);">
            Berdasarkan bukti pengujian konfirmasi positif dan prosedur alternatif, terdapat kepatutan memadai bahwa saldo Piutang Usaha disajikan secara wajar tanpa salah saji material.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="footer-bar">
    <div>
      <span>AUDIT WORKFLOW RUNTIME v18.4 &bull; SA 530 Compliant</span>
    </div>
    <div>
      <button class="btn btn-secondary btn-sm" onclick="resetToDefaults()">Reset Parameter</button>
    </div>
  </footer>
</div>

<script>
  const WORKFLOW_STEPS = {
    1: {
      step: "LANGKAH 01",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Nyatakan Tujuan Pengujian Audit",
      desc: "Auditor menentukan tujuan pengujian substantif atas rincian saldo. Tujuannya adalah memverifikasi apakah jumlah saldo moneter akun (misalnya Piutang Usaha $207,295) disajikan secara wajar bebas dari salah saji material.",
      formula: "Fokus Pengujian: Verifikasi Nilai Dolar ($) vs Tingkat Kejadian (%)",
      diff: "Bab 15 menguji tingkat deviasi kepatuhan (exception rate). Bab 17 menguji jumlah salah saji moneter riil dalam dolar.",
      caseText: "Kasus Hillsburg Hardware: Memverifikasi saldo akhir piutang usaha $2,875,000 pada tanggal neraca.",
      action: "Dokumentasikan asersi manajemen yang diuji (Eksistensi, Akurasi, Penilaian, Kelengkapan, Pisah Batas)."
    },
    2: {
      step: "LANGKAH 02",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Putuskan Keberlakuan Sampling Audit",
      desc: "Auditor memutuskan apakah pengujian akan menggunakan sampling audit atau prosedur non-sampling (pengujian 100% pada akun material atau analisis data otomatis / ADA). Sampling berlaku jika auditor memeriksa sebagian populasi untuk menyimpulkan keseluruhan.",
      formula: "Populasi Sampel: Jumlah Unit Diuji < Total Populasi (N)",
      diff: "Jika menggunakan analisis data menyeluruh (ADA) atas 100% populasi, sampling audit tidak diperlukan.",
      caseText: "Kasus Roynpower Mfg: Dari populasi ribuan item, akun bernilai signifikan di atas batas materialitas dipisahkan untuk uji 100%.",
      action: "Tentukan apakah saldo terdiri dari banyak item homogen yang memungkinkan penarikan sampel representatif."
    },
    3: {
      step: "LANGKAH 03",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Definisikan Kondisi Salah Saji",
      desc: "Salah saji didefinisikan sebagai kondisi apapun yang menyebabkan saldo moneter akun berbeda antara catatan klien dengan bukti audit objektif. Salah saji dapat berupa lebih saji (overstatement) atau kurang saji (understatement).",
      formula: "Salah Saji Moneter = Nilai Tercatat Buku - Nilai Audit Terverifikasi",
      diff: "Di Bab 15 deviasi adalah paraf hilang; di Bab 17 salah saji adalah perbedaan nilai nominal riil.",
      caseText: "Kasus Konfirmasi Piutang: Buku mencatat $3,000, debitur mengonfirmasi $2,700 karena retur barang belum dicatat (salah saji overstatement $300).",
      action: "Tetapkan kriteria rekonsiliasi selisih waktu (timing differences) vs salah saji riil."
    },
    4: {
      step: "LANGKAH 04",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Definisikan Populasi & Stratifikasi",
      desc: "Populasi adalah kumpulan seluruh item yang membentuk saldo akun tercatat. Populasi sering kali distratifikasi ke dalam dua atau lebih kelompok untuk meningkatkan efisiensi dengan memeriksa 100% item bernilai besar secara terpisah.",
      formula: "Populasi = Item Material (100%) + Sub-Populasi Sampling",
      diff: "Stratifikasi sangat krusial dalam pengujian rincian saldo untuk memitigasi varians dolar yang lebar.",
      caseText: "Tabel 17-1: 40 akun total $207,295 dibagi menjadi Stratum 1 (> $15,000, 3 akun = $88,955), Stratum 2 ($5k-$15k), dan Stratum 3 (< $5k).",
      action: "Cocokkan daftar rincian umur piutang (aged trial balance) ke buku besar umum."
    },
    5: {
      step: "LANGKAH 05",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Definisikan Unit Sampling",
      desc: "Unit sampling nonstatistis berupa akun pelanggan atau nomor faktur. Pada Monetary Unit Sampling (MUS), unit sampling didefinisikan secara unik sebagai setiap $1 individu dalam saldo akun tercatat.",
      formula: "Nonstatistis: Saldo Pelanggan | MUS: Setiap $1.00 Dolar Tunggal",
      diff: "Dalam MUS, akun dengan saldo $10,000 memiliki kemungkinan terpilih 10 kali lebih besar dibanding akun bersaldo $1,000.",
      caseText: "Kasus Images, Inc.: Penggunaan dolar individual untuk konfirmasi piutang ritel.",
      action: "Pastikan unit sampling konsisten dengan asersi pengujian (eksistensi vs kelengkapan)."
    },
    6: {
      step: "LANGKAH 06",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Tentukan Tolerable Misstatement (TM)",
      desc: "Tolerable misstatement adalah alokasi materialitas pelaksanaan (performance materiality) untuk prosedur sampling saldo tertentu. Ini batas salah saji maksimum yang dapat ditolerir tanpa mempengaruhi opini wajar.",
      formula: "TM = Alokasi Materialitas Kinerja ke Saldo Akun Spesifik",
      diff: "Bab 15 menggunakan batas persentase TER (%). Bab 17 menggunakan batas nominal TM ($).",
      caseText: "Kasus Russo Auto Parts: Performance materiality dialokasikan sebesar $800,000 pada piutang $12,000,000.",
      action: "Tentukan TM berdasarkan penilaian risiko salah saji material gabungan akun."
    },
    7: {
      step: "LANGKAH 07",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Tetapkan ARIA (Risk of Incorrect Acceptance)",
      desc: "Acceptable Risk of Incorrect Acceptance (ARIA) adalah risiko sampel mendukung kesimpulan saldo tidak salah saji material, padahal kenyataannya SALAH SAJI MATERIAL. Berhubungan terbalik dengan ukuran sampel.",
      formula: "ARIA ∝ PDR = AAR / (IR × CR × Prosedur Analitis Substantif)",
      diff: "ARIA adalah padanan dari ARO (Acceptable Risk of Overreliance) pada pengujian pengendalian.",
      caseText: "Jika pengendalian intern terbukti efektif (CR rendah), ARIA dinaikkan, sehingga ukuran sampel berkurang.",
      action: "Tetapkan tingkat ARIA (mis. 5%, 10%, 14%) sesuai hasil pengujian pengendalian sebelumnya."
    },
    8: {
      step: "LANGKAH 08",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Estimasi Salah Saji dalam Populasi (EPER)",
      desc: "Auditor mengestimasi jumlah salah saji moneter awal berdasarkan pengalaman audit tahun lalu, risiko inheren, atau hasil pengujian pengendalian siklus terkait.",
      formula: "Rasio Salah Saji = Estimasi Salah Saji ($) / Tolerable Misstatement ($)",
      diff: "Jika salah saji diekspektasikan tinggi, ukuran sampel membengkak secara signifikan.",
      caseText: "Tabel 17-5: Penentuan faktor keyakinan berdasarkan rasio salah saji terhadap TM (0% hingga 60%).",
      action: "Evaluasi riwayat koreksi audit tahun lalu untuk memprediksi salah saji berjalan."
    },
    9: {
      step: "LANGKAH 09",
      fase: "FASE I: PERENCANAAN SAMPEL",
      title: "Hitung Ukuran Sampel Awal (n)",
      desc: "Ukuran sampel dihitung menggunakan rumus matematis atau tabel statistik AICPA dengan mempertimbangkan nilai buku populasi, faktor keyakinan, dan TM.",
      formula: "n = (Nilai Buku Populasi × Faktor Keyakinan) / Tolerable Misstatement",
      diff: "Pada nonstatistis ukuran sampel dapat disesuaikan secara pertimbangan audit; pada MUS dihitung secara presisi.",
      caseText: "Populasi $118,340, TM $15,000, ARIA 14% (CF = 2). Ukuran sampel n = ($118,340 / $15,000) × 2 = 16 item.",
      action: "Hitung ukuran sampel awal dan tentukan interval penarikan sistematis."
    },
    10: {
      step: "LANGKAH 10",
      fase: "FASE II: PEMILIHAN SAMPEL & PELAKSANAAN",
      title: "Pilih Sampel dari Populasi",
      desc: "Auditor memilih item menggunakan metode penarikan sistematis PPS (Probability Proportional to Size) atau acak. Pada MUS, pemilihan berjalan berdasarkan interval moneter dolar kumulatif.",
      formula: "Interval Sampling I = BV / n | Titik Awal: Angka Acak antara 0 hingga I",
      diff: "Pada MUS, akun bersaldo lebih besar dari interval otomatis terpilih dalam sampel.",
      caseText: "Tabel 17-4: Pemilihan sampel konfirmasi piutang menggunakan total kumulatif dolar.",
      action: "Ekstrak sampel dokumen debitur sesuai interval yang telah ditentukan."
    },
    11: {
      step: "LANGKAH 11",
      fase: "FASE II: PEMILIHAN SAMPEL & PELAKSANAAN",
      title: "Laksanakan Prosedur Audit Terinci",
      desc: "Auditor menerapkan prosedur audit pada item sampel (seperti pengiriman konfirmasi piutang positif). Untuk konfirmasi yang tidak berbalas, laksanakan prosedur alternatif (verifikasi penerimaan kas berikutnya atau dokumen bukti kirim).",
      formula: "Pemeriksaan Nilai Buku Klien vs Nilai Bukti Audit Terverifikasi",
      diff: "Berfokus pada pembuktian saldo substantif di neraca, bukan kepatuhan proses pengajuan.",
      caseText: "Hillsburg Hardware: Konfirmasi positif semua saldo > $100,000 dan sampel terpilih pada sisa saldo.",
      action: "Dokumentasikan temuan selisih pada kertas kerja rekonsiliasi konfirmasi."
    },
    12: {
      step: "LANGKAH 12",
      fase: "FASE III: EVALUASI HASIL SAMPEL",
      title: "Generalisasi Sampel ke Populasi (Misstatement Bound)",
      desc: "Auditor memproyeksikan salah saji sampel ke populasi serta menambahkan cadangan risiko sampling. Pada MUS dihitung Upper Misstatement Bound (UMB) mencakup Basic Precision, Proyeksi Salah Saji, dan Cadangan Inkremental.",
      formula: "UMB = Basic Precision (I × CF₀) + Total Proyeksi Salah Saji + Incremental Allowance",
      diff: "Nonstatistis menghitung point estimate; MUS dan variabel menghitung rentang batas atas dengan ARIA presisi.",
      caseText: "Contoh Soal 17-33: Basic precision $381,150 + Proyeksi & cadangan inkremental $277,350 = UMB $658,500.",
      action: "Hitung batas atas salah saji menggunakan tabel faktor kenaikan inkremental."
    },
    13: {
      step: "LANGKAH 13",
      fase: "FASE III: EVALUASI HASIL SAMPEL",
      title: "Analisis Kualitatif Sifat Salah Saji",
      desc: "Auditor menyelidiki akar penyebab setiap salah saji: apakah akibat kelalaian pembukuan klerikal biasa, kelemahan sistem pengendalian intern, atau indikasi kecurangan (fraud).",
      formula: "Akar Penyebab: Kesalahan Klerikal vs Defisiensi Sistem vs Indikasi Fraud",
      diff: "Salah saji nominal kecil bernilai sangat kritis apabila berakar dari kesengajaan/fraud.",
      caseText: "Kasus Images, Inc.: Memastikan apakah salah saji bersumber dari masalah pisah batas (cut-off) akhir tahun.",
      action: "Diskusikan penyebab salah saji bersama tim manajemen dan komite audit."
    },
    14: {
      step: "LANGKAH 14",
      fase: "FASE III: EVALUASI HASIL SAMPEL",
      title: "Putuskan Keberterimaan Populasi",
      desc: "Auditor membandingkan estimasi UMB dengan Tolerable Misstatement. Jika UMB ≤ TM, populasi diterima wajar. Jika UMB > TM, populasi DITOLAK. Tindakan: perluas sampel, uji alternatif tambahan, minta penyesuaian jurnal, atau modifikasi opini.",
      formula: "UMB ≤ TM → DITERIMA WAJAR | UMB > TM → DITOLAK (Salah Saji Material)",
      diff: "Penolakan saldo akun mengarah langsung pada opini wajar dengan pengecualian atau tidak wajar.",
      caseText: "Kasus Hart Lumber: UCL $19,840 < TM $25,000, saldo piutang diterima wajar tanpa jurnal koreksi.",
      action: "Terbitkan kesimpulan resmi pada memorandum penyelesaian penugasan audit."
    }
  };

  const MUS_CONFIDENCE_TABLE = {
    "0.05": { 0.00: 3.00, 0.05: 3.31, 0.10: 3.68, 0.15: 4.11, 0.20: 4.63 },
    "0.10": { 0.00: 2.31, 0.05: 2.52, 0.10: 2.77, 0.15: 3.07, 0.20: 3.41 },
    "0.15": { 0.00: 1.90, 0.05: 2.06, 0.10: 2.25, 0.15: 2.47, 0.20: 2.73 },
    "0.20": { 0.00: 1.61, 0.05: 1.74, 0.10: 1.89, 0.15: 2.06, 0.20: 2.26 }
  };

  const MUS_INCREMENTAL_FACTORS = {
    "0.05": [1.75, 1.55, 1.46, 1.40, 1.36],
    "0.10": [1.58, 1.44, 1.37, 1.33, 1.30],
    "0.15": [1.46, 1.35, 1.29, 1.26, 1.23],
    "0.20": [1.39, 1.30, 1.25, 1.22, 1.20]
  };

  let musSampleFindings = [
    { id: 1, recorded: 897.16, audited: 609.16 },
    { id: 2, recorded: 47.02, audited: 0.00 },
    { id: 3, recorded: 1621.68, audited: 1522.68 }
  ];

  function switchTab(tabId) {
    document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));

    const targetTab = document.getElementById(tabId);
    if (targetTab) targetTab.classList.add('active');

    const targetBtn = Array.from(document.querySelectorAll('.tab-btn')).find(b => b.getAttribute('onclick')?.includes(tabId));
    if (targetBtn) targetBtn.classList.add('active');

    if (window.lucide) window.lucide.createIcons();
  }

  function inspectNode(stepNumber) {
    const data = WORKFLOW_STEPS[stepNumber];
    if (!data) return;

    document.querySelectorAll('.wf-node').forEach(node => node.classList.remove('selected'));
    const activeNode = document.getElementById(`node-${stepNumber}`);
    if (activeNode) activeNode.classList.add('selected');

    document.getElementById('insp-badge').textContent = data.step;
    document.getElementById('insp-fase').textContent = data.fase;
    document.getElementById('insp-title').textContent = data.title;
    document.getElementById('insp-desc').textContent = data.desc;
    document.getElementById('insp-formula').textContent = data.formula;
    document.getElementById('insp-diff').textContent = data.diff;
    document.getElementById('insp-case-text').textContent = data.caseText;
    document.getElementById('insp-action').textContent = data.action;

    appendTraceLog(`INSPECT: Mereviu ${data.step} - ${data.title}`, "info");
  }

  function getClosestConfidenceFactor(ariaKey, ratio) {
    const row = MUS_CONFIDENCE_TABLE[ariaKey] || MUS_CONFIDENCE_TABLE["0.10"];
    const ratios = Object.keys(row).map(Number).sort((a,b) => a - b);
    let chosenRatio = ratios[0];
    for (let r of ratios) {
      if (ratio >= r) chosenRatio = r;
      else break;
    }
    return row[chosenRatio] || 2.31;
  }

  function renderMusFindingsTable() {
    const tbody = document.getElementById('mus-findings-tbody');
    if (!tbody) return;
    tbody.innerHTML = '';

    musSampleFindings.forEach((item, index) => {
      const misstatement = Math.max(0, item.recorded - item.audited);
      const tainting = item.recorded > 0 ? (misstatement / item.recorded) * 100 : 0;

      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td>${index + 1}</td>
        <td><input type="number" class="form-control" style="width: 100px; padding: 2px 6px;" value="${item.recorded.toFixed(2)}" onchange="updateMusFinding(${index}, 'recorded', this.value)"></td>
        <td><input type="number" class="form-control" style="width: 100px; padding: 2px 6px;" value="${item.audited.toFixed(2)}" onchange="updateMusFinding(${index}, 'audited', this.value)"></td>
        <td style="color: var(--flow-alert); font-weight: 600;">$${misstatement.toFixed(2)}</td>
        <td style="color: var(--primary); font-weight: 600;">${tainting.toFixed(1)}%</td>
        <td><button class="btn btn-secondary btn-sm" style="padding: 2px 6px;" onclick="removeMusFinding(${index})">&times;</button></td>
      `;
      tbody.appendChild(tr);
    });
  }

  function updateMusFinding(index, field, value) {
    if (musSampleFindings[index]) {
      musSampleFindings[index][field] = parseFloat(value) || 0;
      calculateMUS();
    }
  }

  function addSampleFindingRow() {
    musSampleFindings.push({ id: musSampleFindings.length + 1, recorded: 1000.00, audited: 800.00 });
    calculateMUS();
    appendTraceLog(`MUS: Tambah item sampel uji baru`, "sample");
  }

  function removeMusFinding(index) {
    if (musSampleFindings.length > 0) {
      musSampleFindings.splice(index, 1);
      calculateMUS();
    }
  }

  function calculateMUS() {
    const bv = parseFloat(document.getElementById('mus-bv-input')?.value) || 207295;
    const tm = parseFloat(document.getElementById('mus-tm-input')?.value) || 15000;
    const aria = document.getElementById('mus-aria-select')?.value || "0.10";
    const expected = parseFloat(document.getElementById('mus-expected-input')?.value) || 0;

    document.getElementById('mus-bv-display').textContent = `$${bv.toLocaleString('en-US')}`;
    document.getElementById('mus-tm-display').textContent = `$${tm.toLocaleString('en-US')}`;

    const ratio = tm > 0 ? (expected / tm) : 0;
    const cf = getClosestConfidenceFactor(aria, ratio);
    const n = Math.ceil((bv * cf) / tm);
    const interval = n > 0 ? Math.round(bv / n) : bv;

    document.getElementById('mus-cf-val').textContent = cf.toFixed(2);
    document.getElementById('mus-n-val').textContent = `${n} Item`;
    document.getElementById('mus-interval-val').textContent = `$${interval.toLocaleString('en-US')}`;

    renderMusFindingsTable();

    const cf0 = MUS_CONFIDENCE_TABLE[aria][0.00] || 2.31;
    const basicPrecision = interval * cf0;

    const findingsList = musSampleFindings.map(item => {
      const misstatement = Math.max(0, item.recorded - item.audited);
      const tainting = item.recorded > 0 ? (misstatement / item.recorded) : 0;
      return { recorded: item.recorded, audited: item.audited, misstatement, tainting };
    }).sort((a, b) => b.tainting - a.tainting);

    let totalProjected = 0;
    let totalIncremental = 0;
    const incrementalFactors = MUS_INCREMENTAL_FACTORS[aria] || MUS_INCREMENTAL_FACTORS["0.10"];

    findingsList.forEach((f, idx) => {
      if (f.recorded < interval) {
        const proj = f.tainting * interval;
        totalProjected += proj;
        const factorInc = (incrementalFactors[idx] !== undefined) ? incrementalFactors[idx] : 1.2;
        totalIncremental += proj * (factorInc - 1.0);
      } else {
        totalProjected += f.misstatement;
      }
    });

    const totalUpperMisstatementBound = basicPrecision + totalProjected + totalIncremental;

    document.getElementById('mus-basic-precision-val').textContent = `$${Math.round(basicPrecision).toLocaleString('en-US')}`;
    document.getElementById('mus-projected-val').textContent = `$${Math.round(totalProjected).toLocaleString('en-US')}`;
    document.getElementById('mus-incremental-val').textContent = `$${Math.round(totalIncremental).toLocaleString('en-US')}`;
    document.getElementById('mus-total-bound-val').textContent = `$${Math.round(totalUpperMisstatementBound).toLocaleString('en-US')}`;

    const verdictBox = document.getElementById('mus-verdict-box');
    const verdictTitle = document.getElementById('mus-verdict-title');
    const verdictDesc = document.getElementById('mus-verdict-desc');
    const verdictKpi = document.getElementById('mus-verdict-kpi');

    if (totalUpperMisstatementBound <= tm) {
      verdictBox.className = "verdict-box pass";
      verdictTitle.innerHTML = `<i data-lucide="check-circle-2"></i><span>POPULASI DITERIMA SEBAGAI WAJAR</span>`;
      verdictDesc.textContent = `Upper Misstatement Bound ($${Math.round(totalUpperMisstatementBound).toLocaleString('en-US')}) ≤ Tolerable Misstatement ($${tm.toLocaleString('en-US')}). Risiko sampling dapat diterima pada ARIA ${(parseFloat(aria)*100)}%.`;
      verdictKpi.textContent = "LOLOS";
    } else {
      verdictBox.className = "verdict-box fail";
      verdictTitle.innerHTML = `<i data-lucide="alert-octagon"></i><span>POPULASI DITOLAK (SALAH SAJI MATERIAL)</span>`;
      verdictDesc.textContent = `Upper Misstatement Bound ($${Math.round(totalUpperMisstatementBound).toLocaleString('en-US')}) melebihi batas TM ($${tm.toLocaleString('en-US')}). Perluas sampel atau minta jurnal koreksi.`;
      verdictKpi.textContent = "DITOLAK";
    }
    if (window.lucide) window.lucide.createIcons();
  }

  function loadMusPreset(presetKey) {
    if (presetKey === 'rens_ex1') {
      document.getElementById('mus-bv-input').value = 207295;
      document.getElementById('mus-tm-input').value = 15000;
      document.getElementById('mus-aria-select').value = "0.10";
      document.getElementById('mus-expected-input').value = 0;
      musSampleFindings = [
        { id: 1, recorded: 897.16, audited: 609.16 },
        { id: 2, recorded: 47.02, audited: 0.00 },
        { id: 3, recorded: 1621.68, audited: 1522.68 }
      ];
      calculateMUS();
      appendTraceLog("PRESET: Memuat Kasus Buku Arens Tabel 17-1/17-5 (Piutang $207k, TM $15k)", "info");
    } else if (presetKey === 'roynpower') {
      document.getElementById('mus-bv-input').value = 3600000;
      document.getElementById('mus-tm-input').value = 180000;
      document.getElementById('mus-aria-select').value = "0.05";
      document.getElementById('mus-expected-input').value = 15000;
      musSampleFindings = [
        { id: 1, recorded: 15400, audited: 14200 },
        { id: 2, recorded: 8900, audited: 8900 }
      ];
      calculateMUS();
      appendTraceLog("PRESET: Memuat Kasus Roynpower Mfg ($3.6M Piutang, TM $180k, ARIA 5%)", "info");
    }
  }

  function recalcNonstatistical() {
    const n2 = parseInt(document.getElementById('nonstat-n2')?.value) || 9;
    const n3 = parseInt(document.getElementById('nonstat-n3')?.value) || 7;
    document.getElementById('nonstat-total-n').textContent = 3 + n2 + n3;

    const proj2 = Math.round((971 / 43995) * 71235);
    const proj3 = Math.round((2158 / 13105) * 47105);
    const totalProjected = -2740 + proj2 + proj3;

    document.getElementById('nonstat-proj-2').textContent = `$${proj2.toLocaleString('en-US')}`;
    document.getElementById('nonstat-proj-3').textContent = `$${proj3.toLocaleString('en-US')}`;
    document.getElementById('nonstat-total-proj').textContent = `$${totalProjected.toLocaleString('en-US')}`;
    document.getElementById('nonstat-proj-text').textContent = `$${totalProjected.toLocaleString('en-US')}`;

    appendTraceLog(`NONSTAT: Proyeksi salah saji diperbarui. Total: $${totalProjected.toLocaleString('en-US')}`, "info");
  }

  function calculateVariables() {
    const N = parseFloat(document.getElementById('var-N-input')?.value) || 1000;
    const n = parseFloat(document.getElementById('var-n-input')?.value) || 100;
    const dbar = parseFloat(document.getElementById('var-dbar-input')?.value) || 9.04;
    const sd = parseFloat(document.getElementById('var-sd-input')?.value) || 65.85;
    const tm = parseFloat(document.getElementById('var-tm-input')?.value) || 25000;
    const Z = parseFloat(document.getElementById('var-aria-select')?.value) || 1.28;

    const pe = Math.round(N * dbar);
    const cpi = Math.round(N * Z * (sd / Math.sqrt(n)));
    const ucl = pe + cpi;
    const lcl = pe - cpi;

    document.getElementById('var-pe-val').textContent = `$${pe.toLocaleString('en-US')}`;
    document.getElementById('var-cpi-val').textContent = `± $${cpi.toLocaleString('en-US')}`;
    document.getElementById('var-tm-display').textContent = `$${tm.toLocaleString('en-US')}`;
    document.getElementById('var-ucl-val').textContent = `$${ucl.toLocaleString('en-US')}`;
    document.getElementById('var-lcl-val').textContent = `$${lcl.toLocaleString('en-US')}`;

    const verdictBox = document.getElementById('var-verdict-box');
    const verdictTitle = document.getElementById('var-verdict-title');
    const verdictDesc = document.getElementById('var-verdict-desc');

    if (Math.abs(ucl) <= tm && Math.abs(lcl) <= tm) {
      verdictBox.className = "verdict-box pass";
      verdictTitle.textContent = "POPULASI DITERIMA SEBAGAI WAJAR";
      verdictDesc.textContent = `Batas atas keyakinan ($${ucl.toLocaleString('en-US')}) dan batas bawah ($${lcl.toLocaleString('en-US')}) berada di dalam batas TM ($${tm.toLocaleString('en-US')}).`;
    } else {
      verdictBox.className = "verdict-box fail";
      verdictTitle.textContent = "POPULASI MELEBIHI BATAS TOLERANSI";
      verdictDesc.textContent = `Batas interval keyakinan melebihi batas toleransi TM ($${tm.toLocaleString('en-US')}).`;
    }
  }

  function loadHartLumberCase() {
    document.getElementById('var-N-input').value = 1000;
    document.getElementById('var-n-input').value = 100;
    document.getElementById('var-dbar-input').value = 9.04;
    document.getElementById('var-sd-input').value = 65.85;
    document.getElementById('var-tm-input').value = 25000;
    document.getElementById('var-aria-select').value = "1.28";
    calculateVariables();
    appendTraceLog("PRESET: Memuat Kasus Hart Lumber (N=1000, n=100, Point Estimate=$9,040, UCL=$19,840)", "info");
  }

  function updateRiskModel() {
    const aar = (parseFloat(document.getElementById('arm-aar-range')?.value) || 5) / 100;
    const ir = (parseFloat(document.getElementById('arm-ir-range')?.value) || 80) / 100;
    const cr = (parseFloat(document.getElementById('arm-cr-range')?.value) || 50) / 100;

    document.getElementById('arm-aar-val').textContent = `${Math.round(aar * 100)}%`;
    document.getElementById('arm-ir-val').textContent = `${Math.round(ir * 100)}%`;
    document.getElementById('arm-cr-val').textContent = `${Math.round(cr * 100)}%`;

    const pdr = aar / (ir * cr);
    const pdrPercent = (pdr * 100).toFixed(1);

    document.getElementById('arm-pdr-calc').textContent = `${pdrPercent}%`;

    const ariaRecEl = document.getElementById('arm-aria-rec');
    const sampleBurdenEl = document.getElementById('arm-sample-burden');

    if (pdr >= 0.20) {
      ariaRecEl.textContent = "Tinggi (15% - 25%)";
      sampleBurdenEl.textContent = "Rendah (Sampel Kecil)";
      sampleBurdenEl.className = "wf-node-badge badge-eval";
    } else if (pdr >= 0.08) {
      ariaRecEl.textContent = "Moderat (10% - 15%)";
      sampleBurdenEl.textContent = "Sedang (Moderat)";
      sampleBurdenEl.className = "wf-node-badge badge-select";
    } else {
      ariaRecEl.textContent = "Rendah (3% - 5%)";
      sampleBurdenEl.textContent = "Tinggi (Sampel Ekstensif)";
      sampleBurdenEl.className = "wf-node-badge badge-alert";
    }
  }

  let simulationRunning = false;
  let simIntervalId = null;
  let simStep = 0;

  const SIMULATION_EVENTS = [
    { badge: "info", msg: "Memulai verifikasi populasi saldo Piutang Usaha per daftar umur piutang." },
    { badge: "sample", msg: "Mengirimkan 32 berkas surat konfirmasi positif piutang kepada debitur sampel." },
    { badge: "info", msg: "Menerima 24 konfirmasi kembali dengan kecocokan 100% tanpa selisih." },
    { badge: "error", msg: "Debitur #14 melaporkan selisih: Nilai buku $897.16 vs Audited $609.16 (Overstatement $288.00)." },
    { badge: "sample", msg: "Melaksanakan prosedur alternatif atas 8 konfirmasi tidak kembali via penerimaan kas berikutnya." },
    { badge: "error", msg: "Debitur #29 teridentifikasi salah saji pencatatan faktur ganda senilai $47.02 (Overstatement 100%)." },
    { badge: "info", msg: "Menghitung Tainting Percentage per item dan mengurutkan secara desendensial." },
    { badge: "sample", msg: "Menghitung Basic Precision dengan faktor nol salah saji: Basic Precision = $14,964." },
    { badge: "ok", msg: "Kalkulasi batas akhir: Total UMB di bawah Tolerable Misstatement ($15,000)." },
    { badge: "ok", msg: "SIMULASI SELESAI: Kesimpulan saldo piutang disajikan secara wajar pada ARIA 10%." }
  ];

  function toggleSimulation() {
    const btn = document.getElementById('btn-run-sim');
    const statusChip = document.getElementById('sim-status-chip');

    if (!simulationRunning) {
      simulationRunning = true;
      btn.innerHTML = `<i data-lucide="pause"></i> Jeda Simulasi`;
      statusChip.textContent = "RUNNING...";
      statusChip.style.color = "var(--primary)";

      simIntervalId = setInterval(() => {
        if (simStep < SIMULATION_EVENTS.length) {
          const ev = SIMULATION_EVENTS[simStep];
          appendTraceLog(ev.msg, ev.badge);
          simStep++;
        } else {
          clearInterval(simIntervalId);
          simulationRunning = false;
          btn.innerHTML = `<i data-lucide="rotate-ccw"></i> Ulangi Simulasi`;
          statusChip.textContent = "COMPLETED";
          statusChip.style.color = "var(--positive)";
        }
      }, 1200);
    } else {
      clearInterval(simIntervalId);
      simulationRunning = false;
      btn.innerHTML = `<i data-lucide="play"></i> Lanjutkan Simulasi`;
      statusChip.textContent = "PAUSED";
      statusChip.style.color = "var(--warning)";
    }
    if (window.lucide) window.lucide.createIcons();
  }

  function appendTraceLog(message, badgeType) {
    const term = document.getElementById('trace-terminal');
    if (!term) return;

    const now = new Date();
    const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}:${String(now.getSeconds()).padStart(2, '0')}`;

    const div = document.createElement('div');
    div.className = 'trace-entry';
    div.innerHTML = `
      <span class="trace-time">${timeStr}</span>
      <span class="trace-badge ${badgeType}">${badgeType.toUpperCase()}</span>
      <span class="trace-msg">${message}</span>
    `;

    term.appendChild(div);
    term.scrollTop = term.scrollHeight;
  }

  function clearTraceLog() {
    const term = document.getElementById('trace-terminal');
    if (term) {
      term.innerHTML = `
        <div class="trace-entry">
          <span class="trace-time">00:00:00</span>
          <span class="trace-badge info">RESET</span>
          <span class="trace-msg">Log konsol dibersihkan oleh pengguna.</span>
        </div>
      `;
    }
    simStep = 0;
  }

  function exportWorkingPaper() {
    const memoContent = `
# KERTAS KERJA AUDIT (AUDIT WORKING PAPER)
======================================================
Klien          : Hillsburg Hardware / JA Tire Population
Area Penugasan : Pengujian Rincian Saldo Piutang Usaha
Metodologi     : Monetary Unit Sampling (MUS) & Stratifikasi Nonstatistis
Standar        : Standar Audit (SA) 530 / SAS 142

1. SPESIFIKASI RENCANA SAMPLING
------------------------------------------------------
- Total Populasi Buku Tercatat (BV) : $207,295.00 (40 Akun)
- Tolerable Misstatement (TM)       : $15,000.00
- ARIA                              : 10% (Tingkat Keyakinan 90%)
- Faktor Keyakinan Awal (CF)        : 2.31
- Ukuran Sampel Awal (n)            : 32 Dolar Unit
- Interval Sampling Sistematis (I)  : $6,478.00

2. PROSEDUR DAN TEMUAN AUDIT
------------------------------------------------------
- Ditemukan 3 salah saji moneter dengan rasio tainting 6.1% s/d 100%.
- Basic Precision (Cadangan Dasar)  : Terhitung $14,964.00
- Total Proyeksi Salah Saji Populasi : $389.00 (Point Estimate)
- Batas Atas Salah Saji (UMB)       : Memenuhi kriteria toleransi.

3. KESIMPULAN AUDITOR (AUDIT CONCLUSION)
------------------------------------------------------
Berdasarkan hasil pengujian sampling dan prosedur alternatif yang dilaksanakan, diperoleh bukti memadai bahwa saldo Piutang Usaha disajikan secara wajar, dalam semua hal yang material.
    `.trim();

    const blob = new Blob([memoContent], { type: 'text/markdown' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'Kertas_Kerja_Sampling_Bab17.md';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
    appendTraceLog("EXPORT: Berkas Kertas Kerja Audit berhasil diunduh.", "ok");
  }

  function resetToDefaults() {
    loadMusPreset('rens_ex1');
    loadHartLumberCase();
    recalcNonstatistical();
    updateRiskModel();
    inspectNode(1);
    clearTraceLog();
    appendTraceLog("SYSTEM: Semua parameter telah dikembalikan ke standar awal Arens 18th Ed.", "info");
  }

  document.addEventListener('DOMContentLoaded', () => {
    if (window.lucide) window.lucide.createIcons();
    calculateMUS();
    recalcNonstatistical();
    calculateVariables();
    updateRiskModel();
    inspectNode(1);
  });
</script>

</body>
</html>