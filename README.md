
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Asset Inventory Registry</title>
<style>
*{box-sizing:border-box} body{font-family:Arial,sans-serif;background:#eef2f5;margin:0;padding:10px}
.page{background:#fff;max-width:900px;margin:auto;padding:16px;border-radius:10px}
h1{text-align:center;margin:0;font-size:22px}
.company{margin:10px 0;text-align:center}
.company input{text-align:center;font-size:18px;font-weight:bold;border:none;border-bottom:2px solid #333;border-radius:0;padding:8px}
.tabs{display:flex;gap:6px;margin:14px 0}
.tab{flex:1;padding:12px;border:none;border-radius:8px;background:#ddd;font-weight:bold;cursor:pointer}
.tab.active{background:#0b3d66;color:#fff}
label{font-size:12px;font-weight:bold;display:block;margin:8px 0 3px}
input,select{width:100%;padding:10px;border:1px solid #ccc;border-radius:6px;font-size:14px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
button{padding:12px;border:none;border-radius:8px;font-weight:bold;cursor:pointer;font-size:14px}
.btn-blue{background:#007bff;color:#fff;width:100%;margin-top:12px}
.btn-green{background:#28a745;color:#fff}.btn-orange{background:#ff9800;color:#fff}.btn-purple{background:#6f42c1;color:#fff}
.top{display:flex;justify-content:space-between;background:#f2f6f9;padding:10px;border-radius:8px;font-size:14px;flex-wrap:wrap;gap:6px}
table{width:100%;border-collapse:collapse;margin-top:12px;font-size:13px}
th,td{border:1px solid #999;padding:7px;text-align:left}
th{background:#222;color:#fff}
.actions{display:flex;gap:6px;flex-wrap:wrap;margin-top:12px}
.actions button{flex:1}
.search{margin-top:10px}
.login-box{background:#f9f9f9;border:1px solid #ddd;padding:12px;border-radius:8px;margin-top:10px}
.small{font-size:12px;color:#666;text-align:center}
.hide{display:none}
@media print{
 body{background:#fff;padding:0} .no-print{display:none!important}
 .page{max-width:100%;border-radius:0;box-shadow:none}
 #registryTab{display:block!important} #entryTab{display:none!important}
}
</style>
</head>
<body>
<div class="page">
<h1>ASSET INVENTORY REGISTRY</h1>
<div class="company"><input type="text" id="companyName" placeholder="Enter Company Name"></div>

<!-- LOGIN -->
<div id="loginArea" class="login-box no-print">
<b>Staff Login</b>
<label>Staff Name</label><input type="text" id="staffName" placeholder="Enter your name">
<label>Staff ID / PIN</label><input type="password" id="staffPin" placeholder="Enter PIN - e.g. 1234">
<button class="btn-blue" onclick="login()">Login to Update Registry</button>
<p class="small">Default PIN for first use: <b>1234</b> - You can change PIN below after login. Login is saved on this phone.</p>
<div id="loginMsg" class="small"></div>
</div>

<div id="mainArea" class="hide">
<div class="top no-print"><span>Logged in: <b id="who"></b></span><span id="dateNow"></span><button onclick="logout()" style="background:#dc3545;color:#fff;padding:6px 12px">Logout</button></div>

<div class="tabs no-print">
<button class="tab active" id="tab1Btn" onclick="showTab('entry')">Asset Entry</button>
<button class="tab" id="tab2Btn" onclick="showTab('registry')">Asset Registry (<span id="count">0</span>)</button>
</div>

<!-- TAB 1 : ENTRY -->
<div id="entryTab">
<div class="top"><span><b>Asset No:</b> <span id="assetNo" style="color:#d00"></span></span><span>Date: <span id="entryDate"></span></span></div>
<label>Type of Equipment</label><input type="text" id="equip" placeholder="e.g. Water Pump, Generator, Aircon">
<div class="row">
<div><label>Quantity</label><input type="number" id="qty" min="1" value="1"></div>
<div><label>Category</label><select id="cat"><option>Building</option><option>Mechanical</option><option>Electrical</option><option>Other</option></select></div>
</div>
<div class="row">
<div><label>Location / Site</label><input type="text" id="loc" placeholder="e.g. Kokopo Terminal"></div>
<div><label>Condition</label><select id="cond"><option>Good</option><option>Fair</option><option>Needs Repair</option><option>Not Working</option></select></div>
</div>
<label>Serial No / Description (Optional)</label><input type="text" id="serial" placeholder="Serial / Model / Notes">
<button class="btn-blue" onclick="addAsset()">➕ Send to Asset Registry</button>
<div id="entryMsg" class="small" style="margin-top:8px;color:green"></div>

<div class="login-box no-print" style="margin-top:16px">
<b>Change PIN</b>
<label>New PIN</label><input type="password" id="newPin" placeholder="New PIN">
<button onclick="changePin()" style="background:#222;color:#fff;width:100%">Save New PIN</button>
</div>
</div>

<!-- TAB 2 : REGISTRY -->
<div id="registryTab" class="hide">
<div class="no-print">
<input type="text" id="search" class="search" placeholder="🔍 Search asset, type, location..." oninput="render()">
<div class="row" style="margin-top:8px">
<div><label>Filter Category</label><select id="filterCat" onchange="render()"><option value="">All Categories</option><option>Building</option><option>Mechanical</option><option>Electrical</option><option>Other</option></select></div>
<div><label>Sort By</label><select id="sortBy" onchange="render()"><option value="date">Newest First</option><option value="asset">Asset No</option><option value="type">Type A-Z</option></select></div>
</div>
</div>

<h3 style="text-align:center;margin:14px 0 4px">ASSET REGISTRY LIST</h3>
<p style="text-align:center;font-size:13px;margin:0">Company: <span id="printCompany"></span> | Date: <span id="printDate"></span> | Total: <span id="printTotal"></span></p>

<table>
<thead><tr><th>Asset No</th><th>Type of Equipment</th><th>Qty</th><th>Category</th><th>Location</th><th>Condition</th><th>Added By</th><th class="no-print">Action</th></tr></thead>
<tbody id="listBody"></tbody>
</table>
<div id="empty" class="small" style="margin-top:10px">No assets yet. Add from Asset Entry tab.</div>

<div class="actions no-print">
<button class="btn-green" onclick="chooseFolder()">📁 Select Folder</button>
<button class="btn-blue" onclick="printRegistry()">🖨️ Print / PDF</button>
<button class="btn-green" onclick="exportExcel()">📊 Export Excel</button>
</div>
<div class="actions no-print">
<button class="btn-purple" onclick="exportBackup()">⬆️ Export Backup (Send to Other Phone)</button>
<button class="btn-orange" onclick="document.getElementById('importFile').click()">⬇️ Import Backup</button>
<input type="file" id="importFile" accept=".json" class="hide" onchange="importBackup(this)">
</div>
<div id="folderName" class="small no-print">No folder selected - PDF / Excel goes to Downloads</div>
<p class="small no-print">To update on other phone: 1. Export Backup 2. Send file via WhatsApp / Bluetooth 3. Other phone opens site > Import Backup</p>
</div>
</div>
</div>

<script>
let assets = JSON.parse(localStorage.getItem('assets') || '[]');
let currentUser = localStorage.getItem('staffUser') || '';
let pin = localStorage.getItem('staffPin') || '1234';

function genAssetNo(){
  const n=new Date(); const ymd=n.getFullYear()+String(n.getMonth()+1).padStart(2,'0')+String(n.getDate()).padStart(2,'0');
  const num = String(assets.length+1).padStart(4,'0');
  return 'AST-'+ymd+'-'+num;
}
function refreshAssetNo(){ document.getElementById('assetNo').textContent = genAssetNo(); }
function showTab(t){
  document.getElementById('entryTab').classList.toggle('hide', t!=='entry');
  document.getElementById('registryTab').classList.toggle('hide', t!=='registry');
  document.getElementById('tab1Btn').classList.toggle('active', t==='entry');
  document.getElementById('tab2Btn').classList.toggle('active', t==='registry');
  if(t==='registry'){ document.getElementById('printCompany').textContent=document.getElementById('companyName').value||'—'; document.getElementById('printDate').textContent=new Date().toLocaleDateString('en-GB'); }
}
function login(){
  const name=document.getElementById('staffName').value.trim();
  const p=document.getElementById('staffPin').value.trim();
  if(!name){ document.getElementById('loginMsg').textContent='Enter staff name'; return; }
  if(p!==pin){ document.getElementById('loginMsg').textContent='Wrong PIN. Default is 1234'; return; }
  currentUser=name; localStorage.setItem('staffUser', name);
  document.getElementById('loginArea').classList.add('hide');
  document.getElementById('mainArea').classList.remove('hide');
  document.getElementById('who').textContent=name;
  render(); refreshAssetNo();
}
function logout(){ localStorage.removeItem('staffUser'); location.reload(); }
function changePin(){
  const np=document.getElementById('newPin').value.trim();
  if(np.length<4){ alert('PIN must be 4+ digits'); return; }
  pin=np; localStorage.setItem('staffPin', np); alert('PIN updated to: '+np);
}
function addAsset(){
  const equip=document.getElementById('equip').value.trim();
  if(!equip){ alert('Enter Type of Equipment'); return; }
  const a={ no:genAssetNo(), type:equip, qty:document.getElementById('qty').value||1, cat:document.getElementById('cat').value, loc:document.getElementById('loc').value||'-', cond:document.getElementById('cond').value, serial:document.getElementById('serial').value||'', by:currentUser, date:new Date().toLocaleDateString('en-GB'), ts:Date.now() };
  assets.push(a); localStorage.setItem('assets', JSON.stringify(assets));
  document.getElementById('entryMsg').textContent='Saved: '+a.no+' - '+a.type+' sent to Registry';
  document.getElementById('equip').value=''; document.getElementById('serial').value=''; document.getElementById('loc').value='';
  refreshAssetNo(); render();
  setTimeout(()=>{ showTab('registry'); }, 600);
}
function render(){
  const q=(document.getElementById('search').value||'').toLowerCase();
  const fc=document.getElementById('filterCat').value;
  const sort=document.getElementById('sortBy').value;
  let list=[...assets];
  if(fc) list=list.filter(a=>a.cat===fc);
  if(q) list=list.filter(a=> (a.type+' '+a.no+' '+a.loc+' '+a.by).toLowerCase().includes(q));
  if(sort==='date') list.sort((a,b)=>b.ts-a.ts);
  if(sort==='asset') list.sort((a,b)=>a.no.localeCompare(b.no));
  if(sort==='type') list.sort((a,b)=>a.type.localeCompare(b.type));
  document.getElementById('count').textContent=assets.length;
  document.getElementById('printTotal').textContent=list.length;
  const body=document.getElementById('listBody'); body.innerHTML='';
  document.getElementById('empty').style.display=list.length?'none':'block';
  list.forEach((a,idx)=>{
    const realIdx=assets.indexOf(a);
    body.innerHTML+=`<tr><td>${a.no}</td><td>${a.type}<br><small>${a.serial||''}</small></td><td>${a.qty}</td><td>${a.cat}</td><td>${a.loc}</td><td>${a.cond}</td><td>${a.by}<br><small>${a.date}</small></td><td class="no-print"><button onclick="delAsset(${realIdx})" style="background:#dc3545;color:#fff;padding:5px 8px">Delete</button></td></tr>`;
  });
}
function delAsset(i){ if(confirm('Delete this asset?')){ assets.splice(i,1); localStorage.setItem('assets', JSON.stringify(assets)); render(); refreshAssetNo(); } }
function printRegistry(){ showTab('registry'); setTimeout(()=>window.print(),300); }
function exportExcel(){
  let csv='Company,'+(document.getElementById('companyName').value||'')+'\nAsset No,Type of Equipment,Quantity,Category,Location,Condition,Serial,Added By,Date\n';
  assets.forEach(a=>{ csv+=`"${a.no}","${a.type}",${a.qty},"${a.cat}","${a.loc}","${a.cond}","${a.serial}","${a.by}","${a.date}"\n`; });
  const blob=new Blob([csv],{type:'text/csv'}); const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='Asset-Registry.csv'; a.click();
}
function exportBackup(){
  const blob=new Blob([JSON.stringify(assets)],{type:'application/json'}); const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='Asset-Registry-Backup.json'; a.click();
}
function importBackup(inp){
  const f=inp.files[0]; if(!f)return; const r=new FileReader(); r.onload=()=>{ try{ const data=JSON.parse(r.result); if(Array.isArray(data)){ assets=data; localStorage.setItem('assets',JSON.stringify(assets)); render(); refreshAssetNo(); alert('Imported '+data.length+' assets'); } }catch(e){ alert('Invalid file'); } }; r.readAsText(f);
}
async function chooseFolder(){ try{ if(window.showDirectoryPicker){ const d=await window.showDirectoryPicker(); document.getElementById('folderName').textContent='Folder: '+d.name+' - Choose this folder when saving PDF / Excel'; } else alert('Use Print > Save as PDF and choose folder in save dialog'); }catch(e){} }

// Auto login if already logged in
const d=new Date(); document.getElementById('dateNow').textContent=d.toLocaleDateString('en-GB'); document.getElementById('entryDate').textContent=d.toLocaleDateString('en-GB');
if(currentUser){ document.getElementById('staffName').value=currentUser; document.getElementById('staffPin').value=pin; login(); }
render(); refreshAssetNo();
</script>
</body>
</html>
