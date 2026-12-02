<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Мои финансы PRO</title>
<meta name="theme-color" content="#1f2430">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">

<style>
:root {
  --green: #1b7f3b; --green-dark: #12632c;
  --red: #c62828; --red-dark: #9c1f1f;
  --blue: #2f6fed; --blue-dark: #1f56c4;
  --yellow: #f59e0b;
  
  --bg-body: #f5f7fb; --bg-card: #ffffff; --bg-header: #1f2430;
  --text-main: #1f2430; --text-muted: #657084;
  --border-color: #e2e7f2; --input-bg: #ffffff; --input-border: #c9d2e5;
}

[data-theme="dark"] {
  --bg-body: #12151c; --bg-card: #1c222e; --bg-header: #0d1016;
  --text-main: #e2e8f0; --text-muted: #94a3b8;
  --border-color: #2a3441; --input-bg: #151a23; --input-border: #334155;
  --blue: #3b82f6; --blue-dark: #2563eb; --green: #22c55e; --red: #ef4444;
}

* { box-sizing: border-box; }
body { font-family: Arial, Helvetica, sans-serif; margin: 0; background: var(--bg-body); color: var(--text-main); transition: background .3s, color .3s; -webkit-tap-highlight-color: transparent; }
header { background: var(--bg-header); color: #fff; padding: 16px; display: flex; justify-content: space-between; align-items: center; padding-top: calc(16px + env(safe-area-inset-top)); }
header h1 { margin: 0; font-size: 24px; }
.header-actions { display: flex; gap: 8px; align-items: center; }
.theme-toggle, .install-btn { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: #fff; font-size: 20px; width: 40px; height: 40px; border-radius: 50%; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: transform .2s, background .2s; }
.install-btn { width: auto; padding: 0 14px; border-radius: 20px; font-size: 14px; font-weight: 700; gap: 6px; display: none; }
.install-btn.visible { display: flex; }
.theme-toggle:hover, .install-btn:hover { background: rgba(255,255,255,0.2); transform: scale(1.05); }

nav { display: flex; gap: 10px; flex-wrap: wrap; padding: 14px 16px; background: var(--bg-card); border-bottom: 1px solid var(--border-color); position: sticky; top: 0; z-index: 10; }
nav button { border: none; background: linear-gradient(180deg, var(--bg-card) 0%, var(--bg-body) 100%); color: var(--text-main); padding: 11px 16px; border-radius: 12px; cursor: pointer; font-weight: 800; box-shadow: 0 4px 0 var(--border-color), 0 4px 6px rgba(0,0,0,.05); transition: transform .1s ease-out, box-shadow .1s ease-out; }
nav button:active { transform: translateY(4px); box-shadow: 0 0 0 var(--border-color), 0 1px 2px rgba(0,0,0,.1); }
nav button.active { background: linear-gradient(180deg, #4a86ff 0%, var(--blue) 50%, var(--blue-dark) 100%); color: #fff; box-shadow: 0 4px 0 var(--blue-dark), 0 4px 8px rgba(47, 111, 237, .3); }
nav button.active:active { transform: translateY(4px); box-shadow: 0 0 0 var(--blue-dark), 0 1px 2px rgba(47, 111, 237, .2); }

main { padding: 16px; max-width: 1200px; margin: 0 auto; padding-bottom: calc(16px + env(safe-area-inset-bottom)); }
.tab { display: none; }
.tab.active { display: block; animation: slideFadeIn 0.3s ease-out forwards; }
@keyframes slideFadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-bottom: 16px; }
.card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 16px; transition: background 0.4s ease, border-color 0.4s; }
.card.bg-pos { background: rgba(27, 127, 59, 0.08); border-color: rgba(27, 127, 59, 0.3); }
.card.bg-neg { background: rgba(198, 40, 40, 0.08); border-color: rgba(198, 40, 40, 0.3); }
[data-theme="dark"] .card.bg-pos { background: rgba(34, 197, 94, 0.15); border-color: rgba(34, 197, 94, 0.4); }
[data-theme="dark"] .card.bg-neg { background: rgba(239, 68, 68, 0.15); border-color: rgba(239, 68, 68, 0.4); }

.card h3 { margin-top: 0; }
.label { color: var(--text-muted); margin-bottom: 8px; font-size: 14px; }
.value { font-size: 28px; font-weight: 800; }
.pos, .income-word, .income-num { color: var(--green); font-weight: 800; }
.neg, .expense-word, .expense-num { color: var(--red); font-weight: 800; }

.alert-backup { background: rgba(245, 158, 11, 0.1); border: 1px solid var(--yellow); border-radius: 12px; padding: 12px; margin-bottom: 16px; display: flex; justify-content: space-between; align-items: center; font-size: 14px; color: var(--text-main); }
.alert-backup button { background: var(--yellow); color: #fff; border: none; padding: 6px 12px; border-radius: 8px; cursor: pointer; font-weight: bold; }

.plan-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 16px; margin-bottom: 16px; }
.plan-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; flex-wrap: wrap; gap: 10px; }
.plan-header h3 { margin: 0; }
.plan-input-wrap { display: flex; align-items: center; gap: 8px; }
.plan-input-wrap input { width: 120px; padding: 6px 10px; border-radius: 8px; border: 1px solid var(--input-border); background: var(--input-bg); color: var(--text-main); font-weight: bold; }
.plan-stats { display: flex; justify-content: space-between; font-size: 14px; margin-bottom: 8px; }
.plan-progress { height: 12px; border-radius: 999px; background: var(--input-border); overflow: hidden; margin-bottom: 8px; }
.plan-progress span { display: block; height: 100%; background: var(--green); transition: width 0.5s ease; }
.plan-remaining { font-size: 14px; text-align: right; }

.bar-chart { display: flex; align-items: end; gap: 12px; height: 120px; margin-top: 16px; padding-bottom: 24px; position: relative; border-bottom: 1px solid var(--border-color); }
.bar-col { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: end; height: 100%; position: relative; }
.bar-fill { width: 100%; background: var(--blue); border-radius: 6px 6px 0 0; transition: height 0.5s ease; min-height: 4px; }
.bar-fill.expense { background: var(--red); }
.bar-label { position: absolute; bottom: -22px; font-size: 11px; color: var(--text-muted); font-weight: bold; }

.chart-container { display: flex; align-items: center; justify-content: center; gap: 20px; flex-wrap: wrap; margin-top: 16px; }
.pie-chart { width: 150px; height: 150px; border-radius: 50%; position: relative; }
.pie-chart::after { content: ""; position: absolute; top: 25%; left: 25%; width: 50%; height: 50%; background: var(--bg-card); border-radius: 50%; }
.chart-legend { display: flex; flex-direction: column; gap: 6px; font-size: 14px; }
.legend-item { display: flex; align-items: center; gap: 8px; }
.legend-color { width: 12px; height: 12px; border-radius: 3px; }

.form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; align-items: end; }
label { display: block; font-size: 14px; color: var(--text-muted); margin-bottom: 6px; font-weight: 700; }
input, select, textarea { width: 100%; padding: 10px; border: 1px solid var(--input-border); border-radius: 10px; font: inherit; background: var(--input-bg); color: var(--text-main); transition: border-color 0.2s; }
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--blue); }

.amount-wrap { position: relative; display: flex; align-items: center; }
.amount-wrap input { padding-right: 40px; }
.calc-btn { position: absolute; right: 8px; background: none; border: none; font-size: 18px; cursor: pointer; padding: 4px; opacity: 0.6; }
.calc-btn:hover { opacity: 1; }

.chip-filters { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
.chip { background: var(--bg-body); border: 1px solid var(--border-color); color: var(--text-main); padding: 6px 12px; border-radius: 20px; font-size: 13px; cursor: pointer; font-weight: bold; transition: 0.2s; }
.chip.active { background: var(--blue); color: #fff; border-color: var(--blue); }

.cat-list { display: flex; flex-direction: column; gap: 10px; margin-top: 16px; }
.cat-item { display: flex; align-items: center; justify-content: space-between; background: var(--bg-body); padding: 10px 16px; border-radius: 12px; border: 1px solid var(--border-color); }
.cat-item-info { display: flex; align-items: center; gap: 12px; font-weight: bold; }
.cat-icon { font-size: 24px; }
.icon-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(40px, 1fr)); gap: 8px; max-height: 150px; overflow-y: auto; margin-top: 10px; padding: 4px; border: 1px solid var(--border-color); border-radius: 10px; background: var(--bg-body); }
.icon-opt { font-size: 24px; text-align: center; cursor: pointer; padding: 4px; border-radius: 8px; transition: 0.2s; }
.icon-opt:hover, .icon-opt.selected { background: var(--input-border); transform: scale(1.1); }

.recurring-list { display: flex; flex-direction: column; gap: 10px; margin-top: 16px; }
.recurring-item { display: flex; align-items: center; justify-content: space-between; background: var(--bg-body); padding: 10px 16px; border-radius: 12px; border: 1px solid var(--border-color); gap: 12px; flex-wrap: wrap; }
.recurring-item-info { display: flex; align-items: center; gap: 12px; font-weight: bold; flex: 1; min-width: 150px; }
.recurring-item-amount { font-weight: 800; color: var(--red); }
.recurring-form { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 12px; align-items: end; }
.recurring-form > div { flex: 1; min-width: 120px; }

.btn { border: none; border-radius: 12px; padding: 12px 18px; font-weight: 800; cursor: pointer; transition: transform .1s ease-out, box-shadow .1s ease-out; }
.btn:active { transform: translateY(4px); }
.btn-primary { background: linear-gradient(180deg, #4a86ff 0%, var(--blue) 50%, var(--blue-dark) 100%); color: #fff; box-shadow: 0 4px 0 var(--blue-dark), 0 4px 8px rgba(47, 111, 237, .3); }
.btn-primary:active { box-shadow: 0 0 0 var(--blue-dark), 0 1px 2px rgba(47, 111, 237, .2); }
.btn-danger { background: linear-gradient(180deg, #ffb3b3 0%, #ffd9d9 100%); color: var(--red-dark); box-shadow: 0 4px 0 #c98a8a, 0 4px 8px rgba(198, 40, 40, .2); }
.btn-danger:active { box-shadow: 0 0 0 #c98a8a, 0 1px 2px rgba(198, 40, 40, .2); }
.btn-sm { padding: 6px 10px; font-size: 13px; border-radius: 8px; }
.btn-error { animation: shake 0.4s ease-in-out; background: linear-gradient(180deg, #ff4d4d 0%, var(--red) 100%) !important; color: #fff !important; }
@keyframes shake { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-6px); } 50% { transform: translateX(6px); } 75% { transform: translateX(-4px); } }

.type-toggle { display: flex; gap: 10px; }
.type-btn { flex: 1; padding: 14px; border-radius: 12px; font-weight: 800; font-size: 16px; cursor: pointer; opacity: .5; transition: all .1s ease-out; }
.type-btn.active { opacity: 1; }
.type-btn:active { transform: translateY(4px); }
.expense-btn { background: linear-gradient(180deg, #ffd6d6 0%, #ffb3b3 100%); color: var(--red-dark); border: 2px solid var(--red); box-shadow: 0 4px 0 #c98a8a, 0 4px 6px rgba(198, 40, 40, .2); }
.expense-btn.active { background: linear-gradient(180deg, #ff7b7b 0%, var(--red) 55%, var(--red-dark) 100%); color: #fff; box-shadow: 0 4px 0 #7f1616, 0 4px 10px rgba(198, 40, 40, .3); }
.income-btn { background: linear-gradient(180deg, #cdeed6 0%, #a9e0b8 100%); color: var(--green-dark); border: 2px solid var(--green); box-shadow: 0 4px 0 #7fae8c, 0 4px 6px rgba(27, 127, 59, .2); }
.income-btn.active { background: linear-gradient(180deg, #46c46f 0%, var(--green) 55%, var(--green-dark) 100%); color: #fff; box-shadow: 0 4px 0 #0d4a20, 0 4px 10px rgba(27, 127, 59, .3); }

.table-wrap { overflow: auto; background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; }
table { border-collapse: collapse; width: 100%; min-width: 1000px; }
th, td { padding: 10px; border-bottom: 1px solid var(--border-color); text-align: left; vertical-align: top; }
th { background: var(--bg-body); }
.muted { color: var(--text-muted); }
.progress { height: 12px; border-radius: 999px; background: var(--input-border); overflow: hidden; min-width: 120px; }
.progress span { display: block; height: 100%; background: var(--blue); transition: width 0.3s ease; }
.progress span.over { background: var(--red); }
.good { color: var(--green); font-weight: 800; }
.bad { color: var(--red); font-weight: 800; }
.toolbar { display: flex; gap: 12px; align-items: end; flex-wrap: wrap; margin-bottom: 12px; }
.toolbar > div { min-width: 180px; }
.hint { background: #fff8e6; border: 1px solid #f0dfae; padding: 12px; border-radius: 12px; margin: 12px 0; color: #664d00; }
[data-theme="dark"] .hint { background: #332b1a; border-color: #4d3f1a; color: #e6d5a8; }
.footer-note { margin-top: 12px; color: var(--text-muted); }

.fab { position: fixed; bottom: calc(24px + env(safe-area-inset-bottom)); right: 24px; width: 60px; height: 60px; border-radius: 50%; background: var(--blue); color: #fff; font-size: 32px; border: none; box-shadow: 0 6px 20px rgba(47, 111, 237, 0.4); cursor: pointer; display: flex; align-items: center; justify-content: center; z-index: 100; transition: transform 0.2s; }
.fab:active { transform: scale(0.9); }

.modal { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: none; justify-content: center; align-items: center; z-index: 1000; padding: 16px; }
.modal.active { display: flex; }
.modal-body { background: var(--bg-card); padding: 20px; border-radius: 16px; width: 400px; max-width: 100%; box-shadow: 0 10px 25px rgba(0,0,0,0.2); max-height: 90vh; overflow-y: auto; }
.modal-body h3 { margin-top: 0; }
.modal-actions { display: flex; gap: 10px; margin-top: 16px; }
.modal-actions button { flex: 1; }

.calc-display { width: 100%; text-align: right; font-size: 24px; font-weight: bold; padding: 12px; margin-bottom: 12px; border-radius: 10px; background: var(--bg-body); border: 1px solid var(--border-color); overflow-x: auto; font-family: monospace; }
.calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 12px; }
.calc-key { padding: 14px; font-size: 18px; font-weight: bold; border-radius: 10px; border: none; background: var(--bg-body); color: var(--text-main); cursor: pointer; box-shadow: 0 2px 0 var(--border-color); }
.calc-key:active { transform: translateY(2px); box-shadow: none; }
.calc-key.op { color: var(--blue); }
.calc-key.del { color: var(--red); }

.install-toast { position: fixed; bottom: calc(20px + env(safe-area-inset-bottom)); left: 50%; transform: translateX(-50%) translateY(150%); background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 16px; padding: 14px 18px; box-shadow: 0 8px 30px rgba(0,0,0,0.25); display: flex; align-items: center; gap: 12px; z-index: 2000; transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1); max-width: calc(100% - 32px); width: max-content; }
.install-toast.visible { transform: translateX(-50%) translateY(0); }
.install-toast .toast-text { font-size: 14px; font-weight: 700; }
.install-toast .toast-sub { font-size: 12px; color: var(--text-muted); font-weight: 400; margin-top: 2px; }
.install-toast .toast-actions { display: flex; gap: 6px; margin-left: auto; }
.install-toast .toast-btn { padding: 8px 12px; border-radius: 8px; border: none; font-weight: 700; font-size: 13px; cursor: pointer; }
.install-toast .toast-yes { background: var(--blue); color: #fff; }
.install-toast .toast-no { background: var(--bg-body); color: var(--text-muted); }

@media (max-width: 768px) {
  nav { padding: 10px; gap: 8px; overflow-x: auto; flex-wrap: nowrap; -webkit-overflow-scrolling: touch; scrollbar-width: none; }
  nav::-webkit-scrollbar { display: none; }
  nav button { padding: 8px 12px; font-size: 14px; flex-shrink: 0; }
  .form-grid { grid-template-columns: 1fr; }
  .desktop-table { display: none; }
  .mobile-list { display: flex; flex-direction: column; gap: 12px; }
  .budget-card-mobile { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; padding: 12px; }
  .budget-card-mobile .b-title { font-weight: 800; font-size: 16px; margin-bottom: 8px; }
  .budget-card-mobile .b-input-wrap { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
  .budget-card-mobile .b-stats { display: flex; justify-content: space-between; font-size: 14px; margin-bottom: 8px; }
  .history-card-mobile { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 12px; padding: 12px; display: flex; flex-direction: column; gap: 8px; }
  .history-card-mobile .h-header { display: flex; justify-content: space-between; font-size: 14px; color: var(--text-muted); }
  .history-card-mobile .h-amount { font-size: 20px; font-weight: 800; margin: 4px 0; }
  .history-card-mobile .h-details { display: flex; justify-content: space-between; font-size: 14px; background: var(--bg-body); padding: 8px; border-radius: 8px; }
  .history-card-mobile .actions { display: flex; gap: 8px; }
  header h1 { font-size: 20px; }
}
@media (min-width: 769px) {
  .mobile-list { display: none; }
  .desktop-table { display: block; }
}
</style>
</head>
<body>

<header>
  <h1>Мои финансы PRO</h1>
  <div class="header-actions">
    <button class="install-btn" id="installBtn" title="Установить приложение">📲 Установить</button>
    <button class="theme-toggle" id="themeToggle" title="Сменить тему">🌙</button>
  </div>
</header>

<nav>
  <button data-tab="dashboard" class="active">Обзор</button>
  <button data-tab="add">Добавить</button>
  <button data-tab="budget">Бюджет</button>
  <button data-tab="history">История</button>
  <button data-tab="categories">Категории</button>
  <button data-tab="help">Инструкция</button>
</nav>

<main>
  <div id="backupAlert" class="alert-backup" style="display:none;">
    <span>⚠️ Давно не делали резервную копию!</span>
    <button id="backupNowBtn">Скачать</button>
  </div>

  <section id="dashboard" class="tab active">
    <div class="toolbar">
      <div><label for="dashMonth">Месяц для отчета</label><input type="month" id="dashMonth"></div>
    </div>
    <div class="plan-card">
      <div class="plan-header">
        <h3>План по доходам</h3>
        <div class="plan-input-wrap">
          <label for="incomePlanInput" style="margin:0; font-weight:normal;">Цель, ₽:</label>
          <input type="number" id="incomePlanInput" min="0" step="1000" placeholder="120000">
        </div>
      </div>
      <div class="plan-stats"><span>Выполнено: <strong class="income-num" id="planDone">0 ₽</strong></span><span>Цель: <strong id="planTarget">0 ₽</strong></span></div>
      <div class="plan-progress"><span id="planProgressBar" style="width: 0%;"></span></div>
      <div class="plan-remaining" id="planRemaining"></div>
    </div>
    <div class="grid" id="dashCards"></div>
    
    <div class="card">
      <h3>Структура расходов (Аналитика)</h3>
      <div id="analyticsChart" class="chart-container"><div class="muted">Нет данных.</div></div>
    </div>

    <div class="card" style="margin-top:16px;">
      <h3>Динамика за 6 месяцев</h3>
      <div id="trendChart" class="bar-chart"></div>
    </div>
  </section>

  <section id="add" class="tab">
    <div class="card">
      <h3>Новая операция</h3>
      <form id="addForm">
        <div class="form-grid">
          <div>
            <label>Тип операции</label>
            <div class="type-toggle">
              <button type="button" id="btnExpense" class="type-btn expense-btn active">Расход</button>
              <button type="button" id="btnIncome" class="type-btn income-btn">Доход</button>
            </div>
          </div>
          <div><label for="opDate">Дата</label><input type="date" id="opDate" required></div>
          <div>
            <label for="opAmount">Сумма, ₽</label>
            <div class="amount-wrap">
              <input type="text" inputmode="decimal" id="opAmount" required placeholder="0">
              <button type="button" class="calc-btn" id="openCalcBtn" title="Калькулятор">🧮</button>
            </div>
          </div>
          <div><label for="opCategory">Категория</label><select id="opCategory"></select></div>
        </div>
        <div style="margin-top:12px;"><label for="opNote">Примечание</label><textarea id="opNote" placeholder="Например: продукты, аренда..."></textarea></div>
        
        <div style="margin-top:12px; display:flex; align-items:center; gap:8px;">
          <input type="checkbox" id="opIsRecurring" style="width:auto;">
          <label for="opIsRecurring" style="margin:0; font-weight:normal;">Сделать этот платеж регулярным</label>
        </div>

        <div class="templates" id="templatesContainer"></div>
        <div style="margin-top:12px;"><button type="submit" id="saveBtn" class="btn btn-primary">Сохранить операцию</button></div>
      </form>
    </div>

    <div class="card" style="margin-top:16px;">
      <h3>Регулярные платежи (Шаблоны)</h3>
      <p class="muted" style="font-size:14px;">Управляйте шаблонами ежемесячных расходов.</p>
      <button class="btn btn-primary" id="addRecurringBtn" style="width:100%;">Добавить регулярные за месяц</button>
      
      <h4 style="margin-top:20px;">Управление шаблонами</h4>
      <div class="recurring-form" id="recurringForm">
        <div><label for="recCat">Категория</label><select id="recCat"></select></div>
        <div><label for="recAmount">Сумма, ₽</label><input type="number" id="recAmount" min="1" step="100" placeholder="1000"></div>
        <div><label for="recNote">Примечание</label><input type="text" id="recNote" placeholder="Например: Аренда"></div>
        <div style="flex:0; min-width:auto;"><button type="button" class="btn btn-primary" id="addRecurringBtnForm">Добавить</button></div>
      </div>
      <div class="recurring-list" id="recurringList"></div>
    </div>
  </section>

  <section id="budget" class="tab">
    <div class="card">
      <h3>Бюджет на месяц</h3>
      
      <div style="margin-bottom:12px; display:flex; align-items:center; gap:8px;">
        <input type="checkbox" id="autoBudgetTransfer" style="width:auto;">
        <label for="autoBudgetTransfer" style="margin:0; font-weight:normal;">Копировать бюджеты из прошлого месяца при смене месяца</label>
      </div>

      <div class="table-wrap desktop-table">
        <table>
          <thead><tr><th>Категория</th><th>Бюджет, ₽</th><th>Потрачено</th><th>Остаток</th><th>Прогресс</th><th>Статус</th></tr></thead>
          <tbody id="budgetBody"></tbody>
        </table>
      </div>
      <div id="budgetBodyMobile" class="mobile-list"></div>
    </div>
  </section>

  <section id="history" class="tab">
    <div class="toolbar">
      <div><label for="histMonth">Месяц</label><input type="month" id="histMonth"></div>
      <div><label for="histSearch">Поиск</label><input type="text" id="histSearch" placeholder="Поиск..."></div>
      <div><label for="histFilter">Фильтр</label><select id="histFilter"><option value="all">Все</option><option value="expense">Расходы</option><option value="income">Доходы</option></select></div>
      <div><button class="btn btn-primary" id="exportCsvBtn" style="width:100%; margin-bottom: 2px;">В CSV</button></div>
      <div><button class="btn btn-danger" id="clearMonthBtn" style="width:100%;">Удалить месяц</button></div>
    </div>

    <div class="chip-filters">
      <button class="chip" data-range="this-month">Этот месяц</button>
      <button class="chip" data-range="last-month">Прошлый месяц</button>
      <button class="chip" data-range="last-7">Последние 7 дней</button>
    </div>

    <div class="table-wrap desktop-table">
      <table>
        <thead><tr><th>Дата</th><th>Тип</th><th>Категория</th><th>Сумма</th><th>Бюджет</th><th>Остаток</th><th>Баланс</th><th>Примечание</th><th>Действия</th></tr></thead>
        <tbody id="historyBody"></tbody>
      </table>
    </div>
    <div id="historyBodyMobile" class="mobile-list"></div>
    <div class="footer-note" id="historyTotals" style="margin-top: 16px;"></div>
  </section>

  <section id="categories" class="tab">
    <div class="card">
      <h3>Управление категориями</h3>
      <p class="muted">Добавляйте свои категории и выбирайте для них иконки.</p>
      
      <div class="type-toggle" style="margin-bottom:16px;">
        <button type="button" class="type-btn expense-btn active" id="catBtnExpense">Расходы</button>
        <button type="button" class="type-btn income-btn" id="catBtnIncome">Доходы</button>
      </div>

      <div class="form-grid" style="align-items: start; margin-bottom: 16px;">
        <div><label>Название категории</label><input type="text" id="newCatName" placeholder="Например: Хобби"></div>
        <div>
          <label>Иконка</label>
          <div id="iconPickerDisplay" class="cat-item" style="cursor:pointer; justify-content:center; padding: 8px;">
            <span id="selectedIconPreview" class="cat-icon">📦</span>
            <span class="muted" style="font-size:12px;">Выбрать</span>
          </div>
        </div>
        <div><button class="btn btn-primary" id="addCategoryBtn" style="width:100%;">Добавить</button></div>
      </div>

      <div id="iconPickerGrid" class="icon-grid" style="display:none;"></div>
      <div class="cat-list" id="catList"></div>
    </div>
  </section>

  <section id="help" class="tab">
    <div class="card">
      <h3>Инструкция</h3>
      <ul>
        <li><strong>Категории</strong> — добавляйте свои категории и выбирайте для них иконки.</li>
        <li><strong>Обзор</strong> — общая картина, план по доходам, график расходов и тренд за полгода.</li>
        <li><strong>Добавить</strong> — ввод операций, калькулятор, шаблоны и настройка автоплатежей.</li>
        <li><strong>История</strong> — поиск, быстрые фильтры, редактирование, копирование и выгрузка в CSV.</li>
        <li><strong>Установка</strong> — нажмите «📲 Установить» в шапке.</li>
      </ul>
      <div class="hint">Бэкап: приложение напоминает о бэкапе раз в 30 дней. Все данные хранятся локально — ничего не уходит в интернет.</div>
      <div class="toolbar">
        <button class="btn btn-primary" id="exportBtn">Скачать JSON</button>
        <input type="file" id="importFile" accept=".json" style="max-width:200px;">
      </div>
    </div>
  </section>
</main>

<button class="fab" id="fabAdd" title="Добавить операцию">+</button>

<div class="modal" id="calcModal">
  <div class="modal-body">
    <div class="calc-display" id="calcDisplay">0</div>
    <div class="calc-grid">
      <button class="calc-key" data-calc="7">7</button><button class="calc-key" data-calc="8">8</button><button class="calc-key" data-calc="9">9</button><button class="calc-key del" data-calc="DEL">⌫</button>
      <button class="calc-key" data-calc="4">4</button><button class="calc-key" data-calc="5">5</button><button class="calc-key" data-calc="6">6</button><button class="calc-key op" data-calc="/">÷</button>
      <button class="calc-key" data-calc="1">1</button><button class="calc-key" data-calc="2">2</button><button class="calc-key" data-calc="3">3</button><button class="calc-key op" data-calc="*">×</button>
      <button class="calc-key" data-calc=".">.</button><button class="calc-key" data-calc="0">0</button><button class="calc-key op" data-calc="+">+</button><button class="calc-key op" data-calc="-">-</button>
    </div>
    <div class="modal-actions"><button class="btn btn-danger" id="calcCancelBtn">Отмена</button><button class="btn btn-primary" id="calcApplyBtn">Готово</button></div>
  </div>
</div>

<div class="modal" id="editModal">
  <div class="modal-body">
    <h3>Редактировать операцию</h3>
    <input type="hidden" id="editId">
    <div style="margin-bottom:10px;"><label>Дата</label><input type="date" id="editDate"></div>
    <div style="margin-bottom:10px;"><label>Сумма</label><input type="number" id="editAmount"></div>
    <div style="margin-bottom:10px;"><label>Категория</label><select id="editCategory"></select></div>
    <div style="margin-bottom:10px;"><label>Примечание</label><input type="text" id="editNote"></div>
    <div class="modal-actions"><button class="btn btn-danger" id="editCancelBtn">Отмена</button><button class="btn btn-primary" id="editSaveBtn">Сохранить</button></div>
  </div>
</div>

<div class="modal" id="quickAddModal">
  <div class="modal-body">
    <h3>Быстрое добавление</h3>
    <form id="quickAddForm">
      <div style="margin-bottom:10px;">
        <label>Тип</label>
        <div class="type-toggle">
          <button type="button" id="qBtnExpense" class="type-btn expense-btn active">Расход</button>
          <button type="button" id="qBtnIncome" class="type-btn income-btn">Доход</button>
        </div>
      </div>
      <div style="margin-bottom:10px;"><label>Сумма</label><input type="number" id="qAmount" required placeholder="0"></div>
      <div style="margin-bottom:10px;"><label>Категория</label><select id="qCategory"></select></div>
      <div style="margin-bottom:10px;"><label>Примечание</label><input type="text" id="qNote" placeholder="Необязательно"></div>
      <div class="modal-actions">
        <button type="button" class="btn btn-danger" id="qCancelBtn">Отмена</button>
        <button type="submit" class="btn btn-primary">Сохранить</button>
      </div>
    </form>
  </div>
</div>

<div class="install-toast" id="installToast">
  <div>
    <div class="toast-text">📲 Установить приложение?</div>
    <div class="toast-sub">Быстрый доступ с домашнего экрана</div>
  </div>
  <div class="toast-actions">
    <button class="toast-btn toast-no" id="installNo">Позже</button>
    <button class="toast-btn toast-yes" id="installYes">Установить</button>
  </div>
</div>

<button id="backToTop" title="Наверх" style="position:fixed; bottom:calc(24px + env(safe-area-inset-bottom)); right:100px; width:50px; height:50px; border-radius:50%; background:var(--border-color); color:var(--text-main); border:none; font-size:24px; cursor:pointer; box-shadow:0 4px 15px rgba(0,0,0,0.1); opacity:0; visibility:hidden; transition:all 0.3s; z-index:100;">↑</button>

<script>
const APP_ICON_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><defs><linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#4a86ff"/><stop offset="1" stop-color="#1f56c4"/></linearGradient></defs><rect width="512" height="512" rx="120" fill="url(#bg)"/><text x="256" y="200" font-family="Arial" font-size="140" font-weight="bold" fill="#ffffff" text-anchor="middle">₽</text><rect x="96" y="270" width="320" height="40" rx="10" fill="#ffffff" opacity="0.9"/><rect x="96" y="340" width="220" height="40" rx="10" fill="#ffffff" opacity="0.6"/><rect x="96" y="410" width="270" height="40" rx="10" fill="#ffffff" opacity="0.35"/></svg>`;
const ICON_DATA_URL = 'data:image/svg+xml;base64,' + btoa(unescape(encodeURIComponent(APP_ICON_SVG)));
document.getElementById('favicon').href = ICON_DATA_URL;
document.getElementById('appleIcon').href = ICON_DATA_URL;

const MANIFEST = { name: 'Мои финансы PRO', short_name: 'Финансы PRO', description: 'Локальный трекер личных финансов. Работает офлайн.', start_url: '.', scope: '.', display: 'standalone', orientation: 'portrait', background_color: '#f5f7fb', theme_color: '#1f2430', lang: 'ru', icons: [{ src: ICON_DATA_URL, sizes: 'any', type: 'image/svg+xml', purpose: 'any' }, { src: ICON_DATA_URL, sizes: 'any', type: 'image/svg+xml', purpose: 'maskable' }] };
const manifestBlob = new Blob([JSON.stringify(MANIFEST)], { type: 'application/manifest+json' });
const manifestURL = URL.createObjectURL(manifestBlob);
const manifestLink = document.createElement('link');
manifestLink.rel = 'manifest';
manifestLink.href = manifestURL;
document.head.appendChild(manifestLink);

if ('serviceWorker' in navigator) {
  const swCode = `self.addEventListener('install', (e) => { e.waitUntil(caches.open('app-v1').then(c => c.addAll(['./', location.href]))); self.skipWaiting(); }); self.addEventListener('activate', (e) => e.waitUntil(self.clients.claim())); self.addEventListener('fetch', (e) => { e.respondWith(caches.match(e.request).then(r => r || fetch(e.request).then(resp => { if (!resp || resp.status !== 200 || resp.type === 'opaque') return resp; const copy = resp.clone(); caches.open('app-v1').then(c => c.put(e.request, copy)).catch(()=>{}); return resp; }).catch(() => caches.match('./')))); });`;
  const swBlob = new Blob([swCode], { type: 'application/javascript' });
  const swURL = URL.createObjectURL(swBlob);
  navigator.serviceWorker.register(swURL).catch(err => console.info('SW не зарегистрирован:', err.message));
}

let deferredPrompt = null;
const installBtn = document.getElementById('installBtn');
const installToast = document.getElementById('installToast');
window.addEventListener('beforeinstallprompt', (e) => { e.preventDefault(); deferredPrompt = e; installBtn.classList.add('visible'); if (!localStorage.getItem('install-dismissed')) { setTimeout(() => installToast.classList.add('visible'), 2000); } });
async function promptInstall() { installToast.classList.remove('visible'); installBtn.classList.remove('visible'); if (!deferredPrompt) { alert('Чтобы установить приложение:\n\n• iPhone/iPad: Safari → «Поделиться» → «На экран Домой»\n• Android/Chrome: меню ⋮ → «Установить приложение»'); return; } deferredPrompt.prompt(); const { outcome } = await deferredPrompt.userChoice; deferredPrompt = null; }
installBtn.addEventListener('click', promptInstall);
document.getElementById('installYes').addEventListener('click', promptInstall);
document.getElementById('installNo').addEventListener('click', () => { installToast.classList.remove('visible'); localStorage.setItem('install-dismissed', Date.now()); });

const LS_KEY = 'budget-app-v1';
const THEME_KEY = 'budget-app-theme';
const BACKUP_KEY = 'budget-app-last-backup';

const DEFAULT_EXPENSE_CATS = [ { name: 'Аренда', icon: '🏠' }, { name: 'Еда', icon: '🍔' }, { name: 'Транспорт', icon: '🚗' }, { name: 'Кредит', icon: '🏦' }, { name: 'Подписки', icon: '📱' }, { name: 'Ребенок', icon: '🧸' }, { name: 'Медицина', icon: '💊' }, { name: 'Накопления', icon: '💰' }, { name: 'Прочее', icon: '📦' } ];
const DEFAULT_INCOME_CATS = [ { name: 'Работа', icon: '💼' }, { name: 'Подработка', icon: '💻' }, { name: 'Кэшбэк', icon: '💳' }, { name: 'Проценты', icon: '📈' }, { name: 'Прочее', icon: '🎁' } ];
const DEFAULT_RECURRING = [];
const ICONS = ['🍔','🍕','☕','🛒','🍎','🍺','🚗','🚌','🚇','⛽','🏠','💡','📱','💻','👕','👟','💊','🏥','🧸','🎓','🎮','🎬','✈️','🏖️','🎁','💼','💳','📈','💰','🐶','🐱','🚿','🧹','🔧','🎨','📚','⚽','💅','👶','📦'];

let state = loadState();
let currentType = 'expense';
let currentCatType = 'expense';
let calcValue = '';
let selectedIcon = '📦';
let quickType = 'expense';

function playCoinSound() { if (!window.audioCtx) window.audioCtx = new (window.AudioContext || window.webkitAudioContext)(); const ctx = window.audioCtx; if (ctx.state === 'suspended') ctx.resume(); for(let i=0; i<8; i++) setTimeout(() => { const osc = ctx.createOscillator(), gain = ctx.createGain(), filter = ctx.createBiquadFilter(); osc.type = 'square'; osc.frequency.setValueAtTime(1200+Math.random()*800, ctx.currentTime); filter.type = 'bandpass'; filter.frequency.value = 2000+Math.random()*1000; filter.Q.value = 5; gain.gain.setValueAtTime(0.1, ctx.currentTime); gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime+0.15); osc.connect(filter); filter.connect(gain); gain.connect(ctx.destination); osc.start(); osc.stop(ctx.currentTime+0.2); }, i*70+Math.random()*50); }
function playIncomeSound() { if (!window.audioCtx) window.audioCtx = new (window.AudioContext || window.webkitAudioContext)(); const ctx = window.audioCtx; if (ctx.state === 'suspended') ctx.resume(); const now = ctx.currentTime; [523.25, 659.25, 783.99].forEach((f, i) => { const o = ctx.createOscillator(), g = ctx.createGain(); o.type = 'triangle'; o.frequency.setValueAtTime(f, now+i*0.05); g.gain.setValueAtTime(0, now+i*0.05); g.gain.linearRampToValueAtTime(0.15, now+i*0.05+0.02); g.gain.exponentialRampToValueAtTime(0.001, now+i*0.05+0.6); o.connect(g); g.connect(ctx.destination); o.start(now+i*0.05); o.stop(now+i*0.05+0.7); }); }

function defaultState() { return { operations: [], budgets: { 'Аренда': 17000, 'Еда': 21000, 'Транспорт': 3000, 'Кредит': 5000, 'Подписки': 400, 'Ребенок': 800, 'Медицина': 2000, 'Прочее': 2000 }, incomePlans: {}, customCats: { expense: DEFAULT_EXPENSE_CATS.map(c=>({...c})), income: DEFAULT_INCOME_CATS.map(c=>({...c})) }, recurring: [] }; }
function loadState() { try { const raw = localStorage.getItem(LS_KEY); if (!raw) return defaultState(); const p = JSON.parse(raw); const s = { operations: p.operations || [], budgets: p.budgets || defaultState().budgets, incomePlans: p.incomePlans || {}, customCats: p.customCats || defaultState().customCats, recurring: p.recurring || [] }; syncCatsFromOperations(s); return s; } catch(e) { return defaultState(); } }
function syncCatsFromOperations(s) { if (!s || !Array.isArray(s.operations)) return; s.customCats = s.customCats || { expense: [], income: [] }; s.customCats.expense = s.customCats.expense || []; s.customCats.income = s.customCats.income || []; s.operations.forEach(op => { if (!op || !op.category) return; const list = op.type === 'income' ? s.customCats.income : s.customCats.expense; if (!list.some(c => c.name === op.category)) { list.push({ name: op.category, icon: '📦' }); } }); }
function saveState() { localStorage.setItem(LS_KEY, JSON.stringify(state)); }

function initTheme() { const saved = localStorage.getItem(THEME_KEY); if (saved === 'dark' || (!saved && window.matchMedia('(prefers-color-scheme: dark)').matches)) { document.documentElement.setAttribute('data-theme', 'dark'); document.getElementById('themeToggle').textContent = '☀️'; } }
document.getElementById('themeToggle').addEventListener('click', () => { const isDark = document.documentElement.getAttribute('data-theme') === 'dark'; if (isDark) { document.documentElement.removeAttribute('data-theme'); localStorage.setItem(THEME_KEY, 'light'); document.getElementById('themeToggle').textContent = '🌙'; } else { document.documentElement.setAttribute('data-theme', 'dark'); localStorage.setItem(THEME_KEY, 'dark'); document.getElementById('themeToggle').textContent = '☀️'; } });

function currentMonth() { const d = new Date(); return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}`; }
function todayStr() { const d = new Date(); return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`; }
const rub = new Intl.NumberFormat('ru-RU', { maximumFractionDigits: 0 });
function fmt(n) { return rub.format(Math.round(Number(n)||0)) + ' ₽'; }
function positiveMoney(n) { return (Number(n)>0?'+':'') + fmt(n); }
function negativeMoney(n) { return (Number(n)>0?'-':'') + fmt(n); }
function esc(s) { return String(s??'').replace(/[&<>"']/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m])); }

const dashMonth = document.getElementById('dashMonth'), histMonth = document.getElementById('histMonth');
const dashCards = document.getElementById('dashCards');
const btnExpense = document.getElementById('btnExpense'), btnIncome = document.getElementById('btnIncome');
const opDate = document.getElementById('opDate'), opAmount = document.getElementById('opAmount'), opCategory = document.getElementById('opCategory'), opNote = document.getElementById('opNote');
const addForm = document.getElementById('addForm'), saveBtn = document.getElementById('saveBtn');
const histSearch = document.getElementById('histSearch'), histFilter = document.getElementById('histFilter');

dashMonth.value = currentMonth(); histMonth.value = currentMonth(); opDate.value = todayStr();
initTheme();

document.querySelectorAll('nav button').forEach(btn => { btn.addEventListener('click', () => { document.querySelectorAll('nav button').forEach(b => b.classList.remove('active')); btn.classList.add('active'); document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active')); document.getElementById(btn.dataset.tab).classList.add('active'); renderAll(); window.scrollTo({ top: 0, behavior: 'smooth' }); }); });
document.querySelectorAll('.chip').forEach(chip => { chip.addEventListener('click', () => { document.querySelectorAll('.chip').forEach(c => c.classList.remove('active')); chip.classList.add('active'); const range = chip.dataset.range; const now = new Date(); let d = new Date(); if (range === 'last-month') { d.setMonth(d.getMonth() - 1); } else if (range === 'last-7') { d.setDate(d.getDate() - 7); } if (range === 'last-7') { histMonth.value = ''; } else { histMonth.value = `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}`; } renderHistory(); }); });

dashMonth.addEventListener('change', renderAll);
histMonth.addEventListener('change', renderHistory);
histSearch.addEventListener('input', renderHistory);
histFilter.addEventListener('change', renderHistory);
addForm.addEventListener('submit', addOperation);
btnExpense.addEventListener('click', () => setType('expense'));
btnIncome.addEventListener('click', () => setType('income'));

const backToTop = document.getElementById('backToTop');
window.addEventListener('scroll', () => { if(window.scrollY > 300) { backToTop.style.opacity='1'; backToTop.style.visibility='visible'; } else { backToTop.style.opacity='0'; backToTop.style.visibility='hidden'; } });
backToTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

function doExportJson() { const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' }); const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `budget-backup-${todayStr()}.json`; a.click(); localStorage.setItem(BACKUP_KEY, Date.now()); document.getElementById('backupAlert').style.display = 'none'; }
document.getElementById('exportBtn').addEventListener('click', doExportJson);
document.getElementById('backupNowBtn').addEventListener('click', doExportJson);

document.getElementById('importFile').addEventListener('change', (e) => { const file = e.target.files[0]; if(!file) return; const r = new FileReader(); r.onload = () => { try { const d = JSON.parse(r.result); const s = { operations: Array.isArray(d.operations) ? d.operations : [], budgets: d.budgets || defaultState().budgets, incomePlans: d.incomePlans || {}, customCats: d.customCats || defaultState().customCats, recurring: d.recurring || [] }; syncCatsFromOperations(s); state = s; saveState(); renderAll(); alert('Данные загружены.'); } catch(e) { alert('Ошибка при импорте файла.'); } }; r.readAsText(file); e.target.value = ''; });

document.getElementById('exportCsvBtn').addEventListener('click', () => { const month = histMonth.value || currentMonth(), ops = getMonthOps(month); if(!ops.length) return alert('Нет данных.'); let csv = 'Дата;Тип;Категория;Сумма;Примечание\n'; ops.forEach(op => { const note = (op.note||'').replace(/;/g,',').replace(/[\r\n]+/g,' '); csv += `${op.date};${op.type==='income'?'Доход':'Расход'};${op.category};${op.type==='income'?op.amount:-op.amount};${note}\n`; }); const blob = new Blob([new Uint8Array([0xEF,0xBB,0xBF]), csv], {type:'text/csv;charset=utf-8'}); const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `report_${month}.csv`; a.click(); });

function getCatList(type) { return state.customCats[type] || []; }
function getCatIcon(catName) { const all = [...(state.customCats.expense||[]), ...(state.customCats.income||[])]; const found = all.find(c => c.name === catName); return found ? found.icon : '📦'; }
function switchCatType(type) { currentCatType = type; renderCategories(); }
function renderCategories() { const grid = document.getElementById('iconPickerGrid'); grid.innerHTML = ICONS.map(icon => `<div class="icon-opt ${icon === selectedIcon ? 'selected' : ''}" data-icon="${icon}">${icon}</div>`).join(''); document.getElementById('selectedIconPreview').textContent = selectedIcon; const list = getCatList(currentCatType), listEl = document.getElementById('catList'); if (!list.length) { listEl.innerHTML = '<div class="muted" style="text-align:center; padding:12px;">Категорий пока нет.</div>'; } else { listEl.innerHTML = list.map(c => `<div class="cat-item"><div class="cat-item-info"><span class="cat-icon">${esc(c.icon)}</span> ${esc(c.name)}</div><button class="btn btn-danger btn-sm" data-del-cat="${esc(c.name)}">Удалить</button></div>`).join(''); } document.getElementById('catBtnExpense').classList.toggle('active', currentCatType === 'expense'); document.getElementById('catBtnIncome').classList.toggle('active', currentCatType === 'income'); }
function addCategory() { const input = document.getElementById('newCatName'), name = input.value.trim(); if (!name) return alert('Введите название.'); if (getCatList(currentCatType).some(c => c.name.toLowerCase() === name.toLowerCase())) return alert('Такая категория уже есть.'); state.customCats[currentCatType].push({ name, icon: selectedIcon }); saveState(); input.value = ''; selectedIcon = '📦'; renderCategories(); renderAll(); }
function deleteCategory(name) { const isUsed = state.operations.some(op => op.category === name); if (isUsed) return alert('Нельзя удалить категорию, по которой уже есть операции.'); if (!confirm(`Удалить категорию "${name}"?`)) return; state.customCats[currentCatType] = getCatList(currentCatType).filter(c => c.name !== name); if (currentCatType === 'expense') delete state.budgets[name]; state.recurring = (state.recurring||[]).filter(r => r.cat !== name); saveState(); renderCategories(); renderAll(); }

function renderRecurringForm() { const sel = document.getElementById('recCat'), cats = getCatList('expense'); sel.innerHTML = cats.map(c => `<option value="${esc(c.name)}">${esc(c.icon)} ${esc(c.name)}</option>`).join(''); }
function renderRecurringList() { const list = state.recurring || [], el = document.getElementById('recurringList'); if (!list.length) { el.innerHTML = '<div class="muted" style="font-size:13px;">Шаблонов нет. Добавьте выше.</div>'; return; } el.innerHTML = list.map((r, idx) => { const icon = getCatIcon(r.cat); return `<div class="recurring-item"><div class="recurring-item-info">${esc(icon)} ${esc(r.cat)} <span class="recurring-item-amount">${fmt(r.amount)}</span></div><div class="muted" style="font-size:13px; flex:1;">${esc(r.note||'')}</div><button class="btn btn-danger btn-sm" data-del-rec="${idx}">Удалить</button></div>`; }).join(''); }
function addRecurringTemplate() { const cat = document.getElementById('recCat').value, amount = Math.round(Number(document.getElementById('recAmount').value)||0), note = document.getElementById('recNote').value.trim(); if (!cat) return alert('Выберите категорию.'); if (!amount || amount <= 0) return alert('Введите сумму.'); state.recurring = state.recurring || []; state.recurring.push({ cat, amount, note }); saveState(); document.getElementById('recAmount').value = ''; document.getElementById('recNote').value = ''; renderRecurringList(); }
function deleteRecurring(idx) { if (!confirm('Удалить шаблон?')) return; state.recurring.splice(idx, 1); saveState(); renderRecurringList(); }
function applyRecurringForMonth() { const dateStr = opDate.value || todayStr(), list = state.recurring || []; let count = 0; list.forEach(r => { if (state.customCats.expense.some(c => c.name === r.cat)) { state.operations.push({ id: Date.now()+Math.random().toString(16).slice(2), type: 'expense', date: dateStr, category: r.cat, amount: Number(r.amount)||0, note: r.note || '', created: Date.now() }); count++; } }); if (count === 0) return alert('Нет активных шаблонов.'); saveState(); renderAll(); alert(`Добавлено ${count} платежей.`); }

function setType(t) { currentType = t; btnExpense.classList.toggle('active', t === 'expense'); btnIncome.classList.toggle('active', t === 'income'); fillCategories(); }
function fillCategories() { const cats = getCatList(currentType); opCategory.innerHTML = cats.map(c => `<option value="${esc(c.name)}">${esc(c.icon)} ${esc(c.name)}</option>`).join(''); }
function evalMath(s) { const c = String(s).replace(/,/g, '.').replace(/[^0-9+\-*/().]/g, ''); if(!c) return 0; try { return Math.round(Number(Function(`"use strict";return (${c})`)()))||0; } catch(e) { return 0; } }

function addOperation(e) {
  e.preventDefault();
  const amount = evalMath(opAmount.value);
  if(!amount || amount <= 0) { saveBtn.classList.add('btn-error'); setTimeout(()=>saveBtn.classList.remove('btn-error'),500); return; }
  if(currentType === 'expense') playCoinSound(); else playIncomeSound();
  const isRecurring = document.getElementById('opIsRecurring').checked;
  state.operations.push({ id: Date.now()+Math.random().toString(16).slice(2), type: currentType, date: opDate.value||todayStr(), category: opCategory.value, amount, note: opNote.value.trim(), created: Date.now() });
  if (isRecurring) { state.recurring = state.recurring || []; state.recurring.push({ cat: opCategory.value, amount, note: opNote.value.trim() }); }
  saveState(); addForm.reset(); opDate.value = todayStr(); setType(currentType); renderAll(); 
}

function openEdit(id) { const op = state.operations.find(o => String(o.id) === String(id)); if(!op) return; document.getElementById('editId').value = op.id; document.getElementById('editDate').value = op.date; document.getElementById('editAmount').value = op.amount; document.getElementById('editNote').value = op.note; const cats = getCatList(op.type); document.getElementById('editCategory').innerHTML = cats.map(c => `<option value="${esc(c.name)}" ${c.name===op.category?'selected':''}>${esc(c.icon)} ${esc(c.name)}</option>`).join(''); document.getElementById('editModal').classList.add('active'); }
function saveEdit() { const op = state.operations.find(o => String(o.id) === document.getElementById('editId').value); if(op) { op.date = document.getElementById('editDate').value; op.amount = Math.max(1, Math.round(Number(document.getElementById('editAmount').value)||1)); op.category = document.getElementById('editCategory').value; op.note = document.getElementById('editNote').value; saveState(); renderAll(); document.getElementById('editModal').classList.remove('active'); } }
function deleteOperation(id) { if(!confirm('Удалить операцию?')) return; state.operations = state.operations.filter(op => String(op.id) !== String(id)); saveState(); renderAll(); }
function repeatOperation(id) {
  const op = state.operations.find(o => String(o.id) === String(id));
  if (!op) return;
  if (op.type === 'expense') playCoinSound(); else playIncomeSound();
  state.operations.push({ ...op, id: Date.now()+Math.random().toString(16).slice(2), date: todayStr(), created: Date.now() });
  saveState(); renderAll(); alert('Операция повторена на сегодня!');
}

document.addEventListener('click', (e) => {
  const iconEl = e.target.closest('.icon-opt');
  if (iconEl && iconEl.dataset.icon) { selectedIcon = iconEl.dataset.icon; document.getElementById('iconPickerGrid').style.display = 'none'; renderCategories(); return; }
  const delCat = e.target.closest('[data-del-cat]');
  if (delCat) { deleteCategory(delCat.dataset.delCat); return; }
  const delRec = e.target.closest('[data-del-rec]');
  if (delRec) { deleteRecurring(Number(delRec.dataset.delRec)); return; }
  const editBtn = e.target.closest('[data-edit-op]');
  if (editBtn) { openEdit(editBtn.dataset.editOp); return; }
  const delOp = e.target.closest('[data-del-op]');
  if (delOp) { deleteOperation(delOp.dataset.delOp); return; }
  const repOp = e.target.closest('[data-rep-op]');
  if (repOp) { repeatOperation(repOp.dataset.repOp); return; }
  const picker = document.getElementById('iconPickerGrid');
  const display = document.getElementById('iconPickerDisplay');
  if (picker && picker.style.display !== 'none' && !picker.contains(e.target) && !display.contains(e.target)) { picker.style.display = 'none'; }
});

document.getElementById('iconPickerDisplay').addEventListener('click', () => { const grid = document.getElementById('iconPickerGrid'); grid.style.display = grid.style.display === 'none' ? 'grid' : 'none'; });
document.getElementById('addCategoryBtn').addEventListener('click', addCategory);
document.getElementById('catBtnExpense').addEventListener('click', () => switchCatType('expense'));
document.getElementById('catBtnIncome').addEventListener('click', () => switchCatType('income'));
document.getElementById('addRecurringBtn').addEventListener('click', applyRecurringForMonth);
document.getElementById('addRecurringBtnForm').addEventListener('click', addRecurringTemplate);

function updatePlanUI() { const m = dashMonth.value || currentMonth(); const plan = state.incomePlans[m] || 0; const { income } = monthIncomeExpense(m); document.getElementById('incomePlanInput').value = plan > 0 ? plan : ''; document.getElementById('planDone').textContent = fmt(income); document.getElementById('planTarget').textContent = fmt(plan); if(plan > 0) { const pct = Math.min(100, Math.round((income/plan)*100)); document.getElementById('planProgressBar').style.width = pct+'%'; document.getElementById('planRemaining').innerHTML = income >= plan ? `<span class="good">Выполнено! 🎉</span>` : `Осталось: <span class="expense-num">${fmt(plan-income)}</span> (${pct}%)`; } else { document.getElementById('planProgressBar').style.width = '0%'; document.getElementById('planRemaining').innerHTML = `<span class="muted">Введите цель.</span>`; } }
document.getElementById('incomePlanInput').addEventListener('change', (e) => { state.incomePlans[dashMonth.value || currentMonth()] = Math.max(0, Number(e.target.value)||0); saveState(); updatePlanUI(); });

function getMonthOps(m) { return state.operations.filter(o => o.date && o.date.startsWith(m)).sort((a,b) => a.date.localeCompare(b.date) || (a.created||0)-(b.created||0)); }
function allBalance() { return state.operations.reduce((s,o) => s + (o.type==='income'?Number(o.amount):-Number(o.amount)), 0); }
function monthIncomeExpense(m) { return getMonthOps(m).reduce((a,o) => { if(o.type==='income') a.income+=Number(o.amount); else a.expense+=Number(o.amount); return a; }, {income:0, expense:0}); }
function spentByCategory(m) { return getMonthOps(m).filter(o=>o.type==='expense').reduce((a,o) => { a[o.category]=(a[o.category]||0)+Number(o.amount); return a; }, {}); }
function startBalanceBefore(m) { return state.operations.filter(o => o.date && o.date < `${m}-01`).reduce((s,o) => s + (o.type==='income'?Number(o.amount):-Number(o.amount)), 0); }

function renderDashboard() {
  const m = dashMonth.value || currentMonth();
  const { income, expense } = monthIncomeExpense(m);
  const mb = income - expense, tb = allBalance();
  const bt = Object.values(state.budgets).reduce((s,n) => s+(Number(n)||0), 0);
  const br = bt - expense;
  dashCards.innerHTML = `<div class="card ${mb > 0 ? 'bg-pos' : (mb < 0 ? 'bg-neg' : '')}"><div class="label">Баланс за месяц</div><div class="value ${mb>=0?'pos':'neg'}">${fmt(mb)}</div></div><div class="card ${tb > 0 ? 'bg-pos' : (tb < 0 ? 'bg-neg' : '')}"><div class="label">Общий баланс</div><div class="value ${tb>=0?'pos':'neg'}">${fmt(tb)}</div></div><div class="card"><div class="label">Доходы</div><div class="value income-num">${positiveMoney(income)}</div></div><div class="card"><div class="label">Расходы</div><div class="value expense-num">${negativeMoney(expense)}</div></div><div class="card"><div class="label">Бюджет</div><div class="value">${fmt(bt)}</div></div><div class="card ${br >= 0 ? 'bg-pos' : 'bg-neg'}"><div class="label">Остаток бюджета</div><div class="value ${br>=0?'pos':'neg'}">${fmt(br)}</div></div>`;
  updatePlanUI(); renderChart(m); renderTrend();
}

function renderChart(m) { const spent = spentByCategory(m); const entries = Object.entries(spent).filter(([_,v]) => v > 0).sort((a,b) => b[1]-a[1]); const total = entries.reduce((s,[_,v]) => s+v, 0); const el = document.getElementById('analyticsChart'); if(!entries.length) { el.innerHTML = '<div class="muted">Нет расходов.</div>'; return; } const colors = ['#3b82f6', '#ef4444', '#f59e0b', '#10b981', '#8b5cf6', '#ec4899', '#64748b']; let angle = 0; const grad = []; let legend = ''; entries.forEach(([cat, val], i) => { const pct = (val/total)*100, next = angle + pct*3.6, color = colors[i%colors.length]; grad.push(`${color} ${angle}deg ${next}deg`); angle = next; legend += `<div class="legend-item"><div class="legend-color" style="background:${color}"></div>${esc(getCatIcon(cat))} ${esc(cat)} (${Math.round(pct)}%)</div>`; }); el.innerHTML = `<div class="pie-chart" style="background: conic-gradient(${grad.join(', ')});"></div><div class="chart-legend">${legend}</div>`; }

function renderTrend() {
  const el = document.getElementById('trendChart'); el.innerHTML = '';
  const months = [];
  for (let i = 5; i >= 0; i--) {
    const d = new Date(); d.setMonth(d.getMonth() - i);
    months.push(`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}`);
  }
  const data = months.map(m => monthIncomeExpense(m).expense);
  const max = Math.max(...data, 1);
  months.forEach((m, i) => {
    const val = data[i], height = Math.round((val / max) * 100);
    const d = new Date(m + '-01');
    const label = d.toLocaleString('ru', { month: 'short' });
    el.innerHTML += `<div class="bar-col"><div class="bar-fill expense" style="height: ${height}%"></div><div class="bar-label">${label}</div></div>`;
  });
}

function renderBudget() {
  const m = dashMonth.value || currentMonth(); const spent = spentByCategory(m); const cats = getCatList('expense'); let hd = '', hm = '';
  cats.forEach(c => { const b = Number(state.budgets[c.name] || 0), s = Number(spent[c.name] || 0); const r = b - s, p = b > 0 ? Math.min(100, Math.round((s/b)*100)) : (s > 0 ? 100 : 0); const over = s > b, st = over ? '<span class="bad">Перерасход</span>' : (b > 0 && p >= 90 ? '<span class="bad">Почти</span>' : '<span class="good">Норма</span>'); hd += `<tr><td>${esc(c.icon)} <strong>${esc(c.name)}</strong></td><td><input type="number" min="0" step="100" value="${b}" data-budget="${esc(c.name)}" style="max-width:140px;"></td><td class="${s>0?'expense-num':''}">${s>0?'-':''}${fmt(s)}</td><td class="${r>=0?'good':'bad'}">${fmt(r)}</td><td><div class="progress"><span class="${over?'over':''}" style="width:${p}%"></span></div></td><td>${st}</td></tr>`; hm += `<div class="budget-card-mobile"><div class="b-title">${esc(c.icon)} ${esc(c.name)}</div><div class="b-input-wrap"><span>Бюджет:</span><input type="number" min="0" step="100" value="${b}" data-budget-mob="${esc(c.name)}" style="max-width:100px;"></div><div class="b-stats"><span>Потрачено: <strong class="${s>0?'expense-num':''}">${s>0?'-':''}${fmt(s)}</strong></span><span>Остаток: <strong class="${r>=0?'good':'bad'}">${fmt(r)}</strong></span></div><div class="progress" style="margin-bottom: 4px;"><span class="${over?'over':''}" style="width:${p}%"></span></div><div style="text-align:right; font-size: 12px;">${st}</div></div>`; });
  document.getElementById('budgetBody').innerHTML = hd; document.getElementById('budgetBodyMobile').innerHTML = hm;
  document.querySelectorAll('[data-budget], [data-budget-mob]').forEach(inp => { inp.addEventListener('change', (e) => { const name = e.target.dataset.budget || e.target.dataset.budgetMob; state.budgets[name] = Math.max(0, Math.round(Number(e.target.value)||0)); saveState(); renderAll(); }); });
}

function renderHistory() {
  const m = histMonth.value || currentMonth(); let ops = getMonthOps(m); const search = histSearch.value.toLowerCase(); const filter = histFilter.value; if(filter !== 'all') ops = ops.filter(o => o.type === filter); if(search) ops = ops.filter(o => (o.note||'').toLowerCase().includes(search) || o.category.toLowerCase().includes(search)); let running = startBalanceBefore(m), catSpent = {}, hd = '', hm = '';
  ops.forEach(o => {
    const amt = Number(o.amount)||0; if(o.type === 'income') running += amt; else running -= amt; let bc = '—', rc = '—', bm = '', rm = '';
    if(o.type === 'expense') { catSpent[o.category] = (catSpent[o.category]||0)+amt; const cb = Number(state.budgets[o.category]||0), r = cb - catSpent[o.category]; bc = fmt(cb); rc = `<span class="${r>=0?'good':'bad'}">${fmt(r)}</span>`; bm = `Бюджет: ${fmt(cb)}`; rm = `Остаток: <span class="${r>=0?'good':'bad'}">${fmt(r)}</span>`; }
    const icon = getCatIcon(o.category);
    hd += `<tr><td>${esc(o.date)}</td><td>${o.type==='income'?'<span class="income-word">Доход</span>':'<span class="expense-word">Расход</span>'}</td><td>${esc(icon)} ${esc(o.category)}</td><td>${o.type==='income'?`<span class="income-num">${positiveMoney(amt)}</span>`:`<span class="expense-num">${negativeMoney(amt)}</span>`}</td><td>${bc}</td><td>${rc}</td><td class="${running>=0?'pos':'neg'}">${fmt(running)}</td><td>${esc(o.note)}</td><td style="white-space:nowrap;"><button class="btn btn-primary btn-sm" data-rep-op="${esc(o.id)}" style="margin-right:4px;">➕</button><button class="btn btn-primary btn-sm" data-edit-op="${esc(o.id)}" style="margin-right:4px;">✏️</button><button class="btn btn-danger btn-sm" data-del-op="${esc(o.id)}">🗑️</button></td></tr>`;
    hm += `<div class="history-card-mobile"><div class="h-header"><span>${esc(o.date)}</span>${o.type==='income'?'<span class="income-word">Доход</span>':'<span class="expense-word">Расход</span>'}</div><div class="h-amount ${o.type==='income'?'income-num':'expense-num'}">${o.type==='income'?positiveMoney(amt):negativeMoney(amt)} — ${esc(icon)} ${esc(o.category)}</div>${o.type==='expense'?`<div class="h-details"><span>${bm}</span><span>${rm}</span></div>`:''}${o.note?`<div class="h-note">"${esc(o.note)}"</div>`:''}<div class="actions"><button class="btn btn-primary btn-sm" data-rep-op="${esc(o.id)}">➕</button><button class="btn btn-primary btn-sm" data-edit-op="${esc(o.id)}">✏️</button><button class="btn btn-danger btn-sm" data-del-op="${esc(o.id)}">🗑️</button></div></div>`;
  });
  document.getElementById('historyBody').innerHTML = hd || `<tr><td colspan="9">Ничего нет.</td></tr>`; document.getElementById('historyBodyMobile').innerHTML = hm || `<div class="muted" style="text-align:center; padding:20px;">Ничего нет.</div>`; const tot = monthIncomeExpense(m); document.getElementById('historyTotals').innerHTML = `Итого: <span class="income-num">${positiveMoney(tot.income)}</span> / <span class="expense-num">${negativeMoney(tot.expense)}</span>`;
}

document.getElementById('clearMonthBtn').addEventListener('click', () => { const m = histMonth.value || currentMonth(); if(!confirm(`Удалить все операции за ${m}?`)) return; state.operations = state.operations.filter(o => !(o.date && o.date.startsWith(m))); saveState(); renderAll(); });

const calcModal = document.getElementById('calcModal');
document.getElementById('openCalcBtn').addEventListener('click', () => { calcValue = opAmount.value || ''; document.getElementById('calcDisplay').textContent = calcValue || '0'; calcModal.classList.add('active'); });
document.querySelectorAll('[data-calc]').forEach(btn => { btn.addEventListener('click', () => { const ch = btn.dataset.calc; if(ch === 'DEL') calcValue = calcValue.slice(0, -1); else { const last = calcValue.slice(-1); if(['+','-','*','/'].includes(ch) && ['+','-','*','/'].includes(last)) calcValue = calcValue.slice(0,-1)+ch; else calcValue += ch; } document.getElementById('calcDisplay').textContent = calcValue || '0'; }); });
document.getElementById('calcCancelBtn').addEventListener('click', () => calcModal.classList.remove('active'));
document.getElementById('calcApplyBtn').addEventListener('click', () => { const res = evalMath(calcValue); opAmount.value = (res && res > 0) ? res : calcValue; calcModal.classList.remove('active'); });
document.getElementById('editCancelBtn').addEventListener('click', () => document.getElementById('editModal').classList.remove('active'));
document.getElementById('editSaveBtn').addEventListener('click', saveEdit);

// Быстрое добавление
document.getElementById('fabAdd').addEventListener('click', () => {
  document.getElementById('quickAddModal').classList.add('active');
  document.getElementById('qAmount').value = '';
  document.getElementById('qNote').value = '';
  setQuickType('expense');
});
function setQuickType(t) {
  quickType = t;
  document.getElementById('qBtnExpense').classList.toggle('active', t === 'expense');
  document.getElementById('qBtnIncome').classList.toggle('active', t === 'income');
  const cats = getCatList(t);
  document.getElementById('qCategory').innerHTML = cats.map(c => `<option value="${esc(c.name)}">${esc(c.icon)} ${esc(c.name)}</option>`).join('');
}
document.getElementById('qBtnExpense').addEventListener('click', () => setQuickType('expense'));
document.getElementById('qBtnIncome').addEventListener('click', () => setQuickType('income'));
document.getElementById('qCancelBtn').addEventListener('click', () => document.getElementById('quickAddModal').classList.remove('active'));
document.getElementById('quickAddForm').addEventListener('submit', (e) => {
  e.preventDefault();
  const amount = Math.round(Number(document.getElementById('qAmount').value)||0);
  if (!amount || amount <= 0) return;
  if (quickType === 'expense') playCoinSound(); else playIncomeSound();
  state.operations.push({ id: Date.now()+Math.random().toString(16).slice(2), type: quickType, date: todayStr(), category: document.getElementById('qCategory').value, amount, note: document.getElementById('qNote').value.trim(), created: Date.now() });
  saveState(); document.getElementById('quickAddModal').classList.remove('active'); renderAll();
});

function checkBackup() { const last = localStorage.getItem(BACKUP_KEY); if(!last || Date.now() - Number(last) > 30*24*60*60*1000) document.getElementById('backupAlert').style.display = 'flex'; }
function renderAll() { renderDashboard(); renderBudget(); renderHistory(); renderCategories(); renderRecurringForm(); renderRecurringList(); }

setType('expense');
renderAll();
checkBackup();
</script>
</body>
</html>
