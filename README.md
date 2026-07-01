# jeff-schoenau-usask
Graduate inquiry portfolio — Prof. Schoenau, USask
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OLADIPUPO, Erioluwa Oluwabamise · Prof. Jeff Schoenau · University of Saskatchewan</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --green:   #1c3d2c;
  --cream:   #f5f0e7;
  --clay-l:  #faeee4;
  --ink:     #191911;
  --muted:   #6b6b5a;
  --border:  rgba(0,0,0,0.085);
  --white:   #ffffff;
}

body {
  font-family: 'Outfit', system-ui, sans-serif;
  background: var(--cream);
  color: var(--ink);
  min-height: 100vh;
  padding: 2.25rem 1.25rem 3.5rem;
}
.page { max-width: 700px; margin: 0 auto; }

@keyframes fadeUp { from { opacity:0; transform:translateY(15px); } to { opacity:1; transform:translateY(0); } }
@keyframes pulse  { 0%,100%{opacity:1;} 50%{opacity:0.28;} }

.a1{animation:fadeUp .5s 0.00s ease both;}
.a2{animation:fadeUp .5s 0.10s ease both;}
.a3{animation:fadeUp .5s 0.17s ease both;}
.a4{animation:fadeUp .5s 0.24s ease both;}
.a5{animation:fadeUp .5s 0.30s ease both;}
.a6{animation:fadeUp .5s 0.36s ease both;}
.a7{animation:fadeUp .5s 0.42s ease both;}
.a8{animation:fadeUp .5s 0.48s ease both;}

.dot { width:7px;height:7px;border-radius:50%;background:#7dc97a;flex-shrink:0;animation:pulse 2s ease-in-out infinite; }
.eyebrow { font-size:9.5px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:.55rem; }
.divider  { font-size:9.5px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:.4rem;padding-left:.1rem; }

/* ─── HERO ─── */
.hero {
  background: var(--green);
  border-radius: 20px;
  padding: 3rem 2.5rem 2.75rem;
  position: relative; overflow: hidden;
  margin-bottom: 1.25rem;
}
.bubble { position:absolute;border-radius:50%;pointer-events:none; }
.b1 { width:250px;height:250px;background:rgba(196,98,45,.13);bottom:-70px;right:-55px; }
.b2 { width:100px;height:100px;background:rgba(255,255,255,.04);top:-25px;right:95px; }
.b3 { width:50px;height:50px;background:rgba(125,201,100,.09);top:55px;right:208px; }

.live-badge {
  display:inline-flex;align-items:center;gap:7px;
  background:rgba(255,255,255,.10);border:.5px solid rgba(255,255,255,.20);
  border-radius:30px;padding:5px 14px;
  font-size:10px;letter-spacing:1px;text-transform:uppercase;
  color:rgba(255,255,255,.75);margin-bottom:1.5rem;
}
.hero-surname  { font-size:.78rem;letter-spacing:2.5px;text-transform:uppercase;color:rgba(255,255,255,.35);margin-bottom:.2rem; }
.hero-name     { font-family:'Playfair Display',Georgia,serif;font-size:3rem;font-weight:700;color:#f3ede0;line-height:1.06;margin-bottom:.2rem; }
.hero-fullname { font-size:.75rem;color:rgba(255,255,255,.32);letter-spacing:.5px;margin-bottom:1rem; }
.hero-sub      { font-size:.85rem;color:rgba(255,255,255,.52);line-height:1.65;margin-bottom:1.75rem; }

.tags { display:flex;flex-wrap:wrap;gap:7px; }
.tag  { background:rgba(255,255,255,.08);border:.5px solid rgba(255,255,255,.14);border-radius:5px;padding:4px 11px;font-size:11px;color:rgba(255,255,255,.68); }
.tag.hot { background:rgba(196,98,45,.28);border-color:rgba(196,98,45,.45);color:#f5c09a; }

/* ─── THESIS ─── */
.thesis-card {
  background:var(--white);border:.5px solid var(--border);
  border-left:3.5px solid var(--green);
  border-radius:0 16px 16px 0;
  padding:1.5rem 1.75rem;margin-bottom:1.25rem;
}
.thesis-title {
  font-family:'Playfair Display',Georgia,serif;
  font-size:1.07rem;font-weight:400;
  color:var(--ink);line-height:1.65;margin-bottom:1.1rem;
}
.pillars { display:grid;grid-template-columns:repeat(auto-fit,minmax(133px,1fr));gap:9px;margin-bottom:1.1rem; }
.pillar  { background:var(--cream);border:.5px solid var(--border);border-radius:10px;padding:.85rem; }
.picon   { width:32px;height:32px;border-radius:7px;display:flex;align-items:center;justify-content:center;font-size:9.5px;font-weight:500;letter-spacing:.3px;margin-bottom:8px; }
.plabel  { font-size:11.5px;font-weight:500;line-height:1.35;color:var(--ink); }
.psub    { font-size:10px;color:var(--muted);margin-top:2px;line-height:1.4; }
.thesis-desc { font-size:13px;color:var(--muted);line-height:1.7; }

/* ─── STATEMENT ─── */
.stmt-card {
  background:var(--white);border:.5px solid var(--border);
  border-radius:16px;padding:1.75rem 1.85rem;margin-bottom:1.25rem;
  position:relative;overflow:hidden;
}
.stmt-card::before {
  content:'\201C';
  position:absolute;top:.6rem;right:1.5rem;
  font-family:'Playfair Display',serif;
  font-size:6rem;line-height:1;
  color:rgba(28,61,44,.055);pointer-events:none;
}
.stmt-p { font-size:13.5px;color:var(--muted);line-height:1.84;margin-bottom:.95rem; }
.stmt-p:last-child { margin-bottom:0; }

/* ─── ANALYTICAL LAB ─── */
.lab-card {
  background:var(--green);border-radius:16px;
  padding:1.75rem;margin-bottom:1.25rem;
  position:relative;overflow:hidden;
}
.lb1 { width:180px;height:180px;background:rgba(255,255,255,.04);bottom:-55px;right:-45px; }
.lb2 { width:75px;height:75px;background:rgba(196,98,45,.11);top:-22px;left:190px; }

.lab-eyebrow { font-size:9.5px;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,.38);margin-bottom:.55rem; }
.lab-heading  { font-family:'Playfair Display',serif;font-size:1.2rem;font-weight:400;color:#f3ede0;margin-bottom:.2rem;line-height:1.35; }
.lab-sub      { font-size:.78rem;color:rgba(255,255,255,.38);margin-bottom:.9rem; }
.lab-body     { font-size:12.5px;color:rgba(255,255,255,.53);line-height:1.75;margin-bottom:1.25rem; }

.lab-partner-badge {
  display:inline-flex;align-items:center;gap:6px;
  background:rgba(196,98,45,.22);border:.5px solid rgba(196,98,45,.35);
  border-radius:20px;padding:4px 12px;
  font-size:10px;color:#f5c09a;margin-bottom:1rem;
}

.analyses-grid { display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:1.1rem; }
@media(max-width:480px){ .analyses-grid { grid-template-columns:1fr 1fr; } }

.analysis-col {
  background:rgba(255,255,255,.07);border:.5px solid rgba(255,255,255,.10);
  border-radius:10px;padding:.85rem .9rem;
}
.analysis-col-label { font-size:9px;letter-spacing:1.5px;text-transform:uppercase;color:rgba(255,255,255,.38);margin-bottom:.55rem; }
.analysis-col-head  { font-size:11.5px;font-weight:600;color:rgba(255,255,255,.85);margin-bottom:.5rem; }
.analysis-list      { list-style:none;padding:0; }
.analysis-list li   { font-size:10px;color:rgba(255,255,255,.45);line-height:1.6;padding:1.5px 0; }
.analysis-list li::before { content:'·';margin-right:5px;color:rgba(255,255,255,.25); }

.lab-extra {
  background:rgba(255,255,255,.05);border:.5px solid rgba(255,255,255,.08);
  border-radius:8px;padding:.75rem 1rem;
  font-size:11.5px;color:rgba(255,255,255,.48);line-height:1.65;
}

/* ─── GENERIC CARD ─── */
.card { background:var(--white);border:.5px solid var(--border);border-radius:16px;padding:1.5rem 1.75rem;margin-bottom:1.25rem; }
.card-heading { font-size:.95rem;font-weight:500;color:var(--ink);margin-bottom:.7rem; }

.skill-wrap { display:flex;flex-wrap:wrap;gap:6px; }
.sk { background:var(--cream);border:.5px solid var(--border);border-radius:5px;padding:4px 10px;font-size:11.5px;color:var(--muted); }

/* ─── REFERENCE CARD ─── */
.ref-card {
  background:var(--white);border:.5px solid var(--border);
  border-radius:16px;padding:1.5rem 1.75rem;margin-bottom:1.25rem;
}
.ref-inner {
  display:grid;grid-template-columns:1fr 1fr;gap:1rem;
}
@media(max-width:480px){ .ref-inner { grid-template-columns:1fr; } }

.ref-person {
  background:var(--cream);border:.5px solid var(--border);
  border-radius:12px;padding:1rem 1.1rem;
}
.ref-name    { font-size:13.5px;font-weight:600;color:var(--ink);margin-bottom:.25rem; }
.ref-role    { font-size:11px;color:var(--muted);line-height:1.5;margin-bottom:.55rem; }
.ref-detail  { font-size:11px;color:var(--muted);line-height:1.6; }
.ref-detail a { color:var(--green);text-decoration:none;border-bottom:.5px solid rgba(28,61,44,.25); }
.ref-detail a:hover { border-bottom-color:var(--green); }
.ref-badge   {
  display:inline-block;margin-bottom:.55rem;
  background:var(--green);color:rgba(255,255,255,.8);
  font-size:9px;letter-spacing:1px;text-transform:uppercase;
  border-radius:4px;padding:2px 8px;
}
.ref-placeholder {
  background:rgba(28,61,44,.04);border:.5px dashed rgba(28,61,44,.18);
  border-radius:12px;padding:1rem 1.1rem;
  display:flex;align-items:center;justify-content:center;text-align:center;
}
.ref-placeholder-text { font-size:11.5px;color:rgba(107,107,90,.6);line-height:1.6; }

/* ─── CONTACT ─── */
.contact-grid { display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1.25rem; }
@media(max-width:420px){ .contact-grid { grid-template-columns:1fr; } }
.contact-label { font-size:9.5px;letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);margin-bottom:4px; }
.contact-value { font-size:13px;color:var(--ink);line-height:1.45;word-break:break-word; }
.contact-value a { color:var(--ink);text-decoration:none;border-bottom:.5px solid rgba(0,0,0,.12); }
.contact-value a:hover { color:var(--green);border-bottom-color:var(--green); }

.link-divider { border:none;border-top:.5px solid var(--border);margin-bottom:1rem; }
.link-item {
  display:flex;align-items:center;gap:12px;
  padding:.7rem .9rem;border-radius:10px;
  background:var(--cream);border:.5px solid var(--border);
  text-decoration:none;color:var(--ink);
  transition:border-color .15s;
}
.link-item:hover { border-color:rgba(28,61,44,.35); }
.link-icon  { width:34px;height:34px;border-radius:8px;flex-shrink:0;display:flex;align-items:center;justify-content:center; }
.link-label { font-size:12px;font-weight:500; }
.link-url   { font-size:10.5px;color:var(--muted);margin-top:1px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap; }

/* ─── STATUS BAR ─── */
.status-bar {
  background:var(--green);border-radius:12px;
  padding:.9rem 1.5rem;
  display:flex;align-items:center;justify-content:space-between;
  flex-wrap:wrap;gap:10px;
}
.status-left  { font-size:12px;color:rgba(255,255,255,.48); }
.status-right {
  display:flex;align-items:center;gap:6px;
  background:rgba(125,201,100,.15);border:.5px solid rgba(125,201,100,.3);
  border-radius:30px;padding:4px 13px;
  font-size:10.5px;color:#8ed98a;letter-spacing:.3px;
}
</style>
</head>
<body>
<div class="page">

  <!-- ─── HERO ─── -->
  <div class="hero a1">
    <div class="bubble b1"></div>
    <div class="bubble b2"></div>
    <div class="bubble b3"></div>
    <div class="live-badge"><div class="dot"></div>Graduate Studies Inquiry — University of Saskatchewan</div>
    <div class="hero-surname">Oladipupo</div>
    <div class="hero-name">Erioluwa<br>Oluwabamise</div>
    <div class="hero-fullname">OLADIPUPO, Erioluwa Oluwabamise</div>
    <div class="hero-sub">
      B.Agric · Soil Resources &amp; Environmental Management<br>
      Ekiti State University · Class of 2026
    </div>
    <div class="tags">
      <span class="tag">Soil Science</span>
      <span class="tag">Soil Fertility</span>
      <span class="tag">Organic Amendments</span>
      <span class="tag">Nutrient Cycling</span>
      <span class="tag">Soil Physics</span>
      <span class="tag">4R Nutrient Stewardship</span>
      <span class="tag hot">Schoenau Lab · USask</span>
    </div>
  </div>

  <!-- ─── THESIS ─── -->
  <div class="divider a2">Undergraduate Research</div>
  <div class="thesis-card a2">
    <div class="eyebrow">Final-Year Thesis · Supervised by Prof. G.O. Awe</div>
    <div class="thesis-title">
      Tomato Performance and Soil Physical Properties as Affected by Different Levels of Black Soldier Fly Frass Fertilizer and Drip Irrigation Amount under Open-Field Conditions
    </div>
    <div class="pillars">
      <div class="pillar">
        <div class="picon" style="background:#eaf2e5;color:#2a5c38;">BSF</div>
        <div class="plabel">BSF Frass Fertilizer</div>
        <div class="psub">Insect-derived organic amendment rates</div>
      </div>
      <div class="pillar">
        <div class="picon" style="background:#e4edf8;color:#1a4882;">H₂O</div>
        <div class="plabel">Drip Irrigation</div>
        <div class="psub">Varied water application levels</div>
      </div>
      <div class="pillar">
        <div class="picon" style="background:#faeee4;color:#7a3410;">YLD</div>
        <div class="plabel">Tomato Performance</div>
        <div class="psub">Growth, yield &amp; quality metrics</div>
      </div>
      <div class="pillar">
        <div class="picon" style="background:#f0ebe2;color:#5a4020;">SΦ</div>
        <div class="plabel">Soil Physical Props</div>
        <div class="psub">Structure, bulk density, moisture</div>
      </div>
    </div>
    <div class="thesis-desc">
      An open-field study examining how insect-derived organic fertilizers and precision water delivery interact to influence crop productivity and the underlying soil physical environment — research that demanded hands-on soil sampling, laboratory characterisation, and statistical modelling across treatment plots.
    </div>
  </div>

  <!-- ─── APPLICATION STATEMENT ─── -->
  <div class="divider a3">Application Statement</div>
  <div class="stmt-card a3">
    <div class="eyebrow">Why I want to join Prof. Schoenau's Research Group</div>
    <p class="stmt-p">
      My interest in Prof. Schoenau's research group grows directly from my undergraduate thesis, which examined how Black Soldier Fly frass fertilizer and drip irrigation interact to influence tomato performance and soil physical properties. That work positioned BSF frass as an organic amendment — tracking how its application affected bulk density, saturated hydraulic conductivity, and available nutrient pools across treatment plots. The questions I could not fully resolve were the ones your group has been systematically answering for decades: how organic amendments cycle nutrients through the soil, how their interactions with soil physical structure determine nutrient use efficiency, and how management placement and timing decisions govern what crops actually receive.
    </p>
    <p class="stmt-p">
      The connection I see is specific. Prof. Schoenau's work on amendment with manures and biochar and their effects on GHG fluxes, nitrogen and phosphorus uptake in intercropping systems, and subsoiling effects on soil structure and permeability speaks directly to the physical and chemical dimensions of what I measured in my own experiment — but with the methodological rigour and comparative depth that a field-scale undergraduate thesis cannot achieve. The 4R fertilization framework — right source, rate, time, and place — is precisely the lens I want to apply to organic amendments like BSF frass, which I believe represent an underexplored frontier in nutrient stewardship for both tropical and temperate agricultural systems.
    </p>
    <p class="stmt-p">
      I am writing to explore whether there is an opportunity to pursue graduate studies in your group. My background equips me to contribute to field and laboratory work from day one — soil sampling, physical property characterisation, experimental design, and data analysis. Saskatchewan's prairie agricultural soils present a fascinating contrast to the tropical Alfisols I worked with in Nigeria, and I believe that cross-ecosystem perspective could be a productive asset in your research programme. I would be grateful for the opportunity to discuss whether my profile aligns with any current or upcoming graduate projects in your group.
    </p>
  </div>

  <!-- ─── RESEARCH GROUP ─── -->
  <div class="divider a4">Research Group</div>
  <div class="lab-card a4">
    <div class="bubble lb1"></div>
    <div class="bubble lb2"></div>
    <div class="lab-eyebrow">University of Saskatchewan · Soil Science</div>
    <div class="lab-heading">Schoenau Soil Nutrient Management Lab</div>
    <div class="lab-sub">Prairie Agricultural Soils — 4R Fertilization · Organic Amendments · Nutrient Cycling</div>
    <div class="lab-partner-badge"><div class="dot"></div>Funded by NSERC · Sask Agriculture · Western Grains Research Foundation</div>
    <div class="lab-body">
      Prof. Jeff Schoenau holds the Saskatchewan Ministry of Agriculture SRP Chair in Soil Nutrient Management in the Department of Soil Science at the University of Saskatchewan. His group conducts field and laboratory research on soil management strategies to improve soil fertility, productivity, and health — with emphasis on prairie agricultural soils, 4R fertilization practices, effective utilization of manures and organic amendments, and novel nutrient and water management practices to maximise efficiencies across crop and rangeland systems.
    </div>
    <div class="analyses-grid">
      <div class="analysis-col">
        <div class="analysis-col-label">4R Fertilization</div>
        <div class="analysis-col-head">Nutrient Stewardship</div>
        <ul class="analysis-list">
          <li>Right source selection</li>
          <li>Rate optimisation</li>
          <li>Timing and placement</li>
          <li>Micronutrient management</li>
          <li>Nutrient use efficiency</li>
          <li>Fertilizer-soil interactions</li>
        </ul>
      </div>
      <div class="analysis-col">
        <div class="analysis-col-label">Organic Amendments</div>
        <div class="analysis-col-head">Carbon &amp; Nutrient Cycling</div>
        <ul class="analysis-list">
          <li>Manure utilisation</li>
          <li>Biochar amendment effects</li>
          <li>GHG flux monitoring</li>
          <li>C and N mineralisation</li>
          <li>Labile C and N fractions</li>
          <li>Amendment-soil interactions</li>
        </ul>
      </div>
      <div class="analysis-col">
        <div class="analysis-col-label">Soil Health</div>
        <div class="analysis-col-head">Structure &amp; Productivity</div>
        <ul class="analysis-list">
          <li>Soil organic matter</li>
          <li>Soil carbon dynamics</li>
          <li>Subsoiling and permeability</li>
          <li>Salt-affected soils</li>
          <li>Cropping system effects</li>
          <li>Prairie soil health indicators</li>
        </ul>
      </div>
    </div>
    <div class="lab-extra">
      <strong style="color:rgba(255,255,255,.7);font-weight:500;">Notable:</strong> Co-developer of the Plant Root Simulator (PRS) technology — a field-deployable ion-exchange resin probe for in-situ nutrient supply assessment — recognised with the NSERC 2004 Synergy Award for Innovation. Research spans field, greenhouse, and laboratory scales across commodity crops including wheat, canola, pulse, and perennial forage systems.
    </div>
  </div>

  <!-- ─── SKILLS ─── -->
  <div class="card a5">
    <div class="eyebrow">What I Bring</div>
    <div class="card-heading">Research Skills &amp; Technical Competencies</div>
    <div class="skill-wrap">
      <span class="sk">Soil sampling &amp; profiling</span>
      <span class="sk">Bulk density analysis</span>
      <span class="sk">Particle size analysis (pipette)</span>
      <span class="sk">Saturated hydraulic conductivity</span>
      <span class="sk">Soil water retention curves</span>
      <span class="sk">Organic matter (Walkley-Black)</span>
      <span class="sk">Total N (Kjeldahl)</span>
      <span class="sk">Available P (Bray &amp; Kurtz)</span>
      <span class="sk">Exchangeable cations</span>
      <span class="sk">AAS &amp; flame photometry</span>
      <span class="sk">Drip irrigation management</span>
      <span class="sk">Field experimental design (RCBD)</span>
      <span class="sk">R statistical software</span>
      <span class="sk">Scientific writing</span>
      <span class="sk">Lab safety awareness</span>
    </div>
  </div>

  <!-- ─── ACADEMIC REFERENCE ─── -->
  <div class="divider a6">Academic Reference</div>
  <div class="ref-card a6">
    <div class="eyebrow">Thesis Supervisor</div>
    <div class="ref-inner">

      <div class="ref-person">
        <div class="ref-badge">Academic Referee</div>
        <div class="ref-name">Prof. Gabriel Oladele Awe</div>
        <div class="ref-role">
          CNPq Research Fellow<br>
          Dept. of Nuclear Energy<br>
          Federal University of Pernambuco<br>
          Recife, Pernambuco — Brazil
        </div>
        <div class="ref-role" style="margin-top:.4rem;padding-top:.4rem;border-top:.5px solid rgba(0,0,0,.07);">
          Concurrent Appointment<br>
          Dept. of Soil Resources &amp; Environmental Management<br>
          Ekiti State University, Ado Ekiti — Nigeria
        </div>
        <div class="ref-detail" style="margin-top:.55rem;">
          <strong style="color:var(--ink);">Relationship:</strong> Undergraduate thesis supervisor<br>
          <strong style="color:var(--ink);">Email:</strong>
          <a href="mailto:gabrielolaawe@yahoo.com">gabrielolaawe@yahoo.com</a>
        </div>
      </div>

      <div class="ref-placeholder">
        <div class="ref-placeholder-text">
          <div style="font-size:1.5rem;margin-bottom:.4rem;opacity:.3;">+</div>
          Second referee available upon request<br>
          <span style="font-size:10px;opacity:.7;">(Professional — SIWES placement,<br>Afe Babalola University Farms)</span>
        </div>
      </div>

    </div>
  </div>

  <!-- ─── CONTACT & LINKS ─── -->
  <div class="divider a7">Contact &amp; Links</div>
  <div class="card a7">
    <div class="eyebrow">Get in touch</div>
    <div class="contact-grid">
      <div>
        <div class="contact-label">Email</div>
        <div class="contact-value">
          <a href="mailto:erioluwaoladipupo12@gmail.com">erioluwaoladipupo12@gmail.com</a>
        </div>
      </div>
      <div>
        <div class="contact-label">Phone</div>
        <div class="contact-value">
          <a href="tel:+2347061650990">(+234) 706 165 0990</a>
        </div>
      </div>
    </div>
    <hr class="link-divider">
    <a class="link-item" href="https://www.linkedin.com/in/erioluwa-oladipupo-174939382" target="_blank" rel="noopener">
      <div class="link-icon" style="background:#0a66c2;">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="white" xmlns="http://www.w3.org/2000/svg">
          <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
        </svg>
      </div>
      <div style="min-width:0;">
        <div class="link-label">LinkedIn</div>
        <div class="link-url">linkedin.com/in/erioluwa-oladipupo-174939382</div>
      </div>
    </a>
  </div>

  <!-- ─── STATUS BAR ─── -->
  <div class="status-bar a8">
    <div class="status-left">EKSU · B.Agric 2026 · Nigeria → USask · MSc/PhD Inquiry</div>
    <div class="status-right"><div class="dot"></div>Cold outreach in progress</div>
  </div>

</div>
</body>
</html>

