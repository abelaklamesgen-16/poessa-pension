<!DOCTYPE html>
<html lang="am">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#0b4f6c">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>POESSA የጡረታ አበል ውሳኔ ሲስተም</title>
<style>
  :root{--p:#0b4f6c;--pd:#063144;--a:#d97706;--bg:#f1f5f9;--c:#fff;--t:#0f172a;--m:#64748b;--b:#cbd5e1;--ok:#065f46;--okbg:#d1fae5;--w:#92400e;--wbg:#fef3c7;--er:#991b1b;--erbg:#fee2e2;--in:#075985;--inbg:#e0f2fe}
  *{box-sizing:border-box;font-family:"Noto Sans Ethiopic","Nyala",system-ui,sans-serif}
  body{margin:0;background:var(--bg);color:var(--t);font-size:14px;line-height:1.45}
  header{background:linear-gradient(135deg,var(--pd),var(--p));color:#fff;padding:12px 14px;position:sticky;top:0;z-index:50;box-shadow:0 2px 8px rgba(0,0,0,.18)}
  header h1{margin:0;font-size:1rem}
  header p{margin:2px 0 0;font-size:.76rem;opacity:.9}
  .wrap{max-width:1150px;margin:10px auto;padding:0 10px 60px}
  .tabs{display:flex;flex-wrap:wrap;gap:5px;background:#e2e8f0;padding:5px;border-radius:10px;margin-bottom:10px}
  .tb{flex:1 1 115px;border:none;background:transparent;padding:8px 7px;border-radius:7px;cursor:pointer;font-weight:700;font-size:.78rem;color:var(--t)}
  .tb.active{background:var(--p);color:#fff}
  .tc{display:none}.tc.active{display:block}
  .card{background:var(--c);border-radius:10px;padding:14px;margin-bottom:12px;border:1px solid #e2e8f0;box-shadow:0 1px 3px rgba(0,0,0,.05)}
  .card h2{margin:0 0 10px;font-size:.95rem;color:var(--p);border-bottom:2px solid #e2e8f0;padding-bottom:5px}
  .card h3{margin:10px 0 6px;font-size:.88rem;color:var(--pd)}
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(195px,1fr));gap:9px}
  label{display:block;font-size:.77rem;font-weight:700;margin-bottom:3px;color:#334155}
  input,select{width:100%;padding:8px 9px;border:1px solid var(--b);border-radius:6px;font-size:.88rem;background:#fff}
  .btn{background:var(--p);color:#fff;border:none;padding:9px 13px;border-radius:7px;cursor:pointer;font-weight:700;font-size:.82rem;display:inline-flex;align-items:center;gap:5px;margin-top:8px}
  .btn:hover{background:var(--pd)}
  .btn-s{background:#475569}.btn-a{background:var(--a)}.btn-ok{background:#059669}.btn-d{background:#dc2626;padding:5px 9px;font-size:.75rem;margin:0}
  .btn-sm{padding:5px 9px;font-size:.75rem;margin-top:3px}
  .al{padding:10px 12px;border-radius:7px;margin-top:9px;font-size:.85rem}
  .al-ok{background:var(--okbg);color:var(--ok);border-left:4px solid var(--ok)}
  .al-w{background:var(--wbg);color:var(--w);border-left:4px solid var(--w)}
  .al-er{background:var(--erbg);color:var(--er);border-left:4px solid var(--er)}
  .al-in{background:var(--inbg);color:var(--in);border-left:4px solid var(--in)}
  .box{border:1px solid var(--b);padding:10px;border-radius:8px;margin-bottom:9px;background:#f8fafc}
  .tbl-wrap{overflow-x:auto}
  table{width:100%;border-collapse:collapse;margin-top:8px;font-size:.81rem}
  th,td{border:1px solid var(--b);padding:6px 7px;text-align:left}
  th{background:#f1f5f9;color:var(--pd)}
  .num{text-align:right;font-variant-numeric:tabular-nums}
  .sal-tbl input{padding:5px;font-size:.82rem;text-align:right;min-width:75px}
  .chk{display:flex;align-items:flex-start;gap:8px;padding:6px 0;border-bottom:1px dashed #e2e8f0;cursor:pointer}
  .chk input{width:17px;height:17px;margin-top:2px;flex-shrink:0}
  .muted{color:var(--m);font-size:.77rem}
  .notice-box{border:2px solid var(--p);padding:14px;border-radius:10px;background:#fff}
  @media print{
    header,.tabs,.no-print{display:none!important}
    body{background:#fff}
    .tc{display:none!important}#t7{display:block!important}
    .card{border:1px solid #999;box-shadow:none;page-break-inside:avoid}
  }
</style>
</head>
<body>
<header>
  <h1>POESSA — የጡረታ አበል ውሳኔ ሲስተም</h1>
  <p>አዋጅ 1268/2014 እና መመሪያ 01/2016 | ለስልክ እና ለኮምፒውተር</p>
</header>

<div class="wrap">
  <div class="tabs no-print">
    <button class="tb active" onclick="go('t1',this)">1. ሽፋንና ልደት</button>
    <button class="tb" onclick="go('t2',this)">2. አገልግሎት</button>
    <button class="tb" onclick="go('t3',this)">3. 36 ወር Excel</button>
    <button class="tb" onclick="go('t4',this)">4. አበል ስሌት</button>
    <button class="tb" onclick="go('t5',this)">5. ውዝፍና ይርጋ</button>
    <button class="tb" onclick="go('t6',this)">6. ማስረጃና ቅሬታ</button>
    <button class="tb" onclick="go('t7',this)">7. ውሳኔና መዝገብ</button>
  </div>

  <!-- TAB 1 -->
  <div id="t1" class="tc active">
    <div class="card">
      <h2>1.1 የባለመብት መረጃ እና የሽፋን ብቁነት (አዋጅ 2–5, 52(2))</h2>
      <div class="grid">
        <div><label>የባለመብት ስም / መለያ (አማራጭ)</label><input id="benName" placeholder="ለምሳሌ ፋይል-01"></div>
        <div><label>የማህበራዊ ዋስትና መለያ ቁጥር</label><input id="benId" placeholder="POESSA-xxxx"></div>
        <div><label>የመጨረሻው የግል ድርጅት</label><input id="orgName" placeholder="የድርጅቱ ስም"></div>
      </div>
      <div class="grid" style="margin-top:9px">
        <div>
          <label>የሽፋን ሁኔታ (አዋጅ 3)</label>
          <select id="covStatus" onchange="chkCov()">
            <option value="ok">መደበኛ የግል ድርጅት ሠራተኛ (≥45 ቀን)</option>
            <option value="vol">በፈቃደኝነት የተሸፈነ (ሃይማኖት/ፖለቲካ/መደበኛ ያልሆነ)</option>
            <option value="dom">የቤት ሠራተኛ (አዋጅ 3(4)(ሀ) - አይሸፈንም)</option>
            <option value="dip">ዓለም አቀፍ/ዲፕሎማቲክ ድርጅት (አዋጅ 3(4)(ለ) - አይሸፈንም)</option>
            <option value="sole">በስሙ ድርጅት ከፍቶ የሚያሠራ ባለቤት/ሥራ መሪ (3(4)(ሐ))</option>
            <option value="dual">የመንግሥት ሠራተኛ ሆኖ በግል የሚሠራ (አዋጅ 52(2))</option>
          </select>
        </div>
        <div>
          <label>የምዝገባ እና የመዋጮ ሁኔታ</label>
          <select id="regStatus" onchange="chkCov()">
            <option value="ok">ተመዝግቧል፤ መዋጮ ተከፍሏል</option>
            <option value="dis">ድርጅቱ ፈርሷል / አልተባበረም (መመሪያ 18.4–18.5)</option>
            <option value="no">አልተመዘገበም (መጀመሪያ መመዝገብ አለበት)</option>
          </select>
        </div>
      </div>
      <div id="covOut"></div>
    </div>

    <div class="card">
      <h2>1.2 የልደት ዘመን አያያዝ (መመሪያ 27–34, 56)</h2>
      <div class="grid">
        <div>
          <label>የተመዘገበው መረጃ</label>
          <select id="dobMode" onchange="togDob()">
            <option value="full">ሙሉ የልደት ቀን (ቀን / ወር / ዓ.ም)</option>
            <option value="my">ወር እና ዓመት ብቻ (ቀን የሌለው - 29.4)</option>
            <option value="yo">ዓመት ብቻ (ነሐሴ 30 $\rightarrow$ መስከረም 1 - 29.2)</option>
            <option value="ao">ዕድሜ ብቻ (አንቀጽ 30)</option>
          </select>
        </div>
        <div><label>አቆጣጠር</label><select id="calType"><option value="EC">የኢትዮጵያ (ዓ.ም)</option><option value="GC">G.C</option></select></div>
        <div><label>መደበኛ የጡረታ ዕድሜ</label><input type="number" id="retAge" value="60"></div>
      </div>
      <div id="dobF" class="grid" style="margin-top:9px">
        <div><label>የልደት ዓመት</label><input type="number" id="dY" placeholder="1956"></div>
        <div><label>ወር (1–13 EC / 1–12 GC)</label><input type="number" id="dM" min="1" max="13" placeholder="1-13"></div>
        <div id="dDW"><label>ቀን (1–31)</label><input type="number" id="dD" min="1" max="31" placeholder="1-30"></div>
      </div>
      <div id="dobY" class="grid" style="margin-top:9px;display:none">
        <div><label>የልደት ዓመት ብቻ</label><input type="number" id="dYO" placeholder="1956"></div>
      </div>
      <div id="dobA" class="grid" style="margin-top:9px;display:none">
        <div><label>የተመዘገበው ዕድሜ</label><input type="number" id="rAge" placeholder="28"></div>
        <div><label>ቅጹ የተሞላበት ዓመት</label><input type="number" id="rYr" placeholder="1984"></div>
      </div>
      <button class="btn" onclick="calcDOB()">የልደት ዘመንና መነሻ ቀን አስላ</button>
      <div id="dobOut"></div>
    </div>
  </div>

  <!-- TAB 2 -->
  <div id="t2" class="tc">
    <div class="card">
      <h2>2. የአገልግሎት ዘመን ማስያ (አዋጅ 16–17 / መመሪያ 35–37)</h2>
      <p class="muted">1 ዓመት = 360 ቀን (12×30)። አገልግሎት የሚቆጠረው <strong>15 ዓመት ከሞላበት ቀን ጀምሮ</strong> ነው (መመሪያ 37)።</p>
      <div class="box grid">
        <div><label>የልደት ቀን (15 ዓመት ለማረጋገጥ)</label><input id="srvDob" placeholder="YYYY-MM-DD"></div>
        <div>
          <label>የስንብት ምክንያት</label>
          <select id="sepReason">
            <option value="age">ዕድሜ 60 በመሙላቱ</option>
            <option value="vol">በራሱ ፈቃድ / ሌላ</option>
            <option value="disc">በዲስፕሊን ጉድለት (25 ዓመት ቅድመ-ጡረታን ይከለክላል)</option>
            <option value="inv">በጤና ጉድለት / የሥራ ላይ ጉዳት</option>
            <option value="death">በሞት (ተተኪዎች)</option>
          </select>
        </div>
      </div>
      <div id="srvRows"></div>
      <button class="btn btn-s" onclick="addSrv()">+ የሥራ ቦታ ጨምር</button>
      <button class="btn" onclick="calcSrv()">ጠቅላላ አገልግሎት አስላ</button>
      <div id="srvOut"></div>
    </div>
  </div>

  <!-- TAB 3 -->
  <div id="t3" class="tc">
    <div class="card">
      <h2>3. የ37ኛ ወር እና የ36 ወራት ደመወዝ Excel ሠንጠረዥ</h2>
      <div class="grid">
        <div><label>የ37ኛ ወር መደበኛ ደመወዝ (S₀)</label><input type="number" id="s37" placeholder="ለምሳሌ 10005" oninput="calcSal()"></div>
        <div>
          <label>ፈጣን ሙከራ</label>
          <button class="btn btn-s btn-sm" onclick="loadSample()">ናሙና ሙላ (10005)</button>
          <button class="btn btn-s btn-sm" onclick="clearSal()">አጽዳ</button>
        </div>
        <div><label>ከ3 ዓመት በታች ዳረጎት (አማራጭ - 43.5)</label><input type="number" id="salUnder3" placeholder="ከ3 ዓመት በታች ከሆነ" oninput="calcSal()"></div>
      </div>

      <div class="tbl-wrap">
        <table class="sal-tbl">
          <thead>
            <tr>
              <th>ወር</th>
              <th>1ኛ ዓመት<br><input type="number" id="f1" placeholder="ሁሉን" style="width:75px"> <button class="btn btn-s btn-sm" onclick="fillCol(1)">ሙላ</button></th>
              <th>2ኛ ዓመት<br><input type="number" id="f2" placeholder="ሁሉን" style="width:75px"> <button class="btn btn-s btn-sm" onclick="fillCol(2)">ሙላ</button></th>
              <th>3ኛ ዓመት<br><input type="number" id="f3" placeholder="ሁሉን" style="width:75px"> <button class="btn btn-s btn-sm" onclick="fillCol(3)">ሙላ</button></th>
            </tr>
          </thead>
          <tbody id="salBody"></tbody>
          <tfoot>
            <tr style="background:#f8fafc;font-weight:700"><td>ድምር</td><td id="sum1" class="num">0.00</td><td id="sum2" class="num">0.00</td><td id="sum3" class="num">0.00</td></tr>
            <tr style="background:#f1f5f9;font-weight:700"><td>አማካይ (Av)</td><td id="av1" class="num">0.00</td><td id="av2" class="num">0.00</td><td id="av3" class="num">0.00</td></tr>
          </tfoot>
        </table>
      </div>

      <h3>የ25% ገደብ እና የተወሰደ አማካይ (አዋጅ 20(2))</h3>
      <div class="tbl-wrap">
        <table>
          <thead><tr><th>ዓመት</th><th>Av</th><th>25% ገደብ</th><th>የተወሰደ አማካይ</th></tr></thead>
          <tbody id="capBody"></tbody>
        </table>
      </div>
      <div id="salOut"></div>
    </div>
  </div>

  <!-- TAB 4 -->
  <div id="t4" class="tc">
    <div class="card">
      <h2>4. የጡረታ አበል እና ዳረጎት ውሳኔ ስሌት (አዋጅ 19–45, 52)</h2>
      <div class="grid">
        <div>
          <label>የውሳኔው ዓይነት</label>
          <select id="bType" onchange="togBen()">
            <option value="ret">1. የአገልግሎት (60 / 25 ዓመት) ጡረታ / ዳረጎት</option>
            <option value="inv">2. የጤና ጉድለት ጡረታ / ዳረጎት</option>
            <option value="inj">3. የሥራ ላይ ጉዳት (≥10%)</option>
            <option value="surv">4. የተተኪዎች አበል / ዳረጎት</option>
            <option value="reemp">5. እንደገና የተቀጠረ ጡረተኛ ማሻሻያ (52)</option>
          </select>
        </div>
        <div><label>ዝቅተኛ ወርሃዊ አበል (ብር - አዋጅ 45)</label><input type="number" id="minPen" value="1500"></div>
        <div><label>ግል/ሲቪል አገልግሎት (ዓመት)</label><input type="number" step="0.0001" id="bNorm" value="0"></div>
        <div><label>መከላከያ/ፖሊስ (ዓመት - 1.65%)</label><input type="number" step="0.0001" id="bMil" value="0"></div>
        <div><label>የ36 ወር የተወሰደ አማካይ ደመወዝ</label><input type="number" step="0.01" id="bAvg" value="0"></div>
        <div><label>የመጨረሻ ወር ደመወዝ (ለዳረጎት)</label><input type="number" step="0.01" id="bLast" value="0"></div>
      </div>

      <div id="injBox" class="box" style="display:none;margin-top:9px">
        <h3>የሥራ ላይ ጉዳት መረጃ (አዋጅ 34–38)</h3>
        <div class="grid">
          <div><label>ከጉዳቱ ወር በፊት የነበረ ደመወዝ</label><input type="number" id="injSal" value="0"></div>
          <div><label>የጉዳት መቶኛ (%)</label><input type="number" id="injPct" value="0" min="0" max="100"></div>
          <div><label>የሥራ ብቃት</label><select id="injCap"><option value="unfit">መስራት አይችልም (47%)</option><option value="fit">መስራት ይችላል (ዳረጎት)</option></select></div>
          <div><label>ካሣ/መድን አግኝቷል?</label><select id="injComp"><option value="no">አላገኘም</option><option value="yes">አዎ አግኝቷል (ዳረጎት የለም)</option></select></div>
        </div>
      </div>

      <div id="survBox" class="box" style="display:none;margin-top:9px">
        <h3>የተተኪዎች መረጃ (አዋጅ 39–44 / መመሪያ 24, 41)</h3>
        <div class="grid">
          <div><label>የሟች ሁኔታ</label><select id="survWhy"><option value="p10">አበል ተቀባይ / ≥10 ዓመት</option><option value="inj">በሥራ ላይ ጉዳት (47% መነሻ)</option><option value="u10">&lt;10 ዓመት በሥራ ላይ (ዳረጎት ብቻ)</option></select></div>
          <div><label>ሟች ይወስድ የነበረው አበል (ካለ)</label><input type="number" id="survOldP" value="0"></div>
          <div><label>ሚስት / ባል (50%)</label><select id="survSp"><option value="1">አለ</option><option value="0">የለም</option></select></div>
          <div><label>ልጆች (1 ወላጅ የሞተ - 20%)</label><input type="number" id="survC20" value="0" min="0"></div>
          <div><label>ልጆች (2ቱም ወላጅ የሞቱ - 30%)</label><input type="number" id="survC30" value="0" min="0"></div>
          <div><label>ወላጆች (15% / 20%)</label><input type="number" id="survPar" value="0" min="0" max="2"></div>
        </div>
      </div>

      <div id="reempBox" class="box" style="display:none;margin-top:9px">
        <h3>እንደገና የተቀጠረ ጡረተኛ (አዋጅ 52)</h3>
        <div class="grid">
          <div><label>ቀድሞ ይወስድ የነበረው ወርሃዊ አበል</label><input type="number" id="prevPen" value="0"></div>
          <div><label>60 ዓመት ደርሷል / ጉዳት ደርሷል?</label><select id="reElig"><option value="yes">አዎ</option><option value="no">አይ</option></select></div>
        </div>
      </div>

      <button class="btn" onclick="calcBen()">ውሳኔውን አስላ</button>
      <div id="benOut"></div>
    </div>
  </div>

  <!-- TAB 5 -->
  <div id="t5" class="tc">
    <div class="card">
      <h2>5. ውዝፍ አበል፣ የ5 ዓመት ይርጋ እና ተቀናሽ (አዋጅ 46–51)</h2>
      <div class="grid">
        <div><label>መብቱ የተጀመረበት ቀን</label><input type="date" id="limS"></div>
        <div><label>ጥያቄው የቀረበበት ቀን</label><input type="date" id="limE"></div>
        <div><label>የፍርድ ቤት / ድርጅት መዘግየት (ቀናት - 48(3))</label><input type="number" id="limEx" value="0" min="0"></div>
        <div><label>የውዝፍ ወራት ብዛት</label><input type="number" id="arrMon" value="0" min="0"></div>
        <div><label>ያለአግባብ ክፍያ ዕዳ (1/3 ተቀናሽ - 50.2)</label><input type="number" id="debtAmt" value="0" min="0"></div>
        <div><label>የፍ/ቤት ቀለብ / ግብር ወርሃዊ ተቀናሽ (51)</label><input type="number" id="courtDed" value="0" min="0"></div>
      </div>
      <button class="btn" onclick="calcArr()">ይርጋና ውዝፍ አስላ</button>
      <div id="arrOut"></div>
    </div>
  </div>

  <!-- TAB 6 -->
  <div id="t6" class="tc">
    <div class="card">
      <h2>6. የማስረጃዎች ቼክሊስት (መመሪያ 18–24)</h2>
      <select id="chkSel" onchange="renderChk()">
        <option value="ret">የአገልግሎት ጡረታ / ዳረጎት</option>
        <option value="inv">የጤና ጉድለት</option>
        <option value="inj">የሥራ ላይ ጉዳት</option>
        <option value="surv">የተተኪዎች</option>
        <option value="spec">ልዩ ሁኔታ (አንቀጽ 22)</option>
      </select>
      <div id="chkList" style="margin-top:8px"></div>
    </div>
    <div class="card">
      <h2>የቅሬታና የህይወት ቁጥጥር ቀነ-ገደቦች (መመሪያ 55, 59–71)</h2>
      <div class="tbl-wrap">
        <table>
          <thead><tr><th>ጉዳይ</th><th>አካል</th><th>የጊዜ ገደብ</th></tr></thead>
          <tbody>
            <tr><td>በህይወት መኖር ቁጥጥር</td><td>POESSA (55)</td><td>በየዓመቱ <strong>ሚያዝያ 1 – ግንቦት 30</strong></td></tr>
            <tr><td>1ኛ ቅሬታ</td><td>ቡድን መሪ / ቅርንጫፍ (59)</td><td>በ <strong>1 ዓመት</strong> (ውሳኔ በ2/5 የሥራ ቀን)</td></tr>
            <tr><td>2ኛ ቅሬታ</td><td>ኦፕሬሽን ም/ዋ/ሥ/አ (64)</td><td>በ <strong>5 የሥራ ቀን</strong> (ውሳኔ በ10 ቀን)</td></tr>
            <tr><td>ይግባኝ</td><td>ይግባኝ ሰሚ ጉባኤ (71)</td><td>በ <strong>1 ዓመት</strong> (ለፌ/ጠ/ፍ/ቤት በ30 ቀን)</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- TAB 7 -->
  <div id="t7" class="tc">
    <div class="card no-print">
      <h2>7. ውሳኔ ማስቀመጥ፣ Excel Export እና Backup</h2>
      <button class="btn btn-ok" onclick="saveCase()">💾 መዝገቡን አስቀምጥ (Save)</button>
      <button class="btn" onclick="exportExcel()">📥 Excel (.xls) አውርድ</button>
      <button class="btn btn-s" onclick="exportCSV()">📄 CSV (Mobile Excel)</button>
      <button class="btn btn-a" onclick="buildFinal();window.print()">🖨️ አትም / PDF</button>
    </div>

    <div class="card">
      <h2>ሀ) ለባለመብቱ የሚሰጥ ውሳኔ ማሳወቂያ (መመሪያ 47)</h2>
      <div id="benNotice" class="notice-box">ስሌቱ ሲጠናቀቅ እዚህ ይታያል።</div>
    </div>

    <div class="card">
      <h2>ለ) የባለሙያ የስሌት ማጠቃለያ</h2>
      <div id="officerSheet">-</div>
    </div>

    <div class="card no-print">
      <h2>ሐ) የተቀመጡ መዝገቦች እና የስልክ ↔ ኮምፒውተር Backup</h2>
      <button class="btn btn-s btn-sm" onclick="exportBackup()">📤 Backup አውርድ (.json)</button>
      <label class="btn btn-s btn-sm" style="cursor:pointer;display:inline-flex">📥 Backup ጫን (.json)<input type="file" accept=".json" onchange="importBackup(event)" style="display:none"></label>
      <div class="tbl-wrap" id="savedList" style="margin-top:8px"></div>
    </div>
  </div>
</div>

<script>
const S={cov:'መደበኛ የግል ድርጅት ሠራተኛ',dob:'-',startD:'-',normY:0,milY:0,totY:0,srvTxt:'-',s37:0,y1:Array(12).fill(0),y2:Array(12).fill(0),y3:Array(12).fill(0),av:[0,0,0],cap:[0,0,0],tak:[0,0,0],sum:[0,0,0],avg36:0,lastSal:0,benTitle:'-',monPen:0,grat:0,benNote:'-',arrTot:0,netMon:0,limNote:'-'};
const ecM=["","መስከረም","ጥቅምት","ኅዳር","ታኅሣሥ","ጥር","የካቲት","መጋቢት","ሚያዝያ","ግንቦት","ሰኔ","ሐምሌ","ነሐሴ","ጳጉሜን"];
const gcM=["","Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
const r2=n=>Math.round((n+Number.EPSILON)*100)/100;
const fm=n=>Number(n||0).toLocaleString(undefined,{minimumFractionDigits:2,maximumFractionDigits:2});

function go(id,b){document.querySelectorAll('.tc').forEach(x=>x.classList.remove('active'));document.querySelectorAll('.tb').forEach(x=>x.classList.remove('active'));document.getElementById(id).classList.add('active');b.classList.add('active');if(id==='t7'){buildFinal();renderSaved();}}

function chkCov(){
  const c=document.getElementById('covStatus').value, r=document.getElementById('regStatus').value;
  S.cov=document.getElementById('covStatus').options[document.getElementById('covStatus').selectedIndex].text;
  const ok=(c==='ok'||c==='vol');
  document.getElementById('covOut').innerHTML=ok?
    `<div class="al ${r==='no'?'al-w':'al-ok'}"><strong>ሽፋን፦</strong> ${S.cov} — ይሸፈናል። ${r==='no'?'(መጀመሪያ ምዝገባ ያስፈልጋል)':''}</div>`:
    `<div class="al al-er"><strong>ማስጠንቀቂያ፦</strong> በአዋጁ መሠረት አይሸፈንም / አይታሰብም!</div>`;
}
chkCov();

function togDob(){
  const m=document.getElementById('dobMode').value;
  document.getElementById('dobF').style.display=(m==='full'||m==='my')?'grid':'none';
  document.getElementById('dDW').style.display=m==='full'?'block':'none';
  document.getElementById('dobY').style.display=m==='yo'?'grid':'none';
  document.getElementById('dobA').style.display=m==='ao'?'grid':'none';
}

function calcDOB(){
  const m=document.getElementById('dobMode').value, cal=document.getElementById('calType').value, target=parseInt(document.getElementById('retAge').value)||60;
  const mn=cal==='EC'?ecM:gcM, maxM=cal==='EC'?13:12;
  let by=0, r60='', r55='', rule='', dobISO='';
  if(m==='yo'||m==='ao'){
    by=m==='yo'?parseInt(document.getElementById('dYO').value):(parseInt(document.getElementById('rYr').value)-parseInt(document.getElementById('rAge').value));
    if(!by)return alert('ትክክለኛ ዓመት/ዕድሜ ያስገቡ');
    rule=m==='yo'?'መመሪያ 29.2 (ዓመት ብቻ)':'መመሪያ 30 (ዕድሜ ብቻ)';
    r60=cal==='EC'?`መስከረም 1 ቀን ${by+target+1} ዓ.ም`:`Jan 1, ${by+target+1}`;
    r55=cal==='EC'?`መስከረም 1 ቀን ${by+55+1} ዓ.ም`:`Jan 1, ${by+55+1}`;
    dobISO=`${by}-12-30`;
  }else{
    by=parseInt(document.getElementById('dY').value);
    const mo=parseInt(document.getElementById('dM').value);
    const da=m==='my'?2:parseInt(document.getElementById('dD').value);
    if(!by||!mo||!da)return alert('ቀን፣ ወር እና ዓመት ይሙሉ');
    dobISO=`${by}-${String(mo).padStart(2,'0')}-${String(da).padStart(2,'0')}`;
    if(da===1){
      rule='መመሪያ 29.3 (1ኛ ቀን)';
      r60=`${mn[mo]} 1 ቀን ${by+target} ${cal==='EC'?'ዓ.ም':''}`;
      r55=`${mn[mo]} 1 ቀን ${by+55} ${cal==='EC'?'ዓ.ም':''}`;
    }else{
      rule='መመሪያ 29.4 (ከ2–30)';
      let nm=mo+1, yo=0; if(nm>maxM){nm=1;yo=1;}
      r60=`${mn[nm]} 1 ቀን ${by+target+yo} ${cal==='EC'?'ዓ.ም':''}`;
      r55=`${mn[nm]} 1 ቀን ${by+55+yo} ${cal==='EC'?'ዓ.ም':''}`;
    }
  }
  S.dob=`${dobISO} (${cal})`; S.startD=r60;
  document.getElementById('srvDob').value=dobISO;
  document.getElementById('dobOut').innerHTML=`<div class="al al-ok"><strong>የልደት ዓመት፦</strong> ${by} | <strong>የ${target} ዓመት መነሻ፦</strong> ${r60}<br><strong>የ25 ዓመት (55 ዓመት) መነሻ፦</strong> ${r55} <span class="muted">(${rule})</span></div>`;
}

function addSrv(){
  const d=document.createElement('div'); d.className='box';
  d.innerHTML=`<div class="grid">
    <div><label>ዓይነት</label><select class="st"><option value="n">ግል / ሲቪል (1.25%)</option><option value="m">መከላከያ / ፖሊስ (1.65%)</option></select></div>
    <div><label>ቅጥር (YYYY-MM-DD)</label><input class="ss" placeholder="2002-01-01"></div>
    <div><label>ስንብት (YYYY-MM-DD)</label><input class="se" placeholder="2016-06-30"></div>
    <div><label>የተቋረጡ ቀናት</label><input type="number" class="sd" value="0" min="0"></div>
  </div><div style="text-align:right;margin-top:4px"><button class="btn btn-d" onclick="this.parentElement.parentElement.remove()">አጥፋ</button></div>`;
  document.getElementById('srvRows').appendChild(d);
}
addSrv();

const pYMD=s=>{const p=s.trim().split(/[-\/]/).map(Number);return(p.length===3&&!p.some(isNaN))?{y:p[0],m:p[1],d:p[2]}:null;};
const toD=o=>o.y*360+(o.m-1)*30+o.d;

function calcSrv(){
  const dob=pYMD(document.getElementById('srvDob').value);
  const age15D=dob?(toD({y:dob.y+15,m:dob.m,d:dob.d})-1):0;
  let nd=0, md=0, warn15=false;
  for(let r of document.querySelectorAll('#srvRows .box')){
    const t=r.querySelector('.st').value, s=pYMD(r.querySelector('.ss').value), e=pYMD(r.querySelector('.se').value), ded=parseInt(r.querySelector('.sd').value)||0;
    if(!s||!e)return alert('ቀናትን በ YYYY-MM-DD ያስገቡ');
    let sd=toD(s)-1, ed=toD(e);
    if(age15D && sd<age15D){sd=age15D;warn15=true;}
    const net=Math.max(0,(ed-sd)-ded);
    if(t==='m')md+=net; else nd+=net;
  }
  const td=nd+md, f=x=>`${Math.floor(x/360)} ዓመት፣ ${Math.floor((x%360)/30)} ወር፣ ${x%30} ቀን (${(x/360).toFixed(3)})`;
  S.normY=nd/360; S.milY=md/360; S.totY=td/360; S.srvTxt=f(td);
  document.getElementById('bNorm').value=S.normY.toFixed(4);
  document.getElementById('bMil').value=S.milY.toFixed(4);
  const sep=document.getElementById('sepReason').value;
  let el=S.totY>=25?(sep==='disc'?'≥25 ዓመት (በዲስፕሊን ስለተሰናበተ በ60 ብቻ)':'ለ60 እና ለ55 ዓመት ቅድመ-ጡረታ ብቁ'):(S.totY>=10?'ለአበል ብቁ (≥10 ዓመት)':'ከ10 ዓመት በታች (ዳረጎት)');
  document.getElementById('srvOut').innerHTML=`<div class="al al-ok"><strong>ግል/ሲቪል፦</strong> ${f(nd)}<br><strong>መከላከያ/ፖሊስ፦</strong> ${f(md)}<br><strong>ጠቅላላ፦</strong> ${f(td)}<br><strong>ብቁነት፦</strong> ${el}${warn15?'<br><span style="color:#92400e">ከ15 ዓመት በፊት የነበረው ጊዜ ተቀንሷል።</span>':''}</div>`;
}

(function(){
  let h='';
  for(let i=1;i<=12;i++)h+=`<tr><td>ወር ${i}</td><td><input type="number" class="m1" oninput="calcSal()"></td><td><input type="number" class="m2" oninput="calcSal()"></td><td><input type="number" class="m3" oninput="calcSal()"></td></tr>`;
  document.getElementById('salBody').innerHTML=h;
})();

function fillCol(c){const v=document.getElementById('f'+c).value;document.querySelectorAll('.m'+c).forEach(e=>e.value=v);calcSal();}
function loadSample(){
  document.getElementById('s37').value=10005;
  const c1=document.querySelectorAll('.m1'), c2=document.querySelectorAll('.m2'), c3=document.querySelectorAll('.m3');
  c1[0].value=10005; for(let i=1;i<12;i++)c1[i].value=12006;
  c2[0].value=12006; for(let i=1;i<12;i++)c2[i].value=15367.68;
  for(let i=0;i<12;i++)c3[i].value=15367.68;
  calcSal();
}
function clearSal(){document.getElementById('s37').value='';document.getElementById('salUnder3').value='';document.querySelectorAll('.m1,.m2,.m3').forEach(e=>e.value='');calcSal();}

function calcSal(){
  const u3=parseFloat(document.getElementById('salUnder3').value);
  if(u3>0){S.avg36=u3;S.lastSal=u3;document.getElementById('bAvg').value=u3;document.getElementById('bLast').value=u3;document.getElementById('salOut').innerHTML=`<div class="al al-in">ከ3 ዓመት በታች: <strong>${fm(u3)} ብር</strong></div>`;return;}
  const s37=parseFloat(document.getElementById('s37').value)||0;
  const ga=c=>Array.from(document.querySelectorAll('.'+c)).map(e=>parseFloat(e.value)||0);
  S.y1=ga('m1');S.y2=ga('m2');S.y3=ga('m3');S.s37=s37;
  const sm=a=>a.reduce((x,y)=>x+y,0);
  S.sum=[r2(sm(S.y1)),r2(sm(S.y2)),r2(sm(S.y3))];
  S.av=[r2(S.sum[0]/12),r2(S.sum[1]/12),r2(S.sum[2]/12)];
  const c1=r2(s37*1.25),t1=Math.min(S.av[0],c1),c2=r2(t1*1.25),t2=Math.min(S.av[1],c2),c3=r2(t2*1.25),t3=Math.min(S.av[2],c3);
  S.cap=[c1,c2,c3];S.tak=[t1,t2,t3];S.avg36=r2((t1+t2+t3)/3);S.lastSal=Math.min(S.y3[11]||t3,c3);
  [1,2,3].forEach(k=>{document.getElementById('sum'+k).innerText=fm(S.sum[k-1]);document.getElementById('av'+k).innerText=fm(S.av[k-1]);});
  document.getElementById('capBody').innerHTML=`
    <tr><td>1ኛ ዓመት</td><td class="num">${fm(S.av[0])}</td><td class="num">${fm(c1)}</td><td class="num"><strong>${fm(t1)}</strong></td></tr>
    <tr><td>2ኛ ዓመት</td><td class="num">${fm(S.av[1])}</td><td class="num">${fm(c2)}</td><td class="num"><strong>${fm(t2)}</strong></td></tr>
    <tr><td>3ኛ ዓመት</td><td class="num">${fm(S.av[2])}</td><td class="num">${fm(c3)}</td><td class="num"><strong>${fm(t3)}</strong></td></tr>
    <tr style="background:#d1fae5;font-weight:700"><td colspan="3">የ36 ወር የተወሰደ አማካይ ደመወዝ</td><td class="num">${fm(S.avg36)} ብር</td></tr>`;
  document.getElementById('bAvg').value=S.avg36;document.getElementById('bLast').value=S.lastSal;
  document.getElementById('salOut').innerHTML=`<div class="al al-ok"><strong>36 ወር አማካይ፦</strong> ${fm(S.avg36)} ብር | <strong>የመጨረሻ ወር (ዳረጎት)፦</strong> ${fm(S.lastSal)} ብር</div>`;
}

function togBen(){
  const t=document.getElementById('bType').value;
  document.getElementById('injBox').style.display=t==='inj'?'block':'none';
  document.getElementById('survBox').style.display=t==='surv'?'block':'none';
  document.getElementById('reempBox').style.display=t==='reemp'?'block':'none';
}

function pctF(ny,my){
  const tot=ny+my;if(tot<10)return{pct:0,txt:'<10 ዓመት'};
  let exN=ny>=10?ny-10:0,exM=ny>=10?my:my-(10-ny),raw=30+(exN*1.25)+(exM*1.65),cap=Math.min(raw,70);
  return{pct:cap,txt:`30% + (${exN.toFixed(2)}×1.25%) + (${exM.toFixed(2)}×1.65%) = ${cap.toFixed(2)}%`};
}

function calcBen(){
  const t=document.getElementById('bType').value,minP=parseFloat(document.getElementById('minPen').value)||0;
  const ny=parseFloat(document.getElementById('bNorm').value)||0,my=parseFloat(document.getElementById('bMil').value)||0;
  const avg=parseFloat(document.getElementById('bAvg').value)||0,last=parseFloat(document.getElementById('bLast').value)||avg,tot=ny+my;
  let out='';S.monPen=0;S.grat=0;
  if(t==='ret'||t==='inv'){
    if(tot>=10){
      const r=pctF(ny,my);let p=r2(avg*(r.pct/100)),fl=false;if(p<minP){p=minP;fl=true;}
      S.monPen=p;S.benTitle=t==='ret'?'የአገልግሎት ጡረታ አበል':'የጤና ጉድለት ጡረታ አበል';S.benNote=r.txt+(fl?' (ዝቅተኛ ወለል)':'');
      out=`<div class="al al-ok"><strong>${S.benTitle}፦ ${fm(p)} ብር/ወር</strong><br>${S.benNote}</div>`;
    }else{
      const g=r2(tot*1.25*last);S.grat=g;S.benTitle=t==='ret'?'የአገልግሎት ዳረጎት':'የጤና ጉድለት ዳረጎት';S.benNote=`${tot.toFixed(3)}×1.25×${fm(last)}`;
      out=`<div class="al al-in"><strong>${S.benTitle}፦ ${fm(g)} ብር</strong><br>${S.benNote}</div>`;
    }
  }else if(t==='inj'){
    const isal=parseFloat(document.getElementById('injSal').value)||0,ipct=parseFloat(document.getElementById('injPct').value)||0;
    const cap=document.getElementById('injCap').value,comp=document.getElementById('injComp').value;
    if(ipct<10){S.benTitle='ጉዳት (<10%)';S.benNote='አይከፈልም (34)';out=`<div class="al al-er">ከ10% በታች ክፍያ የለውም።</div>`;}
    else if(cap==='unfit'){
      const ip=r2(isal*0.47),sp=tot>=10?r2(avg*(pctF(ny,my).pct/100)):0,fin=Math.max(ip,sp,minP);
      S.monPen=fin;S.benTitle='የሥራ ላይ ጉዳት ጡረታ';S.benNote=sp>ip?'የአገልግሎት ስለበለጠ (36(2))':'47% (36(1))';
      out=`<div class="al al-ok"><strong>ወርሃዊ አበል፦ ${fm(fin)} ብር</strong> (47%=${fm(ip)} | አገልግሎት=${fm(sp)})</div>`;
    }else{
      if(comp==='yes'){S.benTitle='የጉዳት ዳረጎት';S.benNote='ካሣ ስላገኘ አይከፈልም (37(2))';out=`<div class="al al-er">${S.benNote}</div>`;}
      else{const g=r2(isal*0.47*60*(ipct/100));S.grat=g;S.benTitle='የጉዳት ዳረጎት';S.benNote=`${fm(isal)}×47%×60×${ipct}%`;out=`<div class="al al-in"><strong>የጉዳት ዳረጎት፦ ${fm(g)} ብር</strong></div>`;}
    }
  }else if(t==='surv'){
    const why=document.getElementById('survWhy').value,oldP=parseFloat(document.getElementById('survOldP').value)||0;
    const sp=parseInt(document.getElementById('survSp').value),c20=parseInt(document.getElementById('survC20').value)||0,c30=parseInt(document.getElementById('survC30').value)||0,par=parseInt(document.getElementById('survPar').value)||0;
    let base=0,isG=(why==='u10');
    if(isG)base=r2(tot*1.25*last);else if(oldP>0)base=oldP;else if(why==='inj')base=Math.max(r2(avg*0.47),tot>=10?r2(avg*(pctF(ny,my).pct/100)):0,minP);else base=Math.max(r2(avg*(pctF(ny,my).pct/100)),minP);
    const pSp=sp?50:0,pC20=c20*20,pC30=c30*30,pParE=(!isG&&par>0)?((!sp&&c20===0&&c30===0)?20:15):0,rawP=pSp+pC20+pC30+(par*pParE),fac=rawP>100?(100/rawP):1,tp=r2(base*(Math.min(rawP,100)/100));
    if(isG)S.grat=tp;else S.monPen=tp;
    S.benTitle=`የተተኪዎች ${isG?'ዳረጎት':'ጡረታ'}`;S.benNote=`መነሻ ${fm(base)} | ድምር ${rawP}%${rawP>100?' (Pro-rata 100%)':''}`;
    out=`<div class="al al-ok"><strong>${S.benTitle}፦ ${fm(tp)} ብር</strong> (${S.benNote})</div>`;
  }else if(t==='reemp'){
    const prev=parseFloat(document.getElementById('prevPen').value)||0,ok=document.getElementById('reElig').value==='yes';
    const np=Math.max(r2(avg*(pctF(ny,my).pct/100)),minP),fin=(ok&&np>prev)?np:prev;
    S.monPen=fin;S.benTitle='እንደገና የተቀጠረ ማሻሻያ';S.benNote=ok?(np>prev?'ተሻሽሏል':'ቀድሞው ይቀጥላል'):'በ60 ዓመት ይታያል';
    out=`<div class="al al-ok"><strong>ወርሃዊ አበል፦ ${fm(fin)} ብር</strong></div>`;
  }
  S.netMon=S.monPen;
  document.getElementById('benOut').innerHTML=out;
}

function calcArr(){
  const s=document.getElementById('limS').value,e=document.getElementById('limE').value,ex=parseInt(document.getElementById('limEx').value)||0;
  const mon=parseInt(document.getElementById('arrMon').value)||0,debt=parseFloat(document.getElementById('debtAmt').value)||0,cDed=parseFloat(document.getElementById('courtDed').value)||0;
  let lm='ቀናት አልተሞሉም';
  if(s&&e){const net=Math.floor((new Date(e)-new Date(s))/86400000)-ex;lm=`የተጣራ ${net} ቀናት (${(net/365.25).toFixed(2)} ዓመት) $\\rightarrow$ ${net>1826?'በ5 ዓመት ይርጋ ይታገዳል!':'በይርጋ ጊዜ ውስጥ ነው'}`;}
  const ga=r2(mon*S.monPen),td=debt>0?r2(S.monPen/3):0,nm=Math.max(0,r2(S.monPen-td-cDed));
  S.arrTot=ga;S.netMon=nm;S.limNote=lm;
  document.getElementById('arrOut').innerHTML=`<div class="al al-in"><strong>ይርጋ፦</strong> ${lm}<br><strong>ውዝፍ (${mon} ወር)፦</strong> ${fm(ga)} ብር | <strong>1/3 ዕዳ፦</strong> ${fm(td)} | <strong>የተጣራ ወርሃዊ፦</strong> <strong>${fm(nm)} ብር</strong></div>`;
}

const chks={
  ret:["በአሠሪው የተሞላ የአበል መጠየቂያ ቅጽ","የቅጥር እና የስንብት ደብዳቤ","በመጀመሪያ ቅጥር የተሞላ የልደት መመዝገቢያ","የ36 ወራት ደመወዝ እና የመዋጮ ማረጋገጫ","25 ዓመት ከሆነ፡ በዲሲፕሊን አለመሰናበቱን ማረጋገጫ"],
  inv:["መጠየቂያ ቅጽ እና ስንብት","መስራት አለመቻሉን የሚያረጋግጥ የሕክምና ቦርድ ውሳኔ","የ36 ወር/መጨረሻ ደመወዝ እና አገልግሎት"],
  inj:["በ30 ቀን የቀረበ የአደጋ ማሳወቂያ ቅጽ","≥10% ጉዳት የሕክምና ቦርድ ውሳኔ","ከጉዳቱ ወር በፊት ደመወዝ እና የፖሊስ ሪፖርት","ለዳረጎት፡ ካሣ/መድን አለማግኘቱን ማረጋገጫ"],
  surv:["የሞት ሰርተፍኬት","የጋብቻ ሰርተፍኬት (በህይወት እያለ የተመዘገበ)","የልጆች ልደት ሰርተፍኬት (<18 / <21 አካል ጉዳተኛ)","የወላጆች የፍ/ቤት የድጋፍ ማረጋገጫ"],
  spec:["ሁለቱም ዓይን ማየት የተሳናቸው / ሽባ / አዕምሮ ህመም (በአካል ታይቶ በአፋጣኝ መወሰን)"]
};
function renderChk(){document.getElementById('chkList').innerHTML=(chks[document.getElementById('chkSel').value]||[]).map(t=>`<label class="chk"><input type="checkbox"><span>${t}</span></label>`).join('');}
renderChk();

function buildFinal(){
  const nm=document.getElementById('benName').value||'-',id=document.getElementById('benId').value||'-',org=document.getElementById('orgName').value||'-';
  const pay=S.grat>0?`${fm(S.grat)} ብር (ዳረጎት)`:`${fm(S.netMon)} ብር / ወር`;
  document.getElementById('benNotice').innerHTML=`
    <div style="text-align:center;font-weight:700;color:var(--p);margin-bottom:6px">POESSA - የጡረታ አበል ውሳኔ ማሳወቂያ</div>
    <table>
      <tr><th>ስም / መለያ</th><td>${nm} (${id})</td><th>ድርጅት</th><td>${org}</td></tr>
      <tr><th>አበል ዓይነት</th><td><strong>${S.benTitle}</strong></td><th>መነሻ ቀን</th><td><strong>${S.startD}</strong></td></tr>
      <tr><th>አገልግሎት</th><td>${S.srvTxt}</td><th>የተወሰነው ክፍያ</th><td><strong style="color:var(--ok)">${pay}</strong> ${S.arrTot>0?`| ውዝፍ: ${fm(S.arrTot)}`:''}</td></tr>
    </table>
    <p class="muted" style="margin-top:6px">ቅሬታ ካለ በ1 ዓመት ውስጥ ያቅርቡ (መመሪያ 59)። በየዓመቱ ሚያዝያ 1 – ግንቦት 30 በህይወት መኖርዎን ያረጋግጡ (55)።</p>`;
  document.getElementById('officerSheet').innerHTML=`<p><strong>1. ልደት:</strong> ${S.dob} | <strong>2. አገልግሎት:</strong> ${S.srvTxt}<br><strong>3. ደመወዝ (S₃₇=${fm(S.s37)}):</strong> Av=[${S.av.map(fm).join(', ')}] | የተወሰደ=[${S.tak.map(fm).join(', ')}] | <strong>36ወር አማካይ=${fm(S.avg36)}</strong><br><strong>4. ውሳኔ:</strong> ${S.benTitle} (${S.benNote}) | <strong>5. ይርጋ/ውዝፍ:</strong> ${S.limNote}</p>`;
}

const STORE='poessa_cases_v2';
function saveCase(){
  buildFinal();
  const list=JSON.parse(localStorage.getItem(STORE)||'[]');
  list.unshift({ts:new Date().toLocaleString(),benName:document.getElementById('benName').value||'-',benId:document.getElementById('benId').value||'-',orgName:document.getElementById('orgName').value||'-',S:{...S}});
  localStorage.setItem(STORE,JSON.stringify(list));
  renderSaved();
  alert('መዝገቡ በተሳካ ሁኔታ ተቀምጧል!');
}

function renderSaved(){
  const list=JSON.parse(localStorage.getItem(STORE)||'[]');
  if(!list.length){document.getElementById('savedList').innerHTML='<p class="muted">እስካሁን የተቀመጠ መዝገብ የለም።</p>';return;}
  document.getElementById('savedList').innerHTML=`<table><thead><tr><th>ቀን</th><th>ስም / መለያ</th><th>ውሳኔ</th><th>መጠን</th><th>ድርጊት</th></tr></thead><tbody>${list.map((c,i)=>`<tr><td>${c.ts}</td><td>${c.benName} (${c.benId})</td><td>${c.S.benTitle}</td><td class="num">${c.S.grat>0?fm(c.S.grat):fm(c.S.netMon)}</td><td><button class="btn btn-s btn-sm" onclick="loadCase(${i})">ጫን</button> <button class="btn btn-d" onclick="delCase(${i})">አጥፋ</button></td></tr>`).join('')}</tbody></table>`;
}

function loadCase(i){
  const c=JSON.parse(localStorage.getItem(STORE)||'[]')[i]; if(!c)return;
  Object.assign(S,c.S);
  document.getElementById('benName').value=c.benName;document.getElementById('benId').value=c.benId;document.getElementById('orgName').value=c.orgName;
  document.getElementById('s37').value=S.s37;
  const c1=document.querySelectorAll('.m1'),c2=document.querySelectorAll('.m2'),c3=document.querySelectorAll('.m3');
  for(let k=0;k<12;k++){c1[k].value=S.y1[k]||0;c2[k].value=S.y2[k]||0;c3[k].value=S.y3[k]||0;}
  calcSal();
  document.getElementById('bNorm').value=S.normY;document.getElementById('bMil').value=S.milY;
  buildFinal(); alert('መዝገቡ ተጭኗል!');
}

function delCase(i){const l=JSON.parse(localStorage.getItem(STORE)||'[]');l.splice(i,1);localStorage.setItem(STORE,JSON.stringify(l));renderSaved();}

function exportBackup(){
  const data=localStorage.getItem(STORE)||'[]';
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type:'application/json'}));
  a.download='POESSA_Backup.json';a.click();
}
function importBackup(ev){
  const f=ev.target.files[0];if(!f)return;
  const r=new FileReader();r.onload=e=>{localStorage.setItem(STORE,e.target.result);renderSaved();alert('Backup ተጭኗል!');};r.readAsText(f);
}

function exportExcel(){
  buildFinal();
  let rows='';for(let i=0;i<12;i++)rows+=`<tr><td>ወር ${i+1}</td><td>${S.y1[i]||0}</td><td>${S.y2[i]||0}</td><td>${S.y3[i]||0}</td></tr>`;
  const h=`<html xmlns:x="urn:schemas-microsoft-com:office:excel"><head><meta charset="UTF-8"></head><body>
    <h3>POESSA የጡረታ አበል ውሳኔ ቅጽ</h3>
    <table border="1"><tr><th>ስም</th><td>${document.getElementById('benName').value||'-'}</td><th>መለያ</th><td>${document.getElementById('benId').value||'-'}</td></tr><tr><th>S37</th><td>${S.s37}</td><th>መነሻ ቀን</th><td>${S.startD}</td></tr><tr><th>አገልግሎት</th><td colspan="3">${S.srvTxt}</td></tr></table><br>
    <table border="1"><tr><th>ወር</th><th>1ኛ ዓመት</th><th>2ኛ ዓመት</th><th>3ኛ ዓመት</th></tr>${rows}<tr><td><b>ድምር</b></td><td><b>${S.sum[0]}</b></td><td><b>${S.sum[1]}</b></td><td><b>${S.sum[2]}</b></td></tr><tr><td><b>Av</b></td><td><b>${S.av[0]}</b></td><td><b>${S.av[1]}</b></td><td><b>${S.av[2]}</b></td></tr></table><br>
    <table border="1"><tr><th>${S.s37}</th><th>Av</th><th>25%</th><th>የተወሰደ አማካይ</th></tr><tr><td>1ኛ ዓመት</td><td>${S.av[0]}</td><td>${S.cap[0]}</td><td>${S.tak[0]}</td></tr><tr><td>2ኛ ዓመት</td><td>${S.av[1]}</td><td>${S.cap[1]}</td><td>${S.tak[1]}</td></tr><tr><td>3ኛ ዓመት</td><td>${S.av[2]}</td><td>${S.cap[2]}</td><td>${S.tak[2]}</td></tr><tr><td colspan="3"><b>36 ወር አማካይ</b></td><td><b>${S.avg36}</b></td></tr></table><br>
    <table border="1"><tr><th>ውሳኔ</th><td>${S.benTitle}</td></tr><tr><th>ማብራሪያ</th><td>${S.benNote}</td></tr><tr><th>ወርሃዊ አበል</th><td>${S.monPen}</td></tr><tr><th>ዳረጎት</th><td>${S.grat}</td></tr><tr><th>ውዝፍ</th><td>${S.arrTot}</td></tr><tr><th>የተጣራ ወርሃዊ</th><td>${S.netMon}</td></tr></table></body></html>`;
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob(['\uFEFF'+h],{type:'application/vnd.ms-excel;charset=utf-8'}));
  a.download=`POESSA_${document.getElementById('benId').value||'Decision'}.xls`;a.click();
}

function exportCSV(){
  buildFinal();
  let csv='POESSA የጡረታ ውሳኔ\n';
  csv+=`ስም,${document.getElementById('benName').value||'-'},መለያ,${document.getElementById('benId').value||'-'}\n`;
  csv+=`አገልግሎት,"${S.srvTxt}",መነሻ ቀን,"${S.startD}"\n\n`;
  csv+='ወር,1ኛ ዓመት,2ኛ ዓመት,3ኛ ዓመት\n';
  for(let i=0;i<12;i++)csv+=`ወር ${i+1},${S.y1[i]||0},${S.y2[i]||0},${S.y3[i]||0}\n`;
  csv+=`ድምር,${S.sum[0]},${S.sum[1]},${S.sum[2]}\nአማካይ (Av),${S.av[0]},${S.av[1]},${S.av[2]}\n\n`;
  csv+=`S37=${S.s37},Av,25%,የተወሰደ አማካይ\n1ኛ ዓመት,${S.av[0]},${S.cap[0]},${S.tak[0]}\n2ኛ ዓመት,${S.av[1]},${S.cap[1]},${S.tak[1]}\n3ኛ ዓመት,${S.av[2]},${S.cap[2]},${S.tak[2]}\n`;
  csv+=`36 ወር አማካይ,,,${S.avg36}\n\nውሳኔ,${S.benTitle}\nወርሃዊ አበል,${S.monPen}\nዳረጎት,${S.grat}\nውዝፍ,${S.arrTot}\nየተጣራ ወርሃዊ,${S.netMon}\n`;
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob(['\uFEFF'+csv],{type:'text/csv;charset=utf-8'}));
  a.download=`POESSA_${document.getElementById('benId').value||'Decision'}.csv`;a.click();
}
</script>
</body>
</html>
