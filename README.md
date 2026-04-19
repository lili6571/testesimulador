<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulador de Evasão 2026</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #f8f7f4;
    --surface: #ffffff;
    --surface2: #f1f0ec;
    --border: rgba(0,0,0,0.1);
    --border2: rgba(0,0,0,0.18);
    --text: #1a1a18;
    --text2: #6b6b65;
    --text3: #9b9b94;
    --blue: #1a6fbd;
    --blue-bg: #e8f1fb;
    --green: #3a6e10;
    --green-bg: #eaf3de;
    --red: #a12b2b;
    --red-bg: #fbebeb;
    --amber: #7a4a08;
    --amber-bg: #faeeda;
    --coral: #8a3218;
    --coral-bg: #faece7;
    --radius: 8px;
    --radius-lg: 12px;
  }
  body { font-family: 'Georgia', serif; background: var(--bg); color: var(--text); min-height: 100vh; }
  .page { max-width: 860px; margin: 0 auto; padding: 2rem 1.5rem; }
  h1 { font-size: 22px; font-weight: normal; color: var(--text); margin-bottom: 4px; letter-spacing: -0.3px; }
  .subtitle { font-size: 13px; color: var(--text2); margin-bottom: 2rem; font-family: 'Arial', sans-serif; }

  /* TABS */
  .tabs { display: flex; gap: 0; border-bottom: 1px solid var(--border2); margin-bottom: 1.5rem; }
  .tab { padding: 9px 22px; font-size: 13px; font-family: 'Arial', sans-serif; color: var(--text2); cursor: pointer; border-bottom: 2px solid transparent; margin-bottom: -1px; transition: color 0.15s; background: none; border-top: none; border-left: none; border-right: none; }
  .tab:hover { color: var(--text); }
  .tab.active { color: var(--blue); border-bottom-color: var(--blue); }
  .panel { display: none; }
  .panel.active { display: block; }

  /* METRICS */
  .metric-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 1rem; }
  .metric { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 14px 16px; }
  .metric-label { font-size: 11px; font-family: 'Arial', sans-serif; color: var(--text3); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }
  .metric-value { font-size: 26px; font-weight: normal; letter-spacing: -0.5px; }
  .v-danger { color: var(--red); }
  .v-success { color: var(--green); }
  .v-neutral { color: var(--blue); }
  .v-warn { color: var(--amber); }

  /* PROGRESS */
  .progress-bar { height: 6px; border-radius: 3px; background: var(--surface2); overflow: hidden; margin: 8px 0 1.5rem; }
  .progress-fill { height: 100%; border-radius: 3px; transition: width 0.25s, background 0.25s; }

  /* INSTRUCTION */
  .instruction { background: var(--surface); border: 1px solid var(--border); border-left: 3px solid var(--blue); border-radius: var(--radius); padding: 10px 14px; margin-bottom: 1.25rem; font-size: 13px; font-family: 'Arial', sans-serif; color: var(--text2); line-height: 1.6; }
  .instruction strong { color: var(--text); font-weight: 600; }

  /* TABLE */
  .cluster-table { width: 100%; border-collapse: collapse; font-size: 13px; font-family: 'Arial', sans-serif; }
  .cluster-table th { text-align: left; padding: 8px 10px; color: var(--text3); font-weight: 600; font-size: 11px; text-transform: uppercase; letter-spacing: 0.4px; border-bottom: 1px solid var(--border2); }
  .cluster-table td { padding: 10px 10px; border-bottom: 1px solid var(--border); vertical-align: middle; }
  .cluster-table tfoot td { border-bottom: none; padding-top: 12px; }
  .cluster-table tbody tr:last-child td { border-bottom: none; }
  .badge { display: inline-block; padding: 3px 9px; border-radius: 4px; font-size: 12px; font-weight: 600; font-family: 'Arial', sans-serif; }
  .slider-wrap { display: flex; align-items: center; gap: 8px; }
  .slider-wrap input[type=range] { flex: 1; min-width: 80px; accent-color: var(--blue); }
  .pct-out { font-weight: 600; min-width: 36px; text-align: right; font-size: 13px; color: var(--text); }
  .sum-status { font-size: 12px; font-weight: 600; font-family: 'Arial', sans-serif; margin-top: 4px; }
  .hint { font-size: 12px; color: var(--text3); margin-top: 1rem; border-top: 1px solid var(--border); padding-top: 0.75rem; line-height: 1.6; font-family: 'Arial', sans-serif; }

  /* MENSAL */
  .section-title { font-size: 13px; font-weight: 600; font-family: 'Arial', sans-serif; color: var(--text2); text-transform: uppercase; letter-spacing: 0.5px; margin: 1.5rem 0 0.75rem; }
  .month-selector { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 1rem; }
  .month-btn { padding: 5px 13px; font-size: 12px; font-family: 'Arial', sans-serif; border-radius: var(--radius); border: 1px solid var(--border2); background: var(--surface); color: var(--text2); cursor: pointer; transition: all 0.15s; }
  .month-btn:hover { border-color: var(--blue); color: var(--blue); }
  .month-btn.active { background: var(--blue); color: #fff; border-color: var(--blue); }
  .month-btn.has-data { border-color: #3a6e10; color: #3a6e10; }
  .month-btn.has-data.active { background: #3a6e10; color: #fff; border-color: #3a6e10; }
  .month-input-row { display: flex; align-items: flex-end; gap: 10px; margin-bottom: 1rem; flex-wrap: wrap; }
  .month-input-cell { display: flex; flex-direction: column; gap: 4px; }
  .month-input-cell label { font-size: 11px; font-family: 'Arial', sans-serif; color: var(--text3); font-weight: 600; text-transform: uppercase; letter-spacing: 0.3px; }
  .month-input-cell input[type=number] { width: 72px; padding: 7px 8px; font-size: 13px; font-family: 'Arial', sans-serif; border: 1px solid var(--border2); border-radius: var(--radius); background: var(--surface); color: var(--text); text-align: center; }
  .month-input-cell input[type=number]:focus { outline: none; border-color: var(--blue); }
  .save-btn { padding: 8px 20px; font-size: 13px; font-family: 'Arial', sans-serif; font-weight: 600; border-radius: var(--radius); border: none; background: var(--blue); color: #fff; cursor: pointer; transition: background 0.15s; white-space: nowrap; }
  .save-btn:hover { background: #145a9e; }
  .month-sum-status { font-size: 12px; font-weight: 600; font-family: 'Arial', sans-serif; }
  .chart-wrap { position: relative; width: 100%; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 16px; margin-bottom: 1rem; }
  .legend-row { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 10px; font-size: 12px; font-family: 'Arial', sans-serif; color: var(--text2); }
  .legend-dot { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
  .timeline-table { width: 100%; border-collapse: collapse; font-size: 12px; font-family: 'Arial', sans-serif; background: var(--surface); border-radius: var(--radius-lg); overflow: hidden; border: 1px solid var(--border); }
  .timeline-table th { text-align: center; padding: 8px 8px; color: var(--text3); font-weight: 600; font-size: 11px; text-transform: uppercase; letter-spacing: 0.3px; border-bottom: 1px solid var(--border2); background: var(--surface2); }
  .timeline-table td { text-align: center; padding: 8px 8px; border-bottom: 1px solid var(--border); }
  .timeline-table tbody tr:last-child td { border-bottom: none; }
  .save-feedback { font-size: 12px; font-family: 'Arial', sans-serif; }
</style>
</head>
<body>
<div class="page">
  <h1>Simulador de Evasão — Safra 2026</h1>
  <p class="subtitle">Projeção e acompanhamento por cluster · Total de matriculados: 3.010</p>

  <div class="tabs">
    <button class="tab active" onclick="switchTab('simulador')">Simulador de distribuição</button>
    <button class="tab" onclick="switchTab('mensal')">Acompanhamento mensal</button>
  </div>

  <!-- PAINEL SIMULADOR -->
  <div class="panel active" id="panel-simulador">
    <div class="instruction"><strong>Como usar:</strong> ajuste os sliders para simular a distribuição ideal por cluster em 2026. A evasão projetada recalcula em tempo real. Mantenha a soma em <strong>100%</strong> e busque atingir a meta de <strong>23%</strong>.</div>
    <div class="metric-row">
      <div class="metric"><div class="metric-label">Evasão projetada</div><div class="metric-value" id="s-evasao">—</div></div>
      <div class="metric"><div class="metric-label">Meta de evasão</div><div class="metric-value v-neutral">23,0%</div></div>
      <div class="metric"><div class="metric-label">Diferença para meta</div><div class="metric-value" id="s-diff">—</div></div>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="s-progress" style="width:0%"></div></div>
    <table class="cluster-table">
      <thead>
        <tr>
          <th>Cluster</th>
          <th>Share 2025</th>
          <th>% Evasão 2025</th>
          <th style="min-width:190px">% Share 2026 (ajuste aqui)</th>
          <th>Alunos proj.</th>
          <th>Evadidos proj.</th>
        </tr>
      </thead>
      <tbody id="s-rows"></tbody>
      <tfoot>
        <tr>
          <td colspan="3"></td>
          <td><div class="sum-status" id="s-sum"></div></td>
          <td style="font-weight:600" id="s-total-al"></td>
          <td style="font-weight:600" id="s-total-ev"></td>
        </tr>
      </tfoot>
    </table>
    <p class="hint">* Cluster 0 em 2026 inclui alunos ainda cursando a 1ª disciplina e que podem não ter evadido. Na safra 2025 (já madura), esse cluster teve 97,9% de evasão. Use o acompanhamento mensal para monitorar a migração ao longo do ano.</p>
  </div>

  <!-- PAINEL MENSAL -->
  <div class="panel" id="panel-mensal">
    <div class="instruction"><strong>Como usar:</strong> selecione o mês, preencha a distribuição real dos alunos por cluster e clique em <strong>Salvar mês</strong>. Os gráficos mostram como o cluster 0 migra e como a evasão projetada converge ao longo do ano.</div>

    <div class="section-title">Selecione o mês</div>
    <div class="month-selector" id="month-selector"></div>

    <div style="display:flex;align-items:center;gap:12px;margin-bottom:0.75rem;flex-wrap:wrap;">
      <span style="font-size:13px;font-weight:600;font-family:Arial,sans-serif;color:var(--text)">Distribuição por cluster — <span id="mes-label">Jan</span></span>
      <span class="month-sum-status" id="m-sum-status"></span>
    </div>
    <div class="month-input-row" id="month-input-row"></div>
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:1.5rem;">
      <button class="save-btn" onclick="saveMes()">Salvar mês</button>
      <span class="save-feedback" id="save-feedback"></span>
    </div>

    <div class="section-title">Evolução da evasão projetada</div>
    <div class="chart-wrap">
      <div class="legend-row">
        <span style="display:flex;align-items:center;gap:5px"><span class="legend-dot" style="background:#1a6fbd"></span>Evasão projetada</span>
        <span style="display:flex;align-items:center;gap:5px"><span style="width:14px;height:0;border-top:2px dashed #3a6e10;display:inline-block"></span>Meta 23%</span>
      </div>
      <div style="position:relative;height:200px"><canvas id="chart-evasao" role="img" aria-label="Gráfico de evolução da evasão projetada mês a mês"></canvas></div>
    </div>

    <div class="section-title">Migração dos clusters ao longo do ano</div>
    <div class="chart-wrap">
      <div class="legend-row" id="legend-c0"></div>
      <div style="position:relative;height:190px"><canvas id="chart-c0" role="img" aria-label="Gráfico de distribuição dos clusters por mês"></canvas></div>
    </div>

    <div class="section-title">Histórico mensal</div>
    <table class="timeline-table">
      <thead><tr><th>Mês</th><th>C0%</th><th>C1%</th><th>C2%</th><th>C3%</th><th>C4%</th><th>Evasão proj.</th><th>vs Meta</th></tr></thead>
      <tbody id="timeline-body"></tbody>
    </table>
  </div>
</div>

<script>
const TOTAL = 3010;
const TARGET = 23.0;
const MESES = ['Jan','Fev','Mar','Abr','Mai','Jun','Jul','Ago','Set','Out','Nov','Dez'];
const EVASAO_HIST = [97.9, 5.7, 16.6, 47.7, 58.5];
const SHARE_2025  = [7.65, 44.93, 18.99, 21.98, 6.45];
const COLORS_C    = ['#c0392b','#3a6e10','#7a4a08','#8a3218','#5a1f1f'];
const BG_C        = ['#fbebeb','#eaf3de','#faeeda','#faece7','#f5e0e0'];

// ---- SIMULADOR ----
const simShares = [54, 33, 6, 5, 2];

function calcEvasao(shares) {
  return shares.reduce((a, s, i) => a + (s/100)*(EVASAO_HIST[i]/100), 0) * 100;
}

function renderSimulador() {
  const tbody = document.getElementById('s-rows');
  tbody.innerHTML = '';
  simShares.forEach((sh, i) => {
    const alunos   = Math.round(TOTAL * (sh/100));
    const evadidos = Math.round(alunos * (EVASAO_HIST[i]/100));
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td style="font-weight:600">Cluster ${i}</td>
      <td><span class="badge" style="background:${BG_C[i]};color:${COLORS_C[i]}">${SHARE_2025[i].toFixed(2)}%</span></td>
      <td><span class="badge" style="background:${BG_C[i]};color:${COLORS_C[i]}">${EVASAO_HIST[i].toFixed(1)}%</span></td>
      <td>
        <div class="slider-wrap">
          <input type="range" min="0" max="100" step="1" value="${sh}" id="sl-${i}">
          <span class="pct-out" id="pct-${i}">${sh}%</span>
        </div>
      </td>
      <td style="color:var(--text2);font-size:12px">${alunos.toLocaleString('pt-BR')}</td>
      <td style="font-weight:600;color:${COLORS_C[i]}">${evadidos.toLocaleString('pt-BR')}</td>`;
    tbody.appendChild(tr);
    tr.querySelector(`#sl-${i}`).addEventListener('input', e => {
      simShares[i] = parseInt(e.target.value);
      document.getElementById(`pct-${i}`).textContent = simShares[i] + '%';
      updateSimRows();
      updateSimMetrics();
    });
  });
  updateSimMetrics();
}

function updateSimRows() {
  simShares.forEach((sh, i) => {
    const alunos   = Math.round(TOTAL * (sh/100));
    const evadidos = Math.round(alunos * (EVASAO_HIST[i]/100));
    const row = document.getElementById('s-rows').rows[i];
    row.cells[4].textContent = alunos.toLocaleString('pt-BR');
    row.cells[5].textContent = evadidos.toLocaleString('pt-BR');
  });
}

function updateSimMetrics() {
  const soma    = simShares.reduce((a,b)=>a+b,0);
  const evasao  = calcEvasao(simShares);
  const diff    = evasao - TARGET;

  const eEl = document.getElementById('s-evasao');
  eEl.textContent  = evasao.toFixed(1) + '%';
  eEl.className    = 'metric-value ' + (evasao <= TARGET ? 'v-success' : 'v-danger');

  const dEl = document.getElementById('s-diff');
  dEl.textContent  = (diff >= 0 ? '+' : '') + diff.toFixed(1) + ' pp';
  dEl.className    = 'metric-value ' + (diff <= 0 ? 'v-success' : 'v-danger');

  const sumEl = document.getElementById('s-sum');
  sumEl.textContent = soma === 100 ? '✓ Soma = 100%' : `Soma = ${soma}% (faltam ${100-soma}pp)`;
  sumEl.style.color = soma === 100 ? '#3a6e10' : '#a12b2b';

  const totAl = simShares.reduce((s,sh)=>s+Math.round(TOTAL*(sh/100)),0);
  const totEv = simShares.reduce((s,sh,i)=>s+Math.round(TOTAL*(sh/100)*(EVASAO_HIST[i]/100)),0);
  document.getElementById('s-total-al').textContent = totAl.toLocaleString('pt-BR');
  document.getElementById('s-total-ev').textContent = totEv.toLocaleString('pt-BR');

  const pct  = Math.min(100, (evasao / 50) * 100);
  const fill = document.getElementById('s-progress');
  fill.style.width      = pct + '%';
  fill.style.background = evasao <= TARGET ? '#3a6e10' : (evasao <= 27 ? '#ba7510' : '#c0392b');
}

// ---- MENSAL ----
let mesAtivo = 0;
const dadosMensais = {};
let chartEvasaoInst = null, chartC0Inst = null;

function renderMonthSelector() {
  const el = document.getElementById('month-selector');
  el.innerHTML = '';
  MESES.forEach((m, i) => {
    const btn = document.createElement('button');
    btn.className = 'month-btn' + (i===mesAtivo?' active':'') + (dadosMensais[i]?' has-data':'');
    btn.textContent = m;
    btn.onclick = () => { mesAtivo = i; renderMonthSelector(); renderMonthInputs(); };
    el.appendChild(btn);
  });
}

function renderMonthInputs() {
  document.getElementById('mes-label').textContent = MESES[mesAtivo];
  const row = document.getElementById('month-input-row');
  row.innerHTML = '';
  const vals = dadosMensais[mesAtivo] || [54, 33, 6, 5, 2];
  [0,1,2,3,4].forEach(i => {
    const cell = document.createElement('div');
    cell.className = 'month-input-cell';
    cell.innerHTML = `<label>Cluster ${i} (%)</label><input type="number" min="0" max="100" step="1" value="${vals[i]}" id="mi-${i}" oninput="updateMonthSum()">`;
    row.appendChild(cell);
  });
  updateMonthSum();
}

function getMonthVals() {
  return [0,1,2,3,4].map(i => parseFloat(document.getElementById(`mi-${i}`)?.value)||0);
}

function updateMonthSum() {
  const soma = getMonthVals().reduce((a,b)=>a+b,0);
  const el   = document.getElementById('m-sum-status');
  el.textContent = soma === 100 ? '✓ Soma = 100%' : `Soma = ${soma}% (faltam ${100-soma}pp)`;
  el.style.color = soma === 100 ? '#3a6e10' : '#a12b2b';
}

function saveMes() {
  const vals = getMonthVals();
  const soma = vals.reduce((a,b)=>a+b,0);
  const fb   = document.getElementById('save-feedback');
  if (Math.round(soma) !== 100) {
    fb.textContent = '⚠ A soma deve ser 100% antes de salvar.';
    fb.style.color = '#a12b2b';
    return;
  }
  dadosMensais[mesAtivo] = vals;
  fb.textContent = `✓ ${MESES[mesAtivo]} salvo!`;
  fb.style.color = '#3a6e10';
  setTimeout(() => { fb.textContent = ''; }, 2500);
  renderMonthSelector();
  updateCharts();
  updateTimeline();
}

function getMesesComDados() {
  return Object.keys(dadosMensais).map(Number).sort((a,b)=>a-b);
}

function updateCharts() {
  const meses   = getMesesComDados();
  const labels  = meses.map(i => MESES[i]);
  const evasoes = meses.map(i => parseFloat(calcEvasao(dadosMensais[i]).toFixed(1)));

  if (chartEvasaoInst) chartEvasaoInst.destroy();
  if (chartC0Inst)     chartC0Inst.destroy();

  chartEvasaoInst = new Chart(document.getElementById('chart-evasao').getContext('2d'), {
    type: 'line',
    data: {
      labels,
      datasets: [
        {
          label: 'Evasão projetada',
          data: evasoes,
          borderColor: '#1a6fbd',
          backgroundColor: 'rgba(26,111,189,0.08)',
          fill: true,
          tension: 0.3,
          pointRadius: 5,
          pointBackgroundColor: evasoes.map(v => v <= TARGET ? '#3a6e10' : '#c0392b'),
          pointBorderColor: evasoes.map(v => v <= TARGET ? '#3a6e10' : '#c0392b'),
        },
        {
          label: 'Meta 23%',
          data: labels.map(() => TARGET),
          borderColor: '#3a6e10',
          borderDash: [6, 4],
          borderWidth: 1.5,
          pointRadius: 0,
          fill: false
        }
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        y: { min: 0, max: 100, ticks: { callback: v => v + '%', font: { size: 11, family: 'Arial' } }, grid: { color: 'rgba(0,0,0,0.05)' } },
        x: { ticks: { font: { size: 11, family: 'Arial' } }, grid: { display: false } }
      }
    }
  });

  const legendC0 = document.getElementById('legend-c0');
  legendC0.innerHTML = [0,1,2,3,4].map(i =>
    `<span style="display:flex;align-items:center;gap:4px"><span class="legend-dot" style="background:${COLORS_C[i]}"></span>Cluster ${i}</span>`
  ).join('');

  chartC0Inst = new Chart(document.getElementById('chart-c0').getContext('2d'), {
    type: 'bar',
    data: {
      labels,
      datasets: [0,1,2,3,4].map(i => ({
        label: `Cluster ${i}`,
        data: meses.map(m => dadosMensais[m][i]),
        backgroundColor: COLORS_C[i] + 'BB',
        borderColor: COLORS_C[i],
        borderWidth: 1
      }))
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        x: { stacked: true, ticks: { font: { size: 11, family: 'Arial' } }, grid: { display: false } },
        y: { stacked: true, min: 0, max: 100, ticks: { callback: v => v + '%', font: { size: 11, family: 'Arial' } }, grid: { color: 'rgba(0,0,0,0.05)' } }
      }
    }
  });
}

function updateTimeline() {
  const meses = getMesesComDados();
  const tbody = document.getElementById('timeline-body');
  tbody.innerHTML = '';
  meses.forEach(m => {
    const d    = dadosMensais[m];
    const ev   = calcEvasao(d);
    const diff = ev - TARGET;
    const tr   = document.createElement('tr');
    tr.innerHTML = `
      <td style="font-weight:600">${MESES[m]}</td>
      ${d.map((v,i) => `<td><span class="badge" style="background:${BG_C[i]};color:${COLORS_C[i]};font-size:11px">${v}%</span></td>`).join('')}
      <td style="font-weight:600;color:${ev<=TARGET?'#3a6e10':'#c0392b'}">${ev.toFixed(1)}%</td>
      <td style="font-weight:600;color:${diff<=0?'#3a6e10':'#c0392b'}">${(diff>=0?'+':'')+diff.toFixed(1)}pp</td>`;
    tbody.appendChild(tr);
  });
}

function switchTab(id) {
  document.querySelectorAll('.tab').forEach((t, i) => t.classList.toggle('active', ['simulador','mensal'][i] === id));
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.getElementById('panel-' + id).classList.add('active');
}

renderSimulador();
renderMonthSelector();
renderMonthInputs();
</script>
</body>
</html>
