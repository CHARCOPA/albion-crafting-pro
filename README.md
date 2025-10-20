[index.html](https://github.com/user-attachments/files/22994165/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Albion Crafting PRO+ — Calculadora Avanzada</title>
<link rel="icon" type="image/png" href="logo.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
<!-- Chart.js y jsPDF para gráficos y exportar a PDF -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  :root{
    --bg:#05070a; --panel:#0d1116; --muted:#9fb0c8; --accent:#d4af37; --accent-2:#b3872e; --success:#16a34a; --danger:#ef4444; --glass: rgba(255,255,255,0.03);
    --tier4:#6ee7b7; --tier5:#60a5fa; --tier6:#fbbf24; --tier7:#f472b6; --tier8:#ef4444;
  }
  *{box-sizing:border-box;font-family:Inter,system-ui,Segoe UI,Roboto,-apple-system,"Helvetica Neue",Arial}
  body{margin:0;background:linear-gradient(180deg,#020305 0%,var(--bg) 100%);color:#e6eef8;min-height:100vh}
  header{display:flex;align-items:center;gap:16px;padding:18px 28px;border-bottom:1px solid rgba(255,255,255,0.03);backdrop-filter:blur(4px)}
  .logo{display:flex;align-items:center;gap:14px}
  .logo-square{width:46px;height:46px;border-radius:8px;background:linear-gradient(135deg,#22262b,#0b0f13);display:flex;align-items:center;justify-content:center;box-shadow:0 6px 24px rgba(0,0,0,0.6)}
  .logo-square svg{fill:var(--accent)}
  h1{margin:0;font-weight:800;font-size:18px;letter-spacing:0.6px}
  .sub{color:var(--muted);font-size:13px;margin-top:2px}

  .container{max-width:1300px;margin:22px auto;padding:12px}
  .grid{display:grid;grid-template-columns:1fr 430px;gap:20px}
  .panel{background:var(--panel);border-radius:12px;padding:14px;box-shadow:0 10px 40px rgba(2,6,23,0.7);border:1px solid rgba(255,255,255,0.03)}
  .panel h2{margin:0 0 12px 0;font-size:16px}

  table{width:100%;border-collapse:collapse;font-size:13px}
  thead th{color:var(--muted);font-weight:600;text-align:center;padding:10px 8px;border-bottom:1px solid rgba(255,255,255,0.03)}
  tbody td{padding:8px 6px;text-align:center;border-bottom:1px dashed rgba(255,255,255,0.02)}
  input[type=number], select, input[type=text]{width:100%;padding:6px;border-radius:6px;border:1px solid rgba(255,255,255,0.04);background:var(--glass);color:inherit}
  button{background:linear-gradient(180deg,var(--accent),var(--accent-2));border:none;color:#071018;padding:8px 12px;border-radius:8px;font-weight:700;cursor:pointer}
  .ghost{background:transparent;border:1px solid rgba(255,255,255,0.04);color:var(--muted);padding:8px 10px;border-radius:8px}
  .row-actions{display:flex;gap:6px;justify-content:center}

  .small{font-size:12px;color:var(--muted)}
  .muted{color:var(--muted)}

  .legend{display:flex;gap:8px;align-items:center;margin-top:10px}
  .bubble{width:12px;height:12px;border-radius:3px}
  .positive{background:var(--success)}.low{background:#f59e0b}.neg{background:var(--danger)}

  /* responsive */
  @media(max-width:1100px){.grid{grid-template-columns:1fr;}.container{padding:12px}}
  .table-wrap{overflow:auto;max-height:520px;padding-right:6px}

  footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center}

  .controls{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
  .stat{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.02)}

  .danger{background:linear-gradient(180deg, rgba(239,68,68,0.08), rgba(239,68,68,0.03));}

  /* modal */
  .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.6)}
  .modal .card{background:var(--panel);padding:18px;border-radius:10px;width:520px}
</style>
<style>
  header {
    background: linear-gradient(90deg, #1a1a1a, #0e0e0e);
    border-bottom: 1px solid #3a3a3a;
    box-shadow: 0 2px 10px rgba(255, 215, 0, 0.2);
  }
  header img {
    filter: drop-shadow(0 0 8px rgba(255, 215, 0, 0.4));
  }
</style>

</head>
<body>
<header class="flex items-center justify-center gap-4 py-6">
  <img src="logo.png" alt="Logo Albion Crafting PRO" class="w-16 h-16">
  <h1 class="text-4xl font-bold text-yellow-400">Albion Crafting PRO+</h1>
</header>

<header>
  <div class="logo">
    <div class="logo-square" aria-hidden>
      <svg width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M3 21h6v-2H5v-4H3v6zm13.41-17.41L14 6.59 16.59 9 18 7.59 16.41 6 19 3.41 20.41 4.82 19 6.24zM7 11l4 4-1.41 1.41L5.59 12.41 7 11z"/></svg>
    </div>
    <div>
      <h1>Albion Crafting PRO+</h1>
      <div class="sub">Calculadora avanzada de crafting — modo oscuro profesional</div>
    </div>
  </div>
  <div style="margin-left:auto;display:flex;gap:10px;align-items:center">
    <div class="small muted">Autosave: ON</div>
    <button id="saveBtn" class="ghost">Guardar</button>
    <button id="loadBtn" class="ghost">Cargar</button>
    <button id="exportCSV" class="ghost">Exportar CSV</button>
    <button id="exportPDF" class="ghost">Exportar PDF</button>
  </div>
</header>

<main class="container">
  <div class="grid">
    <section class="panel">
      <h2>Tabla de crafting</h2>
      <div class="controls" style="margin-bottom:10px">
        <button id="addRow" title="Agregar fila">+ Agregar fila</button>
        <button id="calcBtn" class="ghost" title="Ejecutar cálculos">Calcular</button>
        <button id="clearBtn" class="ghost danger" title="Limpiar todo">Limpiar tabla</button>
        <select id="presetCity" class="ghost" style="margin-left:auto"><option value="">Seleccionar ciudad...</option><option>Bridgewatch</option><option>Martlock</option><option>Fort Sterling</option><option>Lymhurst</option><option>Thetford</option></select>
      </div>

      <div class="table-wrap">
        <table id="craftTable" aria-label="Tabla de crafting">
          <thead>
            <tr>
              <th>Ítem</th>
              <th>Tier</th>
              <th>Costo mat.</th>
              <th>Reparac.</th>
              <th>Durab.%</th>
              <th>Horas</th>
              <th>Costo/h</th>
              <th>Precio venta</th>
              <th>% Impuesto</th>
              <th>Ciudad</th>
              <th>Focus</th>
              <th>% Retorno</th>
              <th>Cost. tras ret.</th>
              <th>Coste real</th>
              <th>Precio neto</th>
              <th>Gan. neta</th>
              <th>% gan.</th>
              <th>Gan/h</th>
              <th></th>
            </tr>
          </thead>
          <tbody></tbody>
        </table>
      </div>

      <div class="legend" style="margin-top:12px">
        <div class="bubble positive"></div><div class="small">Alta rentabilidad (&gt;=10%)</div>
        <div class="bubble low"></div><div class="small">Baja rentabilidad (0–10%)</div>
        <div class="bubble neg"></div><div class="small">Pérdida (&lt;0)</div>
      </div>
    </section>

    <aside class="panel">
      <h2>Panel resumen</h2>
      <div style="display:grid;gap:10px">
        <div class="stat"><strong>Total Ganancia:</strong> <div id="totalProfit">0 Ⱡ</div></div>
        <div class="stat"><strong>Ganancia / hora:</strong> <div id="profitHour">0 Ⱡ/h</div></div>
        <div class="stat"><strong>Promedio % Gan:</strong> <div id="avgProfit">0 %</div></div>
        <div class="stat"><strong>Nº ítems:</strong> <div id="countItems">0</div></div>
        <div class="stat"><strong>Top 3 ítems (por Gan. Neta)</strong><ol id="top3"></ol></div>

        <h3 style="margin:0">Comparador de ciudades</h3>
        <div class="small muted">Ajusta impuestos y retornos por ciudad</div>
        <div style="display:grid;gap:8px;margin-top:6px">
          <div style="display:flex;gap:6px;align-items:center"><input id="citySelect" list="cityList"><datalist id="cityList"><option>Bridgewatch</option><option>Martlock</option><option>Fort Sterling</option><option>Lymhurst</option><option>Thetford</option></datalist><input id="cityTax" type="number" placeholder="Impuesto %" value="5"><input id="cityRet" type="number" placeholder="Retorno %" value="10"></div>
          <div style="display:flex;gap:6px"><button id="saveCity" class="ghost">Guardar ciudad</button><button id="applyCity" class="ghost">Aplicar a filas</button></div>
        </div>

        <h3 style="margin-top:10px">Historial de sesiones</h3>
        <div id="historyList" style="max-height:140px;overflow:auto;background:rgba(255,255,255,0.01);padding:8px;border-radius:6px"></div>

        <h3 style="margin-top:12px">Simulador Focus & Conversión</h3>
        <div style="display:grid;gap:8px">
          <label class="small">Costo por Focus (energy) Ⱡ</label><input id="focusCost" type="number" value="50">
          <label class="small">Conversión oro→silver (1 oro = ? silver)</label><input id="goldToSilver" type="number" value="1000">
          <label class="small">Predicción por Tier (multiplicador)</label>
          <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr 1fr;gap:6px">
            <input id="mT4" type="number" value="1.0" title="Multiplicador T4"><input id="mT5" type="number" value="1.15"><input id="mT6" type="number" value="1.3"><input id="mT7" type="number" value="1.6"><input id="mT8" type="number" value="2.0">
          </div>
        </div>

        <h3 style="margin-top:12px">Gráficos</h3>
        <canvas id="mainChart" width="380" height="200"></canvas>
      </div>
    </aside>
  </div>

  <footer>
    Albion Crafting PRO+ — creado para ti. Autosave activo — datos guardados localmente. Ⱡ = silver (moneda del juego)
  </footer>
</main>

<!-- Modal confirm clear -->
<div id="confirmModal" class="modal"><div class="card"><h3>Confirmar limpieza</h3><p>¿Estás seguro de que deseas limpiar toda la tabla? Esta acción no se puede deshacer.</p><div style="display:flex;gap:8px;justify-content:flex-end;margin-top:12px"><button id="confirmYes">Sí, limpiar</button><button id="confirmNo" class="ghost">Cancelar</button></div></div></div>

<script>
// --- Utilidades y datos base ---
const ITEMS = [
  {id:'T4_Espada', name:'Espada Ancha (T4)', tier:'T4'},
  {id:'T4_Capucha', name:'Capucha Cuero (T4)', tier:'T4'},
  {id:'T5_Espada', name:'Espada Ancha (T5)', tier:'T5'},
  {id:'T6_Runica', name:'Espada Rúnica (T6)', tier:'T6'},
  {id:'T7_Arco', name:'Arco Ligero (T7)', tier:'T7'},
  {id:'T8_Maza', name:'Maza del Caos (T8)', tier:'T8'}
];
const TIERS = ['T4','T5','T6','T7','T8'];
let CITY_SETTINGS = JSON.parse(localStorage.getItem('albion_city_settings')||'{}');

const tbody = document.querySelector('#craftTable tbody');
function addRow(prefill = {}){
  const tr = document.createElement('tr');
  tr.innerHTML = `
    <td><select class='item'>${ITEMS.map(i=>`<option value='${i.id}'>${i.name}</option>`).join('')}</select></td>
    <td><select class='tier'>${TIERS.map(t=>`<option value='${t}'>${t}</option>`).join('')}</select></td>
    <td><input class='matCost' type='number' value='${prefill.matCost||0}'></td>
    <td><input class='repairCost' type='number' value='${prefill.repairCost||0}'></td>
    <td><input class='dur' type='number' value='${prefill.dur||100}'></td>
    <td><input class='hours' type='number' value='${prefill.hours||0.5}' step='0.1'></td>
    <td><input class='costHour' type='number' value='${prefill.costHour||100}'></td>
    <td><input class='price' type='number' value='${prefill.price||0}'></td>
    <td><input class='tax' type='number' value='${prefill.tax||5}'></td>
    <td><select class='city'><option value=''>-</option>${Object.keys(CITY_SETTINGS).length? Object.keys(CITY_SETTINGS).map(c=>`<option value='${c}'>${c}</option>`).join(''): '<option>Bridgewatch</option><option>Martlock</option><option>Fort Sterling</option><option>Lymhurst</option><option>Thetford</option>'}</select></td>
    <td><select class='focus'><option value='no'>No</option><option value='si'>Sí</option></select></td>
    <td><input class='ret' type='number' value='${prefill.ret||10}'></td>
    <td class='costAfter'>0 Ⱡ</td>
    <td class='totalCost'>0 Ⱡ</td>
    <td class='priceNet'>0 Ⱡ</td>
    <td class='netProfit'>0 Ⱡ</td>
    <td class='pctProfit'>0 %</td>
    <td class='profitHour'>0 Ⱡ/h</td>
    <td class='row-actions'><button class='remove ghost'>Eliminar</button></td>
  `;
  tbody.appendChild(tr);
  tr.querySelector('.remove').addEventListener('click',()=>{tr.remove();triggerAutoSave();});
  // prefill selects if provided
  if(prefill.item) tr.querySelector('.item').value = prefill.item;
  if(prefill.tier) tr.querySelector('.tier').value = prefill.tier;
}

// Inicializar con 6 filas
for(let i=0;i<6;i++) addRow();

// --- Eventos botones ---
document.getElementById('addRow').addEventListener('click',()=>{addRow();triggerAutoSave();});
document.getElementById('calcBtn').addEventListener('click',calculateAll);
document.getElementById('clearBtn').addEventListener('click',()=>{document.getElementById('confirmModal').style.display='flex';});
document.getElementById('confirmYes').addEventListener('click',()=>{tbody.innerHTML='';document.getElementById('confirmModal').style.display='none';triggerAutoSave();});
document.getElementById('confirmNo').addEventListener('click',()=>{document.getElementById('confirmModal').style.display='none';});

// City settings save/apply
document.getElementById('saveCity').addEventListener('click',()=>{
  const name = document.getElementById('citySelect').value.trim();
  const tax = parseFloat(document.getElementById('cityTax').value)||5;
  const ret = parseFloat(document.getElementById('cityRet').value)||10;
  if(!name) return alert('Escribe un nombre de ciudad.');
  CITY_SETTINGS[name] = {tax,ret};
  localStorage.setItem('albion_city_settings', JSON.stringify(CITY_SETTINGS));
  alert('Ciudad guardada.');
});

document.getElementById('applyCity').addEventListener('click',()=>{
  const name = document.getElementById('citySelect').value;
  if(!name || !CITY_SETTINGS[name]) return alert('Selecciona una ciudad guardada.');
  const cfg = CITY_SETTINGS[name];
  [...tbody.querySelectorAll('tr')].forEach(tr=>{ tr.querySelector('.city').value = name; tr.querySelector('.tax').value = cfg.tax; tr.querySelector('.ret').value = cfg.ret; });
  triggerAutoSave();
});

// Save/load/export
document.getElementById('saveBtn').addEventListener('click',saveLocal);
document.getElementById('loadBtn').addEventListener('click',loadLocal);
document.getElementById('exportCSV').addEventListener('click',exportCSV);
document.getElementById('exportPDF').addEventListener('click',exportPDF);

// Autosave (debounced)
let autosaveTimer = null;
function triggerAutoSave(){ if(autosaveTimer) clearTimeout(autosaveTimer); autosaveTimer = setTimeout(()=>{saveLocal(false);},700); }

// --- Cálculos principales ---
function calculateAll(){
  const focusCost = parseFloat(document.getElementById('focusCost').value)||0;
  const goldToSilver = parseFloat(document.getElementById('goldToSilver').value)||1000;
  const mT4 = parseFloat(document.getElementById('mT4').value)||1;
  const mT5 = parseFloat(document.getElementById('mT5').value)||1.15;
  const mT6 = parseFloat(document.getElementById('mT6').value)||1.3;
  const mT7 = parseFloat(document.getElementById('mT7').value)||1.6;
  const mT8 = parseFloat(document.getElementById('mT8').value)||2.0;

  const rows = [...tbody.querySelectorAll('tr')];
  const results = [];
  rows.forEach(tr=>{
    const item = tr.querySelector('.item').value;
    const tier = tr.querySelector('.tier').value;
    const matCost = parseFloat(tr.querySelector('.matCost').value)||0;
    const repairCost = parseFloat(tr.querySelector('.repairCost').value)||0;
    const dur = (parseFloat(tr.querySelector('.dur').value)||100)/100;
    const hours = parseFloat(tr.querySelector('.hours').value)||0;
    const costHour = parseFloat(tr.querySelector('.costHour').value)||0;
    const price = parseFloat(tr.querySelector('.price').value)||0;
    const taxPercent = (parseFloat(tr.querySelector('.tax').value)||5)/100;
    const focus = tr.querySelector('.focus').value==='si';
    const retInput = (parseFloat(tr.querySelector('.ret').value)||10)/100;

    const tierMultiplier = tier==='T4'?mT4: tier==='T5'?mT5: tier==='T6'?mT6: tier==='T7'?mT7: mT8;
    // Predicción simple: mayor tier suele aumentar margen
    const predictedMargin = Math.max(0, (tierMultiplier - 1) * 0.3);

    const effectiveReturn = focus? (parseFloat(document.getElementById('returnFocus')?.value||60)/100) : retInput;
    const costAfterReturn = matCost*(1-effectiveReturn)*dur;
    const timeCost = hours*costHour;
    const totalCost = costAfterReturn + repairCost + timeCost + (focus?focusCost:0);
    const priceNet = price*(1-taxPercent);
    const netProfit = priceNet - totalCost;
    const pct = totalCost>0?netProfit/totalCost:0;
    const profitHour = hours>0?netProfit/hours:0;

    tr.querySelector('.costAfter').textContent = fmt(costAfterReturn);
    tr.querySelector('.totalCost').textContent = fmt(totalCost);
    tr.querySelector('.priceNet').textContent = fmt(priceNet);
    tr.querySelector('.netProfit').textContent = fmt(netProfit);
    tr.querySelector('.pctProfit').textContent = (pct*100).toFixed(2) + ' %';
    tr.querySelector('.profitHour').textContent = fmt(profitHour);

    // color class
    const pctCell = tr.querySelector('.pctProfit');
    pctCell.classList.remove('positive','low','neg');
    pctCell.classList.add(pct>=0.10? 'positive' : (pct>=0? 'low' : 'neg'));

    results.push({item, tier, netProfit, pct, profitHour, totalCost});
  });

  updateCharts(results);
  updateSummary(results);
  triggerAutoSave();
}

function fmt(v){ return (Math.round(v*100)/100).toLocaleString('es-ES') + ' Ⱡ'; }

// Charts
let _mainChart = null;
function updateCharts(results){
  const ctx = document.getElementById('mainChart').getContext('2d');
  const labels = results.map(r=>r.item);
  const dataProfit = results.map(r=>r.netProfit);
  const dataPct = results.map(r=>r.pct*100);
  if(_mainChart) _mainChart.destroy();
  _mainChart = new Chart(ctx,{
    type:'bar',
    data:{labels, datasets:[{label:'Ganancia Neta', data:dataProfit, backgroundColor:'#b8860b'},{label:'% Ganancia', data:dataPct, type:'line', borderColor:'#60a5fa', yAxisID:'pct'}]},
    options:{responsive:true, interaction:{mode:'index',intersect:false}, scales:{y:{position:'left',ticks:{color:'#cbd5e1'}}, pct:{position:'right',ticks:{callback:v=>v+'%'}}}, plugins:{legend:{display:true}} }
  });
}

// Summary
function updateSummary(results){
  const total = results.reduce((s,r)=>s + (r.netProfit||0),0);
  const totalHours = results.reduce((s,r)=>s + (r.profitHour>0? (r.netProfit/r.profitHour||0):0),0);
  const avg = results.length? (results.reduce((s,r)=>s + (r.pct||0),0)/results.length) : 0;
  document.getElementById('totalProfit').textContent = fmt(total);
  document.getElementById('profitHour').textContent = fmt(totalHours) + '/h';
  document.getElementById('avgProfit').textContent = (avg*100).toFixed(2) + ' %';
  document.getElementById('countItems').textContent = results.length;
  const top = [...results].sort((a,b)=> (b.netProfit||0)-(a.netProfit||0)).slice(0,3);
  const ol = document.getElementById('top3'); ol.innerHTML=''; top.forEach(t=>{ const li = document.createElement('li'); li.textContent = `${t.item} → ${fmt(t.netProfit)}`; ol.appendChild(li); });
  // history push
  pushHistory({time: new Date().toLocaleString(), total: total, items: results.length});
}

// --- Storage: save/load/export ---
function serialiseTable(){
  return [...tbody.querySelectorAll('tr')].map(tr=>({
    item: tr.querySelector('.item').value,
    tier: tr.querySelector('.tier').value,
    matCost: tr.querySelector('.matCost').value,
    repairCost: tr.querySelector('.repairCost').value,
    dur: tr.querySelector('.dur').value,
    hours: tr.querySelector('.hours').value,
    costHour: tr.querySelector('.costHour').value,
    price: tr.querySelector('.price').value,
    tax: tr.querySelector('.tax').value,
    city: tr.querySelector('.city').value,
    focus: tr.querySelector('.focus').value,
    ret: tr.querySelector('.ret').value
  }));
}

function saveLocal(alertOn=true){
  const rows = serialiseTable();
  localStorage.setItem('albion_crafting_v2', JSON.stringify(rows));
  if(alertOn) alert('Guardado localmente.');
}

function loadLocal(){
  const raw = localStorage.getItem('albion_crafting_v2');
  if(!raw) return alert('No hay datos guardados.');
  const data = JSON.parse(raw);
  tbody.innerHTML=''; data.forEach(d=> addRow(d));
  alert('Cargado. Pulsa Calcular para actualizar.');
}

function exportCSV(){
  const rows = serialiseTable();
  const header = ['Ítem','Tier','CostoMat','Reparac','Dur','Horas','CostoH','Precio','Impuesto','Ciudad','Focus','Retorno'];
  const csv = [header.join(',')].concat(rows.map(r=>[r.item,r.tier,r.matCost,r.repairCost,r.dur,r.hours,r.costHour,r.price,r.tax,r.city,r.focus,r.ret].join(','))).join('
');
  const blob = new Blob([csv],{type:'text/csv'}); const url = URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download='albion_crafting_export.csv'; a.click(); URL.revokeObjectURL(url);
}

async function exportPDF(){
  // simple PDF summary using jsPDF
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  doc.setFontSize(14); doc.text('Albion Crafting PRO+ — Resumen',14,18);
  const rows = serialiseTable();
  const table = rows.slice(0,20).map(r=>[r.item,r.tier,r.matCost,r.price]);
  doc.setFontSize(10);
  doc.text(`Items exportados: ${rows.length}`,14,28);
  doc.autoTable({startY:34, head:[['Ítem','Tier','Costo','Precio']], body:table});
  doc.save('albion_crafting_summary.pdf');
}

// --- History ---
function pushHistory(entry){
  const raw = JSON.parse(localStorage.getItem('albion_history_v1')||'[]');
  raw.unshift(entry); while(raw.length>12) raw.pop(); localStorage.setItem('albion_history_v1', JSON.stringify(raw)); renderHistory();
}
function renderHistory(){ const raw = JSON.parse(localStorage.getItem('albion_history_v1')||'[]'); const el = document.getElementById('historyList'); el.innerHTML=''; raw.forEach(r=>{ const d=document.createElement('div'); d.className='small muted'; d.textContent = `${r.time}: ${ (Math.round(r.total*100)/100).toLocaleString('es-ES')} Ⱡ — ${r.items} ítems`; el.appendChild(d);} ); }
renderHistory();

// Quick initial calculate
calculateAll();

// Autosave on changes: delegate inputs
document.addEventListener('input',(e)=>{ if(e.target && (e.target.tagName==='INPUT' || e.target.tagName==='SELECT')) triggerAutoSave(); });

// Polyfill for jsPDF autoTable (if missing lightly fallback)
if(!window.jspdf?.autoTable){ window.jspdf = window.jspdf || {}; }

// End
</script>
</body>
</html>
