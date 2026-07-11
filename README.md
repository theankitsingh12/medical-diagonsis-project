# medical-diagonsis-project
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ArogyaAI — आपका स्वास्थ्य साथी</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Hind:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #FAFAF6;
    --bg-soft: #F2F6F1;
    --panel: #FFFFFF;
    --teal: #0C6B58;
    --teal-dark: #073F33;
    --teal-tint: #E4F0EC;
    --marigold: #E8952B;
    --marigold-soft: #FCEBD2;
    --ink: #17241F;
    --muted: #5C6B63;
    --line: #E2E7DF;
    --danger: #B23A32;
    --danger-soft: #F7E4E1;
    --amber: #B87A1A;
    --amber-soft: #FCF1DD;
    --ok: #2F7A52;
    --ok-soft: #E5F3EA;
    --radius: 16px;
    --shadow: 0 10px 30px rgba(11,45,36,0.08);
  }
 
  *{ box-sizing: border-box; }
  html{ scroll-behavior: smooth; }
  body{
    margin:0;
    background: var(--bg);
    color: var(--ink);
    font-family: 'Hind', sans-serif;
    font-size: 16px;
    line-height: 1.6;
  }
  h1,h2,h3,h4{
    font-family: 'Baloo 2', sans-serif;
    margin: 0 0 .4em 0;
    line-height: 1.15;
    color: var(--teal-dark);
  }
  a{ color: inherit; }
  p{ margin: 0 0 1em 0; }
  section{ padding: 84px 24px; }
  .wrap{ max-width: 1120px; margin: 0 auto; }
  .eyebrow{
    font-family: 'Hind', sans-serif;
    font-weight: 700;
    letter-spacing: .12em;
    text-transform: uppercase;
    font-size: .75rem;
    color: var(--marigold);
    margin-bottom: 10px;
    display:flex; align-items:center; gap:8px;
  }
  .eyebrow::before{
    content:"";
    width: 18px; height: 2px; background: var(--marigold); display:inline-block; border-radius: 2px;
  }
  button{ font-family: inherit; cursor: pointer; }
  :focus-visible{ outline: 3px solid var(--marigold); outline-offset: 2px; }
 
  @media (prefers-reduced-motion: reduce){
    *{ animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; }
  }
 
  /* ---------- NAV ---------- */
  header{
    position: sticky; top:0; z-index: 50;
    background: rgba(250,250,246,0.92);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
  }
  nav{
    max-width: 1120px; margin: 0 auto; padding: 14px 24px;
    display:flex; align-items:center; justify-content:space-between;
  }
  .brand{ display:flex; align-items:center; gap:10px; font-family:'Baloo 2'; font-weight:700; font-size:1.3rem; color: var(--teal-dark); }
  .brand svg{ width:34px; height:34px; }
  .navlinks{ display:flex; gap: 28px; align-items:center; }
  .navlinks a{
    text-decoration:none; font-weight:600; color: var(--teal-dark); font-size:.95rem;
    padding: 6px 2px; border-bottom: 2px solid transparent;
  }
  .navlinks a:hover{ border-color: var(--marigold); }
  .lang-toggle{
    display:flex; border:1.5px solid var(--teal); border-radius: 999px; overflow:hidden;
  }
  .lang-toggle button{
    border:none; background: transparent; padding: 6px 14px; font-weight:700; font-size:.85rem; color: var(--teal);
  }
  .lang-toggle button.active{ background: var(--teal); color: #fff; }
  .navcta{
    background: var(--marigold); color:#fff; border:none; padding:10px 20px; border-radius: 999px;
    font-weight:700; font-size:.9rem; box-shadow: var(--shadow);
  }
  .mobile-only{ display:none; }
  @media (max-width: 860px){
    .navlinks a.hide-mobile{ display:none; }
    .navcta{ display:none; }
  }
 
  /* ---------- HERO ---------- */
  .hero{
    padding: 64px 24px 40px;
    background: radial-gradient(1200px 500px at 80% -10%, var(--teal-tint), transparent 60%);
  }
  .hero-grid{
    display:grid; grid-template-columns: 1.1fr .9fr; gap: 48px; align-items:center;
  }
  @media (max-width: 900px){ .hero-grid{ grid-template-columns: 1fr; } }
  .hero h1{ font-size: clamp(2rem, 4vw, 3rem); }
  .hero .sub{ color: var(--muted); font-size: 1.1rem; max-width: 46ch; }
  .hero-ctas{ display:flex; gap:14px; margin-top: 28px; flex-wrap:wrap; }
  .btn-primary{
    background: var(--teal); color:#fff; border:none; padding:14px 26px; border-radius: 999px;
    font-weight:700; font-size:1rem; box-shadow: var(--shadow);
  }
  .btn-ghost{
    background: transparent; color: var(--teal-dark); border: 1.5px solid var(--teal); padding:13px 24px; border-radius:999px;
    font-weight:700; font-size:1rem;
  }
  .disclaimer-pill{
    margin-top: 22px; display:inline-flex; gap:8px; align-items:flex-start; font-size: .85rem; color: var(--amber);
    background: var(--amber-soft); border: 1px solid #EFD9A8; padding: 10px 14px; border-radius: 12px; max-width: 52ch;
  }
 
  /* Signature pulse-rangoli */
  .pulse-wrap{ position:relative; display:flex; align-items:center; justify-content:center; }
  .rangoli{
    position:absolute; width: 320px; height:320px;
  }
  .petal{
    position:absolute; left:50%; top:50%; width: 10px; height: 46px;
    background: var(--marigold);
    border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
    transform-origin: 50% 160px;
    opacity: .18;
    animation: bloom 1.8s ease-in-out infinite;
  }
  @keyframes bloom{
    0%, 100% { opacity:.12; transform-origin: 50% 160px; }
    45%{ opacity:.55; }
    50%{ opacity:.75; }
    55%{ opacity:.55; }
  }
  .ekg-box{
    position:relative; z-index:2; background: var(--panel); border-radius: 24px; box-shadow: var(--shadow);
    padding: 28px; width: min(380px, 90%); border: 1px solid var(--line);
  }
  .ekg-box svg{ width:100%; height: 90px; display:block; }
  .ekg-path{
    fill:none; stroke: var(--teal); stroke-width: 3; stroke-linecap: round; stroke-linejoin: round;
    stroke-dasharray: 340; stroke-dashoffset: 340;
    animation: draw 1.8s linear infinite;
  }
  @keyframes draw{ to{ stroke-dashoffset: 0; } }
  .ekg-caption{ display:flex; justify-content:space-between; align-items:center; margin-top: 10px; }
  .ekg-caption .label{ font-size:.8rem; color: var(--muted); font-weight:600; }
  .ekg-caption .val{ font-family:'Baloo 2'; font-weight:700; color: var(--teal); }
  .dot{ width:9px; height:9px; border-radius:50%; background: var(--ok); display:inline-block; margin-right:6px; animation: blinkdot 1.8s infinite; }
  @keyframes blinkdot{ 0%,100%{opacity:1;} 50%{opacity:.3;} }
 
  /* ---------- SEASONAL ALERT ---------- */
  .alert-strip{
    background: var(--amber-soft); border-top:1px solid #EFD9A8; border-bottom:1px solid #EFD9A8;
    padding: 14px 24px;
  }
  .alert-strip .wrap{ display:flex; gap:12px; align-items:center; max-width:1120px; margin:0 auto; }
  .alert-strip strong{ color: var(--amber); }
  .alert-strip p{ margin:0; font-size:.92rem; color: var(--ink); }
 
  /* ---------- SECTION HEADERS ---------- */
  .section-head{ max-width: 640px; margin-bottom: 40px; }
  .bg-soft{ background: var(--bg-soft); }
 
  /* ---------- SYMPTOM CHECKER ---------- */
  .checker-card{
    background: var(--panel); border-radius: var(--radius); box-shadow: var(--shadow);
    border: 1px solid var(--line); padding: 32px;
  }
  .chip-grid{ display:flex; flex-wrap:wrap; gap:10px; margin: 18px 0 26px; }
  .chip{
    border: 1.5px solid var(--line); background: #fff; padding: 10px 18px; border-radius: 999px;
    font-weight:600; font-size:.92rem; color: var(--ink); transition: all .15s ease;
  }
  .chip:hover{ border-color: var(--teal); }
  .chip.active{ background: var(--teal); color:#fff; border-color: var(--teal); }
  .checker-actions{ display:flex; gap:14px; align-items:center; flex-wrap:wrap; }
  .selected-count{ font-size:.88rem; color: var(--muted); }
  .btn-analyze{
    background: var(--teal); color:#fff; border:none; padding:14px 30px; border-radius:999px; font-weight:700;
    font-size:1rem; box-shadow: var(--shadow);
  }
  .btn-analyze:disabled{ background:#B7C8C2; box-shadow:none; cursor:not-allowed; }
  .btn-clear{ background:none; border:none; color: var(--muted); font-weight:600; text-decoration:underline; font-size:.9rem; }
 
  /* ---------- RESULTS ---------- */
  #results{ margin-top: 32px; display:none; }
  .emergency-banner{
    background: var(--danger); color:#fff; border-radius: 14px; padding: 18px 22px; margin-bottom: 20px;
    display:flex; gap:14px; align-items:center;
  }
  .emergency-banner .big{ font-family:'Baloo 2'; font-size:1.15rem; font-weight:700; }
  .emergency-banner a{ text-decoration:underline; color:#fff; }
  .result-card{
    border: 1px solid var(--line); border-radius: 14px; padding: 22px; margin-bottom: 16px; background:#fff;
  }
  .result-top{ display:flex; justify-content:space-between; align-items:flex-start; gap: 16px; flex-wrap:wrap; }
  .result-name{ font-family:'Baloo 2'; font-size:1.2rem; color: var(--teal-dark); }
  .badge{ font-size:.75rem; font-weight:700; padding:5px 12px; border-radius:999px; white-space:nowrap; }
  .badge.routine{ background: var(--ok-soft); color: var(--ok); }
  .badge.soon{ background: var(--amber-soft); color: var(--amber); }
  .badge.urgent{ background: var(--danger-soft); color: var(--danger); }
  .meter{ height:8px; background: var(--bg-soft); border-radius: 999px; overflow:hidden; margin: 12px 0; }
  .meter > div{ height:100%; background: linear-gradient(90deg, var(--teal), var(--marigold)); border-radius: 999px; }
  .result-meta{ display:flex; gap: 22px; flex-wrap:wrap; font-size:.9rem; color: var(--muted); margin-top: 6px; }
  .result-meta b{ color: var(--ink); }
  .no-match{ text-align:center; color: var(--muted); padding: 30px 0; }
 
  /* ---------- HOW IT WORKS ---------- */
  .steps{ display:grid; grid-template-columns: repeat(3,1fr); gap: 24px; }
  @media (max-width: 800px){ .steps{ grid-template-columns: 1fr; } }
  .step{ background:#fff; border:1px solid var(--line); border-radius: var(--radius); padding: 26px; }
  .step .num{ font-family:'Baloo 2'; font-size:1.6rem; color: var(--marigold); font-weight:800; }
 
  /* ---------- DOCTORS ---------- */
  .doctor-grid{ display:grid; grid-template-columns: repeat(3,1fr); gap: 22px; }
  @media (max-width: 900px){ .doctor-grid{ grid-template-columns: repeat(2,1fr); } }
  @media (max-width: 620px){ .doctor-grid{ grid-template-columns: 1fr; } }
  .doctor-card{
    background:#fff; border:1px solid var(--line); border-radius: var(--radius); padding: 22px;
    display:flex; flex-direction:column; gap:8px;
  }
  .doc-avatar{
    width:56px; height:56px; border-radius:50%; background: var(--teal-tint); color: var(--teal-dark);
    display:flex; align-items:center; justify-content:center; font-family:'Baloo 2'; font-weight:700; font-size:1.2rem;
  }
  .doc-name{ font-family:'Baloo 2'; font-weight:700; color: var(--teal-dark); font-size:1.05rem; }
  .doc-spec{ color: var(--marigold); font-weight:600; font-size:.88rem; }
  .doc-meta{ font-size:.85rem; color: var(--muted); }
  .doc-foot{ display:flex; justify-content:space-between; align-items:center; margin-top:10px; }
  .doc-fee{ font-family:'Baloo 2'; font-weight:700; color: var(--teal-dark); }
  .btn-book{ background: var(--marigold); color:#fff; border:none; padding: 8px 16px; border-radius:999px; font-weight:700; font-size:.85rem; }
 
  /* ---------- EMERGENCY NUMBERS ---------- */
  .helpline-band{ background: var(--teal-dark); color:#fff; }
  .helpline-band h2{ color:#fff; }
  .helpline-grid{ display:grid; grid-template-columns: repeat(4,1fr); gap: 18px; margin-top: 24px; }
  @media (max-width:800px){ .helpline-grid{ grid-template-columns: repeat(2,1fr); } }
  .helpline-item{
    background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.15); border-radius: 14px; padding: 20px;
  }
  .helpline-num{ font-family:'Baloo 2'; font-size: 1.8rem; font-weight:800; color: var(--marigold); }
  .helpline-label{ font-size:.85rem; opacity:.85; margin-top:4px; }
 
  /* ---------- FOOTER ---------- */
  footer{ background: var(--bg-soft); padding: 48px 24px 30px; border-top:1px solid var(--line); }
  .foot-grid{ display:flex; justify-content:space-between; gap: 24px; flex-wrap:wrap; }
  .foot-disclaimer{ max-width: 640px; font-size: .85rem; color: var(--muted); }
  .foot-brand{ font-family:'Baloo 2'; font-weight:700; color: var(--teal-dark); margin-bottom: 8px; }
  .copyright{ margin-top: 30px; font-size:.8rem; color: var(--muted); border-top:1px solid var(--line); padding-top:18px; }
</style>
</head>
<body>
 
<header>
  <nav>
    <div class="brand">
      <svg viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#0C6B58" stroke-width="2"/>
        <path d="M6 20 L14 20 L17 12 L22 28 L25 20 L34 20" stroke="#0C6B58" stroke-width="2.4" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
        <circle cx="20" cy="20" r="3" fill="#E8952B"/>
      </svg>
      <span data-en="ArogyaAI" data-hi="आरोग्यAI">ArogyaAI</span>
    </div>
    <div class="navlinks">
      <a href="#checker" class="hide-mobile" data-en="Symptom Checker" data-hi="लक्षण जांच">Symptom Checker</a>
      <a href="#doctors" class="hide-mobile" data-en="Find Doctors" data-hi="डॉक्टर खोजें">Find Doctors</a>
      <a href="#emergency" class="hide-mobile" data-en="Emergency" data-hi="आपातकाल">Emergency</a>
      <div class="lang-toggle">
        <button id="btn-en" class="active">EN</button>
        <button id="btn-hi">हिं</button>
      </div>
      <button class="navcta" onclick="document.getElementById('checker').scrollIntoView()" data-en="Check Symptoms" data-hi="जांच शुरू करें">Check Symptoms</button>
    </div>
  </nav>
</header>
 
<section class="hero">
  <div class="wrap hero-grid">
    <div>
      <div class="eyebrow" data-en="AI-Assisted Health Guidance · Made for India" data-hi="AI-सहायक स्वास्थ्य मार्गदर्शन · भारत के लिए">AI-Assisted Health Guidance · Made for India</div>
      <h1 data-en="Your health, decoded a little faster." data-hi="आपका स्वास्थ्य, थोड़ा तेज़ समझा गया।">Your health, decoded a little faster.</h1>
      <p class="sub" data-en="Describe how you're feeling, and ArogyaAI narrows down likely causes, tells you how urgent it is, and points you to the right specialist near you — in English or Hindi." data-hi="आप कैसा महसूस कर रहे हैं यह बताइए, और ArogyaAI संभावित कारणों को पहचानकर बताएगा कि यह कितना गंभीर है, और आपको सही विशेषज्ञ तक पहुंचाएगा।">Describe how you're feeling, and ArogyaAI narrows down likely causes, tells you how urgent it is, and points you to the right specialist near you — in English or Hindi.</p>
      <div class="hero-ctas">
        <button class="btn-primary" onclick="document.getElementById('checker').scrollIntoView()" data-en="Start Symptom Check" data-hi="लक्षण जांच शुरू करें">Start Symptom Check</button>
        <button class="btn-ghost" onclick="document.getElementById('doctors').scrollIntoView()" data-en="Browse Doctors" data-hi="डॉक्टर देखें">Browse Doctors</button>
      </div>
      <div class="disclaimer-pill">
        ⚠️ <span data-en="Educational demo project only. Not a real diagnostic tool — always consult a licensed doctor for medical concerns." data-hi="केवल शैक्षणिक डेमो प्रोजेक्ट। यह वास्तविक निदान उपकरण नहीं है — स्वास्थ्य समस्याओं के लिए हमेशा एक योग्य डॉक्टर से सलाह लें।">Educational demo project only. Not a real diagnostic tool — always consult a licensed doctor for medical concerns.</span>
      </div>
    </div>
    <div class="pulse-wrap">
      <div class="rangoli" id="rangoli"></div>
      <div class="ekg-box">
        <svg viewBox="0 0 340 90">
          <path class="ekg-path" d="M0 45 L60 45 L75 20 L90 70 L105 45 L130 45 L140 30 L150 45 L340 45"/>
        </svg>
        <div class="ekg-caption">
          <span class="label"><span class="dot"></span><span data-en="Model status" data-hi="मॉडल स्थिति">Model status</span></span>
          <span class="val" data-en="Ready to analyze" data-hi="विश्लेषण के लिए तैयार">Ready to analyze</span>
        </div>
      </div>
    </div>
  </div>
</section>
 
<div class="alert-strip">
  <div class="wrap">
    <span style="font-size:1.4rem;">🦟</span>
    <p><strong data-en="Monsoon health advisory:" data-hi="मानसून स्वास्थ्य सलाह:">Monsoon health advisory:</strong>
    <span data-en="Dengue, malaria and typhoid cases rise across India in the July–September window. Avoid stagnant water near your home and drink boiled/filtered water." data-hi="जुलाई-सितंबर के दौरान भारत में डेंगू, मलेरिया और टाइफाइड के मामले बढ़ते हैं। घर के पास पानी जमा न होने दें और उबला/फिल्टर किया पानी पिएं।">Dengue, malaria and typhoid cases rise across India in the July–September window. Avoid stagnant water near your home and drink boiled/filtered water.</span></p>
  </div>
</div>
 
<section id="checker" class="bg-soft">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow" data-en="Step 1" data-hi="चरण 1">Step 1</div>
      <h2 data-en="Tell us what you're feeling" data-hi="बताइए आप कैसा महसूस कर रहे हैं">Tell us what you're feeling</h2>
      <p style="color:var(--muted)" data-en="Select every symptom that applies. The more you select, the more accurate the match." data-hi="जो भी लक्षण लागू हो उसे चुनें। जितना अधिक चुनेंगे, परिणाम उतना सटीक होगा।">Select every symptom that applies. The more you select, the more accurate the match.</p>
    </div>
    <div class="checker-card">
      <div class="chip-grid" id="chipGrid"></div>
      <div class="checker-actions">
        <button class="btn-analyze" id="analyzeBtn" disabled data-en="Analyze Symptoms" data-hi="लक्षणों का विश्लेषण करें">Analyze Symptoms</button>
        <button class="btn-clear" id="clearBtn" data-en="Clear all" data-hi="सभी साफ़ करें">Clear all</button>
        <span class="selected-count" id="selCount" data-en="0 symptoms selected" data-hi="0 लक्षण चुने गए">0 symptoms selected</span>
      </div>
 
      <div id="results"></div>
    </div>
  </div>
</section>
 
<section>
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow" data-en="How it works" data-hi="यह कैसे काम करता है">How it works</div>
      <h2 data-en="Three steps to clarity" data-hi="स्पष्टता तक तीन कदम">Three steps to clarity</h2>
    </div>
    <div class="steps">
      <div class="step">
        <div class="num">01</div>
        <h3 data-en="Select symptoms" data-hi="लक्षण चुनें">Select symptoms</h3>
        <p style="color:var(--muted)" data-en="Pick from common symptoms like fever, cough, or body ache — no typing needed." data-hi="बुखार, खांसी या शरीर दर्द जैसे सामान्य लक्षणों में से चुनें — टाइप करने की ज़रूरत नहीं।">Pick from common symptoms like fever, cough, or body ache — no typing needed.</p>
      </div>
      <div class="step">
        <div class="num">02</div>
        <h3 data-en="Get a probability match" data-hi="संभावना मिलान प्राप्त करें">Get a probability match</h3>
        <p style="color:var(--muted)" data-en="Our rule-based engine compares your symptoms against common condition patterns and shows a confidence score." data-hi="हमारा नियम-आधारित इंजन आपके लक्षणों की तुलना सामान्य स्थितियों से करता है और एक विश्वास स्कोर दिखाता है।">Our rule-based engine compares your symptoms against common condition patterns and shows a confidence score.</p>
      </div>
      <div class="step">
        <div class="num">03</div>
        <h3 data-en="Know who to see" data-hi="किससे मिलें, जानें">Know who to see</h3>
        <p style="color:var(--muted)" data-en="Each result recommends a specialist type and urgency level, and links straight to doctors near you." data-hi="हर परिणाम एक विशेषज्ञ और तात्कालिकता स्तर सुझाता है, और सीधे आपके पास के डॉक्टरों से जोड़ता है।">Each result recommends a specialist type and urgency level, and links straight to doctors near you.</p>
      </div>
    </div>
  </div>
</section>
 
<section id="doctors" class="bg-soft">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow" data-en="Network" data-hi="नेटवर्क">Network</div>
      <h2 data-en="Doctors you can consult" data-hi="डॉक्टर जिनसे आप सलाह ले सकते हैं">Doctors you can consult</h2>
      <p style="color:var(--muted)" data-en="A sample directory for this demo — in a live product this would connect to real, verified practitioners." data-hi="इस डेमो के लिए एक नमूना सूची — एक लाइव उत्पाद में यह वास्तविक, सत्यापित डॉक्टरों से जुड़ा होगा।">A sample directory for this demo — in a live product this would connect to real, verified practitioners.</p>
    </div>
    <div class="doctor-grid" id="doctorGrid"></div>
  </div>
</section>
 
<section id="emergency" class="helpline-band">
  <div class="wrap">
    <div class="eyebrow" style="color:var(--marigold)" data-en="If this is urgent" data-hi="अगर यह तात्कालिक है">If this is urgent</div>
    <h2 data-en="India emergency helplines" data-hi="भारत आपातकालीन हेल्पलाइन">India emergency helplines</h2>
    <p style="opacity:.85; max-width:56ch;" data-en="If you or someone nearby has chest pain, breathlessness, heavy bleeding, or has lost consciousness — call for help immediately. Don't wait for an app." data-hi="यदि आपको या आस-पास किसी को सीने में दर्द, सांस लेने में तकलीफ, भारी रक्तस्राव है या वे बेहोश हो गए हैं — तुरंत मदद के लिए कॉल करें। किसी ऐप का इंतज़ार न करें।">If you or someone nearby has chest pain, breathlessness, heavy bleeding, or has lost consciousness — call for help immediately. Don't wait for an app.</p>
    <div class="helpline-grid">
      <div class="helpline-item">
        <div class="helpline-num">108</div>
        <div class="helpline-label" data-en="Ambulance (free, most states)" data-hi="एम्बुलेंस (मुफ्त, अधिकांश राज्य)">Ambulance (free, most states)</div>
      </div>
      <div class="helpline-item">
        <div class="helpline-num">112</div>
        <div class="helpline-label" data-en="National Emergency Number" data-hi="राष्ट्रीय आपातकालीन नंबर">National Emergency Number</div>
      </div>
      <div class="helpline-item">
        <div class="helpline-num">104</div>
        <div class="helpline-label" data-en="Health Helpline / Advice" data-hi="स्वास्थ्य हेल्पलाइन / सलाह">Health Helpline / Advice</div>
      </div>
      <div class="helpline-item">
        <div class="helpline-num">1800-599-0019</div>
        <div class="helpline-label" data-en="KIRAN Mental Health Helpline" data-hi="किरण मानसिक स्वास्थ्य हेल्पलाइन">KIRAN Mental Health Helpline</div>
      </div>
    </div>
  </div>
</section>
 
<footer>
  <div class="wrap">
    <div class="foot-grid">
      <div>
        <div class="foot-brand" data-en="ArogyaAI" data-hi="आरोग्यAI">ArogyaAI</div>
        <p class="foot-disclaimer" data-en="A student demo project simulating an AI-assisted symptom checker for the Indian healthcare context. All matching logic runs locally in your browser using simple rule-based scoring — it is not a trained medical model and must not be used for real diagnosis." data-hi="भारतीय स्वास्थ्य सेवा संदर्भ के लिए AI-सहायक लक्षण जांचकर्ता का अनुकरण करने वाला एक छात्र डेमो प्रोजेक्ट। सभी मिलान लॉजिक आपके ब्राउज़र में सरल नियम-आधारित स्कोरिंग का उपयोग करके चलता है — यह प्रशिक्षित मेडिकल मॉडल नहीं है और वास्तविक निदान के लिए उपयोग नहीं किया जाना चाहिए।">A student demo project simulating an AI-assisted symptom checker for the Indian healthcare context. All matching logic runs locally in your browser using simple rule-based scoring — it is not a trained medical model and must not be used for real diagnosis.</p>
      </div>
    </div>
    <div class="copyright">© 2026 ArogyaAI Demo Project · Built for educational purposes · Not affiliated with any hospital or government health body</div>
  </div>
</footer>
 
<script>
  // ---------- Language toggle ----------
  const btnEn = document.getElementById('btn-en');
  const btnHi = document.getElementById('btn-hi');
  function setLang(lang){
    document.querySelectorAll('[data-en]').forEach(el=>{
      el.textContent = el.getAttribute('data-' + lang);
    });
    btnEn.classList.toggle('active', lang==='en');
    btnHi.classList.toggle('active', lang==='hi');
    renderChips(); // re-render dynamic chip labels
    renderDoctors();
  }
  btnEn.addEventListener('click', ()=>setLang('en'));
  btnHi.addEventListener('click', ()=>setLang('hi'));
  let currentLang = 'en';
  btnEn.addEventListener('click', ()=>currentLang='en');
  btnHi.addEventListener('click', ()=>currentLang='hi');
 
  // ---------- Rangoli petals ----------
  const rangoli = document.getElementById('rangoli');
  const petalCount = 16;
  for(let i=0;i<petalCount;i++){
    const p = document.createElement('div');
    p.className = 'petal';
    const angle = (360/petalCount)*i;
    p.style.transform = `translate(-50%,-100%) rotate(${angle}deg)`;
    p.style.animationDelay = (i*0.05)+'s';
    rangoli.appendChild(p);
  }
 
  // ---------- Symptom data ----------
  const symptoms = [
    {id:'fever', en:'Fever', hi:'बुखार'},
    {id:'cough', en:'Cough', hi:'खांसी'},
    {id:'headache', en:'Headache', hi:'सिरदर्द'},
    {id:'fatigue', en:'Fatigue', hi:'थकान'},
    {id:'bodyache', en:'Body Ache', hi:'शरीर में दर्द'},
    {id:'sorethroat', en:'Sore Throat', hi:'गले में खराश'},
    {id:'nausea', en:'Nausea / Vomiting', hi:'मतली / उल्टी'},
    {id:'chestpain', en:'Chest Pain', hi:'सीने में दर्द'},
    {id:'breathless', en:'Breathlessness', hi:'सांस फूलना'},
    {id:'stomachpain', en:'Stomach Pain', hi:'पेट दर्द'},
    {id:'rash', en:'Skin Rash', hi:'त्वचा पर चकत्ते'},
    {id:'jointpain', en:'Joint Pain', hi:'जोड़ों का दर्द'},
    {id:'dizziness', en:'Dizziness', hi:'चक्कर आना'},
    {id:'runnynose', en:'Runny Nose', hi:'नाक बहना'},
    {id:'diarrhea', en:'Diarrhea', hi:'दस्त'},
    {id:'appetite', en:'Loss of Appetite', hi:'भूख न लगना'},
    {id:'chills', en:'Chills', hi:'ठंड लगना'},
    {id:'smelltaste', en:'Loss of Smell/Taste', hi:'सूंघने/स्वाद की कमी'},
  ];
  const selected = new Set();
 
  const chipGrid = document.getElementById('chipGrid');
  function renderChips(){
    chipGrid.innerHTML = '';
    symptoms.forEach(s=>{
      const chip = document.createElement('button');
      chip.className = 'chip' + (selected.has(s.id) ? ' active' : '');
      chip.textContent = currentLang==='hi' ? s.hi : s.en;
      chip.type = 'button';
      chip.addEventListener('click', ()=>{
        if(selected.has(s.id)) selected.delete(s.id); else selected.add(s.id);
        renderChips();
        updateCount();
      });
      chipGrid.appendChild(chip);
    });
  }
  renderChips();
 
  const selCount = document.getElementById('selCount');
  const analyzeBtn = document.getElementById('analyzeBtn');
  function updateCount(){
    const n = selected.size;
    selCount.textContent = currentLang==='hi' ? `${n} लक्षण चुने गए` : `${n} symptom${n===1?'':'s'} selected`;
    analyzeBtn.disabled = n === 0;
  }
  updateCount();
 
  document.getElementById('clearBtn').addEventListener('click', ()=>{
    selected.clear();
    renderChips();
    updateCount();
    document.getElementById('results').style.display = 'none';
  });
 
  // ---------- Condition rules (educational demo — not real medical data) ----------
  const conditions = [
    {
      name:{en:'Common Cold / Viral Fever', hi:'सामान्य सर्दी / वायरल बुखार'},
      symptoms:['runnynose','sorethroat','cough','fever','fatigue','bodyache'],
      urgency:'routine', specialist:{en:'General Physician', hi:'सामान्य चिकित्सक'},
      tip:{en:'Rest, fluids, and paracetamol for fever usually help within a few days.', hi:'आराम, तरल पदार्थ और बुखार के लिए पैरासिटामोल आमतौर पर कुछ दिनों में मदद करते हैं।'}
    },
    {
      name:{en:'Influenza (Flu)', hi:'इन्फ्लूएंजा (फ्लू)'},
      symptoms:['fever','bodyache','chills','fatigue','headache','cough'],
      urgency:'soon', specialist:{en:'General Physician', hi:'सामान्य चिकित्सक'},
      tip:{en:'Monitor temperature closely; see a doctor if fever crosses 3 days.', hi:'तापमान पर बारीकी से नज़र रखें; अगर बुखार 3 दिन से ज़्यादा रहे तो डॉक्टर से मिलें।'}
    },
    {
      name:{en:'Dengue Fever', hi:'डेंगू बुखार'},
      symptoms:['fever','jointpain','headache','rash','fatigue','nausea'],
      urgency:'urgent', specialist:{en:'Internal Medicine / Physician', hi:'आंतरिक चिकित्सा / फिजिशियन'},
      tip:{en:'Get a platelet count checked promptly, especially during monsoon months.', hi:'तुरंत प्लेटलेट काउंट जांच करवाएं, विशेष रूप से मानसून के महीनों में।'}
    },
    {
      name:{en:'Typhoid', hi:'टाइफाइड'},
      symptoms:['fever','stomachpain','appetite','headache','fatigue'],
      urgency:'soon', specialist:{en:'General Physician', hi:'सामान्य चिकित्सक'},
      tip:{en:'Prolonged fever with poor appetite should be checked with a blood test.', hi:'लंबे समय तक बुखार और भूख न लगने पर रक्त परीक्षण करवाना चाहिए।'}
    },
    {
      name:{en:'Gastroenteritis', hi:'गैस्ट्रोएंटेराइटिस'},
      symptoms:['nausea','diarrhea','stomachpain','fever','fatigue'],
      urgency:'routine', specialist:{en:'General Physician', hi:'सामान्य चिकित्सक'},
      tip:{en:'Stay hydrated with ORS; seek care if diarrhea persists beyond 2 days.', hi:'ORS से हाइड्रेटेड रहें; अगर दस्त 2 दिन से ज़्यादा रहे तो देखभाल लें।'}
    },
    {
      name:{en:'Migraine', hi:'माइग्रेन'},
      symptoms:['headache','dizziness','nausea'],
      urgency:'routine', specialist:{en:'Neurologist', hi:'न्यूरोलॉजिस्ट'},
      tip:{en:'Note triggers like light, stress, or sleep patterns to share with a specialist.', hi:'प्रकाश, तनाव या नींद जैसे ट्रिगर नोट करें और विशेषज्ञ को बताएं।'}
    },
    {
      name:{en:'Viral Respiratory Infection (COVID-like)', hi:'वायरल श्वसन संक्रमण (कोविड जैसा)'},
      symptoms:['fever','cough','smelltaste','fatigue','breathless','sorethroat'],
      urgency:'soon', specialist:{en:'General Physician', hi:'सामान्य चिकित्सक'},
      tip:{en:'Isolate where possible and monitor oxygen levels if breathlessness develops.', hi:'जहां संभव हो अलग रहें और सांस फूलने पर ऑक्सीजन स्तर की निगरानी करें।'}
    },
    {
      name:{en:'Possible Cardiac Concern', hi:'संभावित हृदय संबंधी चिंता'},
      symptoms:['chestpain','breathless','dizziness','fatigue'],
      urgency:'urgent', specialist:{en:'Cardiologist / Emergency Room', hi:'कार्डियोलॉजिस्ट / आपातकालीन कक्ष'},
      tip:{en:'This combination can signal a cardiac event. Do not drive yourself — call for help.', hi:'यह संयोजन हृदय संबंधी घटना का संकेत हो सकता है। खुद गाड़ी न चलाएं — मदद के लिए कॉल करें।'}
    },
  ];
 
  function scoreCondition(cond){
    const matched = cond.symptoms.filter(s=>selected.has(s));
    if(matched.length === 0) return 0;
    // weight: overlap with condition's own symptom list, capped to feel appropriately uncertain
    const raw = matched.length / cond.symptoms.length;
    return Math.min(raw, 0.93);
  }
 
  document.getElementById('analyzeBtn').addEventListener('click', ()=>{
    const scored = conditions
      .map(c=>({...c, score: scoreCondition(c)}))
      .filter(c=>c.score > 0)
      .sort((a,b)=>b.score - a.score)
      .slice(0,3);
 
    const resultsEl = document.getElementById('results');
    resultsEl.innerHTML = '';
    resultsEl.style.display = 'block';
 
    const isEmergencyCombo = selected.has('chestpain') && selected.has('breathless');
 
    if(isEmergencyCombo){
      const banner = document.createElement('div');
      banner.className = 'emergency-banner';
      banner.innerHTML = currentLang==='hi'
        ? `<span style="font-size:1.6rem;">🚨</span><div><div class="big">यह तुरंत ध्यान देने योग्य हो सकता है</div><div>सीने में दर्द के साथ सांस फूलना गंभीर हो सकता है। कृपया अभी <a href="tel:108">108</a> पर कॉल करें या नज़दीकी अस्पताल जाएं।</div></div>`
        : `<span style="font-size:1.6rem;">🚨</span><div><div class="big">This may need immediate attention</div><div>Chest pain combined with breathlessness can be serious. Please call <a href="tel:108">108</a> now or go to the nearest hospital.</div></div>`;
      resultsEl.appendChild(banner);
    }
 
    if(scored.length === 0){
      const empty = document.createElement('div');
      empty.className = 'no-match';
      empty.textContent = currentLang==='hi'
        ? 'इन लक्षणों के लिए हमारे डेमो डेटा में कोई मजबूत मिलान नहीं मिला। यदि लक्षण बने रहें तो डॉक्टर से सलाह लें।'
        : "No strong match found in our demo dataset for this combination. If symptoms persist, please consult a doctor.";
      resultsEl.appendChild(empty);
      return;
    }
 
    scored.forEach(c=>{
      const card = document.createElement('div');
      card.className = 'result-card';
      const pct = Math.round(c.score*100);
      const urgencyLabel = {
        routine: currentLang==='hi' ? 'सामान्य' : 'Routine',
        soon: currentLang==='hi' ? 'जल्द दिखाएं' : 'See a doctor soon',
        urgent: currentLang==='hi' ? 'तात्कालिक' : 'Seek care urgently',
      }[c.urgency];
      card.innerHTML = `
        <div class="result-top">
          <div class="result-name">${c.name[currentLang]}</div>
          <span class="badge ${c.urgency}">${urgencyLabel}</span>
        </div>
        <div class="meter"><div style="width:${pct}%"></div></div>
        <div class="result-meta">
          <span>${currentLang==='hi' ? 'मिलान' : 'Match'}: <b>${pct}%</b></span>
          <span>${currentLang==='hi' ? 'सुझाया गया विशेषज्ञ' : 'Recommended specialist'}: <b>${c.specialist[currentLang]}</b></span>
        </div>
        <p style="margin-top:12px; color:var(--muted); font-size:.92rem;">${c.tip[currentLang]}</p>
      `;
      resultsEl.appendChild(card);
    });
 
    const note = document.createElement('p');
    note.style.cssText = 'font-size:.82rem;color:var(--muted);margin-top:10px;';
    note.textContent = currentLang==='hi'
      ? 'ये परिणाम एक सरल नियम-आधारित डेमो इंजन से आते हैं और चिकित्सा सलाह नहीं हैं।'
      : 'These results come from a simple rule-based demo engine and are not medical advice.';
    resultsEl.appendChild(note);
 
    resultsEl.scrollIntoView({behavior:'smooth', block:'nearest'});
  });
 
  // ---------- Doctors ----------
  const doctors = [
    {name:'Dr. Anjali Deshmukh', spec:{en:'General Physician', hi:'सामान्य चिकित्सक'}, city:'Ahmedabad', exp:12, fee:500, lang:'Hindi, English, Gujarati', rating:4.8},
    {name:'Dr. Rohan Mehta', spec:{en:'Cardiologist', hi:'कार्डियोलॉजिस्ट'}, city:'Mumbai', exp:16, fee:1200, lang:'Hindi, English', rating:4.9},
    {name:'Dr. Priya Nair', spec:{en:'Neurologist', hi:'न्यूरोलॉजिस्ट'}, city:'Bengaluru', exp:10, fee:900, lang:'English, Malayalam', rating:4.7},
    {name:'Dr. Karan Shah', spec:{en:'Internal Medicine', hi:'आंतरिक चिकित्सा'}, city:'Surat', exp:9, fee:600, lang:'Gujarati, Hindi, English', rating:4.6},
    {name:'Dr. Meera Iyer', spec:{en:'General Physician', hi:'सामान्य चिकित्सक'}, city:'Vapi', exp:7, fee:400, lang:'Hindi, English, Gujarati', rating:4.5},
    {name:'Dr. Aditya Bhatt', spec:{en:'Pulmonologist', hi:'पल्मोनोलॉजिस्ट'}, city:'Delhi', exp:14, fee:1000, lang:'Hindi, English', rating:4.8},
  ];
 
  function initials(name){
    return name.replace('Dr. ','').split(' ').map(w=>w[0]).join('').slice(0,2);
  }
 
  const doctorGrid = document.getElementById('doctorGrid');
  function renderDoctors(){
    doctorGrid.innerHTML = '';
    doctors.forEach(d=>{
      const card = document.createElement('div');
      card.className = 'doctor-card';
      card.innerHTML = `
        <div class="doc-avatar">${initials(d.name)}</div>
        <div class="doc-name">${d.name}</div>
        <div class="doc-spec">${d.spec[currentLang]}</div>
        <div class="doc-meta">${d.city} · ${d.exp} ${currentLang==='hi' ? 'वर्ष अनुभव' : 'yrs experience'} · ⭐ ${d.rating}</div>
        <div class="doc-meta">${currentLang==='hi' ? 'भाषा' : 'Speaks'}: ${d.lang}</div>
        <div class="doc-foot">
          <span class="doc-fee">₹${d.fee}</span>
          <button class="btn-book">${currentLang==='hi' ? 'बुक करें' : 'Book Now'}</button>
        </div>
      `;
      doctorGrid.appendChild(card);
    });
  }
  renderDoctors();
</script>
</body>
</html>
