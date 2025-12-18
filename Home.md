<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Calculadora de Importação China → Brasil (2025)</title>
  <style>
    :root{--bg:#0b1220;--card:#121b2e;--muted:#9fb0d0;--text:#eaf1ff;--accent:#4ea1ff;--ok:#2fe6a6;--warn:#ffcc66;--bad:#ff6b6b;}
    *{box-sizing:border-box;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;}
    body{margin:0;background:linear-gradient(180deg,#070c16, #0b1220 30%, #070c16);color:var(--text);}
    header{padding:28px 16px;max-width:1100px;margin:0 auto;}
    h1{margin:0 0 6px;font-size:24px;}
    p{margin:0;color:var(--muted);}
    main{max-width:1100px;margin:0 auto;padding:0 16px 28px;display:grid;grid-template-columns:1.1fr 0.9fr;gap:14px;}
    @media (max-width: 980px){main{grid-template-columns:1fr;}}
    .card{background:rgba(18,27,46,0.92);border:1px solid rgba(78,161,255,0.15);border-radius:18px;padding:16px;box-shadow:0 10px 30px rgba(0,0,0,0.35);}
    .card h2{margin:0 0 10px;font-size:16px;}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
    @media (max-width: 560px){.grid{grid-template-columns:1fr;}}
    label{display:block;font-size:12px;color:var(--muted);margin:0 0 6px;}
    input, select{width:100%;padding:10px 10px;border-radius:12px;border:1px solid rgba(159,176,208,0.22);background:#0b1326;color:var(--text);outline:none;}
    input:focus, select:focus{border-color:rgba(78,161,255,0.7);box-shadow:0 0 0 3px rgba(78,161,255,0.15);}
    .row{display:flex;gap:10px;flex-wrap:wrap;align-items:end;}
    .row > div{flex:1;min-width:200px;}
    .btnrow{display:flex;gap:10px;flex-wrap:wrap;margin-top:12px;}
    button{cursor:pointer;border:0;border-radius:12px;padding:10px 12px;background:var(--accent);color:#061025;font-weight:700;}
    button.secondary{background:transparent;border:1px solid rgba(159,176,208,0.22);color:var(--text);}
    .note{font-size:12px;color:var(--muted);line-height:1.35;margin-top:10px;}
    .kpis{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
    @media (max-width: 560px){.kpis{grid-template-columns:1fr;}}
    .kpi{padding:12px;border-radius:14px;border:1px solid rgba(159,176,208,0.18);background:rgba(11,19,38,0.85);}
    .kpi .v{font-size:18px;font-weight:800;margin-top:4px;}
    .mono{font-variant-numeric:tabular-nums;}
    table{width:100%;border-collapse:collapse;margin-top:10px;}
    th,td{padding:10px 8px;border-bottom:1px solid rgba(159,176,208,0.12);text-align:left;font-size:13px;}
    th{color:var(--muted);font-weight:700;}
    .pill{display:inline-block;padding:2px 10px;border-radius:999px;background:rgba(78,161,255,0.15);border:1px solid rgba(78,161,255,0.2);font-size:12px;color:var(--text);}
    .small{font-size:12px;color:var(--muted);}
    .ok{color:var(--ok);} .warn{color:var(--warn);} .bad{color:var(--bad);}
    .footer{max-width:1100px;margin:0 auto;padding:0 16px 26px;color:var(--muted);font-size:12px;}
    .toggle{display:flex;gap:10px;align-items:center;margin-top:8px;}
    .toggle input{width:auto;}
    .hr{height:1px;background:rgba(159,176,208,0.12);margin:12px 0;}
    .hint{font-size:12px;color:var(--muted);margin-top:6px;}
  </style>
</head>
<body>
  <header>
    <h1>Calculadora de Importação China → Brasil (2025) • Entrada em CNY</h1>
    <p>Simula <span class="pill">CIF</span>, impostos (II, IPI, PIS/COFINS, ICMS), AFRMM (se marítimo) e custos usuais (capatazia/THC, armazenagem, despacho, Siscomex etc.).</p>
  </header>

  <main>
    <section class="card">
      <h2>0) Quantidade e preço</h2>
      <div class="grid">
        <div>
          <label>Valor unitário do item (CNY)</label>
          <input id="unitCny" type="number" step="0.01" value="10" />
        </div>
        <div>
          <label>Quantidade (unidades)</label>
          <input id="qty" type="number" step="1" value="1000" />
        </div>
        <div>
          <label>Valor total da mercadoria (CNY) (unitário × quantidade)</label>
          <input id="itemCny" type="number" step="0.01" value="10000" readonly />
          <div class="hint">O total é recalculado automaticamente ao mudar unitário/quantidade.</div>
        </div>
        <div>
          <label>Mês do pedido</label>
          <input id="orderMonth" type="month" />
          <div class="hint">A calculadora assume o pedido no dia 1º do mês selecionado.</div>
        </div>
        <div>
          <label>Prazo estimado até recebimento no Brasil (dias)</label>
          <input id="leadDays" type="number" step="1" value="60" />
          <div class="hint">Você pediu para considerar 60 dias. Ajuste se necessário.</div>
        </div>
        <div>
          <label>Prazo mercado (referência)</label>
          <select id="marketPace">
            <option value="sea">Marítimo (≈ 30–50 dias + alfândega)</option>
            <option value="air">Aéreo (≈ 4–8 dias + alfândega)</option>
          </select>
        </div>
      </div>

      <div class="hr"></div>

      <h2>1) Produto, câmbio e frete</h2>
      <div class="grid">
        <div>
          <label>(Calculado acima) Valor total da mercadoria (CNY)</label>
          <input id="itemCny__shadow" type="number" step="0.01" value="10000" disabled />
          <div class="hint">Este campo é apenas visual; o valor usado no cálculo vem de “Quantidade e preço”.</div>
        </div>
        <div>
          <label>Frete interno / coleta na China (CNY)</label>
          <input id="chinaLocalCny" type="number" step="0.01" value="0" />
        </div>
        <div>
          <label>Câmbio CNY → USD (ex.: 0,14)</label>
          <input id="fxCnyUsd" type="number" step="0.0001" value="0.14" />
          <div class="hint">Dica: se 1 CNY = 0,14 USD, use 0,14.</div>
        </div>
        <div>
          <label>Câmbio USD → BRL (ex.: 5,10)</label>
          <input id="fxUsdBrl" type="number" step="0.0001" value="5.10" />
        </div>
        <div>
          <label>Modal</label>
          <select id="modal">
            <option value="sea">Marítimo</option>
            <option value="air">Aéreo</option>
          </select>
        </div>
        <div>
          <label>Incoterm (informativo)</label>
          <select id="incoterm">
            <option>FOB</option>
            <option>CIF</option>
            <option>EXW</option>
            <option>DDP</option>
          </select>
        </div>
        <div>
          <label>Frete internacional (USD)</label>
          <input id="freightUsd" type="number" step="0.01" value="800" />
        </div>
        <div>
          <label>Seguro (% sobre mercadoria+frete)</label>
          <input id="insurancePct" type="number" step="0.01" value="0.5" />
        </div>
      </div>

      <div class="hr"></div>

      <h2>2) Alíquotas e parâmetros fiscais</h2>
      <div class="grid">
        <div>
          <label>II (Imposto de Importação) % (depende do NCM)</label>
          <input id="iiPct" type="number" step="0.01" value="20" />
        </div>
        <div>
          <label>IPI % (depende do NCM/Tipi)</label>
          <input id="ipiPct" type="number" step="0.01" value="5" />
        </div>
        <div>
          <label>PIS-Importação % (padrão bens: 2,10%)</label>
          <input id="pisPct" type="number" step="0.01" value="2.10" />
        </div>
        <div>
          <label>COFINS-Importação % (padrão bens: 9,65%)</label>
          <input id="cofinsPct" type="number" step="0.01" value="9.65" />
        </div>
        <div>
          <label>ICMS % (estado de destino)</label>
          <input id="icmsPct" type="number" step="0.01" value="18" />
        </div>
        <div>
          <label>AFRMM % (apenas marítimo; ajuste conforme caso)</label>
          <select id="afrmmPct">
            <option value="8">8%</option>
            <option value="25">25%</option>
            <option value="0">Isento / N/A</option>
          </select>
        </div>
      </div>

      <div class="toggle">
        <input id="icmsPorDentro" type="checkbox" checked />
        <label for="icmsPorDentro" style="margin:0">Calcular ICMS “por dentro” (recomendado)</label>
      </div>

      <div class="hr"></div>

      <h2>3) Custos no Brasil (editáveis)</h2>
      <div class="grid">
        <div>
          <label>Taxa Siscomex (BRL)</label>
          <input id="siscomexBrl" type="number" step="0.01" value="185" />
          <div class="hint">Se tiver várias adições, some aqui o total.</div>
        </div>
        <div>
          <label>Despachante + taxas administrativas (BRL)</label>
          <input id="despachoBrl" type="number" step="0.01" value="1500" />
        </div>
        <div>
          <label>Capatazia / THC / terminal (BRL)</label>
          <input id="capataziaBrl" type="number" step="0.01" value="1200" />
        </div>
        <div>
          <label>Armazenagem (BRL)</label>
          <input id="armazenagemBrl" type="number" step="0.01" value="800" />
        </div>
        <div>
          <label>Transporte interno / last mile no Brasil (BRL)</label>
          <input id="lastMileBrl" type="number" step="0.01" value="600" />
        </div>
        <div>
          <label>Outros custos (BRL)</label>
          <input id="outrosBrl" type="number" step="0.01" value="0" />
        </div>
      </div>

      <div class="btnrow">
        <button id="calcBtn">Calcular</button>
        <button id="resetBtn" class="secondary">Reset (exemplo)</button>
        <button id="shareBtn" class="secondary">Gerar link com parâmetros</button>
      </div>

      <div class="note">
        <b>Atenção:</b> esta calculadora é uma simulação prática. Alíquotas de II/IPI variam por NCM; custos de capatazia/armazenagem variam por porto/terminal e volume; regimes especiais podem alterar o resultado.
      </div>
    </section>

    <aside class="card">
      <h2>Resultado</h2>
      <div class="kpis">
        <div class="kpi">
          <div class="small">CIF (USD)</div>
          <div id="kpiCifUsd" class="v mono">—</div>
        </div>
        <div class="kpi">
          <div class="small">CIF (BRL)</div>
          <div id="kpiCifBrl" class="v mono">—</div>
        </div>
        <div class="kpi">
          <div class="small">Tributos (BRL)</div>
          <div id="kpiTributos" class="v mono">—</div>
        </div>
        <div class="kpi">
          <div class="small">Custo total “landed” (BRL)</div>
          <div id="kpiTotal" class="v mono">—</div>
        </div>
      </div>

      <div class="hr"></div>

      <div class="row" style="align-items:center;gap:8px;">
        <button id="tabBreakdown" class="secondary" style="padding:8px 10px;">Detalhamento</button>
        <button id="tabPricing" class="secondary" style="padding:8px 10px;">Precificação (Markup)</button>
        <button id="tabTimeline" class="secondary" style="padding:8px 10px;">Prazo / Recebimento</button>
      </div>

      <div id="panelBreakdown" style="margin-top:8px;">
        <table>
          <thead>
            <tr><th>Item</th><th class="mono">Valor</th></tr>
          </thead>
          <tbody id="breakdown"></tbody>
        </table>
      </div>

      <div id="panelPricing" style="display:none;margin-top:8px;">
        <div class="grid">
          <div>
            <label>Markup mínimo % (>= 80%)</label>
            <input id="markupMin" type="number" step="1" value="80" />
          </div>
          <div>
            <label>Markup máximo % (<= 120%)</label>
            <input id="markupMax" type="number" step="1" value="120" />
          </div>
        </div>
        <table>
          <thead>
            <tr><th>Item</th><th class="mono">Valor</th></tr>
          </thead>
          <tbody id="pricing"></tbody>
        </table>
        <div class="note">Markup aqui é aplicado sobre o <b>custo landed por unidade</b>. Ajuste para incluir margem, taxas de plataforma e impostos de venda (se aplicável).</div>
      </div>

      <div id="panelTimeline" style="display:none;margin-top:8px;">
        <table>
          <thead>
            <tr><th>Etapa</th><th class="mono">Estimativa</th></tr>
          </thead>
          <tbody id="timeline"></tbody>
        </table>
        <div class="note" id="timelineNote"></div>
      </div>

      <div class="note" id="warnings"></div>
    </aside>
  </main>

  <div class="footer">
    <div><b>Como publicar online:</b> salve este arquivo como <span class="mono">index.html</span> e suba no <b>GitHub Pages</b>, <b>Netlify</b> ou <b>Vercel</b>. Ele é 100% front-end (sem servidor).</div>
  </div>

  <script>
    const $ = (id) => document.getElementById(id);

    function fmtBRL(x){
      if (!isFinite(x)) return '—';
      return x.toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
    }
    function fmtUSD(x){
      if (!isFinite(x)) return '—';
      return x.toLocaleString('en-US',{style:'currency',currency:'USD'});
    }

    function n(v){
      const x = Number(v);
      return isFinite(x) ? x : 0;
    }

    function clamp(x, lo, hi){
      return Math.min(hi, Math.max(lo, x));
    }

    function calc(){
      // Quantidade e preço
      const unitCny = n($('unitCny')?.value);
      const qty = Math.max(0, Math.floor(n($('qty')?.value)));
      const totalGoodsCny = unitCny * qty;

      // Mantém total sincronizado (fonte de verdade)
      if ($('itemCny')) {
        const cur = n($('itemCny').value);
        if (Math.abs(cur - totalGoodsCny) > 0.005) $('itemCny').value = totalGoodsCny.toFixed(2);
      }
      if ($('itemCny__shadow')) $('itemCny__shadow').value = totalGoodsCny.toFixed(2);

      // Produto, câmbio e frete
      const itemCny = totalGoodsCny;
      const chinaLocalCny = n($('chinaLocalCny')?.value);
      const fxCnyUsd = n($('fxCnyUsd')?.value);
      const fxUsdBrl = n($('fxUsdBrl')?.value);
      const freightUsd = n($('freightUsd')?.value);
      const insurancePct = n($('insurancePct')?.value) / 100;
      const modal = $('modal')?.value || 'sea';

      // Alíquotas
      const iiPct = n($('iiPct')?.value)/100;
      const ipiPct = n($('ipiPct')?.value)/100;
      const pisPct = n($('pisPct')?.value)/100;
      const cofinsPct = n($('cofinsPct')?.value)/100;
      const icmsPct = n($('icmsPct')?.value)/100;
      const afrmmPct = n($('afrmmPct')?.value)/100;
      const icmsPorDentro = $('icmsPorDentro')?.checked ?? true;

      // Custos Brasil
      const siscomexBrl = n($('siscomexBrl')?.value);
      const despachoBrl = n($('despachoBrl')?.value);
      const capataziaBrl = n($('capataziaBrl')?.value);
      const armazenagemBrl = n($('armazenagemBrl')?.value);
      const lastMileBrl = n($('lastMileBrl')?.value);
      const outrosBrl = n($('outrosBrl')?.value);

      // Markup
      const markupMin = Math.max(80, n($('markupMin')?.value || 80));
      const markupMax = Math.min(120, Math.max(markupMin, n($('markupMax')?.value || 120)));
      if ($('markupMin')) $('markupMin').value = String(markupMin);
      if ($('markupMax')) $('markupMax').value = String(markupMax);

      // Prazo
      const leadDays = Math.max(0, Math.floor(n($('leadDays')?.value || 60)));
      const orderMonth = $('orderMonth')?.value || '';
      const marketPace = $('marketPace')?.value || 'sea';

      // Convert item value to USD
      const goodsUsd = (itemCny + chinaLocalCny) * fxCnyUsd;
      const qtySafe = qty > 0 ? qty : 0;

      // Insurance (% over goods+freight)
      const insuranceUsd = (goodsUsd + freightUsd) * insurancePct;

      // CIF
      const cifUsd = goodsUsd + freightUsd + insuranceUsd;
      const cifBrl = cifUsd * fxUsdBrl;

      // Taxes
      const II = cifBrl * iiPct;

      const baseIPI = cifBrl + II;
      const IPI = baseIPI * ipiPct;

      const basePISCOF = cifBrl + II + IPI;
      const PIS = basePISCOF * pisPct;
      const COFINS = basePISCOF * cofinsPct;

      // AFRMM (sea only)
      const AFRMM = (modal === 'sea') ? (freightUsd * fxUsdBrl) * afrmmPct : 0;

      // Despesas aduaneiras (tipicamente entram na base do ICMS)
      const despesasAduaneiras = siscomexBrl + capataziaBrl + armazenagemBrl;

      // ICMS
      let baseICMS = 0;
      let ICMS = 0;
      const baseAntesICMS = cifBrl + II + IPI + PIS + COFINS + AFRMM + despesasAduaneiras;
      if (icmsPorDentro && icmsPct > 0 && icmsPct < 1){
        baseICMS = baseAntesICMS / (1 - icmsPct);
        ICMS = baseICMS * icmsPct;
      } else {
        baseICMS = baseAntesICMS;
        ICMS = baseICMS * icmsPct;
      }

      const tributos = II + IPI + PIS + COFINS + ICMS + AFRMM;
      const custosBrasil = siscomexBrl + despachoBrl + capataziaBrl + armazenagemBrl + lastMileBrl + outrosBrl;
      const total = cifBrl + tributos + custosBrasil;

      // Unit economics
      const landedUnit = (qtySafe > 0) ? (total / qtySafe) : 0;
      const costUnitBrl = (qtySafe > 0) ? (cifBrl / qtySafe) : 0;
      const tributosUnit = (qtySafe > 0) ? (tributos / qtySafe) : 0;

      const priceMin = landedUnit * (1 + markupMin/100);
      const priceMax = landedUnit * (1 + markupMax/100);
      const totalRevenueMin = priceMin * qtySafe;
      const totalRevenueMax = priceMax * qtySafe;

      // Render KPIs
      $('kpiCifUsd').textContent = fmtUSD(cifUsd);
      $('kpiCifBrl').textContent = fmtBRL(cifBrl);
      $('kpiTributos').textContent = fmtBRL(tributos);
      $('kpiTotal').textContent = fmtBRL(total);

      // Breakdown table
      const rows = [
        ['Quantidade (un)', qtySafe ? qtySafe.toLocaleString('pt-BR') : '—'],
        ['Mercadoria (USD)', fmtUSD(goodsUsd)],
        ['Frete internacional (USD)', fmtUSD(freightUsd)],
        ['Seguro (USD)', fmtUSD(insuranceUsd)],
        ['CIF (BRL)', fmtBRL(cifBrl)],
        ['II (BRL)', fmtBRL(II)],
        ['IPI (BRL)', fmtBRL(IPI)],
        ['PIS-Imp. (BRL)', fmtBRL(PIS)],
        ['COFINS-Imp. (BRL)', fmtBRL(COFINS)],
        ['AFRMM (BRL)', fmtBRL(AFRMM)],
        ['Base ICMS (BRL)', fmtBRL(baseICMS)],
        ['ICMS (BRL)', fmtBRL(ICMS)],
        ['Taxa Siscomex (BRL)', fmtBRL(siscomexBrl)],
        ['Capatazia/THC (BRL)', fmtBRL(capataziaBrl)],
        ['Armazenagem (BRL)', fmtBRL(armazenagemBrl)],
        ['Despachante/adm (BRL)', fmtBRL(despachoBrl)],
        ['Last mile (BRL)', fmtBRL(lastMileBrl)],
        ['Outros (BRL)', fmtBRL(outrosBrl)],
        ['Tributos (BRL)', fmtBRL(tributos)],
        ['Total landed (BRL)', fmtBRL(total)],
      ];
      $('breakdown').innerHTML = rows.map(([k,v])=>`<tr><td>${k}</td><td class="mono">${v}</td></tr>`).join('');

      // Pricing panel
      const pricingRows = [
        ['Custo landed por unidade (BRL)', fmtBRL(landedUnit)],
        ['CIF por unidade (BRL)', fmtBRL(costUnitBrl)],
        ['Tributos por unidade (BRL)', fmtBRL(tributosUnit)],
        [`Preço sugerido c/ markup ${markupMin}% (BRL/un)`, fmtBRL(priceMin)],
        [`Preço sugerido c/ markup ${markupMax}% (BRL/un)`, fmtBRL(priceMax)],
        [`Faturamento estimado (markup ${markupMin}%)`, fmtBRL(totalRevenueMin)],
        [`Faturamento estimado (markup ${markupMax}%)`, fmtBRL(totalRevenueMax)],
      ];
      if ($('pricing')) $('pricing').innerHTML = pricingRows.map(([k,v])=>`<tr><td>${k}</td><td class="mono">${v}</td></tr>`).join('');

      // Timeline panel
      const timelineRows = [];
      let orderDate = null;
      let arrivalDate = null;
      if (orderMonth){
        const [yy,mm] = orderMonth.split('-').map(Number);
        orderDate = new Date(yy, (mm||1)-1, 1);
        arrivalDate = new Date(orderDate.getTime());
        arrivalDate.setDate(arrivalDate.getDate() + leadDays);
      }
      const fmtDate = (d)=> d ? d.toLocaleDateString('pt-BR') : '—';
      timelineRows.push(['Mês do pedido', orderMonth ? orderMonth : '—']);
      timelineRows.push(['Data do pedido (assumida)', fmtDate(orderDate)]);
      timelineRows.push([`Recebimento no Brasil (pedido + ${leadDays} dias)`, fmtDate(arrivalDate)]);
      if (marketPace === 'sea'){
        timelineRows.push(['Referência mercado (marítimo)', '≈ 30–50 dias de trânsito + desembaraço (varia)']);
      } else {
        timelineRows.push(['Referência mercado (aéreo)', '≈ 4–8 dias de trânsito + desembaraço (varia)']);
      }
      if ($('timeline')) $('timeline').innerHTML = timelineRows.map(([k,v])=>`<tr><td>${k}</td><td class="mono">${v}</td></tr>`).join('');
      if ($('timelineNote')) {
        $('timelineNote').innerHTML = 'Observação: o recebimento aqui segue sua regra de <b>' + leadDays + ' dias</b>. Alfândega, parametrização e agendas de navio/voo podem alterar o prazo real.';
      }

      // Warnings
      const warn = [];
      if (fxCnyUsd <= 0 || fxUsdBrl <= 0) warn.push('• Verifique as taxas de câmbio: elas precisam ser maiores que 0.');
      if (modal === 'air' && String($('afrmmPct')?.value) !== '0') warn.push('• AFRMM normalmente não se aplica a modal aéreo (ajuste para 0 se necessário).');
      if (iiPct === 0) warn.push('• II = 0% é incomum para muitos NCMs — confirme a alíquota correta.');
      if (icmsPct >= 0.21) warn.push('• ICMS acima de 20%: confirme a UF/diferencial aplicável.');
      if (qtySafe === 0) warn.push('• Quantidade está 0: custos por unidade e precificação ficarão em 0.');
      if (warn.length === 0) {
        $('warnings').innerHTML = '<span class="ok">Tudo certo.</span> Ajuste os valores conforme seu NCM, porto e cotação real de frete.';
      } else {
        $('warnings').innerHTML = '<b class="warn">Atenções:</b><br>' + warn.join('<br>');
      }

      return {cifUsd,cifBrl,tributos,total,qty:qtySafe,landedUnit,priceMin,priceMax,orderMonth,leadDays};
    }

    function resetExample(){
      $('unitCny').value = 10;
      $('qty').value = 1000;
      const now = new Date();
      $('orderMonth').value = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
      $('leadDays').value = 60;
      $('marketPace').value = 'sea';

      $('chinaLocalCny').value = 0;
      $('fxCnyUsd').value = 0.14;
      $('fxUsdBrl').value = 5.10;
      $('modal').value = 'sea';
      $('incoterm').value = 'FOB';
      $('freightUsd').value = 800;
      $('insurancePct').value = 0.5;

      $('iiPct').value = 20;
      $('ipiPct').value = 5;
      $('pisPct').value = 2.10;
      $('cofinsPct').value = 9.65;
      $('icmsPct').value = 18;
      $('afrmmPct').value = 8;
      $('icmsPorDentro').checked = true;

      $('siscomexBrl').value = 185;
      $('despachoBrl').value = 1500;
      $('capataziaBrl').value = 1200;
      $('armazenagemBrl').value = 800;
      $('lastMileBrl').value = 600;
      $('outrosBrl').value = 0;

      $('markupMin').value = 80;
      $('markupMax').value = 120;

      calc();
    }

    function shareLink(){
      const ids = [
        'unitCny','qty','orderMonth','leadDays','marketPace',
        'chinaLocalCny','fxCnyUsd','fxUsdBrl','modal','incoterm','freightUsd','insurancePct',
        'iiPct','ipiPct','pisPct','cofinsPct','icmsPct','afrmmPct',
        'siscomexBrl','despachoBrl','capataziaBrl','armazenagemBrl','lastMileBrl','outrosBrl',
        'markupMin','markupMax'
      ];
      const params = new URLSearchParams();
      ids.forEach(id => params.set(id, $(id).value));
      params.set('icmsPorDentro', $('icmsPorDentro').checked ? '1' : '0');
      const url = `${location.origin}${location.pathname}?${params.toString()}`;
      navigator.clipboard.writeText(url).then(()=>{
        $('warnings').innerHTML = '<span class="ok">Link copiado para a área de transferência.</span>';
      }).catch(()=>{
        prompt('Copie o link abaixo:', url);
      });
    }

    function loadFromUrl(){
      const params = new URLSearchParams(location.search);
      if (![...params.keys()].length) return;
      const ids = [
        'unitCny','qty','orderMonth','leadDays','marketPace',
        'chinaLocalCny','fxCnyUsd','fxUsdBrl','modal','incoterm','freightUsd','insurancePct',
        'iiPct','ipiPct','pisPct','cofinsPct','icmsPct','afrmmPct',
        'siscomexBrl','despachoBrl','capataziaBrl','armazenagemBrl','lastMileBrl','outrosBrl',
        'markupMin','markupMax'
      ];
      ids.forEach(id => {
        if (params.has(id) && $(id)) $(id).value = params.get(id);
      });
      if (params.has('icmsPorDentro') && $('icmsPorDentro')) $('icmsPorDentro').checked = params.get('icmsPorDentro') === '1';
    }

    // Tabs
    function setTab(which){
      const panels = {
        breakdown: $('panelBreakdown'),
        pricing: $('panelPricing'),
        timeline: $('panelTimeline'),
      };
      const btns = {
        breakdown: $('tabBreakdown'),
        pricing: $('tabPricing'),
        timeline: $('tabTimeline'),
      };
      Object.keys(panels).forEach(k=>{
        if (!panels[k] || !btns[k]) return;
        panels[k].style.display = (k===which) ? 'block' : 'none';
        btns[k].style.borderColor = (k===which) ? 'rgba(78,161,255,0.7)' : 'rgba(159,176,208,0.22)';
      });
    }

    // Basic self-tests (console)
    function runTests(){
      const results = [];
      const assert = (name, cond) => { results.push({name, ok: !!cond}); console.assert(cond, name); };

      // Test 1: quantity and total sync
      $('unitCny').value = 10;
      $('qty').value = 1000;
      calc();
      assert('itemCny should equal unit*qty', Math.abs(n($('itemCny').value) - 10000) < 0.01);

      // Test 2: CIF should be positive when inputs positive
      $('fxCnyUsd').value = 0.14;
      $('fxUsdBrl').value = 5.10;
      $('freightUsd').value = 800;
      const r = calc();
      assert('CIF USD should be > 0', r.cifUsd > 0);
      assert('Total BRL should be > CIF BRL', r.total > r.cifBrl);

      // Restore example
      resetExample();
      return results;
    }

    // Events
    $('calcBtn').addEventListener('click', calc);
    $('resetBtn').addEventListener('click', resetExample);
    $('shareBtn').addEventListener('click', shareLink);

    document.addEventListener('input', (e)=>{
      const t = e.target;
      if (t && (t.tagName === 'INPUT' || t.tagName === 'SELECT')) calc();
    });

    $('tabBreakdown')?.addEventListener('click', ()=>setTab('breakdown'));
    $('tabPricing')?.addEventListener('click', ()=>setTab('pricing'));
    $('tabTimeline')?.addEventListener('click', ()=>setTab('timeline'));

    // Init
    if ($('orderMonth') && !$('orderMonth').value){
      const now = new Date();
      $('orderMonth').value = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
    }

    loadFromUrl();
    setTab('breakdown');
    calc();
    runTests();
  </script>
</body>
</html>

