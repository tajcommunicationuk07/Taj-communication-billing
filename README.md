<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Taj Communication - Billing</title>
<style>
:root{--blue:#124e96;--light:#f3f6fb;--border:#dce3ed}
*{box-sizing:border-box}body{margin:0;font-family:Arial,"Noto Sans Devanagari",sans-serif;background:var(--light);color:#172033}
header{background:var(--blue);color:#fff;padding:18px 16px;text-align:center}header h1{margin:0;font-size:24px}header p{margin:6px 0 0;font-size:13px}
main{max-width:900px;margin:18px auto;padding:0 12px}.panel{background:#fff;border:1px solid var(--border);border-radius:12px;padding:16px;margin-bottom:14px;box-shadow:0 2px 8px #1720330a}
h2{font-size:18px;margin:0 0 12px}.row{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
label{display:block;font-size:13px;color:#4b5563;margin-bottom:5px}input,select{width:100%;padding:11px;border:1px solid #cbd5e1;border-radius:8px;font-size:15px;background:white}
.item-entry{display:grid;grid-template-columns:2fr .7fr 1fr auto;gap:8px;align-items:end}
button{border:0;border-radius:8px;padding:11px 14px;font-weight:700;cursor:pointer;background:var(--blue);color:white}button.secondary{background:#e7eef8;color:#163d70}button.danger{background:#b42318;padding:7px 10px}
table{width:100%;border-collapse:collapse;margin-top:12px}th,td{padding:9px 6px;border-bottom:1px solid var(--border);text-align:left;font-size:14px}th{background:#f8fafc}
.totals{margin:12px 0 0 auto;max-width:300px}.total-line{display:flex;justify-content:space-between;padding:6px 0}.grand{font-size:20px;font-weight:800;border-top:2px solid #172033;margin-top:5px;padding-top:10px}
.actions{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}.muted{font-size:12px;color:#64748b}
#history{max-height:260px;overflow:auto}.history-row{padding:9px 0;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;gap:8px}
@media(max-width:600px){.row{grid-template-columns:1fr}.item-entry{grid-template-columns:1fr 1fr}.item-entry .wide{grid-column:1/-1}.item-entry button{width:100%}th,td{font-size:12px;padding:7px 3px}}
@media print{body{background:#fff}header{background:#fff;color:#000;border-bottom:2px solid #000}.no-print{display:none!important}main{max-width:none;margin:0;padding:0}.panel{border:0;box-shadow:none;padding:8px}.panel:not(#billPanel){display:none}table th{background:#fff}}
</style>
</head>
<body>
<header><h1>TAJ COMMUNICATION</h1><p>Mobile • Accessories • Billing</p></header>
<main>
<section class="panel no-print">
<h2>Customer Details</h2>
<div class="row">
<div><label>Customer Name</label><input id="customer" placeholder="Customer ka naam"></div>
<div><label>Mobile Number</label><input const name=$('product').value.trim(), imei=$('imei').value.trim(), qty=Number($('qty').value), price=Number($('price').value); id="phone" inputmode="tel" placeholder="Mobile number"></div>
<div><label>Payment Mode</label><select id="payment"><option>Cash</option><option>UPI</option><option>Card</option><option>Credit / Udhaar</option></select></div>
<div><label>Bill Date</label><input id="billDate" type="date"></div>
</div>
</section>
<section class="panel no-print">
<h2>Product / Service Add Karein</h2>
<div class="item-entry">
<div class="wide"><label>Product / Service</label><input id="product" placeholder="Jaise: Charger, Cover, Recharge"></div>
<div><label>Qty</label><input id="qty" type="number" min="1" value="1"></div>
<div><label>Price (₹)</label><input id="price" type="number" min="0" step="0.01" placeholder="0"></div>
<button onclick="addItem()">Add</button>
</div>
</section>
<section class="panel" id="billPanel">
<h2>Bill / Invoice</h2>
<div class="muted">Bill No: <b id="billNo"></b> &nbsp; | &nbsp; Date: <b id="shownDate"></b></div>
<table><thead><tr><th>#</th><th>Item</th><th>Qty</th><th>Rate</th><th>Amount</th><th class="no-print"> </th></tr></thead><tbody id="items"></tbody></table>
<div class="totals">
<div class="total-line"><span>Subtotal</span><b id="subtotal">₹0.00</b></div>
<div class="total-line no-print"><label for="discount" style="margin:0">Discount (₹)</label><input id="discount" type="number" min="0" step="0.01" value="0" style="max-width:110px;padding:6px" oninput="render()"></div>
<div class="total-line"><span>Discount</span><b id="discountShown">₹0.00</b></div>
<div class="total-line grand"><span>Grand Total</span><span id="grand">₹0.00</span></div>
</div>
<div class="muted" style="margin-top:18px">Thank you for shopping at Taj Communication!</div>
<div class="actions no-print">
<button onclick="printBill()">Print / Save PDF</button>
<button class="secondary" onclick="saveBill()">Save Bill</button>
<button class="secondary" onclick="newBill()">New Bill</button>
</div>
</section>
<section class="panel no-print">
<h2>Saved Bills (is device par)</h2>
<div id="history"></div>
<p class="muted">Bills isi browser/device mein save hote hain. Data delete karne par bills mit sakte hain.</p>
</section>
</main>
<script>
let cart=[];
let billNumber=Number(localStorage.getItem('taj_bill_counter')||1001);
const $=id=>document.getElementById(id);
const rupees=n=>'₹'+Number(n||0).toFixed(2);
function dateToday(){return new Date().toISOString().slice(0,10)}
function setup(){ $('billDate').value=dateToday(); $('billNo').textContent=billNumber; $('shownDate').textContent=$('billDate').value; render(); showHistory();}
function addItem(){
 const name=$('product').value.trim(), qty=Number($('qty').value), price=Number($('price').value);
 if(!name){alert('Product / service ka naam likhein.');return}
 if(qty<1||!Number.isFinite(qty)||price<0||!Number.isFinite(price)){alert('Quantity aur price sahi enter karein.');return}
 cart.push({name,qty,price});$('product').value='';$('qty').value=1;$('price').value='';render();
}
function removeItem(i){cart.splice(i,1);render()}
function render(){
 $('items').innerHTML=cart.map((x,i)=>`<tr><td>${i+1}</td><td>${escapeHtml(x.name)}</td><td>${x.qty}</td><td>${rupees(x.price)}</td><td>${rupees(x.qty*x.price)}</td><td class="no-print"><button class="danger" onclick="removeItem(${i})">×</button></td></tr>`).join('');
 const subtotal=cart.reduce((s,x)=>s+x.qty*x.price,0), discount=Math.min(Math.max(0,Number($('discount').value)||0),subtotal);
 $('subtotal').textContent=rupees(subtotal);$('discountShown').textContent=rupees(discount);$('grand').textContent=rupees(subtotal-discount);
 $('shownDate').textContent=$('billDate').value||dateToday();
}
function escapeHtml(s){return s.replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function getBill(){const subtotal=cart.reduce((s,x)=>s+x.qty*x.price,0),discount=Math.min(Math.max(0,Number($('discount').value)||0),subtotal);
return {billNo:billNumber,date:$('billDate').value||dateToday(),customer:$('customer').value.trim(),phone:$('phone').value.trim(),payment:$('payment').value,items:cart,subtotal,discount,total:subtotal-discount}}
function printBill(){if(!cart.length){alert('Pehle item add karein.');return}render();window.print()}
function saveBill(){if(!cart.length){alert('Pehle item add karein.');return}const b=getBill();const list=JSON.parse(localStorage.getItem('taj_bills')||'[]');list.unshift(b);localStorage.setItem('taj_bills',JSON.stringify(list));billNumber++;localStorage.setItem('taj_bill_counter',billNumber);$('billNo').textContent=billNumber;showHistory();alert('Bill save ho gaya!')}
function newBill(){cart=[];$('customer').value='';$('phone').value='';$('discount').value=0;$('billDate').value=dateToday();render();$('billNo').textContent=billNumber}
function showHistory(){const list=JSON.parse(localStorage.getItem('taj_bills')||'[]');$('history').innerHTML=list.length?list.slice(0,30).map(b=>`<div class="history-row"><span><b>#${b.billNo}</b> ${escapeHtml(b.customer||'Walk-in')}<br><small>${b.date} · ${b.payment}</small></span><b>${rupees(b.total)}</b></div>`).join(''):'<p class="muted">Abhi koi saved bill nahi hai.</p>'}
setup();
</script>
</body>
</html>
