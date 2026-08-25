# pt-drop-and-collect-hub
Official repository for PT Drop &amp; Collect Hub — a parcel management and customer service system designed to streamline drop‑off, collection, tracking, and communication for local and international shipments.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PT Drop & Collect Hub — Safe Parcel Drop-Off, Storage & Delivery in the Avenues, Harare</title>
<meta name="description" content="PT Drop & Collect Hub, No. 92 Baines, Avenues, Harare. Parcel drop-off, secure storage, rider delivery, and DHL Express UK-to-Harare partnership.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;0,9..144,700;0,9..144,900;1,9..144,500&family=Work+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --cream:#F6EFDD;
    --cream-2:#EFE4C8;
    --forest:#1E4630;
    --forest-2:#153322;
    --brick:#C1501F;
    --brick-2:#9E3E17;
    --gold:#C1963A;
    --ink:#20261F;
    --stamp-red:#9A2E22;
    --line: rgba(30,70,48,0.18);
    --radius: 4px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--cream);
    color:var(--ink);
    font-family:'Work Sans', sans-serif;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  h1,h2,h3{
    font-family:'Fraunces', serif;
    margin:0;
    color:var(--forest-2);
    letter-spacing:-0.01em;
  }
  .mono{
    font-family:'IBM Plex Mono', monospace;
    letter-spacing:0.04em;
  }
  a{color:inherit;}
  .wrap{
    max-width:1140px;
    margin:0 auto;
    padding:0 28px;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important; scroll-behavior:auto !important;}
  }

  /* ===== texture ===== */
  .grain{
    position:fixed; inset:0; pointer-events:none; z-index:999;
    opacity:0.035; mix-blend-mode:multiply;
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }

  /* ===== top bar ===== */
  .topbar{
    position:sticky; top:0; z-index:100;
    background:var(--forest-2);
    color:var(--cream);
    font-family:'IBM Plex Mono', monospace;
    font-size:12.5px;
    letter-spacing:0.06em;
  }
  .topbar .wrap{
    display:flex; justify-content:space-between; align-items:center;
    padding:9px 28px;
  }
  .topbar a{ text-decoration:none; color:var(--cream); opacity:0.92; }
  .topbar a:hover{ opacity:1; text-decoration:underline; }
  .topbar .dot{ color:var(--gold); }

  nav.mainnav{
    position:sticky; top:33px; z-index:99;
    background:rgba(246,239,221,0.92);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
  }
  nav.mainnav .wrap{
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 28px;
  }
  .brandmark{
    display:flex; align-items:center; gap:10px;
    font-family:'Fraunces', serif; font-weight:700; font-size:19px;
    color:var(--forest-2); text-decoration:none;
  }
  .brandmark .seal{
    width:34px; height:34px; border-radius:50%;
    background:var(--brick);
    display:flex; align-items:center; justify-content:center;
    color:var(--cream); font-weight:900; font-size:14px;
    border:2px solid var(--forest-2);
    flex-shrink:0;
  }
  .navlinks{ display:flex; gap:28px; font-size:14.5px; font-weight:500; }
  .navlinks a{ text-decoration:none; color:var(--forest-2); position:relative; padding:2px 0; }
  .navlinks a::after{
    content:''; position:absolute; left:0; bottom:-2px; width:0; height:1.5px;
    background:var(--brick); transition:width 0.25s ease;
  }
  .navlinks a:hover::after{ width:100%; }
  .navcta{
    background:var(--forest-2); color:var(--cream) !important;
    padding:9px 18px; border-radius:2px; font-size:13.5px; font-weight:600;
    text-decoration:none; letter-spacing:0.02em;
  }
  .navcta:hover{ background:var(--brick); }
  .navlinks-mobile-toggle{ display:none; }

  /* ===== hero ===== */
  .hero{
    position:relative;
    padding:76px 0 90px;
    background:
      radial-gradient(ellipse 900px 500px at 85% -10%, rgba(193,80,31,0.10), transparent 60%),
      var(--cream);
    overflow:hidden;
  }
  .hero .wrap{
    display:grid; grid-template-columns:1.15fr 0.85fr; gap:56px; align-items:center;
  }
  .eyebrow{
    display:inline-flex; align-items:center; gap:8px;
    font-family:'IBM Plex Mono', monospace; font-size:12px; letter-spacing:0.12em;
    text-transform:uppercase; color:var(--brick-2);
    padding:5px 12px; border:1px solid rgba(193,80,31,0.35); border-radius:2px;
    margin-bottom:22px; background:rgba(193,80,31,0.05);
  }
  .eyebrow .pulse{
    width:6px;height:6px;border-radius:50%; background:var(--brick);
    animation:pulse 2s ease-in-out infinite;
  }
  @keyframes pulse{ 0%,100%{opacity:1;} 50%{opacity:0.25;} }

  .hero h1{
    font-size:clamp(34px, 4.6vw, 56px);
    line-height:1.04;
    font-weight:700;
  }
  .hero h1 em{
    font-style:italic; font-weight:500; color:var(--brick);
  }
  .hero p.lede{
    margin-top:22px; font-size:18px; line-height:1.6; color:#3c4438;
    max-width:46ch;
  }
  .hero .ctas{
    margin-top:32px; display:flex; gap:14px; flex-wrap:wrap;
  }
  .btn{
    display:inline-flex; align-items:center; gap:9px;
    padding:14px 26px; border-radius:2px;
    font-weight:600; font-size:15px; text-decoration:none;
    border:1.5px solid transparent; transition:transform 0.18s ease, background 0.18s ease, box-shadow 0.18s ease;
  }
  .btn-primary{
    background:var(--brick); color:var(--cream);
    box-shadow:0 3px 0 var(--brick-2);
  }
  .btn-primary:hover{ transform:translateY(-2px); box-shadow:0 5px 0 var(--brick-2); }
  .btn-primary:active{ transform:translateY(1px); box-shadow:0 2px 0 var(--brick-2); }
  .btn-ghost{
    border-color:var(--forest-2); color:var(--forest-2); background:transparent;
  }
  .btn-ghost:hover{ background:var(--forest-2); color:var(--cream); }

  .hero-note{
    margin-top:26px; font-size:13.5px; color:#5b6155; font-family:'IBM Plex Mono', monospace;
    display:flex; align-items:center; gap:10px;
  }

  /* ticket visual */
  .ticket{
    position:relative;
    background:var(--cream-2);
    border:1.5px dashed rgba(30,70,48,0.4);
    border-radius:6px;
    padding:26px 24px;
    transform:rotate(2.4deg);
    box-shadow:0 18px 40px rgba(30,40,25,0.16), 0 2px 0 rgba(0,0,0,0.03);
    transition:transform 0.4s cubic-bezier(.2,.8,.2,1);
  }
  .ticket:hover{ transform:rotate(0deg) translateY(-4px); }
  .ticket::before, .ticket::after{
    content:''; position:absolute; width:26px; height:26px;
    background:var(--cream); border-radius:50%;
    top:50%; transform:translateY(-50%);
  }
  .ticket::before{ left:-13px; }
  .ticket::after{ right:-13px; }
  .ticket-top{
    display:flex; justify-content:space-between; align-items:flex-start;
    border-bottom:1.5px dashed rgba(30,70,48,0.35);
    padding-bottom:14px; margin-bottom:14px;
  }
  .ticket-top .stamp{
    width:52px;height:52px; border-radius:50%;
    border:2.5px solid var(--stamp-red); color:var(--stamp-red);
    display:flex; align-items:center; justify-content:center;
    font-family:'Fraunces',serif; font-weight:900; font-size:15px;
    transform:rotate(-8deg); opacity:0.85;
  }
  .ticket-id{ font-family:'IBM Plex Mono',monospace; font-size:11px; color:#6b7263; text-align:right; }
  .ticket-id b{ display:block; color:var(--forest-2); font-size:13px; }
  .ticket h3{ font-size:22px; margin-bottom:4px; }
  .ticket .sub{ font-size:13.5px; color:#5b6155; margin-bottom:18px;}
  .ticket-row{
    display:flex; justify-content:space-between; font-size:12.5px;
    font-family:'IBM Plex Mono', monospace; color:#4c5344;
    padding:6px 0; border-top:1px solid rgba(30,70,48,0.12);
  }
  .ticket-row span:last-child{ color:var(--forest-2); font-weight:600; }
  .ticket-tear{
    text-align:center; margin-top:16px; font-size:11px; letter-spacing:0.14em;
    text-transform:uppercase; color:#8a9080; font-family:'IBM Plex Mono',monospace;
  }

  /* ===== marquee strip ===== */
  .strip{
    background:var(--forest-2); color:var(--cream);
    padding:13px 0; overflow:hidden; white-space:nowrap;
    border-top:1px solid rgba(246,239,221,0.15);
    border-bottom:1px solid rgba(246,239,221,0.15);
  }
  .strip-track{
    display:inline-flex; gap:40px;
    animation:scroll 26s linear infinite;
  }
  @media (prefers-reduced-motion: reduce){ .strip-track{ animation:none; } }
  @keyframes scroll{ from{transform:translateX(0);} to{transform:translateX(-50%);} }
  .strip-item{
    font-family:'IBM Plex Mono', monospace; font-size:13px; letter-spacing:0.08em;
    display:inline-flex; align-items:center; gap:10px; text-transform:uppercase;
  }
  .strip-item .sep{ color:var(--gold); }

  /* ===== section shared ===== */
  section{ padding:96px 0; }
  .section-head{ max-width:640px; margin-bottom:56px; }
  .section-head .eyebrow{ margin-bottom:16px; }
  .section-head h2{ font-size:clamp(28px,3.4vw,40px); line-height:1.1; }
  .section-head p{ margin-top:16px; font-size:16.5px; color:#4c5344; line-height:1.6; }

  /* ===== services ===== */
  .services-grid{
    display:grid; grid-template-columns:repeat(4,1fr); gap:1px;
    background:var(--line); border:1px solid var(--line); border-radius:8px; overflow:hidden;
  }
  .svc{
    background:var(--cream); padding:34px 26px; position:relative;
    transition:background 0.25s ease;
  }
  .svc:hover{ background:var(--cream-2); }
  .svc .num{
    font-family:'IBM Plex Mono',monospace; font-size:11.5px; color:var(--brick); letter-spacing:0.1em;
  }
  .svc .icon{
    width:44px;height:44px; margin:18px 0 16px; color:var(--forest-2);
  }
  .svc h3{ font-size:18px; margin-bottom:8px; }
  .svc p{ font-size:14px; color:#585f4f; line-height:1.55; margin:0; }
  .svc.dhl{ background:var(--forest-2); color:var(--cream); }
  .svc.dhl h3, .svc.dhl p{ color:var(--cream); }
  .svc.dhl p{ opacity:0.82; }
  .svc.dhl .num{ color:var(--gold); }

  @media (max-width: 900px){
    .services-grid{ grid-template-columns:repeat(2,1fr); }
  }
  @media (max-width: 560px){
    .services-grid{ grid-template-columns:1fr; }
  }

  /* ===== process ===== */
  .process{ background:var(--forest-2); color:var(--cream); position:relative; }
  .process::before{
    content:''; position:absolute; inset:0;
    background-image:radial-gradient(rgba(246,239,221,0.06) 1px, transparent 1px);
    background-size:22px 22px; pointer-events:none;
  }
  .process .section-head h2{ color:var(--cream); }
  .process .section-head p{ color:rgba(246,239,221,0.72); }
  .process .eyebrow{ color:var(--gold); border-color:rgba(193,150,58,0.4); background:rgba(193,150,58,0.08); }
  .process .eyebrow .pulse{ background:var(--gold); }

  .steps{
    display:flex; gap:0; position:relative; z-index:1;
  }
  .step{ flex:1; position:relative; padding:0 22px; }
  .step:not(:last-child)::after{
    content:''; position:absolute; top:26px; right:-20px; width:40px; height:1px;
    background:repeating-linear-gradient(90deg, rgba(246,239,221,0.5) 0 6px, transparent 6px 12px);
  }
  .step .stepnum{
    width:52px; height:52px; border-radius:50%;
    border:1.5px solid var(--gold); color:var(--gold);
    display:flex; align-items:center; justify-content:center;
    font-family:'Fraunces',serif; font-weight:700; font-size:19px;
    margin-bottom:22px;
  }
  .step h3{ color:var(--cream); font-size:19px; margin-bottom:10px; }
  .step p{ color:rgba(246,239,221,0.68); font-size:14.5px; line-height:1.6; }

  @media (max-width:820px){
    .steps{ flex-direction:column; gap:36px; }
    .step:not(:last-child)::after{ display:none; }
  }

  /* ===== handles ===== */
  .handles{ text-align:center; }
  .handles .tags{
    display:flex; flex-wrap:wrap; justify-content:center; gap:12px; margin-top:8px;
  }
  .tag{
    font-family:'IBM Plex Mono',monospace; font-size:14px;
    padding:10px 20px; border:1px solid var(--forest-2); border-radius:20px;
    color:var(--forest-2);
  }

  /* ===== trust band ===== */
  .band{
    background:var(--cream-2);
    border-top:1px solid var(--line); border-bottom:1px solid var(--line);
    padding:0;
  }
  .band .wrap{
    display:flex; justify-content:space-between; padding:44px 28px; flex-wrap:wrap; gap:24px;
  }
  .band-item{ text-align:center; flex:1; min-width:150px; }
  .band-item .word{
    font-family:'Fraunces',serif; font-weight:700; font-size:24px; color:var(--forest-2);
  }
  .band-item .cap{
    font-family:'IBM Plex Mono',monospace; font-size:11.5px; color:#7a8070;
    letter-spacing:0.08em; text-transform:uppercase; margin-top:4px;
  }

  /* ===== location ===== */
  .location .wrap{ display:grid; grid-template-columns:1fr 1fr; gap:60px; align-items:start; }
  .loc-card{
    background:var(--cream-2); border:1px solid var(--line); border-radius:8px; padding:36px;
  }
  .loc-line{
    display:flex; gap:16px; padding:16px 0; border-bottom:1px solid var(--line);
  }
  .loc-line:last-child{ border-bottom:none; }
  .loc-line .ic{
    width:20px; height:20px; color:var(--brick); flex-shrink:0; margin-top:2px;
  }
  .loc-line .lbl{
    font-family:'IBM Plex Mono',monospace; font-size:11px; text-transform:uppercase;
    letter-spacing:0.08em; color:#8a9080; margin-bottom:3px;
  }
  .loc-line .val{ font-size:15.5px; color:var(--forest-2); font-weight:500; }
  .loc-line a.val{ text-decoration:none; }
  .loc-line a.val:hover{ text-decoration:underline; }

  .mapcard{
    background:var(--forest-2); border-radius:8px; padding:36px; color:var(--cream);
    min-height:340px; display:flex; flex-direction:column; justify-content:space-between;
    position:relative; overflow:hidden;
  }
  .mapcard::before{
    content:''; position:absolute; inset:0;
    background-image:
      linear-gradient(rgba(246,239,221,0.06) 1px, transparent 1px),
      linear-gradient(90deg, rgba(246,239,221,0.06) 1px, transparent 1px);
    background-size:34px 34px;
  }
  .mapcard .pin{
    position:relative; z-index:1; width:46px; height:46px; border-radius:50% 50% 50% 0;
    background:var(--brick); transform:rotate(-45deg);
    display:flex; align-items:center; justify-content:center;
    margin:20px 0 0 20px;
    box-shadow:0 10px 24px rgba(0,0,0,0.35);
  }
  .mapcard .pin::after{
    content:''; width:14px; height:14px; border-radius:50%; background:var(--cream);
  }
  .mapcard .maptext{ position:relative; z-index:1; }
  .mapcard h3{ color:var(--cream); font-size:21px; margin-bottom:8px; }
  .mapcard p{ color:rgba(246,239,221,0.7); font-size:14px; line-height:1.6; margin:0; }

  /* ===== CTA ===== */
  .cta-final{
    background:
      radial-gradient(ellipse 700px 400px at 20% 0%, rgba(193,80,31,0.12), transparent 60%),
      var(--cream);
    text-align:center;
  }
  .cta-final h2{ font-size:clamp(28px,4vw,44px); max-width:20ch; margin:0 auto; }
  .cta-final p{ margin:18px auto 34px; max-width:48ch; font-size:17px; color:#4c5344; }
  .cta-final .ctas{ display:flex; gap:14px; justify-content:center; flex-wrap:wrap; }

  /* ===== footer ===== */
  footer{ background:var(--forest-2); color:rgba(246,239,221,0.6); padding:44px 0 30px; }
  footer .wrap{ display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:16px; }
  footer .fbrand{ display:flex; align-items:center; gap:10px; color:var(--cream); font-family:'Fraunces',serif; font-weight:700; }
  footer .fseal{ width:26px;height:26px;border-radius:50%; background:var(--brick); display:flex;align-items:center;justify-content:center; font-size:11px; font-weight:900; color:var(--cream); }
  footer .fmeta{ font-family:'IBM Plex Mono',monospace; font-size:12px; }
  footer .fmeta a{ text-decoration:none; }
  footer .fmeta a:hover{ text-decoration:underline; }

  /* reveal on scroll */
  .reveal{ opacity:0; transform:translateY(18px); transition:opacity 0.7s ease, transform 0.7s ease; }
  .reveal.in{ opacity:1; transform:translateY(0); }

  /* mobile nav */
  @media (max-width: 780px){
    .navlinks{ display:none; }
    .hero .wrap{ grid-template-columns:1fr; }
    .ticket{ max-width:380px; margin:0 auto; transform:rotate(1.2deg); }
    .steps{ }
    .location .wrap{ grid-template-columns:1fr; }
    .band .wrap{ padding:34px 28px; }
  }
</style>
</head>
<body>
<div class="grain"></div>

<div class="topbar">
  <div class="wrap">
    <span>No. 92 Baines, Avenues, Harare <span class="dot">·</span> Open daily</span>
    <a href="https://wa.me/263787017861" target="_blank" rel="noopener">WhatsApp 0787 017 861</a>
  </div>
</div>

<nav class="mainnav">
  <div class="wrap">
    <a href="#top" class="brandmark"><span class="seal">PT</span> Drop & Collect Hub</a>
    <div class="navlinks">
      <a href="#services">Services</a>
      <a href="#process">How it works</a>
      <a href="#location">Visit us</a>
    </div>
    <a class="navcta" href="https://wa.me/263787017861" target="_blank" rel="noopener">Message us</a>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap">
    <div>
      <div class="eyebrow"><span class="pulse"></span> The Avenues, Harare</div>
      <h1>A safe address<br>for your <em>parcels</em>,<br>right in the Avenues.</h1>
      <p class="lede">Drop it off, we look after it, you collect it — or we bring it to your door. Documents, packages, groceries and quick-fix items, handled safely and affordably.</p>
      <div class="ctas">
        <a class="btn btn-primary" href="https://wa.me/263787017861" target="_blank" rel="noopener">Chat on WhatsApp →</a>
        <a class="btn btn-ghost" href="#location">Find us on Baines</a>
      </div>
      <div class="hero-note">✎ ptdropandcollecthub@hotmail.com — usually replies within the hour</div>
    </div>

    <div class="ticket">
      <div class="ticket-top">
        <div class="stamp">SAFE</div>
        <div class="ticket-id">CLAIM TICKET<b>№ PT-092</b></div>
      </div>
      <h3>Drop & Collect</h3>
      <div class="sub">No. 92 Baines, Avenues</div>
      <div class="ticket-row"><span>Item type</span><span>Parcel / Package</span></div>
      <div class="ticket-row"><span>Storage</span><span>Secure, on-site</span></div>
      <div class="ticket-row"><span>Delivery</span><span>Rider on request</span></div>
      <div class="ticket-row"><span>Partner</span><span>DHL Express (UK)</span></div>
      <div class="ticket-tear">✂ - - - - - keep this stub - - - - - ✂</div>
    </div>
  </div>
</header>

<div class="strip">
  <div class="strip-track">
    <span class="strip-item">SAFE <span class="sep">·</span> AFFORDABLE <span class="sep">·</span> RELIABLE</span>
    <span class="strip-item">DOCUMENTS <span class="sep">·</span> PACKAGES <span class="sep">·</span> GROCERIES <span class="sep">·</span> QUICK-FIX ITEMS</span>
    <span class="strip-item">DHL EXPRESS PARTNER — UK TO HARARE</span>
    <span class="strip-item">SAFE <span class="sep">·</span> AFFORDABLE <span class="sep">·</span> RELIABLE</span>
    <span class="strip-item">DOCUMENTS <span class="sep">·</span> PACKAGES <span class="sep">·</span> GROCERIES <span class="sep">·</span> QUICK-FIX ITEMS</span>
    <span class="strip-item">DHL EXPRESS PARTNER — UK TO HARARE</span>
  </div>
</div>

<section id="services">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow"><span class="pulse"></span> What we do</div>
      <h2>Four ways we take the worry out of parcels.</h2>
      <p>Whether it's a delivery you can't be home for, valuables that need a secure spot, or an urgent package from abroad — there's a desk for it here.</p>
    </div>

    <div class="services-grid">
      <div class="svc reveal">
        <div class="num">01 / DROP-OFF</div>
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M3 8l9-5 9 5-9 5-9-5z"/><path d="M3 8v8l9 5 9-5V8"/><path d="M12 13v8"/></svg>
        <h3>Parcel Drop-Off</h3>
        <p>Bring couriers, sellers or friends here instead of an empty house. We sign for it and log it under your name.</p>
      </div>
      <div class="svc reveal">
        <div class="num">02 / STORAGE</div>
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><rect x="4" y="6" width="16" height="14" rx="1.5"/><path d="M9 6V4.5A2.5 2.5 0 0111.5 2h1A2.5 2.5 0 0115 4.5V6"/><circle cx="12" cy="13" r="1.6"/></svg>
        <h3>Secure Storage</h3>
        <p>Held on-site until you're ready — no rushing across town the moment something arrives.</p>
      </div>
      <div class="svc reveal">
        <div class="num">03 / DELIVERY</div>
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><circle cx="6" cy="18" r="2.2"/><circle cx="17" cy="18" r="2.2"/><path d="M3 18h1.5l1-9h9l3 5h2.5v4H19"/><path d="M5.5 9h6v5"/></svg>
        <h3>Rider Delivery</h3>
        <p>Can't make it in? A rider brings your parcel, groceries or documents straight to your door.</p>
      </div>
      <div class="svc dhl reveal">
        <div class="num">04 / PARTNER</div>
        <svg class="icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4"><path d="M4 4h11l5 5v11H4z"/><path d="M15 4v5h5"/><path d="M8 13h8M8 16h5"/></svg>
        <h3>DHL Express Partner</h3>
        <p>In partnership with DHL Express for parcels shipped from the UK straight to Harare.</p>
      </div>
    </div>
  </div>
</section>

<section class="process" id="process">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow"><span class="pulse"></span> How it works</div>
      <h2>Three steps, start to finish.</h2>
      <p>The same claim ticket follows your parcel the whole way — from the door to your hands.</p>
    </div>
    <div class="steps">
      <div class="step reveal">
        <div class="stepnum">1</div>
        <h3>You drop it, or a courier does</h3>
        <p>Bring it in yourself, or give sellers and couriers our address as the delivery point. We sign, log and issue a claim ticket.</p>
      </div>
      <div class="step reveal">
        <div class="stepnum">2</div>
        <h3>We store it securely</h3>
        <p>Your item sits safely on-site for as long as you need — no missed-delivery stress, no leaving valuables on a doorstep.</p>
      </div>
      <div class="step reveal">
        <div class="stepnum">3</div>
        <h3>You collect, or we deliver</h3>
        <p>Walk in with your ticket, or message us on WhatsApp and a rider brings it to you instead.</p>
      </div>
    </div>
  </div>
</section>

<section class="handles">
  <div class="wrap reveal">
    <div class="section-head" style="margin:0 auto 32px; text-align:center;">
      <div class="eyebrow" style="margin:0 auto 16px;"><span class="pulse"></span> What we handle</div>
      <h2>If it needs a safe pair of hands, bring it in.</h2>
    </div>
    <div class="tags">
      <span class="tag">Documents</span>
      <span class="tag">Packages</span>
      <span class="tag">Groceries</span>
      <span class="tag">Quick-fix items</span>
    </div>
  </div>
</section>

<div class="band">
  <div class="wrap">
    <div class="band-item reveal"><div class="word">Safe</div><div class="cap">Signed, logged, secured</div></div>
    <div class="band-item reveal"><div class="word">Affordable</div><div class="cap">Fair rates, no surprises</div></div>
    <div class="band-item reveal"><div class="word">Reliable</div><div class="cap">Open daily, in the Avenues</div></div>
  </div>
</div>

<section class="location" id="location">
  <div class="wrap">
    <div class="reveal">
      <div class="section-head" style="margin-bottom:32px;">
        <div class="eyebrow"><span class="pulse"></span> Visit us</div>
        <h2>Find us on Baines.</h2>
      </div>
      <div class="loc-card">
        <div class="loc-line">
          <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M12 21s-7-6.2-7-11a7 7 0 0114 0c0 4.8-7 11-7 11z"/><circle cx="12" cy="10" r="2.4"/></svg>
          <div><div class="lbl">Address</div><div class="val">No. 92 Baines, Avenues, Harare</div></div>
        </div>
        <div class="loc-line">
          <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 5a2 2 0 012-2h2.2l1.6 4.6-2 1.4a12 12 0 006.2 6.2l1.4-2 4.6 1.6V19a2 2 0 01-2 2h-1C9.4 21 3 14.6 3 6.9V5z"/></svg>
          <div><div class="lbl">WhatsApp</div><a class="val" href="https://wa.me/263787017861" target="_blank" rel="noopener">0787 017 861</a></div>
        </div>
        <div class="loc-line">
          <svg class="ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 6h18v12H3z"/><path d="M3 6l9 7 9-7"/></svg>
          <div><div class="lbl">Email</div><a class="val" href="mailto:ptdropandcollecthub@hotmail.com">ptdropandcollecthub@hotmail.com</a></div>
        </div>
      </div>
    </div>

    <div class="mapcard reveal">
      <div class="pin"></div>
      <div class="maptext">
        <h3>The Avenues, Harare</h3>
        <p>No. 92 Baines — your convenient pick-up and drop-off point, right in the heart of the Avenues.</p>
      </div>
    </div>
  </div>
</section>

<section class="cta-final">
  <div class="wrap reveal">
    <h2>Stop worrying about missed deliveries.</h2>
    <p>Send us a message and we'll walk you through drop-off, storage or your next DHL parcel from the UK.</p>
    <div class="ctas">
      <a class="btn btn-primary" href="https://wa.me/263787017861" target="_blank" rel="noopener">Chat on WhatsApp →</a>
      <a class="btn btn-ghost" href="mailto:ptdropandcollecthub@hotmail.com">Email us instead</a>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="fbrand"><span class="fseal">PT</span> Drop & Collect Hub</div>
    <div class="fmeta">No. 92 Baines, Avenues, Harare &nbsp;·&nbsp; <a href="https://wa.me/263787017861">WhatsApp 0787 017 861</a> &nbsp;·&nbsp; <a href="mailto:ptdropandcollecthub@hotmail.com">ptdropandcollecthub@hotmail.com</a></div>
  </div>
</footer>

<script>
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));
</script>
</body>
</html>
