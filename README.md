<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flashcard – Il Campo Elettrico (Cap. 15)</title>
<style>
  :root {
    --navy:    #0D1B2A;
    --navy2:   #1B2A3E;
    --blue:    #1565C0;
    --electric:#1E88E5;
    --teal:    #00ACC1;
    --gold:    #FFD54F;
    --orange:  #FF7043;
    --green:   #26A69A;
    --white:   #FFFFFF;
    --text:    #ECEFF1;
    --muted:   #90CAF9;
    --gray:    #78909C;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: var(--navy);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  /* ── HEADER ── */
  header {
    width: 100%;
    background: #07111C;
    border-bottom: 3px solid var(--teal);
    padding: 14px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
  }
  header h1 { font-size: 1.15rem; color: var(--white); font-weight: 700; }
  header h1 span { color: var(--gold); }
  .header-sub { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }

  /* ── CONTROLS BAR ── */
  .controls {
    width: 100%;
    max-width: 860px;
    padding: 16px 20px 8px;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }
  select, button {
    font-family: inherit;
    font-size: 0.85rem;
    border-radius: 6px;
    border: none;
    cursor: pointer;
    padding: 7px 14px;
    transition: opacity .15s;
  }
  select {
    background: var(--navy2);
    color: var(--text);
    border: 1px solid #2d4a6a;
    flex: 1; min-width: 180px;
  }
  .btn-primary { background: var(--teal); color: var(--navy); font-weight: 700; }
  .btn-secondary { background: var(--navy2); color: var(--text); border: 1px solid #2d4a6a; }
  .btn-icon { padding: 7px 12px; font-size: 1rem; }
  button:hover { opacity: .85; }
  button:active { opacity: .7; }

  /* ── PROGRESS ── */
  .progress-wrap {
    width: 100%; max-width: 860px;
    padding: 4px 20px 12px;
    display: flex; align-items: center; gap: 12px;
  }
  .progress-bar-bg {
    flex: 1; height: 6px; background: var(--navy2);
    border-radius: 3px; overflow: hidden;
  }
  .progress-bar-fill {
    height: 100%; background: var(--teal);
    border-radius: 3px; transition: width .3s;
  }
  .progress-label { font-size: 0.82rem; color: var(--muted); white-space: nowrap; }

  /* ── CARD AREA ── */
  .card-area {
    width: 100%; max-width: 860px;
    padding: 0 20px 20px;
    flex: 1;
    display: flex; flex-direction: column; align-items: center; gap: 16px;
  }

  /* ── CARD ── */
  .card-scene {
    width: 100%;
    perspective: 1200px;
  }
  .card-inner {
    position: relative;
    width: 100%;
    min-height: 320px;
    transform-style: preserve-3d;
    transition: transform .55s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
  }
  .card-inner.flipped { transform: rotateY(180deg); }
  .card-face {
    position: absolute; inset: 0;
    backface-visibility: hidden;
    -webkit-backface-visibility: hidden;
    border-radius: 12px;
    overflow: hidden;
    display: flex; flex-direction: column;
  }
  .card-face.back { transform: rotateY(180deg); }

  /* Card face layout */
  .card-topbar {
    display: flex; align-items: center; justify-content: space-between;
    padding: 10px 16px;
    border-bottom: 1px solid rgba(255,255,255,.06);
  }
  .card-badge {
    font-size: 0.72rem; font-weight: 700; letter-spacing: .08em;
    padding: 3px 10px; border-radius: 4px;
  }
  .card-num { font-size: 0.95rem; font-weight: 700; }
  .card-sezione { font-size: 0.72rem; color: var(--gray); font-style: italic; }

  .card-label-row {
    padding: 10px 16px 4px;
  }
  .card-label {
    display: inline-flex; align-items: center; gap: 5px;
    font-size: 0.75rem; font-weight: 700; padding: 3px 10px; border-radius: 4px;
  }

  .card-body {
    flex: 1;
    padding: 14px 20px 18px;
    display: flex; align-items: center; justify-content: center;
    border: 2px solid rgba(255,255,255,.07);
    border-top: none;
    margin: 0 10px;
    border-radius: 0 0 10px 10px;
    background: var(--navy2);
    min-height: 200px;
  }
  .card-body p {
    font-size: 1.05rem; line-height: 1.65;
    white-space: pre-wrap;
    text-align: left; width: 100%;
  }
  .card-body p.question { font-size: 1.1rem; color: var(--white); }
  .card-body p.answer   { font-size: 0.98rem; color: var(--text); }

  .card-hint {
    text-align: center; padding: 8px; font-size: 0.75rem; color: var(--gray);
  }

  /* tipo colors */
  .tipo-T .card-topbar,
  .tipo-T .card-body { border-color: var(--teal); }
  .tipo-T .card-badge { background: var(--teal); color: var(--navy); }
  .tipo-T .card-num   { color: var(--teal); }
  .tipo-T .card-label { background: rgba(0,172,193,.18); color: var(--teal); }

  .tipo-E .card-topbar,
  .tipo-E .card-body { border-color: var(--gold); }
  .tipo-E .card-badge { background: var(--gold); color: var(--navy); }
  .tipo-E .card-num   { color: var(--gold); }
  .tipo-E .card-label { background: rgba(255,213,79,.15); color: var(--gold); }

  .tipo-R .card-topbar,
  .tipo-R .card-body { border-color: var(--orange); }
  .tipo-R .card-badge { background: var(--orange); color: var(--white); }
  .tipo-R .card-num   { color: var(--orange); }
  .tipo-R .card-label { background: rgba(255,112,67,.15); color: var(--orange); }

  /* back face answer accent */
  .card-face.back .card-label { background: rgba(38,166,154,.18); color: var(--green); }

  /* ── NAV ── */
  .nav-row {
    display: flex; gap: 12px; align-items: center; justify-content: center; width: 100%;
  }
  .btn-nav {
    background: var(--navy2); color: var(--text);
    border: 1px solid #2d4a6a;
    font-size: 1.3rem; padding: 8px 22px; border-radius: 8px;
  }
  .btn-nav:disabled { opacity: .3; cursor: default; }
  .btn-shuffle { background: var(--blue); color: var(--white); font-weight: 700; }

  /* ── FILTER PILLS ── */
  .filter-row {
    display: flex; gap: 8px; flex-wrap: wrap; width: 100%; max-width: 860px;
    padding: 0 20px 4px;
  }
  .pill {
    font-size: 0.78rem; font-weight: 700; padding: 4px 14px; border-radius: 20px;
    cursor: pointer; border: 1px solid transparent; transition: all .15s;
    background: var(--navy2);
  }
  .pill.active-T { background: rgba(0,172,193,.25); border-color: var(--teal); color: var(--teal); }
  .pill.active-E { background: rgba(255,213,79,.2); border-color: var(--gold); color: var(--gold); }
  .pill.active-R { background: rgba(255,112,67,.2); border-color: var(--orange); color: var(--orange); }
  .pill.active-A { background: rgba(30,136,229,.2); border-color: var(--electric); color: var(--electric); }
  .pill:not([class*="active"]) { color: var(--gray); border-color: #2d4a6a; }

  /* ── STATS ── */
  .stats-row {
    display: flex; gap: 16px; flex-wrap: wrap;
    width: 100%; max-width: 860px; padding: 0 20px 10px;
    font-size: 0.78rem; color: var(--muted);
  }
  .stat { display: flex; align-items: center; gap: 5px; }
  .stat-dot { width: 9px; height: 9px; border-radius: 50%; }

  /* ── EMPTY STATE ── */
  .empty-state {
    text-align: center; padding: 60px 20px; color: var(--gray);
  }

  /* ── KEYBOARD HINT ── */
  .kb-hint {
    font-size: 0.72rem; color: var(--gray); text-align: center;
    padding: 0 20px 16px; max-width: 860px; width: 100%;
  }

  @media (max-width: 500px) {
    .card-body p { font-size: 0.95rem; }
    .card-body p.question { font-size: 1rem; }
  }
</style>
</head>
<body>

<header>
  <div>
    <h1>⚡ Flashcard — <span>Il Campo Elettrico</span></h1>
    <div class="header-sub">Capitolo 15 · Amaldi Blu Vol. 2 · Quarta Liceo Scientifico</div>
  </div>
</header>

<!-- FILTER PILLS -->
<div class="filter-row" id="filterRow">
  <span class="pill active-A" data-filter="A" onclick="setFilter('A')">Tutte (100)</span>
  <span class="pill" data-filter="T" onclick="setFilter('T')">🩵 Teoria</span>
  <span class="pill" data-filter="E" onclick="setFilter('E')">🟡 Esercizio</span>
  <span class="pill" data-filter="R" onclick="setFilter('R')">🟠 Ragionamento</span>
</div>

<!-- SEZIONE FILTER -->
<div class="controls">
  <select id="sezioneFilter" onchange="setSezione(this.value)">
    <option value="A">Tutte le sezioni</option>
    <option value="01">01 · Il vettore campo elettrico</option>
    <option value="02">02 · Campo di una carica puntiforme</option>
    <option value="03">03 · Linee di campo</option>
    <option value="04">04 · Campo elettrico uniforme</option>
    <option value="05">05 · Circuitazione del campo</option>
    <option value="06">06 · Flusso e teorema di Gauss</option>
  </select>
  <button class="btn-primary btn-icon" onclick="shuffleDeck()" title="Mescola">🔀 Mescola</button>
  <button class="btn-secondary btn-icon" onclick="resetDeck()" title="Ricomincia">↺ Reset</button>
</div>

<!-- PROGRESS -->
<div class="progress-wrap">
  <div class="progress-bar-bg"><div class="progress-bar-fill" id="progressFill"></div></div>
  <div class="progress-label" id="progressLabel">0 / 0</div>
</div>

<!-- CARD AREA -->
<div class="card-area">
  <div class="card-scene" id="cardScene">
    <div class="card-inner" id="cardInner" onclick="flipCard()">
      <!-- FRONT -->
      <div class="card-face front" id="cardFront">
        <div class="card-topbar">
          <span class="card-badge" id="frontBadge"></span>
          <span class="card-num" id="frontNum"></span>
          <span class="card-sezione" id="frontSezione"></span>
        </div>
        <div class="card-label-row">
          <span class="card-label">❓ DOMANDA</span>
        </div>
        <div class="card-body">
          <p class="question" id="frontText"></p>
        </div>
        <div class="card-hint">Clicca per vedere la risposta</div>
      </div>
      <!-- BACK -->
      <div class="card-face back" id="cardBack">
        <div class="card-topbar">
          <span class="card-sezione" id="backSezione"></span>
          <span class="card-num" id="backNum"></span>
          <span class="card-badge" id="backBadge"></span>
        </div>
        <div class="card-label-row">
          <span class="card-label">✓ RISPOSTA</span>
        </div>
        <div class="card-body">
          <p class="answer" id="backText"></p>
        </div>
        <div class="card-hint">Clicca per tornare alla domanda</div>
      </div>
    </div>
  </div>

  <!-- NAV -->
  <div class="nav-row">
    <button class="btn-nav" id="btnPrev" onclick="prevCard()">◀</button>
    <button class="btn-secondary" onclick="flipCard()">Gira 🔄</button>
    <button class="btn-nav" id="btnNext" onclick="nextCard()">▶</button>
  </div>

  <div class="kb-hint">⌨️ Tasti: ← → per navigare · Spazio per girare · S per mescolare</div>
</div>

<script>
const ALL_CARDS = [{"n": 1, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Come si definisce il vettore campo elettrico E in un punto P dello spazio?", "risposta": "E = F / q₀\ndove F è la forza elettrica che agisce sulla carica di prova positiva q₀ posta in P.\nÈ una proprietà del punto P, indipendente da q₀."}, {"n": 2, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Qual è l'unità di misura del campo elettrico? Scrivi le equivalenze.", "risposta": "L'unità SI è il Newton/Coulomb (N/C).\nEquivalenza: 1 N/C = 1 V/m (Volt per metro).\nEntrambe le forme sono usate in fisica."}, {"n": 3, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Il campo elettrico è uno scalare o un vettore? Cosa determina il suo verso?", "risposta": "E è un vettore.\nVerso: uguale a quello della forza su una carica di prova positiva q₀ > 0.\nSe la sorgente è negativa, E punta verso la sorgente."}, {"n": 4, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Enuncia il principio di sovrapposizione per il campo elettrico.", "risposta": "Il campo totale prodotto da più cariche è la SOMMA VETTORIALE dei campi prodotti da ciascuna carica singolarmente:\nE_tot = E₁ + E₂ + … + Eₙ\nI campi si sommano come vettori, indipendentemente l'uno dall'altro."}, {"n": 5, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "Perché nella definizione E = F/q₀ si usa una carica di prova piccola? Cosa succederebbe con una carica grande?", "risposta": "Una carica di prova grande perturba il campo che si vuole misurare, spostando le cariche sorgenti.\nUsando q₀ → 0 si misura il campo 'originale' dello spazio, senza alterarlo.\nQuindi E deve essere definito come limite per q₀ → 0."}, {"n": 6, "tipo": "E", "sezione": "01 · Il vettore campo elettrico", "domanda": "Una carica di prova q₀ = 2×10⁻⁶ C è posta in un punto dove subisce una forza F = 6×10⁻³ N. Qual è il modulo del campo elettrico in quel punto?", "risposta": "E = F / q₀\nE = (6×10⁻³ N) / (2×10⁻⁶ C)\nE = 3×10³ N/C = 3000 V/m"}, {"n": 7, "tipo": "E", "sezione": "01 · Il vettore campo elettrico", "domanda": "In un punto P il campo elettrico vale E = 500 N/C. Qual è la forza su una carica q = −4×10⁻⁶ C posta in P? In quale direzione?", "risposta": "F = q·E = (−4×10⁻⁶)(500) = −2×10⁻³ N = −2 mN\nIl segno negativo indica che la forza è OPPOSTA al verso di E.\nModulo: 2×10⁻³ N, verso contrario al campo."}, {"n": 8, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "Due cariche uguali e opposte +Q e −Q sono poste agli estremi di un segmento. Il punto medio ha campo nullo? Giustifica.", "risposta": "NO. Nel punto medio i due campi hanno la stessa direzione (entrambi puntano da + verso −) e si SOMMANO.\nIl campo è massimo nel punto medio del dipolo, non nullo.\nSolo sull'asse perpendicolare al dipolo, molto lontano, il campo è circa nullo."}, {"n": 9, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Cosa si intende dire che il campo elettrico è una 'proprietà dello spazio'?", "risposta": "Significa che E esiste in ogni punto anche in assenza di una carica di prova.\nLe cariche sorgenti modificano lo spazio circostante, creando il campo.\nQuando una carica di prova è introdotta, 'sente' questo campo già presente."}, {"n": 10, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "Due cariche q₁ = +Q e q₂ = +Q sono poste a distanza d. In che punto sull'asse esiste un punto a campo nullo?", "risposta": "Per simmetria, il punto a campo nullo si trova nel punto medio tra le due cariche.\nIn quel punto i due campi (diretti in senso opposto) si cancellano.\nSe le cariche sono diverse, il punto si avvicina alla carica minore."}, {"n": 11, "tipo": "E", "sezione": "01 · Il vettore campo elettrico", "domanda": "In un punto P agiscono due campi: E₁ = 300 N/C verso est, E₂ = 400 N/C verso nord. Calcola il campo risultante.", "risposta": "|E_tot| = √(300² + 400²) = √(90000+160000) = √250000 = 500 N/C\nAngolo: θ = arctan(400/300) = arctan(4/3) ≈ 53° rispetto a est (verso nord-est)"}, {"n": 12, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Il campo elettrico dipende dalla carica di prova q₀ usata per misurarlo?", "risposta": "NO. E = F/q₀ è indipendente da q₀: se q₀ raddoppia, anche F raddoppia, e il rapporto rimane costante.\nQuesto è proprio il motivo per cui si usa il rapporto: si ottiene una grandezza che dipende solo dalla sorgente."}, {"n": 13, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "È possibile che in un punto dello spazio il campo elettrico sia zero ma la forza su una carica posta in quel punto non lo sia? O viceversa?", "risposta": "Se E = 0, allora F = q·E = 0 per qualsiasi carica: forza sempre nulla.\nSe E ≠ 0, allora F = q·E ≠ 0 (a meno che q = 0, ma una carica di prova non è nulla).\nQuindi E = 0 ↔ F = 0 per qualsiasi carica reale."}, {"n": 14, "tipo": "E", "sezione": "01 · Il vettore campo elettrico", "domanda": "Tre campi agiscono in un punto: E₁ = 200 N/C a 0°, E₂ = 200 N/C a 120°, E₃ = 200 N/C a 240°. Qual è E_tot?", "risposta": "Le tre componenti x: 200cos0° + 200cos120° + 200cos240° = 200 − 100 − 100 = 0\nLe tre componenti y: 200sin0° + 200sin120° + 200sin240° = 0 + 173 − 173 = 0\nE_tot = 0 N/C (i tre vettori uguali a 120° si annullano per simmetria)"}, {"n": 15, "tipo": "T", "sezione": "01 · Il vettore campo elettrico", "domanda": "Qual è la differenza tra campo elettrico E e forza elettrica F?", "risposta": "F è la forza su una specifica carica q in un punto: F = q·E\nE è la proprietà del campo in quel punto, indipendente dalla carica.\nF dipende sia dal campo che dalla carica che lo 'sente'; E dipende solo dalle sorgenti."}, {"n": 16, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "Un elettrone e un protone sono posti nello stesso campo elettrico E. La forza su ciascuno ha lo stesso modulo? La stessa direzione?", "risposta": "Moduli: F_e = eE, F_p = eE → stesso modulo (stessa carica elementare e).\nDirezioni: OPPOSTE, perché le cariche hanno segni opposti.\nL'elettrone è accelerato opposto al campo, il protone nella direzione del campo."}, {"n": 17, "tipo": "E", "sezione": "01 · Il vettore campo elettrico", "domanda": "La forza su una carica q = 3 µC in un campo E è F = (9i + 12j) mN. Determina il vettore campo E.", "risposta": "E = F/q = (9×10⁻³ i + 12×10⁻³ j) / (3×10⁻⁶)\nE = (3000 i + 4000 j) N/C\n|E| = √(3000² + 4000²) = 5000 N/C, a θ = arctan(4000/3000) = 53° rispetto a x"}, {"n": 18, "tipo": "R", "sezione": "01 · Il vettore campo elettrico", "domanda": "Il principio di sovrapposizione vale anche per campi molto intensi? È sempre valido in elettrostatica?", "risposta": "Sì, in elettrostatica classica il principio di sovrapposizione è sempre valido: i campi si sommano linearmente.\nNon vale in regimi quantistici (QED) ad altissime intensità, ma a livello liceale è sempre applicabile.\nÈ una conseguenza della linearità delle equazioni di Maxwell."}, {"n": 19, "tipo": "T", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Scrivi la formula del campo elettrico prodotto da una carica puntiforme Q a distanza r.", "risposta": "E = k·|Q| / r²\ndove k = 8,99×10⁹ N·m²/C² = 1/(4πε₀)\nIl modulo dipende da |Q| (valore assoluto) e da r².\nVerso: uscente da Q se Q > 0, entrante se Q < 0."}, {"n": 20, "tipo": "T", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Quali sono il valore e le unità di misura della costante dielettrica del vuoto ε₀?", "risposta": "ε₀ = 8,85×10⁻¹² C²/(N·m²)\nSi chiama permittività del vuoto.\nRelazione con k: k = 1/(4πε₀) = 8,99×10⁹ N·m²/C²"}, {"n": 21, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Calcola il campo elettrico prodotto da una carica Q = +2 µC a distanza r = 0,3 m.", "risposta": "E = k·Q/r² = (8,99×10⁹ × 2×10⁻⁶) / (0,3)²\nE = (17980) / (0,09)\nE ≈ 2,0×10⁵ N/C = 200 kN/C\n(Verso: radiale uscente dalla carica positiva)"}, {"n": 22, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "A quale distanza da una carica Q = +5 µC il campo elettrico vale E = 2×10⁴ N/C?", "risposta": "E = kQ/r²  →  r² = kQ/E\nr² = (8,99×10⁹ × 5×10⁻⁶) / (2×10⁴)\nr² = 44950 / 20000 = 2,25 m²\nr = 1,5 m"}, {"n": 23, "tipo": "R", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Come varia il campo elettrico di una carica puntiforme se si raddoppia la distanza?", "risposta": "E ∝ 1/r²: se r raddoppia, E diminuisce di un fattore 4.\nSe r triplica, E diminuisce di un fattore 9.\nÈ la stessa legge dell'inverso del quadrato della gravitazione universale."}, {"n": 24, "tipo": "T", "sezione": "02 · Campo di una carica puntiforme", "domanda": "La formula E = kQ/r² vale per cariche negative? Come cambia il campo?", "risposta": "Sì, ma il modulo usa |Q|: E = k|Q|/r².\nPer Q < 0 il verso del campo è invertito: le linee di campo convergono verso la carica (entranti).\nIl modulo è identico a quello di una carica positiva dello stesso valore assoluto."}, {"n": 25, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Due cariche Q₁ = +3 µC e Q₂ = +3 µC sono separate da d = 0,6 m. Calcola il campo nel punto medio M.", "risposta": "Distanza da ciascuna carica: r = 0,3 m\nE₁ = k×3×10⁻⁶/(0,3)² = 8,99×10⁹×3×10⁻⁶/0,09 ≈ 3,0×10⁵ N/C (verso destra)\nE₂ = 3,0×10⁵ N/C (verso sinistra)\nI campi sono uguali e opposti → E_tot = 0 N/C"}, {"n": 26, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Due cariche Q₁ = +3 µC e Q₂ = −3 µC sono separate da d = 0,6 m. Calcola il campo nel punto medio M.", "risposta": "r = 0,3 m per ciascuna\nE₁ da Q₁ = 3,0×10⁵ N/C verso destra (da + verso −)\nE₂ da Q₂ = 3,0×10⁵ N/C verso destra (verso la carica negativa)\nE_tot = 6,0×10⁵ N/C nella direzione da Q₁ a Q₂"}, {"n": 27, "tipo": "R", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Spiega perché il campo di una carica puntiforme segue una legge di forza inversa del quadrato e non inversa del cubo o lineare.", "risposta": "Deriva dalla geometria tridimensionale: il 'flusso' totale del campo si distribuisce su sfere di area 4πr². Poiché il flusso totale è costante, E deve variare come 1/r².\nÈ una conseguenza diretta del fatto che viviamo in 3 dimensioni spaziali."}, {"n": 28, "tipo": "T", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Qual è il valore di k (costante di Coulomb) e come si ricava da ε₀?", "risposta": "k = 8,99×10⁹ N·m²/C² ≈ 9×10⁹ N·m²/C²\nRelazione: k = 1/(4πε₀)\n4π × 8,85×10⁻¹² ≈ 1,11×10⁻¹⁰  →  1/k ≈ 1,11×10⁻¹⁰  →  k ≈ 9×10⁹ ✓"}, {"n": 29, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Un protone (q = 1,6×10⁻¹⁹ C) è posto a r = 0,53×10⁻¹⁰ m (raggio di Bohr). Calcola E che subisce l'elettrone.", "risposta": "E = kq/r² = 8,99×10⁹ × 1,6×10⁻¹⁹ / (0,53×10⁻¹⁰)²\nNumeratore: 1,44×10⁻⁹\nDenominatore: 2,81×10⁻²¹\nE ≈ 5,1×10¹¹ N/C ≈ 5×10¹¹ V/m (campo enorme a scala atomica!)"}, {"n": 30, "tipo": "R", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Confronta la legge di Coulomb per il campo elettrico con la legge di gravitazione universale. Quali sono le analogie e le differenze?", "risposta": "Analogie: entrambe ∝ 1/r², agiscono a distanza, principio di sovrapposizione.\nDifferenze: la gravità è sempre attrattiva, l'elettrica può essere repulsiva; le costanti hanno valori molto diversi (k/G ≈ 10³⁶); non esiste 'massa negativa'."}, {"n": 31, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Calcola la forza su un elettrone (q = −1,6×10⁻¹⁹ C, m = 9,1×10⁻³¹ kg) in un campo E = 1000 N/C. Calcola anche l'accelerazione.", "risposta": "F = qE = 1,6×10⁻¹⁹ × 1000 = 1,6×10⁻¹⁶ N\na = F/m = 1,6×10⁻¹⁶ / 9,1×10⁻³¹ ≈ 1,76×10¹⁴ m/s²\n(accelerazione enorme: ≈ 1,8×10¹³ volte g!)"}, {"n": 32, "tipo": "T", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Da cosa dipende la direzione del campo elettrico di una carica puntiforme in un punto P?", "risposta": "La direzione è RADIALE: lungo la retta che congiunge la carica Q al punto P.\nVerso: uscente se Q > 0 (si allontana da Q), entrante se Q < 0 (si avvicina a Q).\nÈ lo stesso verso della forza su una carica di prova positiva in P."}, {"n": 33, "tipo": "R", "sezione": "02 · Campo di una carica puntiforme", "domanda": "In quale punto sull'asse congiungente due cariche Q₁ = +4Q e Q₂ = +Q (distanza d) il campo è nullo? Ragiona senza calcolare.", "risposta": "Il punto nullo è più vicino alla carica minore Q₂.\nI campi si cancellano dove E₁ = E₂, cioè dove k4Q/r₁² = kQ/r₂².\nQuindi 4/r₁² = 1/r₂² → r₁ = 2r₂. Con r₁+r₂ = d → r₂ = d/3, r₁ = 2d/3."}, {"n": 34, "tipo": "E", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Q = −8 µC. Calcola E a r = 0,2 m e indica il verso del campo.", "risposta": "E = k|Q|/r² = 8,99×10⁹ × 8×10⁻⁶ / (0,04)\nE = 71920 / 0,04 ≈ 1,8×10⁶ N/C\nVerso: ENTRANTE verso Q (campo diretto verso la carica negativa)"}, {"n": 35, "tipo": "R", "sezione": "02 · Campo di una carica puntiforme", "domanda": "Perché nella formula E = kQ/r² la distanza r compare al quadrato e non alla prima potenza?", "risposta": "Perché deriva direttamente dalla legge di Coulomb: F = kQq₀/r².\nDividendo per q₀: E = F/q₀ = kQ/r².\nFisicamente: il 'flusso' totale è costante e si distribuisce su una sfera 4πr², quindi l'intensità cala come 1/r²."}, {"n": 36, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Elenca le 5 proprietà fondamentali delle linee di campo elettrico.", "risposta": "1. Tangenti al campo: E è tangente alla linea in ogni punto\n2. Verso: partono da cariche +, terminano su cariche −\n3. Densità ∝ intensità: linee fitte = campo forte\n4. Non si incrociano mai\n5. Non sono curve chiuse (in elettrostatica)"}, {"n": 37, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Cosa indica la densità delle linee di campo in una regione di spazio?", "risposta": "La densità (numero di linee per unità di area trasversale) è proporzionale al modulo del campo E.\nDove le linee sono più fitte → campo più intenso.\nDove le linee sono più rade → campo più debole.\nPermette di 'leggere' l'intensità del campo visivamente."}, {"n": 38, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Perché le linee di campo elettrico non possono mai incrociarsi?", "risposta": "Se si incrociassero, in quel punto ci sarebbero due direzioni di E contemporaneamente.\nMa il campo in ogni punto ha UNA sola direzione e verso.\nL'incrocio implicherebbe ambiguità nel verso del campo, fisicamente impossibile."}, {"n": 39, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Come sono le linee di campo di una carica positiva isolata?", "risposta": "Le linee di campo di una carica positiva isolata sono radiali e USCENTI dalla carica.\nSono distribuite uniformemente nello spazio (simmetria sferica).\nLa densità decresce con la distanza (r²), coerentemente con E ∝ 1/r²."}, {"n": 40, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Come sono le linee di campo di un dipolo elettrico (+Q, −Q)?", "risposta": "Partono dalla carica + e terminano sulla carica −.\nNella regione tra le due cariche le linee sono dense (campo intenso).\nAll'esterno le linee si curvano formando il classico schema 'a fiocco' simmetrico.\nSull'asse perpendicolare al centro del dipolo il campo è diretto parallelamente al dipolo."}, {"n": 41, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Le linee di campo possono essere curve chiuse? Cosa implicherebbe se lo fossero?", "risposta": "NO, in elettrostatica le linee non sono mai chiuse.\nSe lo fossero, la circuitazione del campo lungo quella linea sarebbe ≠ 0, violando Γ(E) = 0.\nLinee chiuse esistono per il campo magnetico (dove le sorgenti sono dipoli, non monopoli)."}, {"n": 42, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Come si può capire dal disegno delle linee di campo se il campo è uniforme?", "risposta": "Se le linee sono PARALLELE ed EQUIDISTANTI, il campo è uniforme.\nLinee parallele → stessa direzione ovunque.\nEquidistanti → stessa densità → stesso modulo ovunque.\nQuesto è esattamente il caso del condensatore piano."}, {"n": 43, "tipo": "E", "sezione": "03 · Linee di campo elettrico", "domanda": "In una regione di spazio passano 12 linee di campo attraverso una superficie di 4 cm². In un'altra regione passano 36 linee in 6 cm². In quale regione il campo è più intenso?", "risposta": "Densità 1: 12/4 = 3 linee/cm²\nDensità 2: 36/6 = 6 linee/cm²\nLa seconda regione ha il campo più intenso (densità doppia → campo doppio)."}, {"n": 44, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Qual è il rapporto tra le linee di campo e la direzione del campo elettrico in ogni punto?", "risposta": "In ogni punto, il vettore E è TANGENTE alla linea di campo e ha il verso indicato dalla freccia sulla linea.\nQuindi se conosco la linea di campo, so la direzione di E.\nQuesto rende le linee di campo uno strumento visivo potente per rappresentare E."}, {"n": 45, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Due cariche +Q e +2Q: dove sono più dense le linee di campo? Il campo è nullo in qualche punto sull'asse?", "risposta": "Le linee sono più dense vicino a +2Q (doppio numero di linee uscenti).\nSull'asse tra le cariche esiste un punto a campo nullo, più vicino a +Q.\nLa posizione: k·Q/r₁² = k·2Q/r₂² → r₂/r₁ = √2 → il punto è a r₁ = d/(1+√2) da Q."}, {"n": 46, "tipo": "T", "sezione": "03 · Linee di campo elettrico", "domanda": "Come si disegnano le linee di campo in prossimità di un conduttore carico in equilibrio?", "risposta": "Le linee di campo sono PERPENDICOLARI alla superficie del conduttore.\nAll'interno del conduttore non ci sono linee (E = 0 internamente).\nLe linee partono (o arrivano) perpendicolarmente alla superficie, con densità proporzionale alla densità superficiale di carica σ."}, {"n": 47, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Le linee di campo forniscono informazioni sia sulla direzione che sull'intensità del campo. Come?", "risposta": "Direzione: il vettore E in ogni punto è tangente alla linea di campo.\nIntensità: la densità di linee (linee per unità di area ⊥ al campo) è proporzionale a |E|.\nDove le linee convergono o sono più fitte, il campo è più forte."}, {"n": 48, "tipo": "R", "sezione": "03 · Linee di campo elettrico", "domanda": "Esiste un punto a campo nullo tra una carica +Q e una carica −Q? Giustifica.", "risposta": "NO. Tra +Q e −Q i campi di ciascuna carica puntano ENTRAMBI nella stessa direzione (da + verso −).\nI due contributi si sommano tra le cariche, non si annullano mai.\nIl punto a campo nullo esiste solo tra cariche dello STESSO segno."}, {"n": 49, "tipo": "E", "sezione": "03 · Linee di campo elettrico", "domanda": "Una carica Q₁ = +4Q emette 40 linee di campo. Quante linee emette una carica Q₂ = +Q? Quante termina Q₃ = −2Q?", "risposta": "Il numero di linee è proporzionale alla carica.\nQ₂ = Q = Q₁/4 → linee = 40/4 = 10 linee (uscenti)\nQ₃ = −2Q = −2(Q₁/4) → linee = 20 linee (entranti, terminano su Q₃)"}, {"n": 50, "tipo": "T", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Definisci il campo elettrico uniforme. Come si realizza praticamente?", "risposta": "Un campo è uniforme se ha la stessa intensità, direzione e verso in ogni punto della regione.\nSi realizza tra le armature piane parallele di un condensatore piano carico (se si trascurano gli effetti di bordo).\nLe linee di campo sono parallele ed equidistanti."}, {"n": 51, "tipo": "T", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Scrivi la formula del campo elettrico tra le armature di un condensatore piano.", "risposta": "E = σ / ε₀\ndove σ = Q/A è la densità superficiale di carica (C/m²) e ε₀ = 8,85×10⁻¹² C²/(N·m²).\nAlternativa: E = V/d dove V è la ddp tra le armature e d la distanza."}, {"n": 52, "tipo": "E", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Un condensatore piano ha armature di area A = 0,1 m² e carica Q = 2×10⁻⁸ C. Calcola il campo tra le armature.", "risposta": "σ = Q/A = 2×10⁻⁸ / 0,1 = 2×10⁻⁷ C/m²\nE = σ/ε₀ = 2×10⁻⁷ / 8,85×10⁻¹² ≈ 2,26×10⁴ N/C ≈ 22,6 kN/C"}, {"n": 53, "tipo": "E", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Un elettrone entra perpendicolarmente alle linee di campo in un campo uniforme E = 10⁴ N/C. Calcola la forza e l'accelerazione (m_e = 9,1×10⁻³¹ kg).", "risposta": "F = eE = 1,6×10⁻¹⁹ × 10⁴ = 1,6×10⁻¹⁵ N\na = F/m = 1,6×10⁻¹⁵ / 9,1×10⁻³¹ ≈ 1,76×10¹⁵ m/s²\n(accelerazione enorme: l'elettrone è deviato rapidamente)"}, {"n": 54, "tipo": "R", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Perché il moto di una carica in un campo uniforme è analogo al moto di un proiettile in campo gravitazionale uniforme?", "risposta": "In entrambi i casi la forza è costante (F = qE o F = mg).\nLa forza è costante → accelerazione costante → moto uniformemente accelerato.\nLa componente perpendicolare alla forza è MRU, quella parallela è MRUA.\nTraiettoria parabolica in entrambi i casi."}, {"n": 55, "tipo": "E", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Una particella di carica q = 1,6×10⁻¹⁹ C e massa m = 1,67×10⁻²⁷ kg (protone) entra con v₀ = 10⁶ m/s in campo E = 10⁵ N/C perpendicolare a v₀. Qual è la deflessione dopo L = 0,1 m?", "risposta": "a = qE/m = 1,6×10⁻¹⁹×10⁵ / 1,67×10⁻²⁷ ≈ 9,58×10¹² m/s²\nt = L/v₀ = 0,1/10⁶ = 10⁻⁷ s\ny = ½at² = ½ × 9,58×10¹² × (10⁻⁷)² ≈ 4,8×10⁻³ m ≈ 4,8 mm"}, {"n": 56, "tipo": "T", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Il campo è uniforme solo tra le armature di un condensatore? Cosa succede vicino ai bordi?", "risposta": "Vicino ai bordi ('effetto di frangia') il campo non è più uniforme: le linee si incurvano all'esterno.\nLa formula E = σ/ε₀ è valida solo nella regione centrale, lontana dai bordi.\nPer armature di area grande rispetto alla distanza, l'effetto di bordo è trascurabile."}, {"n": 57, "tipo": "R", "sezione": "04 · Il campo elettrico uniforme", "domanda": "In un campo uniforme E, una carica positiva si muove parallelamente al campo. Descrive il moto.", "risposta": "La forza F = qE è parallela al moto: la carica accelera uniformemente nella direzione del campo.\nVelocità aumenta linearmente con il tempo: v = v₀ + at\nSpazio percorso: s = v₀t + ½at² con a = qE/m\nMoto rettilineo uniformemente accelerato (MRUA)."}, {"n": 58, "tipo": "R", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Perché il campo tra le armature di un condensatore piano non dipende dalla distanza d tra le armature (a parità di carica)?", "risposta": "E = σ/ε₀ = Q/(ε₀A): dipende solo dalla carica e dall'area, NON da d.\nIn un condensatore ideale (piano infinito), ogni armatura produce E = σ/(2ε₀) e i due campi si sommano.\nLa distanza d influisce sulla capacità C = ε₀A/d e sulla ddp V = Ed, ma non su E stesso."}, {"n": 59, "tipo": "E", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Tra le armature di un condensatore distanti d = 5 mm c'è una ddp V = 100 V. Calcola E.", "risposta": "E = V/d = 100 V / (5×10⁻³ m) = 2×10⁴ V/m = 20 kN/C\n(equivalente a 2×10⁴ N/C poiché 1 V/m = 1 N/C)"}, {"n": 60, "tipo": "T", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Scrivi le relazioni tra E, V (ddp), e d (distanza tra le armature) per un condensatore piano.", "risposta": "E = V/d  →  V = E·d\nQuindi 1 V/m = 1 N/C (le due unità di E sono equivalenti).\nInoltre: E = σ/ε₀ e C = ε₀A/d, da cui V = Q/C = Qd/(ε₀A)"}, {"n": 61, "tipo": "R", "sezione": "04 · Il campo elettrico uniforme", "domanda": "Quale grandezza indica il 'rigore dielettrico' dell'aria e perché è importante per i condensatori?", "risposta": "Il rigore dielettrico dell'aria è circa 3×10⁶ V/m = 3 MV/m.\nSe E supera questo valore, l'aria si ionizza e si produce una scarica elettrica (fulmine).\nI condensatori devono operare sotto questo limite per non 'bucarsi' (breakdown dielettrico)."}, {"n": 62, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Definisci la circuitazione del campo elettrico lungo un percorso chiuso.", "risposta": "Γ(E) = Σ Eᵢ·Δlᵢ·cos(θᵢ)\ndove θᵢ è l'angolo tra E e il tratto elementare Δlᵢ del percorso.\nÈ la somma dei prodotti scalari E·Δl estesa a tutto il percorso chiuso."}, {"n": 63, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Enuncia il teorema della circuitazione per il campo elettrostatico.", "risposta": "Per il campo elettrostatico:\nΓ(E) = 0\nLa circuitazione è nulla lungo qualsiasi percorso chiuso.\nQuesto è equivalente a dire che il campo è conservativo."}, {"n": 64, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Cosa significa che il campo elettrostatico è conservativo?", "risposta": "Significa che il lavoro compiuto dalla forza elettrica su una carica dipende solo dai punti iniziale e finale, NON dal percorso.\nSe il percorso è chiuso, W = 0 (la carica torna al punto di partenza).\nEsiste sempre un'energia potenziale elettrica associata."}, {"n": 65, "tipo": "E", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Una carica q = 2 µC si sposta in un campo E = 500 N/C su un percorso chiuso di forma triangolare. Calcola il lavoro totale compiuto dal campo.", "risposta": "Poiché Γ(E) = 0 per il campo elettrostatico:\nW = q·Γ(E) = q·0 = 0\nIl lavoro è sempre zero lungo un percorso chiuso, indipendentemente dalla forma del percorso."}, {"n": 66, "tipo": "R", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Perché la circuitazione del campo elettrostatico è zero, mentre per il campo magnetico non lo è?", "risposta": "Il campo elettrostatico è prodotto da cariche ferme e ha Γ = 0 (è conservativo, irrotazionale).\nIl campo magnetico è prodotto da correnti e ha Γ ≠ 0 (è un campo solenoidale).\nSono due strutture matematiche diverse: il campo E è conservativo, B no (in generale)."}, {"n": 67, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Scrivi la formula del lavoro compiuto dalla forza elettrica su una carica q che si sposta da A a B.", "risposta": "W_AB = q·E·d·cos(θ) (campo uniforme, percorso rettilineo)\nIn generale: W_AB = -(U_B - U_A) = U_A - U_B\ndove U è l'energia potenziale elettrica.\nW dipende solo da A e B, non dal percorso (campo conservativo)."}, {"n": 68, "tipo": "E", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "In un campo uniforme E = 200 N/C, una carica q = 3 µC si sposta di d = 0,5 m nella direzione del campo. Calcola il lavoro compiuto.", "risposta": "W = q·E·d·cos(0°) = 3×10⁻⁶ × 200 × 0,5 × 1\nW = 3×10⁻⁴ J = 0,3 mJ\n(La carica si sposta nel verso del campo → cos(0°) = 1 → lavoro positivo)"}, {"n": 69, "tipo": "E", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "In un campo uniforme E = 200 N/C, una carica q = 3 µC si sposta di d = 0,5 m perpendicolarmente al campo. Calcola il lavoro.", "risposta": "W = q·E·d·cos(90°) = q·E·d·0 = 0\nIl lavoro è nullo quando lo spostamento è perpendicolare al campo.\nFisicamente: la forza è perpendicolare allo spostamento → non compie lavoro."}, {"n": 70, "tipo": "R", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Due percorsi diversi collegano il punto A al punto B in un campo elettrico. Il lavoro della forza elettrica è lo stesso nei due casi? Perché?", "risposta": "SÌ. Il lavoro dipende solo da A e B, non dal percorso.\nDimostrazione: se W fosse diverso, la differenza W₁-W₂ sarebbe il lavoro su un percorso chiuso (A→B via 1, B→A via 2), che deve essere zero per Γ(E) = 0."}, {"n": 71, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Come è definita l'energia potenziale elettrica Uₑ? Come si collega al lavoro?", "risposta": "W_AB = -(U_B - U_A) = -(ΔUₑ)\nQuindi: ΔUₑ = -W_AB\nL'energia potenziale diminuisce quando la forza compie lavoro positivo.\nL'energia è definita a meno di una costante (si fissa U = 0 a infinito o a terra)."}, {"n": 72, "tipo": "R", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Una carica positiva si sposta nel verso del campo elettrico: il suo potenziale elettrico aumenta o diminuisce? E la sua energia potenziale?", "risposta": "Spostandosi nel verso del campo, la forza compie lavoro positivo (W > 0).\nU_B = U_A - W < U_A → l'energia potenziale DIMINUISCE.\nIl potenziale V = U/q diminuisce anch'esso (la carica si sposta verso potenziale minore)."}, {"n": 73, "tipo": "E", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Una carica q = −2 µC si sposta da A a B subendo una forza elettrica. Il lavoro è W = +4×10⁻⁴ J. Di quanto cambia l'energia potenziale?", "risposta": "ΔUₑ = -W = -4×10⁻⁴ J\nL'energia potenziale DIMINUISCE di 4×10⁻⁴ J.\nNota: anche se q < 0, la formula ΔU = -W vale sempre (W > 0 → U diminuisce)."}, {"n": 74, "tipo": "T", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Cosa si intende per 'superficie equipotenziale'? Che relazione ha con le linee di campo?", "risposta": "Una superficie equipotenziale è un insieme di punti dove il potenziale elettrico V è costante.\nLe linee di campo sono sempre PERPENDICOLARI alle superfici equipotenziali.\nSu una superficie equipotenziale il campo non compie lavoro (W = q·ΔV = 0)."}, {"n": 75, "tipo": "R", "sezione": "05 · La circuitazione del campo elettrico", "domanda": "Il campo elettrico nel punto P è diretto verso nord. In quale direzione deve muoversi una carica positiva perché il campo non compia lavoro?", "risposta": "Il lavoro W = q·E·d·cos(θ) = 0 se θ = 90°.\nLa carica deve muoversi perpendicolarmente al campo → verso est o ovest (o qualsiasi direzione nel piano perpendicolare a nord).\nQuesta direzione è tangente alla superficie equipotenziale passante per P."}, {"n": 76, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Definisci il flusso del campo elettrico attraverso una superficie piana.", "risposta": "Φ(E) = E·A·cos(θ)\ndove E è il modulo del campo, A l'area della superficie, θ l'angolo tra E e la normale n̂ alla superficie.\nUnità di misura: N·m²/C (equivalente a V·m)."}, {"n": 77, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Enuncia il teorema di Gauss per il campo elettrico.", "risposta": "Il flusso totale del campo elettrico attraverso qualsiasi superficie chiusa (gaussiana) è uguale alla carica totale racchiusa divisa per ε₀:\nΦ_tot(E) = Q_interna / ε₀\n(indipendentemente dalla forma della superficie e dalla distribuzione delle cariche interne)"}, {"n": 78, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Una carica Q è posta al centro di una sfera di raggio r. Si raddoppia il raggio della sfera: come cambia il flusso totale?", "risposta": "Il flusso NON cambia: Φ = Q/ε₀ dipende solo dalla carica interna Q, non dalla forma o dimensione della superficie.\nRaddoppiare il raggio: area raddoppia di 4, ma E cala di 4 → Φ rimane invariato.\nIl teorema di Gauss è potente proprio perché Φ non dipende da r."}, {"n": 79, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Calcola il flusso di E = 500 N/C attraverso una superficie di A = 2 m² con θ = 30° tra E e la normale.", "risposta": "Φ = E·A·cos(θ) = 500 × 2 × cos(30°)\ncos(30°) = √3/2 ≈ 0,866\nΦ = 500 × 2 × 0,866 ≈ 866 N·m²/C"}, {"n": 80, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Una superficie chiusa racchiude Q₁ = +3 µC e Q₂ = −1 µC. Calcola il flusso totale uscente.", "risposta": "Q_totale = Q₁ + Q₂ = 3 − 1 = 2 µC = 2×10⁻⁶ C\nΦ = Q_tot / ε₀ = 2×10⁻⁶ / 8,85×10⁻¹² ≈ 2,26×10⁵ N·m²/C"}, {"n": 81, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Il flusso attraverso una superficie chiusa è zero. Significa che il campo è zero ovunque sulla superficie?", "risposta": "NO. Φ = 0 significa che la carica totale racchiusa è zero (Q_int = 0), ma E può essere ≠ 0 sulla superficie.\nEsempio: una carica +Q e una −Q all'interno → Q_tot = 0 → Φ = 0, ma il campo è presente ovunque.\nFlusso nullo ≠ campo nullo."}, {"n": 82, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Come si applica il teorema di Gauss per trovare il campo di una distribuzione sferica di carica?", "risposta": "Si sceglie una superficie gaussiana sferica concentrica di raggio r.\nPer simmetria: E è radiale e uniforme sulla sfera → Φ = E·4πr²\nTeorema di Gauss: E·4πr² = Q/ε₀\nQuindi E = Q/(4πε₀r²) = kQ/r² (stesso risultato della carica puntiforme!)"}, {"n": 83, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Qual è il campo elettrico all'interno di un conduttore in equilibrio elettrostatico? Come si dimostra con Gauss?", "risposta": "E = 0 all'interno del conduttore.\nDimostrazione con Gauss: si traccia una superficie gaussiana appena sotto la superficie del conduttore. Se E ≠ 0, ci sarebbero forze sulle cariche → non sarebbe equilibrio. Quindi E = 0 → Φ = 0 → Q_interna = 0.\nTutte le cariche stanno sulla superficie."}, {"n": 84, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Calcola il flusso attraverso una sfera di raggio r = 1 m che racchiude Q = 1 µC al centro.", "risposta": "Φ = Q/ε₀ = 1×10⁻⁶ / 8,85×10⁻¹² ≈ 1,13×10⁵ N·m²/C\nVerifica: E = kQ/r² = 9×10³ N/C; superficie = 4π×1² = 12,57 m²\nΦ = 9×10³ × 12,57 ≈ 1,13×10⁵ N·m²/C ✓"}, {"n": 85, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Una carica Q è posta esternamente a una superficie chiusa. Qual è il flusso totale attraverso quella superficie?", "risposta": "Φ = 0.\nPoiché Q è esterna, le linee di campo che entrano nella superficie ne escono anche: il flusso netto è zero.\nMatemanticamente: Q_interna = 0 → Φ = Q_int/ε₀ = 0.\nÈ una conseguenza della conservazione del flusso (legge di Gauss)."}, {"n": 86, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Applica il teorema di Gauss per trovare il campo di un piano infinito con densità superficiale di carica σ.", "risposta": "Superficie gaussiana: cilindro con basi ‖ al piano, area A.\nFlusso: Φ = E·A + E·A = 2EA (su entrambe le basi)\nGauss: 2EA = σA/ε₀\nRisultato: E = σ/(2ε₀)\nTra due piani opposti: E = σ/ε₀ (si sommano i contributi)."}, {"n": 87, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Un piano infinito ha σ = 4×10⁻⁶ C/m². Calcola il campo a qualsiasi distanza dal piano.", "risposta": "E = σ/(2ε₀) = 4×10⁻⁶ / (2 × 8,85×10⁻¹²)\nE = 4×10⁻⁶ / 1,77×10⁻¹¹ ≈ 2,26×10⁵ N/C\nNOTA: il campo NON dipende dalla distanza dal piano (caratteristica del campo uniforme)!"}, {"n": 88, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Perché il campo di un piano infinito è costante (non dipende da r), mentre quello di una carica puntiforme decresce con 1/r²?", "risposta": "Per una carica puntiforme: le linee di campo si 'diluiscono' su sfere di area crescente 4πr².\nPer un piano infinito: le linee di campo sono parallele al piano, l'area trasversale non cambia mai con la distanza.\nQuindi la densità di linee (e il campo) rimane costante a qualsiasi distanza."}, {"n": 89, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Dove si distribuisce la carica in un conduttore carico in equilibrio? Come si dimostra?", "risposta": "La carica si distribuisce esclusivamente sulla superficie esterna.\nDimostrazione: all'interno E = 0. Una superficie gaussiana interna ha Φ = 0 → Q_int = 0.\nQualsiasi carica introdotta nel volume migra verso la superficie (gabbia di Faraday)."}, {"n": 90, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "In cosa consiste l'effetto 'gabbia di Faraday'? Come si spiega con il teorema di Gauss?", "risposta": "All'interno di un guscio conduttore chiuso, il campo elettrico è zero, anche se all'esterno c'è un campo.\nSpiegazione: le cariche si redistribuiscono sul conduttore in modo da annullare il campo interno.\nL'interno è 'schermato' da campi esterni → applicazione: schermatura elettromagnetica."}, {"n": 91, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Un filo rettilineo infinito ha densità lineare di carica λ = 2×10⁻⁶ C/m. Calcola il campo a r = 0,1 m usando Gauss.", "risposta": "Superficie gaussiana: cilindro di raggio r, lunghezza L.\nΦ = E·2πrL; Q_int = λL\nGauss: E·2πrL = λL/ε₀\nE = λ/(2πε₀r) = 2×10⁻⁶/(2π×8,85×10⁻¹²×0,1)\nE ≈ 3,6×10⁵ N/C"}, {"n": 92, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Qual è il flusso del campo elettrico attraverso una superficie chiusa che non racchiude nessuna carica?", "risposta": "Φ = Q_int/ε₀ = 0/ε₀ = 0\nIl flusso totale è nullo: ogni linea di campo che entra nella superficie ne esce anche.\nQuesta è una conseguenza del teorema di Gauss e del fatto che i monopoli magnetici non esistono."}, {"n": 93, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Il teorema di Gauss è equivalente alla legge di Coulomb o è più generale?", "risposta": "Sono equivalenti in elettrostatica nel vuoto.\nMa il teorema di Gauss (nella forma integrale) è più generale: vale anche per campi variabili nel tempo (è una delle 4 equazioni di Maxwell) in forma covariante.\nIn elettrostatica, ricavano gli stessi risultati ma Gauss è spesso più semplice da applicare."}, {"n": 94, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Una sfera conduttrice di raggio R = 0,1 m ha Q = 1 µC. Calcola E a r = 0,05 m (interno) e r = 0,2 m (esterno).", "risposta": "Interno (r = 0,05 m < R): E = 0 (conduttore in equilibrio)\nEsterno (r = 0,2 m > R): E = kQ/r² = 9×10⁹×10⁻⁶/(0,04) = 225000 N/C ≈ 2,25×10⁵ N/C\n(Come se tutta la carica fosse nel centro)"}, {"n": 95, "tipo": "T", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Qual è l'unità di misura del flusso elettrico? Scrivi le equivalenze.", "risposta": "Unità SI: N·m²/C\nEquivalenza: N·m²/C = V·m\n(poiché V = N·m/C → V·m = N·m²/C ✓)\nIl flusso è positivo se le linee escono dalla superficie, negativo se entrano."}, {"n": 96, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Puoi avere Φ > 0 su una parte di superficie chiusa e Φ < 0 su un'altra parte? Il teorema di Gauss riguarda il flusso totale o parziale?", "risposta": "Sì: su parti della superficie dove E esce, Φ > 0; dove E entra, Φ < 0.\nIl teorema di Gauss riguarda il FLUSSO TOTALE (somma su tutta la superficie chiusa).\nSolo il totale è uguale a Q_int/ε₀; le parti singole possono essere qualsiasi valore."}, {"n": 97, "tipo": "E", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Tre cariche q₁ = +2 µC, q₂ = −3 µC, q₃ = +1 µC sono all'interno di una superficie chiusa S. Una quarta carica q₄ = +5 µC è all'esterno. Calcola Φ_tot attraverso S.", "risposta": "Solo le cariche interne contribuiscono:\nQ_int = q₁ + q₂ + q₃ = 2 − 3 + 1 = 0 µC\nΦ = Q_int/ε₀ = 0\n(q₄ esterna non contribuisce al flusso totale)"}, {"n": 98, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Spiega perché il campo all'interno di una cavità in un conduttore carico è zero, anche se la cavità è vuota.", "risposta": "Il conduttore è in equilibrio → E = 0 nel metallo.\nUna superficie gaussiana tracciata nel metallo (che circonda la cavità) ha Φ = 0 → Q_cav = 0.\nNella cavità non ci sono cariche → il campo nella cavità è zero.\nEffetto di schermatura elettrostatica (gabbia di Faraday)."}, {"n": 99, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Come giustifica il teorema di Gauss il fatto che all'esterno di una sfera uniformemente carica il campo è come quello di una carica puntiforme?", "risposta": "Per simmetria sferica, si sceglie una superficie gaussiana sferica di raggio r > R.\nE è costante sulla superficie (simmetria) → Φ = E·4πr² = Q/ε₀\nQuindi E = Q/(4πε₀r²) = kQ/r²: identico a una carica puntiforme Q al centro.\nLa simmetria sferica garantisce che la distribuzione interna non importa."}, {"n": 100, "tipo": "R", "sezione": "06 · Il flusso e il teorema di Gauss", "domanda": "Riassumi i tre risultati fondamentali ottenibili con il teorema di Gauss in situazioni simmetriche.", "risposta": "1. SFERA: E_ext = kQ/r² (identico a carica puntiforme); E_int = 0 nei conduttori\n2. PIANO INFINITO: E = σ/(2ε₀) costante (indipendente dalla distanza)\n3. FILO INFINITO: E = λ/(2πε₀r) (decresce con 1/r, non 1/r²)\nOgni caso usa una superficie gaussiana sfruttando la simmetria."}];

let deck = [...ALL_CARDS];
let currentIdx = 0;
let isFlipped = false;
let filterTipo = 'A';
let filterSez = 'A';

const TIPO_LABEL = { T: 'TEORIA', E: 'ESERCIZIO', R: 'RAGIONAMENTO' };

function applyFilters() {
  deck = ALL_CARDS.filter(c => {
    const tipoOk = filterTipo === 'A' || c.tipo === filterTipo;
    const sezOk  = filterSez === 'A'  || c.sezione.startsWith(filterSez);
    return tipoOk && sezOk;
  });
  currentIdx = 0;
  isFlipped = false;
  updateCard();
  updatePills();
  updateProgress();
}

function setFilter(f) {
  filterTipo = f;
  applyFilters();
}

function setSezione(v) {
  filterSez = v;
  applyFilters();
}

function shuffleDeck() {
  for (let i = deck.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [deck[i], deck[j]] = [deck[j], deck[i]];
  }
  currentIdx = 0;
  isFlipped = false;
  updateCard();
  updateProgress();
}

function resetDeck() {
  filterTipo = 'A'; filterSez = 'A';
  document.getElementById('sezioneFilter').value = 'A';
  deck = [...ALL_CARDS];
  currentIdx = 0; isFlipped = false;
  updateCard(); updatePills(); updateProgress();
}

function flipCard() {
  isFlipped = !isFlipped;
  document.getElementById('cardInner').classList.toggle('flipped', isFlipped);
}

function nextCard() {
  if (currentIdx < deck.length - 1) {
    currentIdx++;
    isFlipped = false;
    document.getElementById('cardInner').classList.remove('flipped');
    updateCard();
    updateProgress();
  }
}

function prevCard() {
  if (currentIdx > 0) {
    currentIdx--;
    isFlipped = false;
    document.getElementById('cardInner').classList.remove('flipped');
    updateCard();
    updateProgress();
  }
}

function updateCard() {
  if (deck.length === 0) {
    document.getElementById('cardScene').innerHTML =
      '<div class="empty-state"><p style="font-size:2rem">🔍</p><p style="margin-top:12px">Nessuna flashcard trovata per i filtri selezionati.</p></div>';
    document.getElementById('btnPrev').disabled = true;
    document.getElementById('btnNext').disabled = true;
    return;
  }

  const c = deck[currentIdx];
  const tipo = c.tipo;
  const color = tipo === 'T' ? 'var(--teal)' : tipo === 'E' ? 'var(--gold)' : 'var(--orange)';

  // Front
  document.getElementById('frontBadge').textContent = TIPO_LABEL[tipo];
  document.getElementById('frontNum').textContent = '#' + String(c.n).padStart(3,'0');
  document.getElementById('frontSezione').textContent = c.sezione;
  document.getElementById('frontText').textContent = c.domanda;

  // Back
  document.getElementById('backBadge').textContent = TIPO_LABEL[tipo];
  document.getElementById('backNum').textContent = '#' + String(c.n).padStart(3,'0');
  document.getElementById('backSezione').textContent = c.sezione;
  document.getElementById('backText').textContent = c.risposta;

  // tipo class on card-inner
  const inner = document.getElementById('cardInner');
  inner.className = inner.className.replace(/tipo-\w/g,'');
  inner.classList.add('tipo-' + tipo);

  // nav buttons
  document.getElementById('btnPrev').disabled = currentIdx === 0;
  document.getElementById('btnNext').disabled = currentIdx === deck.length - 1;
}

function updateProgress() {
  const total = deck.length;
  const cur   = total === 0 ? 0 : currentIdx + 1;
  const pct   = total === 0 ? 0 : (cur / total * 100).toFixed(1);
  document.getElementById('progressFill').style.width = pct + '%';
  document.getElementById('progressLabel').textContent = cur + ' / ' + total;
}

function updatePills() {
  document.querySelectorAll('#filterRow .pill').forEach(p => {
    const f = p.dataset.filter;
    p.className = 'pill';
    if (f === filterTipo) p.classList.add('active-' + f);
  });
  // update counts in pills
  const counts = { A: ALL_CARDS.length, T: 0, E: 0, R: 0 };
  ALL_CARDS.filter(c => filterSez === 'A' || c.sezione.startsWith(filterSez))
           .forEach(c => counts[c.tipo]++);
  document.querySelectorAll('#filterRow .pill').forEach(p => {
    const f = p.dataset.filter;
    const icons = { A:'Tutte', T:'🩵 Teoria', E:'🟡 Esercizio', R:'🟠 Ragionamento' };
    const n = f === 'A' ? ALL_CARDS.filter(c => filterSez==='A'||c.sezione.startsWith(filterSez)).length : counts[f];
    p.textContent = icons[f] + ' (' + n + ')';
  });
}

// Keyboard nav
document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight') nextCard();
  else if (e.key === 'ArrowLeft') prevCard();
  else if (e.key === ' ') { e.preventDefault(); flipCard(); }
  else if (e.key === 's' || e.key === 'S') shuffleDeck();
});

// Init
applyFilters();
</script>
</body>
</html>