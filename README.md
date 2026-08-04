# ksdddo.github.io
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Le jardin d'argent</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Jua&family=Noto+Sans+KR:wght@400;500;600;700;900&display=swap" rel="stylesheet">
<style>
  :root{
    --apple-dark:#5E9B3E;
    --apple-mid:#8FC466;
    --apple-light:#E3F1D6;
    --apple-pale:#F1F8EA;
    --butter:#F6C945;
    --butter-deep:#E0A925;
    --butter-light:#FDF0C4;
    --cream:#FFFCF5;
    --card:#FFFFFF;
    --ink:#37402C;
    --muted:#8B9480;
    --coral:#EE8B6B;
    --coral-light:#FBE3D8;
    --line:#E9E4D4;
    --shadow: 0 4px 16px rgba(94,155,62,0.10), 0 1px 3px rgba(94,155,62,0.08);
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:
      radial-gradient(circle at 8% 0%, var(--apple-pale) 0%, transparent 45%),
      radial-gradient(circle at 100% 10%, var(--butter-light) 0%, transparent 40%),
      var(--cream);
    font-family:'Noto Sans KR', sans-serif;
    color:var(--ink);
    min-height:100vh;
    padding-bottom:60px;
  }
  .wrap{max-width:920px;margin:0 auto;padding:28px 20px 40px;}

  /* ---------- Header ---------- */
  .app-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:22px;flex-wrap:wrap;gap:14px;}
  .brand{display:flex;align-items:center;gap:10px;}
  .brand-mark{
    width:40px;height:40px;border-radius:14px;
    background:linear-gradient(145deg,var(--apple-mid),var(--apple-dark));
    display:flex;align-items:center;justify-content:center;font-size:20px;
    box-shadow: var(--shadow);
  }
  .brand h1{font-family:'Jua',sans-serif;font-size:22px;margin:0;font-weight:400;letter-spacing:-0.5px;}
  .brand p{margin:0;font-size:11.5px;color:var(--muted);}

  .month-nav{display:flex;align-items:center;gap:10px;background:var(--card);border-radius:999px;padding:6px 8px;box-shadow:var(--shadow);}
  .month-nav button{
    width:30px;height:30px;border-radius:50%;border:none;background:var(--apple-pale);color:var(--apple-dark);
    font-size:15px;cursor:pointer;display:flex;align-items:center;justify-content:center;font-weight:700;
    transition:.15s;
  }
  .month-nav button:hover{background:var(--apple-light);}
  .month-nav .m-label{font-family:'Jua',sans-serif;font-size:15px;min-width:96px;text-align:center;}
  .month-nav .today-btn{
    font-family:'Noto Sans KR';font-size:11px;font-weight:600;border-radius:999px;width:auto;padding:0 10px;height:26px;
    background:var(--butter-light);color:var(--butter-deep);
  }

  /* ---------- Tabs ---------- */
  .tabs{display:flex;gap:6px;margin-bottom:22px;overflow-x:auto;padding-bottom:2px;}
  .tab-btn{
    flex:0 0 auto;
    padding:10px 16px;border-radius:12px;border:none;background:transparent;
    font-family:'Noto Sans KR';font-size:13.5px;font-weight:600;color:var(--muted);cursor:pointer;
    transition:.15s; white-space:nowrap;
  }
  .tab-btn.active{background:var(--apple-dark);color:#fff;box-shadow:var(--shadow);}
  .tab-btn:not(.active):hover{background:var(--apple-pale);color:var(--ink);}

  .view{display:none;animation:fadein .25s ease;}
  .view.active{display:block;}
  @keyframes fadein{from{opacity:0;transform:translateY(4px);}to{opacity:1;transform:translateY(0);}}

  /* ---------- Cards ---------- */
  .card{background:var(--card);border-radius:20px;padding:22px;box-shadow:var(--shadow);margin-bottom:16px;}
  .card h2{font-family:'Jua',sans-serif;font-size:16px;font-weight:400;margin:0 0 16px;display:flex;align-items:center;gap:8px;}
  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
  .grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;}
  @media(max-width:640px){.grid2,.grid3{grid-template-columns:1fr;}}

  .field-label{font-size:12px;color:var(--muted);font-weight:600;margin-bottom:6px;display:block;}
  input[type=number], input[type=text], input[type=date], select, textarea{
    width:100%;border:1.5px solid var(--line);border-radius:12px;padding:11px 13px;
    font-family:'Noto Sans KR';font-size:14.5px;color:var(--ink);background:var(--cream);
    transition:.15s; outline:none;
  }
  input:focus, select:focus, textarea:focus{border-color:var(--apple-mid);background:#fff;box-shadow:0 0 0 3px var(--apple-light);}
  textarea{resize:vertical;min-height:70px;font-family:'Noto Sans KR';}

  .big-num{font-family:'Jua',sans-serif;font-size:30px;line-height:1.2;}
  .big-num.pos{color:var(--apple-dark);}
  .big-num.neg{color:var(--coral);}
  .sub-num{font-size:12.5px;color:var(--muted);margin-top:2px;}

  .stat-box{background:var(--apple-pale);border-radius:16px;padding:16px 18px;}
  .stat-box.butter{background:var(--butter-light);}
  .stat-box .label{font-size:12px;color:var(--muted);font-weight:600;margin-bottom:6px;}

  /* ---------- Leaf progress bar (signature element) ---------- */
  .leafbar-row{display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--line);}
  .leafbar-row:last-child{border-bottom:none;}
  .leafbar-name{width:96px;flex:0 0 96px;font-size:13px;font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
  .leafbar-track{flex:1;height:14px;background:var(--apple-pale);border-radius:999px;position:relative;overflow:visible;}
  .leafbar-fill{height:100%;border-radius:999px;background:linear-gradient(90deg,var(--apple-mid),var(--apple-dark));position:relative;transition:width .4s ease;}
  .leafbar-fill.over{background:linear-gradient(90deg,var(--butter),var(--coral));}
  .leafbar-fill::after{
    content:"🍃"; position:absolute; right:-9px; top:50%; transform:translateY(-50%); font-size:14px;
  }
  .leafbar-nums{width:120px;flex:0 0 120px;text-align:right;font-size:12px;color:var(--muted);}
  .leafbar-nums b{color:var(--ink);font-size:13px;}

  /* ---------- Buttons ---------- */
  .btn{
    border:none;border-radius:12px;padding:11px 18px;font-family:'Noto Sans KR';font-weight:700;font-size:13.5px;
    cursor:pointer;transition:.15s; display:inline-flex;align-items:center;gap:6px;
  }
  .btn-primary{background:var(--apple-dark);color:#fff;}
  .btn-primary:hover{background:#4d8433;}
  .btn-butter{background:var(--butter);color:#5c4300;}
  .btn-butter:hover{background:var(--butter-deep);color:#fff;}
  .btn-ghost{background:var(--apple-pale);color:var(--apple-dark);}
  .btn-ghost:hover{background:var(--apple-light);}
  .btn-danger{background:var(--coral-light);color:#b3502f;}
  .btn-danger:hover{background:var(--coral);color:#fff;}
  .btn-sm{padding:7px 12px;font-size:12px;border-radius:9px;}

  /* ---------- Tables/lists ---------- */
  table{width:100%;border-collapse:collapse;font-size:13.5px;}
  th{text-align:left;font-size:11.5px;color:var(--muted);font-weight:700;padding:8px 10px;border-bottom:2px solid var(--line);}
  td{padding:10px;border-bottom:1px solid var(--line);vertical-align:middle;}
  tr:last-child td{border-bottom:none;}
  .amt{font-weight:700;text-align:right;}
  .row-actions{display:flex;gap:6px;justify-content:flex-end;}
  .icon-btn{
    border:none;background:var(--apple-pale);width:28px;height:28px;border-radius:8px;cursor:pointer;
    display:flex;align-items:center;justify-content:center;font-size:13px;color:var(--apple-dark);
  }
  .icon-btn.del{background:var(--coral-light);color:#b3502f;}
  .icon-btn:hover{filter:brightness(0.95);}

  .empty{
    text-align:center;padding:36px 20px;color:var(--muted);font-size:13.5px;
  }
  .empty .emoji{font-size:30px;display:block;margin-bottom:8px;}

  /* ---------- Category settings rows ---------- */
  .cat-row{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--line);}
  .cat-row:last-child{border-bottom:none;}
  .cat-dot{width:10px;height:10px;border-radius:50%;background:var(--apple-mid);flex:0 0 10px;}
  .cat-row input[type=text]{flex:1.4;}
  .cat-row input[type=number]{flex:1;}

  .add-cat-form{display:flex;gap:10px;margin-top:14px;flex-wrap:wrap;}
  .add-cat-form input{flex:1;min-width:120px;}

  /* ---------- Category chips (stats tab) ---------- */
  .chip-grid{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:18px;}
  .chip{
    padding:9px 15px;border-radius:999px;border:1.5px solid var(--line);background:#fff;
    font-size:13px;font-weight:600;cursor:pointer;transition:.15s;color:var(--ink);
  }
  .chip.active{background:var(--apple-dark);border-color:var(--apple-dark);color:#fff;}
  .chip:not(.active):hover{border-color:var(--apple-mid);}

  .mini-bar-row{display:flex;align-items:center;gap:10px;padding:6px 0;}
  .mini-bar-label{width:64px;flex:0 0 64px;font-size:12px;color:var(--muted);}
  .mini-bar-track{flex:1;height:10px;background:var(--apple-pale);border-radius:999px;overflow:hidden;}
  .mini-bar-fill{height:100%;background:linear-gradient(90deg,var(--butter),var(--apple-mid));border-radius:999px;}
  .mini-bar-val{width:88px;flex:0 0 88px;text-align:right;font-size:12px;font-weight:700;}

  .badge{display:inline-block;padding:3px 9px;border-radius:999px;font-size:11px;font-weight:700;}
  .badge.ok{background:var(--apple-light);color:var(--apple-dark);}
  .badge.warn{background:var(--coral-light);color:#b3502f;}

  .hint{font-size:11.5px;color:var(--muted);margin-top:8px;line-height:1.5;}
  .toast{
    position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(20px);
    background:var(--ink);color:#fff;padding:10px 18px;border-radius:999px;font-size:13px;
    opacity:0;transition:.25s;pointer-events:none;z-index:50;box-shadow:0 6px 20px rgba(0,0,0,.2);
  }
  .toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

  .month-history-row{display:flex;flex-wrap:wrap;gap:14px;align-items:flex-start;padding:16px 0;border-bottom:1px solid var(--line);}
  .month-history-row:last-child{border-bottom:none;}
  .mh-left{width:100px;flex:0 0 100px;}
  .mh-left .m{font-family:'Jua',sans-serif;font-size:16px;}
  .mh-mid{flex:0 0 220px;display:flex;flex-direction:column;gap:4px;}
  .mh-mid .line{display:flex;justify-content:space-between;font-size:12.5px;}
  .mh-mid .line b{font-size:13px;}
  .mh-right{flex:1;min-width:200px;}
  .mh-right textarea{min-height:52px;font-size:13px;}

  .loading{display:flex;align-items:center;justify-content:center;padding:60px 0;color:var(--muted);font-size:13px;gap:10px;}
  .spin{width:16px;height:16px;border:2px solid var(--apple-light);border-top-color:var(--apple-dark);border-radius:50%;animation:spin .7s linear infinite;}
  @keyframes spin{to{transform:rotate(360deg);}}
</style>
</head>
<body>
<div class="wrap">

  <div class="app-header">
    <div class="brand">
      <div class="brand-mark">🍏</div>
      <div>
        <h1>Le jardin d'argent</h1>
        <p>수입·지출을 심고, 저축을 가꿔요</p>
      </div>
    </div>
    <div class="month-nav">
      <button id="prevMonth">‹</button>
      <span class="m-label" id="monthLabel">2026년 8월</span>
      <button id="nextMonth">›</button>
      <button class="today-btn" id="todayBtn">이번달</button>
    </div>
  </div>

  <div class="tabs">
    <button class="tab-btn active" data-tab="dashboard">🏡 대시보드</button>
    <button class="tab-btn" data-tab="entry">✏️ 지출 입력</button>
    <button class="tab-btn" data-tab="settings">🌱 카테고리 설정</button>
    <button class="tab-btn" data-tab="catstats">📊 카테고리 통계</button>
    <button class="tab-btn" data-tab="history">📖 월별 히스토리</button>
  </div>

  <div id="loadingScreen" class="loading"><div class="spin"></div> 정원을 가꾸는 중...</div>

  <!-- ================= DASHBOARD ================= -->
  <div class="view" id="view-dashboard">
    <div class="grid2">
      <div class="card">
        <h2>💵 월 수입</h2>
        <label class="field-label">이번 달 수입액</label>
        <input type="number" id="incomeInput" placeholder="예: 3000000">
        <p class="hint">입력하면 자동 저장돼요.</p>
      </div>
      <div class="card">
        <h2>🧾 월 지출 요약</h2>
        <div class="grid2" style="gap:10px;">
          <div class="stat-box">
            <div class="label">실제 지출</div>
            <div class="big-num" id="actualExpense" style="font-size:22px;">0원</div>
          </div>
          <div class="stat-box butter">
            <div class="label">계획(목표) 지출</div>
            <div class="big-num" id="planExpense" style="font-size:22px;color:var(--butter-deep);">0원</div>
          </div>
        </div>
      </div>
    </div>

    <div class="grid2">
      <div class="card">
        <h2>⚖️ 플랜 대비 실제 지출 차액</h2>
        <div class="big-num" id="planDiff">0원</div>
        <div class="sub-num" id="planDiffSub">계획 대비 계산 중...</div>
      </div>
      <div class="card">
        <h2>🪙 수입 대비 지출 차액</h2>
        <div class="big-num" id="incomeDiff">0원</div>
        <div class="sub-num" id="incomeDiffSub">이번 달 저축 가능액</div>
      </div>
    </div>

    <div class="card">
      <h2>🍃 카테고리별 진행 현황</h2>
      <div id="dashboardLeafbars"></div>
      <div id="dashboardEmptyCats" class="empty" style="display:none;">
        <span class="emoji">🌱</span>
        아직 카테고리가 없어요. '카테고리 설정' 탭에서 먼저 만들어보세요.
      </div>
    </div>
  </div>

  <!-- ================= ENTRY ================= -->
  <div class="view" id="view-entry">
    <div class="card">
      <h2>✏️ 지출 추가</h2>
      <div class="grid3">
        <div>
          <label class="field-label">날짜</label>
          <input type="date" id="expDate">
        </div>
        <div>
          <label class="field-label">카테고리</label>
          <select id="expCategory"></select>
        </div>
        <div>
          <label class="field-label">금액</label>
          <input type="number" id="expAmount" placeholder="예: 25000">
        </div>
      </div>
      <div style="margin-top:12px;">
        <label class="field-label">메모 (선택)</label>
        <input type="text" id="expMemo" placeholder="예: 마트 장보기">
      </div>
      <div style="margin-top:14px;">
        <button class="btn btn-primary" id="addExpenseBtn">+ 지출 추가하기</button>
      </div>
    </div>

    <div class="card">
      <h2>📋 이번 달 지출 내역</h2>
      <div id="expenseTableWrap"></div>
    </div>
  </div>

  <!-- ================= SETTINGS ================= -->
  <div class="view" id="view-settings">
    <div class="card">
      <h2>🌱 카테고리 & 목표금액 설정</h2>
      <p class="hint" style="margin-top:-8px;margin-bottom:14px;">여기서 만든 카테고리는 지출 입력·통계·대시보드 전체에서 사용돼요.</p>
      <div id="categoryList"></div>
      <div class="add-cat-form">
        <input type="text" id="newCatName" placeholder="카테고리 이름 (예: 식비)">
        <input type="number" id="newCatTarget" placeholder="월 목표금액 (원)">
        <button class="btn btn-primary" id="addCategoryBtn">+ 추가</button>
      </div>
    </div>
  </div>

  <!-- ================= CATEGORY STATS ================= -->
  <div class="view" id="view-catstats">
    <div class="card">
      <h2>📊 카테고리별 통계</h2>
      <div class="chip-grid" id="catChipGrid"></div>
      <div id="catStatsDetail"></div>
      <div id="catStatsEmpty" class="empty" style="display:none;">
        <span class="emoji">🔍</span>
        <span class="msg">위에서 카테고리를 선택하면 상세 통계를 볼 수 있어요.</span>
      </div>
    </div>
  </div>

  <!-- ================= HISTORY ================= -->
  <div class="view" id="view-history">
    <div class="card">
      <h2>📖 월별 히스토리 & 회고</h2>
      <div id="historyList"></div>
      <div id="historyEmpty" class="empty" style="display:none;">
        <span class="emoji">📭</span>
        아직 기록된 달이 없어요. 수입이나 지출을 입력하면 여기에 쌓여요.
      </div>
    </div>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
(function(){
  "use strict";

  // ---------------- Utilities ----------------
  const $ = (sel) => document.querySelector(sel);
  const $$ = (sel) => document.querySelectorAll(sel);
  const fmtWon = (n) => (Math.round(n||0)).toLocaleString('ko-KR') + '원';
  const pad2 = (n) => String(n).padStart(2,'0');
  const monthKeyOf = (d) => `${d.getFullYear()}-${pad2(d.getMonth()+1)}`;
  const monthLabelOf = (key) => {
    const [y,m] = key.split('-');
    return `${y}년 ${parseInt(m)}월`;
  };
  const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2,7);

  function showToast(msg){
    const t = $('#toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(showToast._timer);
    showToast._timer = setTimeout(()=> t.classList.remove('show'), 1800);
  }

  // ---------------- State ----------------
  let categories = [];              // [{id,name,target}]
  let currentDate = new Date();
  let currentMonthKey = monthKeyOf(currentDate);
  let monthData = { income: 0, expenses: [], memo: "" };
  let selectedCatId = null;
  let allMonthsCache = null;        // {monthKey: data} cache for stats/history

  // ---------------- Storage helpers ----------------
  async function safeGet(key, shared=false){
    try{
      const res = await window.storage.get(key, shared);
      return res ? res.value : null;
    }catch(e){
      return null;
    }
  }
  async function safeSet(key, value, shared=false){
    try{
      await window.storage.set(key, value, shared);
      return true;
    }catch(e){
      console.error('storage set failed', key, e);
      showToast('저장에 실패했어요. 다시 시도해주세요.');
      return false;
    }
  }
  async function safeList(prefix, shared=false){
    try{
      const res = await window.storage.list(prefix, shared);
      return res ? res.keys : [];
    }catch(e){
      return [];
    }
  }

  // ---------------- Load / Save ----------------
  async function loadCategories(){
    const raw = await safeGet('categories');
    if(raw){
      try{ categories = JSON.parse(raw); }catch(e){ categories = []; }
    } else {
      // 첫 실행: 기본 카테고리 예시로 세팅 (자유롭게 수정 가능)
      categories = [
        {id: uid(), name:'Housing', target:497000},
        {id: uid(), name:'Telecom', target:21000},
        {id: uid(), name:'Insurance', target:157000},
        {id: uid(), name:'Subscriptions', target:11000},
        {id: uid(), name:'Utilities', target:120000},
        {id: uid(), name:'Transportation', target:60000},
        {id: uid(), name:'Saving for house', target:20000},
        {id: uid(), name:'Youth account', target:700000},
        {id: uid(), name:'Saving for travel', target:100000},
        {id: uid(), name:'Saving for seed', target:100000},
        {id: uid(), name:'ISA', target:60000},
        {id: uid(), name:'Stock', target:200000},
        {id: uid(), name:'Food', target:400000},
        {id: uid(), name:'Leisure&Date', target:220000},
        {id: uid(), name:'Beauty and Looks', target:100000},
        {id: uid(), name:'Essentials', target:50000},
        {id: uid(), name:'Health care', target:30000},
        {id: uid(), name:'Events', target:100000},
        {id: uid(), name:'Emergency', target:100000},
      ];
      await safeSet('categories', JSON.stringify(categories));
    }
  }

  async function loadMonth(key){
    const raw = await safeGet(`month:${key}`);
    if(raw){
      try{ return JSON.parse(raw); }catch(e){ return {income:0, expenses:[], memo:""}; }
    }
    return {income:0, expenses:[], memo:""};
  }

  async function saveMonth(){
    await safeSet(`month:${currentMonthKey}`, JSON.stringify(monthData));
    allMonthsCache = null; // invalidate cache
  }

  async function loadAllMonths(){
    if(allMonthsCache) return allMonthsCache;
    const keys = await safeList('month:');
    const result = {};
    for(const k of keys){
      const raw = await safeGet(k);
      if(raw){
        try{ result[k.replace('month:','')] = JSON.parse(raw); }catch(e){}
      }
    }
    allMonthsCache = result;
    return result;
  }

  // ---------------- Category helpers ----------------
  function catById(id){ return categories.find(c=>c.id===id); }
  function catName(id){ const c = catById(id); return c ? c.name : '(삭제된 카테고리)'; }

  function categoryTotalsForMonth(data){
    const totals = {};
    categories.forEach(c => totals[c.id] = 0);
    (data.expenses||[]).forEach(e => {
      if(totals[e.categoryId] === undefined) totals[e.categoryId] = 0;
      totals[e.categoryId] += Number(e.amount)||0;
    });
    return totals;
  }

  function monthTotalExpense(data){
    return (data.expenses||[]).reduce((s,e)=> s + (Number(e.amount)||0), 0);
  }

  function monthTotalPlan(){
    return categories.reduce((s,c)=> s + (Number(c.target)||0), 0);
  }

  // ---------------- Render: Header / month nav ----------------
  function renderMonthLabel(){
    $('#monthLabel').textContent = monthLabelOf(currentMonthKey);
  }

  // ---------------- Render: Dashboard ----------------
  function renderDashboard(){
    $('#incomeInput').value = monthData.income || '';
    const actual = monthTotalExpense(monthData);
    const plan = monthTotalPlan();
    $('#actualExpense').textContent = fmtWon(actual);
    $('#planExpense').textContent = fmtWon(plan);

    const planDiff = plan - actual; // 계획 - 실제 (양수면 여유, 음수면 초과)
    const planDiffEl = $('#planDiff');
    planDiffEl.textContent = (planDiff>=0?'+':'') + fmtWon(planDiff);
    planDiffEl.className = 'big-num ' + (planDiff>=0 ? 'pos' : 'neg');
    $('#planDiffSub').textContent = planDiff>=0
      ? `계획보다 ${fmtWon(planDiff)} 여유있게 쓰고 있어요`
      : `계획보다 ${fmtWon(Math.abs(planDiff))} 초과했어요`;

    const income = Number(monthData.income)||0;
    const incomeDiff = income - actual;
    const incomeDiffEl = $('#incomeDiff');
    incomeDiffEl.textContent = (incomeDiff>=0?'+':'') + fmtWon(incomeDiff);
    incomeDiffEl.className = 'big-num ' + (incomeDiff>=0 ? 'pos' : 'neg');
    $('#incomeDiffSub').textContent = incomeDiff>=0
      ? `이번 달 ${fmtWon(incomeDiff)} 저축할 수 있어요`
      : `수입보다 ${fmtWon(Math.abs(incomeDiff))} 더 썼어요`;

    // leaf bars per category
    const wrap = $('#dashboardLeafbars');
    const totals = categoryTotalsForMonth(monthData);
    if(categories.length === 0){
      wrap.innerHTML = '';
      $('#dashboardEmptyCats').style.display = 'block';
    } else {
      $('#dashboardEmptyCats').style.display = 'none';
      wrap.innerHTML = categories.map(c => {
        const spent = totals[c.id]||0;
        const target = Number(c.target)||0;
        const pct = target>0 ? Math.min(100, (spent/target)*100) : (spent>0?100:0);
        const over = target>0 && spent>target;
        return `
          <div class="leafbar-row">
            <div class="leafbar-name">${escapeHtml(c.name)}</div>
            <div class="leafbar-track">
              <div class="leafbar-fill ${over?'over':''}" style="width:${pct}%;"></div>
            </div>
            <div class="leafbar-nums"><b>${fmtWon(spent)}</b> / ${fmtWon(target)}</div>
          </div>`;
      }).join('');
    }
  }

  // ---------------- Render: Entry tab ----------------
  function renderCategorySelect(){
    const sel = $('#expCategory');
    if(categories.length === 0){
      sel.innerHTML = '<option value="">카테고리를 먼저 만들어주세요</option>';
      return;
    }
    sel.innerHTML = categories.map(c => `<option value="${c.id}">${escapeHtml(c.name)}</option>`).join('');
  }

  function renderExpenseTable(){
    const wrap = $('#expenseTableWrap');
    const list = (monthData.expenses||[]).slice().sort((a,b)=> (b.date||'').localeCompare(a.date||''));
    if(list.length === 0){
      wrap.innerHTML = `<div class="empty"><span class="emoji">🧺</span>아직 이번 달 지출 내역이 없어요.</div>`;
      return;
    }
    const rows = list.map(e => `
      <tr data-id="${e.id}">
        <td>${e.date||''}</td>
        <td>${escapeHtml(catName(e.categoryId))}</td>
        <td>${escapeHtml(e.memo||'')}</td>
        <td class="amt">${fmtWon(e.amount)}</td>
        <td>
          <div class="row-actions">
            <button class="icon-btn del" data-action="del-exp" data-id="${e.id}" title="삭제">✕</button>
          </div>
        </td>
      </tr>`).join('');
    wrap.innerHTML = `
      <table>
        <thead><tr><th>날짜</th><th>카테고리</th><th>메모</th><th style="text-align:right;">금액</th><th></th></tr></thead>
        <tbody>${rows}</tbody>
      </table>`;
  }

  // ---------------- Render: Settings tab ----------------
  function renderCategoryList(){
    const wrap = $('#categoryList');
    if(categories.length === 0){
      wrap.innerHTML = `<div class="empty"><span class="emoji">🌱</span>아직 카테고리가 없어요. 아래에서 추가해보세요.</div>`;
      return;
    }
    wrap.innerHTML = categories.map(c => `
      <div class="cat-row" data-id="${c.id}">
        <div class="cat-dot"></div>
        <input type="text" value="${escapeAttr(c.name)}" data-field="name" data-id="${c.id}">
        <input type="number" value="${c.target}" data-field="target" data-id="${c.id}">
        <button class="icon-btn del" data-action="del-cat" data-id="${c.id}" title="삭제">✕</button>
      </div>`).join('');
  }

  // ---------------- Render: Category stats tab ----------------
  function renderCatChips(){
    const wrap = $('#catChipGrid');
    const emptyEl = $('#catStatsEmpty');
    if(categories.length === 0){
      wrap.innerHTML = '';
      emptyEl.querySelector('.emoji').textContent = '🌱';
      emptyEl.querySelector('.msg').textContent = "아직 카테고리가 없어요. '카테고리 설정' 탭에서 먼저 만들어보세요.";
      emptyEl.style.display = 'block';
      $('#catStatsDetail').innerHTML = '';
      return;
    }
    wrap.innerHTML = categories.map(c => `
      <button class="chip ${c.id===selectedCatId?'active':''}" data-id="${c.id}">${escapeHtml(c.name)}</button>
    `).join('');
  }

  async function renderCatStatsDetail(){
    const detailWrap = $('#catStatsDetail');
    const emptyEl = $('#catStatsEmpty');
    if(categories.length === 0) return; // handled in renderCatChips
    if(!selectedCatId || !catById(selectedCatId)){
      detailWrap.innerHTML = '';
      emptyEl.querySelector('.emoji').textContent = '🔍';
      emptyEl.querySelector('.msg').textContent = '위에서 카테고리를 선택하면 상세 통계를 볼 수 있어요.';
      emptyEl.style.display = 'block';
      return;
    }
    emptyEl.style.display = 'none';

    const all = await loadAllMonths();
    // ensure current month included even if not yet saved to storage
    const merged = Object.assign({}, all, { [currentMonthKey]: monthData });

    const monthKeys = Object.keys(merged).sort();
    let cumulative = 0;
    let monthsWithSpend = 0;
    const perMonth = [];
    monthKeys.forEach(mk => {
      const data = merged[mk];
      const totals = categoryTotalsForMonth(data);
      const spent = totals[selectedCatId] || (data.expenses||[]).filter(e=>e.categoryId===selectedCatId).reduce((s,e)=>s+(Number(e.amount)||0),0);
      if(spent > 0){ monthsWithSpend++; }
      cumulative += spent;
      perMonth.push({month:mk, spent});
    });
    const avg = monthsWithSpend>0 ? cumulative/monthsWithSpend : 0;
    const thisMonthSpent = perMonth.find(p=>p.month===currentMonthKey)?.spent || 0;
    const cat = catById(selectedCatId);
    const target = Number(cat.target)||0;
    const pct = target>0 ? Math.min(100,(thisMonthSpent/target)*100) : 0;

    const recent = perMonth.slice(-6);
    const maxVal = Math.max(1, ...recent.map(r=>r.spent));

    detailWrap.innerHTML = `
      <div class="grid3" style="margin-bottom:18px;">
        <div class="stat-box">
          <div class="label">전체 누적 지출</div>
          <div class="big-num" style="font-size:20px;">${fmtWon(cumulative)}</div>
        </div>
        <div class="stat-box butter">
          <div class="label">월 평균 지출 (지출 있던 달 기준)</div>
          <div class="big-num" style="font-size:20px;color:var(--butter-deep);">${fmtWon(avg)}</div>
        </div>
        <div class="stat-box">
          <div class="label">이번 달 목표 대비</div>
          <div class="big-num" style="font-size:20px;">${pct.toFixed(0)}%</div>
        </div>
      </div>
      <h2 style="font-size:14px;">최근 ${recent.length}개월 추이</h2>
      <div>
        ${recent.map(r => `
          <div class="mini-bar-row">
            <div class="mini-bar-label">${monthLabelOf(r.month).replace('년 ',' ')}</div>
            <div class="mini-bar-track"><div class="mini-bar-fill" style="width:${(r.spent/maxVal)*100}%;"></div></div>
            <div class="mini-bar-val">${fmtWon(r.spent)}</div>
          </div>`).join('') || '<p class="hint">아직 데이터가 없어요.</p>'}
      </div>
    `;
  }

  // ---------------- Render: History tab ----------------
  async function renderHistory(){
    const wrap = $('#historyList');
    const all = await loadAllMonths();
    const merged = Object.assign({}, all, { [currentMonthKey]: monthData });
    const keys = Object.keys(merged).sort().reverse();

    if(keys.length === 0){
      wrap.innerHTML = '';
      $('#historyEmpty').style.display = 'block';
      return;
    }
    $('#historyEmpty').style.display = 'none';

    wrap.innerHTML = keys.map(mk => {
      const data = merged[mk];
      const expense = monthTotalExpense(data);
      const income = Number(data.income)||0;
      const balance = income - expense;
      return `
        <div class="month-history-row" data-month="${mk}">
          <div class="mh-left"><div class="m">${monthLabelOf(mk)}</div></div>
          <div class="mh-mid">
            <div class="line"><span>지출</span><b>${fmtWon(expense)}</b></div>
            <div class="line"><span>수입</span><b>${fmtWon(income)}</b></div>
            <div class="line"><span>잔액</span><b style="color:${balance>=0?'var(--apple-dark)':'var(--coral)'}">${(balance>=0?'+':'')+fmtWon(balance)}</b></div>
          </div>
          <div class="mh-right">
            <textarea data-month="${mk}" placeholder="이 달을 돌아보며 메모를 남겨보세요...">${escapeHtml(data.memo||'')}</textarea>
          </div>
        </div>`;
    }).join('');
  }

  // ---------------- Escape helpers ----------------
  function escapeHtml(str){
    return String(str??'').replace(/[&<>"']/g, s => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[s]));
  }
  function escapeAttr(str){ return escapeHtml(str); }

  // ---------------- Tab switching ----------------
  function switchTab(tab){
    $$('.tab-btn').forEach(b => b.classList.toggle('active', b.dataset.tab===tab));
    $$('.view').forEach(v => v.classList.remove('active'));
    $(`#view-${tab}`).classList.add('active');
    if(tab === 'catstats'){ renderCatChips(); renderCatStatsDetail(); }
    if(tab === 'history'){ renderHistory(); }
  }

  // ---------------- Full refresh ----------------
  async function refreshAll(){
    renderMonthLabel();
    renderDashboard();
    renderCategorySelect();
    renderExpenseTable();
    renderCategoryList();
    const activeTab = $('.tab-btn.active')?.dataset.tab;
    if(activeTab === 'catstats'){ renderCatChips(); renderCatStatsDetail(); }
    if(activeTab === 'history'){ renderHistory(); }
  }

  async function switchMonth(newDate){
    currentDate = newDate;
    currentMonthKey = monthKeyOf(currentDate);
    monthData = await loadMonth(currentMonthKey);
    // set default expense date to a sensible day within selected month
    const today = new Date();
    let defaultDay;
    if(monthKeyOf(today) === currentMonthKey){
      defaultDay = today;
    } else {
      defaultDay = new Date(currentDate.getFullYear(), currentDate.getMonth(), 1);
    }
    $('#expDate').value = `${defaultDay.getFullYear()}-${pad2(defaultDay.getMonth()+1)}-${pad2(defaultDay.getDate())}`;
    await refreshAll();
  }

  // ---------------- Event bindings ----------------
  function bindEvents(){
    $$('.tab-btn').forEach(btn => btn.addEventListener('click', () => switchTab(btn.dataset.tab)));

    $('#prevMonth').addEventListener('click', () => {
      const d = new Date(currentDate.getFullYear(), currentDate.getMonth()-1, 1);
      switchMonth(d);
    });
    $('#nextMonth').addEventListener('click', () => {
      const d = new Date(currentDate.getFullYear(), currentDate.getMonth()+1, 1);
      switchMonth(d);
    });
    $('#todayBtn').addEventListener('click', () => switchMonth(new Date()));

    $('#incomeInput').addEventListener('change', async (e) => {
      monthData.income = Number(e.target.value) || 0;
      await saveMonth();
      renderDashboard();
      showToast('수입이 저장됐어요 💰');
    });

    $('#addExpenseBtn').addEventListener('click', async () => {
      const date = $('#expDate').value;
      const categoryId = $('#expCategory').value;
      const amount = Number($('#expAmount').value);
      const memo = $('#expMemo').value.trim();
      if(!date){ showToast('날짜를 선택해주세요'); return; }
      if(!categoryId){ showToast('카테고리를 먼저 만들어주세요'); return; }
      if(!amount || amount<=0){ showToast('금액을 입력해주세요'); return; }
      monthData.expenses = monthData.expenses || [];
      monthData.expenses.push({id: uid(), date, categoryId, amount, memo});
      await saveMonth();
      $('#expAmount').value = '';
      $('#expMemo').value = '';
      renderExpenseTable();
      renderDashboard();
      showToast('지출이 추가됐어요 🌿');
    });

    $('#expenseTableWrap').addEventListener('click', async (e) => {
      const btn = e.target.closest('[data-action="del-exp"]');
      if(!btn) return;
      const id = btn.dataset.id;
      monthData.expenses = (monthData.expenses||[]).filter(x=>x.id!==id);
      await saveMonth();
      renderExpenseTable();
      renderDashboard();
      showToast('삭제했어요');
    });

    $('#addCategoryBtn').addEventListener('click', async () => {
      const nameInput = $('#newCatName');
      const targetInput = $('#newCatTarget');
      const name = nameInput.value.trim();
      const target = Number(targetInput.value) || 0;
      if(!name){ showToast('카테고리 이름을 입력해주세요'); return; }
      categories.push({id: uid(), name, target});
      await safeSet('categories', JSON.stringify(categories));
      nameInput.value=''; targetInput.value='';
      renderCategoryList();
      renderCategorySelect();
      renderDashboard();
      showToast('카테고리를 추가했어요 🌱');
    });

    $('#categoryList').addEventListener('change', async (e) => {
      const t = e.target;
      const id = t.dataset.id;
      if(!id) return;
      const cat = catById(id);
      if(!cat) return;
      if(t.dataset.field === 'name') cat.name = t.value.trim() || cat.name;
      if(t.dataset.field === 'target') cat.target = Number(t.value) || 0;
      await safeSet('categories', JSON.stringify(categories));
      renderCategorySelect();
      renderDashboard();
      showToast('저장됐어요');
    });

    $('#categoryList').addEventListener('click', async (e) => {
      const btn = e.target.closest('[data-action="del-cat"]');
      if(!btn) return;
      const id = btn.dataset.id;
      if(!confirm('이 카테고리를 삭제할까요? (지난 지출 기록은 유지돼요)')) return;
      categories = categories.filter(c=>c.id!==id);
      await safeSet('categories', JSON.stringify(categories));
      if(selectedCatId===id) selectedCatId=null;
      renderCategoryList();
      renderCategorySelect();
      renderDashboard();
      showToast('삭제했어요');
    });

    $('#catChipGrid').addEventListener('click', (e) => {
      const chip = e.target.closest('.chip');
      if(!chip) return;
      selectedCatId = chip.dataset.id;
      renderCatChips();
      renderCatStatsDetail();
    });

    $('#historyList').addEventListener('change', async (e) => {
      const ta = e.target.closest('textarea[data-month]');
      if(!ta) return;
      const mk = ta.dataset.month;
      if(mk === currentMonthKey){
        monthData.memo = ta.value;
        await saveMonth();
      } else {
        const raw = await safeGet(`month:${mk}`);
        let data = raw ? JSON.parse(raw) : {income:0, expenses:[], memo:''};
        data.memo = ta.value;
        await safeSet(`month:${mk}`, JSON.stringify(data));
        allMonthsCache = null;
      }
      showToast('메모가 저장됐어요 📝');
    });
  }

  // ---------------- Init ----------------
  async function init(){
    bindEvents();
    await loadCategories();
    monthData = await loadMonth(currentMonthKey);
    const today = new Date();
    $('#expDate').value = `${today.getFullYear()}-${pad2(today.getMonth()+1)}-${pad2(today.getDate())}`;
    await refreshAll();
    $('#loadingScreen').style.display = 'none';
    $$('.view')[0].classList.add('active');
  }

  init();
})();
</script>
</body>
</html>
