<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gestify — Gestão Inteligente para Pequenos Negócios</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,600&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
:root{
  --b:#6B1A2A;
  --bv:#9C2A3F;
  --c:#FAF6EE;
  --cd:#F0E9DA;
  --t:#C9956A;
  --dk:#0f0608;
  --mid:#3a1520;
  --mut:#8a6070;
  --w:#fff;
}
html{scroll-behavior:smooth;}
body{background:var(--c);color:var(--dk);font-family:'DM Sans',sans-serif;overflow-x:hidden;cursor:none;}

/* ── CURSOR ── */
#cur{position:fixed;width:8px;height:8px;background:var(--b);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);transition:width .18s,height .18s;}
#cring{position:fixed;width:32px;height:32px;border:1px solid rgba(107,26,42,.4);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:all .08s linear;}

/* ── NOISE ── */
body::after{content:'';position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.025;
background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='f'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23f)'/%3E%3C/svg%3E");background-size:220px;}

/* ── NAV ── */
nav{position:fixed;top:0;left:0;right:0;z-index:500;height:72px;display:flex;align-items:center;justify-content:space-between;padding:0 60px;background:rgba(250,246,238,.94);backdrop-filter:blur(20px);border-bottom:1px solid rgba(107,26,42,.08);transition:box-shadow .3s;}
nav.s{box-shadow:0 2px 40px rgba(107,26,42,.1);}
.nlogo{display:flex;align-items:center;gap:11px;text-decoration:none;}
.nicon{width:36px;height:36px;background:var(--b);border-radius:9px;display:flex;align-items:center;justify-content:center;}
.nicon svg{width:22px;height:22px;}
.nname{font-family:'Cormorant Garamond',serif;font-size:21px;font-weight:600;color:var(--b);letter-spacing:-.2px;}
.nsub{font-size:8.5px;letter-spacing:.22em;text-transform:uppercase;color:var(--t);font-weight:500;display:block;line-height:1;margin-top:2px;}
.nlinks{display:flex;gap:34px;list-style:none;align-items:center;}
.nlinks a{font-size:13px;font-weight:500;color:var(--mut);text-decoration:none;letter-spacing:.02em;transition:color .2s;position:relative;}
.nlinks a::after{content:'';position:absolute;bottom:-2px;left:0;right:0;height:1px;background:var(--bv);transform:scaleX(0);transition:transform .25s;}
.nlinks a:hover{color:var(--b);}
.nlinks a:hover::after{transform:scaleX(1);}
.ncta{background:var(--b)!important;color:var(--c)!important;padding:9px 22px;border-radius:4px;font-weight:600!important;transition:background .2s,transform .2s!important;}
.ncta::after{display:none!important;}
.ncta:hover{background:var(--bv)!important;transform:translateY(-1px)!important;}

/* ── HERO ── */
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:140px 40px 120px;position:relative;z-index:1;overflow:hidden;}

/* orbits */
.orb{position:absolute;border-radius:50%;pointer-events:none;}
.o1{width:900px;height:900px;top:-300px;left:50%;transform:translateX(-50%);border:1px solid rgba(107,26,42,.05);animation:rot 40s linear infinite;}
.o2{width:620px;height:620px;top:-100px;left:50%;transform:translateX(-50%);border:1px solid rgba(201,149,106,.08);animation:rot 28s linear infinite reverse;}
.o3{width:380px;height:380px;top:60px;left:50%;transform:translateX(-50%);border:1px solid rgba(107,26,42,.06);}
@keyframes rot{from{transform:translateX(-50%) rotate(0)}to{transform:translateX(-50%) rotate(360deg)}}

/* hero glow */
.hglow{position:absolute;width:600px;height:400px;top:50%;left:50%;transform:translate(-50%,-60%);background:radial-gradient(ellipse,rgba(107,26,42,.1) 0%,transparent 70%);pointer-events:none;filter:blur(60px);}

.hero-label{display:inline-flex;align-items:center;gap:10px;padding:6px 18px;border:1px solid rgba(107,26,42,.18);border-radius:100px;background:rgba(107,26,42,.05);font-size:11.5px;color:var(--b);font-weight:500;letter-spacing:.04em;margin-bottom:40px;position:relative;}
.hl-dot{width:6px;height:6px;border-radius:50%;background:var(--t);animation:blink 2s step-end infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

.hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(60px,9vw,128px);font-weight:300;line-height:.95;letter-spacing:-3px;color:var(--dk);margin-bottom:32px;position:relative;}
.hero h1 em{font-style:italic;color:var(--b);}
.hero h1 .thin{font-weight:300;color:rgba(15,6,8,.3);}

.hero-sub{font-size:18px;line-height:1.75;color:var(--mut);max-width:560px;margin:0 auto 52px;font-weight:400;position:relative;}
.hero-sub strong{color:var(--b);font-weight:600;}

.hbtns{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;position:relative;}
.btn-p{background:var(--b);color:var(--c);padding:16px 38px;border-radius:4px;font-size:15px;font-weight:600;text-decoration:none;letter-spacing:.02em;box-shadow:0 8px 32px rgba(107,26,42,.35);transition:background .2s,transform .2s,box-shadow .2s;display:inline-block;}
.btn-p:hover{background:var(--bv);transform:translateY(-2px);box-shadow:0 14px 48px rgba(107,26,42,.45);}
.btn-g{background:transparent;color:var(--b);padding:16px 38px;border-radius:4px;border:1.5px solid rgba(107,26,42,.25);font-size:15px;font-weight:600;text-decoration:none;letter-spacing:.02em;transition:all .2s;display:inline-flex;align-items:center;gap:8px;}
.btn-g:hover{border-color:var(--b);background:rgba(107,26,42,.04);}

/* scroll line */
.scroll-hint{position:absolute;bottom:48px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:10px;opacity:.5;}
.scroll-line{width:1px;height:52px;background:linear-gradient(to bottom,var(--b),transparent);animation:sl 2s ease-in-out infinite;}
.scroll-txt{font-size:9px;letter-spacing:.22em;text-transform:uppercase;color:var(--b);font-weight:600;}
@keyframes sl{0%,100%{opacity:1;transform:scaleY(1)}50%{opacity:.3;transform:scaleY(.5)}}

/* ── MARQUEE ── */
.mq-wrap{border-top:1px solid rgba(107,26,42,.1);border-bottom:1px solid rgba(107,26,42,.1);background:var(--cd);padding:18px 0;overflow:hidden;position:relative;z-index:1;}
.mq-track{display:flex;gap:0;animation:mq 24s linear infinite;width:max-content;}
.mq-item{display:flex;align-items:center;gap:0;white-space:nowrap;padding:0 48px;border-right:1px solid rgba(107,26,42,.12);font-size:12px;font-weight:500;letter-spacing:.15em;text-transform:uppercase;color:rgba(107,26,42,.4);}
.mq-item span{color:var(--t);margin-right:16px;font-size:14px;}
@keyframes mq{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ── PROBLEMA ── */
.problem{padding:140px 60px;max-width:1200px;margin:0 auto;position:relative;z-index:1;display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;}
.prob-left .eyebrow{font-size:10.5px;text-transform:uppercase;letter-spacing:.28em;color:var(--bv);font-weight:600;margin-bottom:20px;display:flex;align-items:center;gap:10px;}
.prob-left .eyebrow::before{content:'';width:28px;height:1px;background:var(--t);}
.prob-left h2{font-family:'Cormorant Garamond',serif;font-size:clamp(38px,4vw,58px);font-weight:300;line-height:1.1;letter-spacing:-1.5px;color:var(--dk);margin-bottom:28px;}
.prob-left h2 em{font-style:italic;color:var(--b);}
.prob-left p{font-size:16px;line-height:1.8;color:var(--mut);margin-bottom:20px;}

.prob-right{display:flex;flex-direction:column;gap:20px;}
.prob-card{background:var(--w);border:1px solid rgba(107,26,42,.08);border-radius:14px;padding:28px 30px;display:flex;gap:20px;align-items:flex-start;transition:transform .3s,box-shadow .3s;position:relative;overflow:hidden;}
.prob-card::before{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:linear-gradient(to bottom,var(--b),var(--t));transform:scaleY(0);transform-origin:top;transition:transform .4s;}
.prob-card:hover{transform:translateX(6px);box-shadow:0 12px 36px rgba(107,26,42,.09);}
.prob-card:hover::before{transform:scaleY(1);}
.pc-icon{width:44px;height:44px;border-radius:11px;background:rgba(107,26,42,.07);display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0;}
.pc-title{font-family:'Cormorant Garamond',serif;font-size:17px;font-weight:600;color:var(--dk);margin-bottom:6px;}
.pc-txt{font-size:13.5px;line-height:1.65;color:var(--mut);}

/* ── STAT BAR ── */
.statbar{background:var(--b);position:relative;z-index:1;overflow:hidden;}
.statbar::before{content:'';position:absolute;width:800px;height:800px;border-radius:50%;border:1px solid rgba(250,246,238,.05);top:-400px;left:-200px;}
.statbar-inner{max-width:1200px;margin:0 auto;padding:80px 60px;display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:rgba(250,246,238,.08);}
.stat-item{padding:48px 40px;background:transparent;text-align:center;}
.si-num{font-family:'Cormorant Garamond',serif;font-size:64px;font-weight:300;font-style:italic;color:var(--c);line-height:1;display:block;margin-bottom:10px;}
.si-num span{color:var(--t);}
.si-label{font-size:13px;color:rgba(250,246,238,.5);letter-spacing:.04em;line-height:1.5;}

/* ── MISSAO ── */
.missao{padding:140px 60px;position:relative;z-index:1;background:var(--cd);overflow:hidden;}
.missao-inner{max-width:1200px;margin:0 auto;}
.missao::before{content:'';position:absolute;width:700px;height:700px;border-radius:50%;border:1px solid rgba(107,26,42,.06);top:-300px;right:-200px;}
.missao-top{display:grid;grid-template-columns:1fr 1.4fr;gap:80px;align-items:start;margin-bottom:100px;}
.eyebrow{font-size:10.5px;text-transform:uppercase;letter-spacing:.28em;color:var(--bv);font-weight:600;margin-bottom:20px;display:flex;align-items:center;gap:10px;}
.eyebrow::before{content:'';width:28px;height:1px;background:var(--t);}
.mt-left h2{font-family:'Cormorant Garamond',serif;font-size:clamp(40px,4.5vw,62px);font-weight:300;line-height:1.05;letter-spacing:-2px;color:var(--dk);}
.mt-left h2 em{font-style:italic;color:var(--b);}
.mt-right{padding-top:20px;}
.mt-right p{font-size:17px;line-height:1.8;color:var(--mut);margin-bottom:24px;}
.mt-right p:last-child{margin-bottom:0;}
.mt-right strong{color:var(--b);font-weight:600;}

/* valores grid */
.valores-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:16px;}
.valor{background:var(--w);border-radius:14px;padding:32px 24px;border:1px solid rgba(107,26,42,.07);text-align:center;transition:transform .3s,box-shadow .3s;}
.valor:hover{transform:translateY(-6px);box-shadow:0 20px 52px rgba(107,26,42,.1);}
.valor-icon{font-size:28px;margin-bottom:14px;display:block;}
.valor-name{font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:600;color:var(--b);margin-bottom:6px;}
.valor-txt{font-size:12.5px;color:var(--mut);line-height:1.6;}

/* ── COMO OPERA ── */
.opera{padding:140px 60px;max-width:1200px;margin:0 auto;position:relative;z-index:1;}
.opera-header{text-align:center;margin-bottom:100px;}
.opera-header h2{font-family:'Cormorant Garamond',serif;font-size:clamp(40px,5vw,68px);font-weight:300;letter-spacing:-2.5px;line-height:1.02;color:var(--dk);margin-bottom:20px;}
.opera-header h2 em{font-style:italic;color:var(--b);}
.opera-header p{font-size:17px;color:var(--mut);max-width:520px;margin:0 auto;line-height:1.75;}

.opera-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-bottom:60px;}
.op-card{border-radius:18px;overflow:hidden;position:relative;}
.op-card-inner{padding:52px 40px 44px;height:100%;background:var(--w);border:1px solid rgba(107,26,42,.08);border-radius:18px;transition:transform .35s,box-shadow .35s;}
.op-card:hover .op-card-inner{transform:translateY(-8px);box-shadow:0 32px 72px rgba(107,26,42,.14);}
.op-num{font-family:'Cormorant Garamond',serif;font-size:80px;font-weight:300;font-style:italic;color:rgba(107,26,42,.07);line-height:1;margin-bottom:20px;display:block;}
.op-icon{width:52px;height:52px;border-radius:14px;background:rgba(107,26,42,.07);display:flex;align-items:center;justify-content:center;font-size:24px;margin-bottom:22px;}
.op-card h3{font-family:'Cormorant Garamond',serif;font-size:24px;font-weight:600;color:var(--dk);margin-bottom:14px;letter-spacing:-.3px;}
.op-card p{font-size:14px;line-height:1.75;color:var(--mut);}
.op-tag{display:inline-block;margin-top:24px;font-size:10.5px;text-transform:uppercase;letter-spacing:.16em;color:var(--bv);font-weight:600;}

.op-card.dark .op-card-inner{background:var(--b);border-color:transparent;}
.op-card.dark .op-num{color:rgba(250,246,238,.07);}
.op-card.dark .op-icon{background:rgba(250,246,238,.12);}
.op-card.dark h3{color:var(--c);}
.op-card.dark p{color:rgba(250,246,238,.55);}
.op-card.dark .op-tag{color:var(--t);}

/* ── DIFERENCIAIS ── */
.dif{padding:140px 60px;background:var(--dk);position:relative;z-index:1;overflow:hidden;}
.dif-inner{max-width:1200px;margin:0 auto;}
.dif::before{content:'';position:absolute;width:800px;height:800px;border-radius:50%;background:radial-gradient(ellipse,rgba(107,26,42,.3) 0%,transparent 70%);top:-400px;right:-200px;pointer-events:none;}
.dif::after{content:'';position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(ellipse,rgba(201,149,106,.12) 0%,transparent 70%);bottom:-200px;left:-100px;pointer-events:none;}

.dif .eyebrow{color:var(--t);}
.dif .eyebrow::before{background:var(--t);}
.dif h2{font-family:'Cormorant Garamond',serif;font-size:clamp(40px,5vw,70px);font-weight:300;line-height:1.02;letter-spacing:-2.5px;color:var(--c);margin-bottom:80px;}
.dif h2 em{font-style:italic;color:var(--t);}

.dif-list{display:flex;flex-direction:column;gap:0;border-top:1px solid rgba(250,246,238,.08);}
.dif-item{display:grid;grid-template-columns:80px 1fr 1fr;gap:48px;padding:52px 0;border-bottom:1px solid rgba(250,246,238,.08);align-items:center;transition:background .3s;cursor:default;}
.dif-item:hover{background:rgba(250,246,238,.02);}
.di-n{font-family:'Cormorant Garamond',serif;font-size:18px;font-style:italic;color:rgba(250,246,238,.2);font-weight:300;}
.di-title{font-family:'Cormorant Garamond',serif;font-size:26px;font-weight:500;color:var(--c);letter-spacing:-.3px;}
.di-txt{font-size:14px;line-height:1.75;color:rgba(250,246,238,.45);}

/* ── VISAO ── */
.visao{padding:160px 60px;position:relative;z-index:1;overflow:hidden;background:var(--c);}
.visao-inner{max-width:1200px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:100px;align-items:center;}
.visao-left h2{font-family:'Cormorant Garamond',serif;font-size:clamp(48px,6vw,88px);font-weight:300;line-height:.95;letter-spacing:-3px;color:var(--dk);margin-bottom:36px;}
.visao-left h2 em{font-style:italic;color:var(--b);}
.visao-left p{font-size:16px;line-height:1.8;color:var(--mut);margin-bottom:22px;}
.visao-left p strong{color:var(--b);font-weight:600;}
.visao-right{position:relative;}

/* phase timeline */
.phases{display:flex;flex-direction:column;gap:0;}
.phase{padding:28px 0;border-bottom:1px solid rgba(107,26,42,.1);display:grid;grid-template-columns:56px 1fr;gap:24px;align-items:start;transition:all .3s;}
.phase:last-child{border-bottom:none;}
.phase:hover{padding-left:8px;}
.ph-n{font-family:'Cormorant Garamond',serif;font-size:38px;font-weight:300;font-style:italic;color:rgba(107,26,42,.15);line-height:1;}
.ph-right{}
.ph-title{font-family:'Cormorant Garamond',serif;font-size:19px;font-weight:600;color:var(--b);margin-bottom:4px;}
.ph-meta{font-size:10.5px;text-transform:uppercase;letter-spacing:.18em;color:var(--t);font-weight:600;margin-bottom:8px;}
.ph-txt{font-size:13.5px;line-height:1.65;color:var(--mut);}

/* ── MANIFESTO ── */
.manifesto{padding:160px 60px;background:var(--b);position:relative;z-index:1;overflow:hidden;text-align:center;}
.manifesto::before{content:'';position:absolute;width:1000px;height:1000px;border-radius:50%;border:1px solid rgba(250,246,238,.04);top:50%;left:50%;transform:translate(-50%,-50%);}
.manifesto::after{content:'';position:absolute;width:600px;height:600px;border-radius:50%;border:1px solid rgba(201,149,106,.08);top:50%;left:50%;transform:translate(-50%,-50%);}
.manifesto-inner{position:relative;z-index:2;max-width:900px;margin:0 auto;}
.manifesto-q{font-family:'Cormorant Garamond',serif;font-size:clamp(32px,5vw,64px);font-weight:300;font-style:italic;line-height:1.2;color:var(--c);margin-bottom:40px;letter-spacing:-.5px;}
.manifesto-q em{color:var(--t);font-style:normal;}
.manifesto-by{font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:rgba(250,246,238,.35);font-weight:500;}

/* ── CTA ── */
.cta{padding:160px 60px;background:var(--cd);position:relative;z-index:1;overflow:hidden;text-align:center;}
.cta-bg{position:absolute;font-family:'Cormorant Garamond',serif;font-size:clamp(120px,20vw,280px);font-weight:300;font-style:italic;color:rgba(107,26,42,.04);top:50%;left:50%;transform:translate(-50%,-50%);white-space:nowrap;pointer-events:none;user-select:none;letter-spacing:-10px;}
.cta .eyebrow{justify-content:center;margin-bottom:24px;}
.cta .eyebrow::before{display:none;}
.cta .eyebrow::after{content:'';width:28px;height:1px;background:var(--t);}
.cta h2{font-family:'Cormorant Garamond',serif;font-size:clamp(44px,6vw,80px);font-weight:300;letter-spacing:-2.5px;line-height:1.05;color:var(--dk);margin-bottom:20px;position:relative;}
.cta h2 em{font-style:italic;color:var(--b);}
.cta p{font-size:17px;color:var(--mut);line-height:1.75;margin-bottom:48px;position:relative;}
.cta-btns{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;position:relative;}
.cta-note{font-size:12px;color:var(--mut);margin-top:24px;position:relative;letter-spacing:.03em;}

/* ── FOOTER ── */
footer{background:var(--dk);padding:80px 60px 44px;position:relative;z-index:1;}
.fg{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:60px;margin-bottom:56px;}
.fb-name{font-family:'Cormorant Garamond',serif;font-size:24px;font-weight:600;color:var(--c);letter-spacing:-.3px;margin-bottom:4px;}
.fb-sub{font-size:9px;letter-spacing:.22em;text-transform:uppercase;color:rgba(201,149,106,.6);font-weight:500;}
.fb p{font-size:13.5px;line-height:1.75;color:rgba(250,246,238,.3);margin-top:18px;max-width:230px;}
.fc h4{font-size:9.5px;text-transform:uppercase;letter-spacing:.22em;color:rgba(250,246,238,.2);font-weight:600;margin-bottom:20px;}
.fc ul{list-style:none;}
.fc li{margin-bottom:10px;}
.fc a{font-size:13.5px;color:rgba(250,246,238,.45);text-decoration:none;transition:color .2s;}
.fc a:hover{color:var(--c);}
.fbot{border-top:1px solid rgba(250,246,238,.07);padding-top:28px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;}
.fbot p{font-size:12px;color:rgba(250,246,238,.3);}
.fbot-tag{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:15px;color:rgba(201,149,106,.6);}

/* ── REVEAL ── */
@keyframes fadeUp{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}
.rev{opacity:0;transform:translateY(32px);transition:opacity .7s ease,transform .7s ease;}
.rev.on{opacity:1;transform:translateY(0);}

/* ── RESP ── */
@media(max-width:1060px){
  nav,footer{padding-left:28px;padding-right:28px;}
  .nlinks li:not(:last-child){display:none;}
  .problem,.visao-inner{grid-template-columns:1fr;gap:48px;}
  .prob-right{order:-1;}
  .missao-top{grid-template-columns:1fr;}
  .valores-grid{grid-template-columns:repeat(3,1fr);}
  .statbar-inner{grid-template-columns:1fr 1fr;}
  .opera-grid{grid-template-columns:1fr;}
  .dif-item{grid-template-columns:40px 1fr;gap:24px;}
  .di-txt{display:none;}
  .fg{grid-template-columns:1fr 1fr;}
  .problem,.opera,.missao,.dif,.visao,.cta{padding-left:28px;padding-right:28px;}
}
@media(max-width:640px){
  .valores-grid{grid-template-columns:1fr 1fr;}
  .statbar-inner{grid-template-columns:1fr;}
  .fg{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<div id="cur"></div>
<div id="cring"></div>

<!-- NAV -->
<nav id="nav">
  <a href="#" class="nlogo">
    <div class="nicon">
      <svg viewBox="0 0 22 22" fill="none">
        <rect x="2" y="2" width="8" height="8" rx="1.5" fill="#FAF6EE" opacity=".95"/>
        <rect x="12" y="2" width="8" height="8" rx="1.5" fill="#FAF6EE" opacity=".4"/>
        <rect x="2" y="12" width="8" height="8" rx="1.5" fill="#FAF6EE" opacity=".4"/>
        <rect x="12" y="12" width="8" height="8" rx="1.5" fill="#C9956A" opacity=".95"/>
      </svg>
    </div>
    <div>
      <div class="nname">Gestify</div>
      <span class="nsub">Gestão Inteligente</span>
    </div>
  </a>
  <ul class="nlinks">
    <li><a href="#problema">O Problema</a></li>
    <li><a href="#missao">Nossa Missão</a></li>
    <li><a href="#como">Como Operamos</a></li>
    <li><a href="#visao">Visão</a></li>
    <li><a href="#contato" class="ncta">Falar conosco</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="orb o1"></div>
  <div class="orb o2"></div>
  <div class="orb o3"></div>
  <div class="hglow"></div>

  <div class="hero-label">
    <span class="hl-dot"></span>
    Gestão Inteligente · Marketing · Vendas · Operações
  </div>

  <h1 style="animation:fadeUp .8s ease both">
    <span class="thin">O futuro da gestão</span><br>
    dos pequenos<br>
    <em>negócios</em><br>
    <span class="thin">começa aqui.</span>
  </h1>

  <p class="hero-sub" style="animation:fadeUp .8s .12s ease both">
    A Gestify nasceu com uma missão clara: <strong>democratizar o acesso à gestão profissional</strong> para os milhões de empreendedores brasileiros que merecem ferramentas de verdade.
  </p>

  <div class="hbtns" style="animation:fadeUp .8s .22s ease both">
    <a href="#missao" class="btn-p">Conheça nossa missão</a>
    <a href="#como" class="btn-g">
      <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><circle cx="7" cy="7" r="6.5" stroke="currentColor"/><path d="M5.5 4.5L9 7L5.5 9.5V4.5Z" fill="currentColor"/></svg>
      Como operamos
    </a>
  </div>

  <div class="scroll-hint" style="animation:fadeUp .8s .5s ease both">
    <div class="scroll-line"></div>
    <span class="scroll-txt">Scroll</span>
  </div>
</section>

<!-- MARQUEE -->
<div class="mq-wrap">
  <div class="mq-track">
    <div class="mq-item"><span>◆</span> Gestão Inteligente</div>
    <div class="mq-item"><span>◆</span> Marketing Digital</div>
    <div class="mq-item"><span>◆</span> Controle de Vendas</div>
    <div class="mq-item"><span>◆</span> Operações Integradas</div>
    <div class="mq-item"><span>◆</span> Presença Digital</div>
    <div class="mq-item"><span>◆</span> Relatórios Automáticos</div>
    <div class="mq-item"><span>◆</span> All-in-One</div>
    <div class="mq-item"><span>◆</span> PMEs Brasileiras</div>
    <!-- duplicate for seamless loop -->
    <div class="mq-item"><span>◆</span> Gestão Inteligente</div>
    <div class="mq-item"><span>◆</span> Marketing Digital</div>
    <div class="mq-item"><span>◆</span> Controle de Vendas</div>
    <div class="mq-item"><span>◆</span> Operações Integradas</div>
    <div class="mq-item"><span>◆</span> Presença Digital</div>
    <div class="mq-item"><span>◆</span> Relatórios Automáticos</div>
    <div class="mq-item"><span>◆</span> All-in-One</div>
    <div class="mq-item"><span>◆</span> PMEs Brasileiras</div>
  </div>
</div>

<!-- PROBLEMA -->
<section id="problema" class="problem">
  <div class="prob-left">
    <div class="eyebrow rev">O Problema</div>
    <h2 class="rev">17 milhões de negócios<br>geridos <em>no improviso.</em></h2>
    <p class="rev">O Brasil tem mais de 17 milhões de micro e pequenas empresas. A grande maioria delas opera sem nenhum sistema de gestão — usando planilhas, cadernos ou simplesmente na memória.</p>
    <p class="rev">Isso não é falta de ambição. É falta de acesso a ferramentas que sejam ao mesmo tempo <strong>poderosas, acessíveis e simples</strong> o suficiente para o dia a dia de quem trabalha muito e tem pouco tempo.</p>
    <p class="rev">A Gestify existe para resolver exatamente isso.</p>
  </div>
  <div class="prob-right">
    <div class="prob-card rev">
      <div class="pc-icon">📊</div>
      <div>
        <div class="pc-title">Sem visão financeira</div>
        <div class="pc-txt">A maioria dos pequenos negócios não sabe, ao final do mês, se teve lucro ou prejuízo. O dinheiro some sem rastro e a gestão é impossível.</div>
      </div>
    </div>
    <div class="prob-card rev">
      <div class="pc-icon">🗂️</div>
      <div>
        <div class="pc-title">Dados espalhados em todo lugar</div>
        <div class="pc-txt">Clientes no WhatsApp, estoque em planilha, finanças no caderno e marketing no instinto. Sistemas que não conversam entre si geram caos e perda de oportunidades.</div>
      </div>
    </div>
    <div class="prob-card rev">
      <div class="pc-icon">🧩</div>
      <div>
        <div class="pc-title">Ferramentas complexas demais</div>
        <div class="pc-txt">As soluções de mercado foram feitas para grandes empresas. São caras, complicadas e exigem treinamento. O empreendedor desiste antes de ver resultado.</div>
      </div>
    </div>
    <div class="prob-card rev">
      <div class="pc-icon">📉</div>
      <div>
        <div class="pc-title">Crescimento sem estrutura</div>
        <div class="pc-txt">Quem cresce sem gestão cresce para o problema. Mais clientes, mais caos. Sem dados, cada decisão é um chute — e os chutes custam caro.</div>
      </div>
    </div>
  </div>
</section>

<!-- STAT BAR -->
<div class="statbar">
  <div class="statbar-inner">
    <div class="stat-item rev">
      <span class="si-num">17<span>M</span></span>
      <div class="si-label">Micro e pequenas empresas<br>no Brasil sem sistema de gestão</div>
    </div>
    <div class="stat-item rev">
      <span class="si-num">60<span>%</span></span>
      <div class="si-label">Das PMEs fecham antes dos<br>5 anos — a maioria por falta de gestão</div>
    </div>
    <div class="stat-item rev">
      <span class="si-num">3<span>×</span></span>
      <div class="si-label">Mais produtividade com<br>gestão integrada e automatizada</div>
    </div>
    <div class="stat-item rev">
      <span class="si-num">R$<span>79</span></span>
      <div class="si-label">A partir de por mês —<br>menos que um almoço por semana</div>
    </div>
  </div>
</div>

<!-- MISSÃO -->
<section id="missao" class="missao">
  <div class="missao-inner">
    <div class="missao-top">
      <div class="mt-left">
        <div class="eyebrow rev">Nossa Missão</div>
        <h2 class="rev">Gestão profissional<br>ao alcance de <em>todos.</em></h2>
      </div>
      <div class="mt-right">
        <p class="rev"><strong>Democratizar o acesso à gestão profissional</strong> — oferecendo soluções acessíveis, intuitivas e integradas que transformam o dia a dia de pequenos empreendedores em vantagem competitiva.</p>
        <p class="rev">Acreditamos que um dono de padaria, uma prestadora de serviços ou um pequeno varejista merece as mesmas ferramentas que uma grande empresa. Só que adaptadas à sua realidade: sem jargão, sem complicação, com suporte próximo.</p>
        <p class="rev">Nosso trabalho é fazer com que você <strong>gaste menos tempo gerenciando e mais tempo crescendo.</strong></p>
      </div>
    </div>

    <div class="eyebrow rev" style="margin-bottom:32px">Nossos Valores</div>
    <div class="valores-grid">
      <div class="valor rev">
        <span class="valor-icon">✦</span>
        <div class="valor-name">Simplicidade</div>
        <div class="valor-txt">Soluções fáceis de usar, sem complicação nem curva de aprendizado longa.</div>
      </div>
      <div class="valor rev">
        <span class="valor-icon">◈</span>
        <div class="valor-name">Resultados</div>
        <div class="valor-txt">Foco no que gera impacto real para o negócio, não em recursos que ninguém usa.</div>
      </div>
      <div class="valor rev">
        <span class="valor-icon">◉</span>
        <div class="valor-name">Acesso</div>
        <div class="valor-txt">Tecnologia de ponta ao alcance de qualquer empreendedor, a preços justos.</div>
      </div>
      <div class="valor rev">
        <span class="valor-icon">❖</span>
        <div class="valor-name">Parceria</div>
        <div class="valor-txt">Crescemos junto com nossos clientes. Seu sucesso é o nosso sucesso.</div>
      </div>
      <div class="valor rev">
        <span class="valor-icon">⬡</span>
        <div class="valor-name">Inovação</div>
        <div class="valor-txt">Sempre evoluindo para atender o empreendedor moderno com o que há de melhor.</div>
      </div>
    </div>
  </div>
</section>

<!-- COMO OPERA -->
<section id="como" class="opera">
  <div class="opera-header rev">
    <div class="eyebrow" style="justify-content:center;margin-bottom:20px;"><span style="width:28px;height:1px;background:var(--t);display:block;"></span> Como Operamos <span style="width:28px;height:1px;background:var(--t);display:block;"></span></div>
    <h2>Três pilares.<br><em>Uma plataforma.</em><br>Resultado real.</h2>
    <p>Marketing, Vendas e Operações integrados em um único lugar, com uma interface que qualquer empreendedor consegue usar desde o primeiro dia.</p>
  </div>

  <div class="opera-grid">
    <div class="op-card rev">
      <div class="op-card-inner">
        <span class="op-num">01</span>
        <div class="op-icon">📣</div>
        <h3>Marketing Digital</h3>
        <p>Automatize campanhas, gerencie seus clientes num CRM integrado e analise o desempenho de cada ação. Mais clientes, menos esforço — sem precisar de uma agência.</p>
        <span class="op-tag">Atrair clientes →</span>
      </div>
    </div>
    <div class="op-card dark rev">
      <div class="op-card-inner">
        <span class="op-num">02</span>
        <div class="op-icon">💼</div>
        <h3>Gestão de Vendas</h3>
        <p>Do pedido ao pagamento, tudo registrado e rastreável. Controle comissões, metas por vendedor e acompanhe cada venda em tempo real — com relatórios que se atualizam sozinhos.</p>
        <span class="op-tag">Vender mais →</span>
      </div>
    </div>
    <div class="op-card rev">
      <div class="op-card-inner">
        <span class="op-num">03</span>
        <div class="op-icon">⚙️</div>
        <h3>Operações</h3>
        <p>Financeiro, estoque, fornecedores e equipe num painel só. A visão completa que seu negócio precisa para tomar decisões certas, na hora certa, sem achismo.</p>
        <span class="op-tag">Operar com eficiência →</span>
      </div>
    </div>
  </div>
</section>

<!-- DIFERENCIAIS -->
<section class="dif">
  <div class="dif-inner">
    <div class="eyebrow rev" style="margin-bottom:28px">Por que a Gestify</div>
    <h2 class="rev">O que nos torna<br><em>diferentes.</em></h2>

    <div class="dif-list">
      <div class="dif-item rev">
        <div class="di-n">01</div>
        <div class="di-title">All-in-one de verdade</div>
        <div class="di-txt">Não somos mais um sistema de vendas ou mais um app financeiro. Somos a única plataforma que une Marketing, Vendas e Operações num lugar só — feita para PMEs, não adaptada delas.</div>
      </div>
      <div class="dif-item rev">
        <div class="di-n">02</div>
        <div class="di-title">Feita para o empreendedor, não para o TI</div>
        <div class="di-txt">Nossa interface foi desenhada para quem tem negócio para gerir, não para quem tem tempo de fazer curso. Simples, rápida, intuitiva — pronto em minutos, não em semanas.</div>
      </div>
      <div class="dif-item rev">
        <div class="di-n">03</div>
        <div class="di-title">Preço que cabe no bolso de quem começa</div>
        <div class="di-txt">A partir de R$79/mês — menos do que uma consultoria de uma hora. Porque acreditamos que ferramentas de qualidade não deveriam ser privilégio de quem já chegou.</div>
      </div>
      <div class="dif-item rev">
        <div class="di-n">04</div>
        <div class="di-title">Suporte próximo, não um ticket</div>
        <div class="di-txt">Somos parceiros, não fornecedores. Seu sucesso é o nosso sucesso — por isso nosso suporte existe para resolver, não para protocolar.</div>
      </div>
      <div class="dif-item rev">
        <div class="di-n">05</div>
        <div class="di-title">Dados que viram decisão</div>
        <div class="di-txt">Relatórios automáticos, dashboards visuais e alertas inteligentes para você sair do achismo e entrar no dado. Cada número da sua operação transformado em clareza.</div>
      </div>
    </div>
  </div>
</section>

<!-- VISÃO -->
<section id="visao" class="visao">
  <div class="visao-inner">
    <div class="visao-left">
      <div class="eyebrow rev">Nossa Visão</div>
      <h2 class="rev">Ser a<br>referência<br><em>no Brasil.</em></h2>
      <p class="rev">Ser a plataforma de referência para gestão de pequenos negócios no Brasil — <strong>reconhecida pela simplicidade, eficácia e pelo impacto real</strong> na vida dos empreendedores.</p>
      <p class="rev">Não queremos ser a maior empresa de software do mundo. Queremos ser a mais importante para o dono de negócio que acorda às 6h da manhã e vai dormir pensando em como crescer.</p>
      <p class="rev">Cada pequeno negócio que organiza sua operação com a Gestify é <strong>uma vitória para o Brasil que trabalha.</strong></p>
    </div>
    <div class="visao-right">
      <div class="eyebrow rev" style="margin-bottom:32px">Nosso Roteiro</div>
      <div class="phases">
        <div class="phase rev">
          <div class="ph-n">0</div>
          <div class="ph-right">
            <div class="ph-meta">Fase atual · Fundação</div>
            <div class="ph-title">Estruturando as bases</div>
            <div class="ph-txt">CNPJ, identidade visual, plano estratégico, produto definido. A Gestify está sendo construída com fundação sólida antes de ir a mercado.</div>
          </div>
        </div>
        <div class="phase rev">
          <div class="ph-n">1</div>
          <div class="ph-right">
            <div class="ph-meta">Próxima fase · Construção</div>
            <div class="ph-title">Desenvolvendo o MVP</div>
            <div class="ph-txt">Produto mínimo viável com controle financeiro, CRM e relatórios automáticos. Teste com clientes-piloto selecionados.</div>
          </div>
        </div>
        <div class="phase rev">
          <div class="ph-n">2</div>
          <div class="ph-right">
            <div class="ph-meta">Em breve · Validação</div>
            <div class="ph-title">Primeiros clientes pagantes</div>
            <div class="ph-txt">10 empresas reais, feedback real, receita real. A prova de que o problema existe e a Gestify resolve.</div>
          </div>
        </div>
        <div class="phase rev">
          <div class="ph-n">3</div>
          <div class="ph-right">
            <div class="ph-meta">Horizonte · Crescimento</div>
            <div class="ph-title">Escala e liderança de mercado</div>
            <div class="ph-txt">100+ clientes, equipe formada, produto maduro. A Gestify como referência para PMEs em todo o Brasil.</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- MANIFESTO -->
<div class="manifesto">
  <div class="manifesto-inner">
    <div class="manifesto-q rev">
      "Acreditamos que todo empreendedor que acorda cedo e dorme tarde <em>merece</em> as melhores ferramentas para crescer — não amanhã, <em>hoje.</em>"
    </div>
    <div class="manifesto-by rev">— Time Gestify · 2025</div>
  </div>
</div>

<!-- CTA -->
<section id="contato" class="cta">
  <div class="cta-bg">Gestify</div>
  <div class="eyebrow rev">Entre em contato</div>
  <h2 class="rev">Vamos construir<br>isso <em>juntos.</em></h2>
  <p class="rev">Somos uma startup em construção — e estamos buscando os primeiros parceiros, clientes-piloto e colaboradores que acreditam nessa visão.</p>
  <div class="cta-btns rev">
    <a href="mailto:contato@gestify.com.br" class="btn-p">Falar conosco</a>
    <a href="#problema" class="btn-g">Ver nossa missão →</a>
  </div>
  <p class="cta-note rev">Marketing · Vendas · Operações — tudo em um só lugar.</p>
</section>

<!-- FOOTER -->
<footer>
  <div class="fg">
    <div class="fb">
      <div class="fb-name">Gestify</div>
      <div class="fb-sub">Gestão Inteligente · 2025</div>
      <p>Plataforma all-in-one de gestão para pequenos negócios que querem crescer com organização, profissionalismo e inteligência.</p>
    </div>
    <div class="fc">
      <h4>Empresa</h4>
      <ul>
        <li><a href="#">Sobre nós</a></li>
        <li><a href="#">Nossa missão</a></li>
        <li><a href="#">Como operamos</a></li>
        <li><a href="#">Visão e roadmap</a></li>
      </ul>
    </div>
    <div class="fc">
      <h4>Produto</h4>
      <ul>
        <li><a href="#">Marketing</a></li>
        <li><a href="#">Vendas</a></li>
        <li><a href="#">Operações</a></li>
        <li><a href="#">Planos</a></li>
      </ul>
    </div>
    <div class="fc">
      <h4>Contato</h4>
      <ul>
        <li><a href="#">contato@gestify.com.br</a></li>
        <li><a href="#">WhatsApp</a></li>
        <li><a href="#">LinkedIn</a></li>
        <li><a href="#">Instagram</a></li>
      </ul>
    </div>
  </div>
  <div class="fbot">
    <p>© 2025 Gestify. Todos os direitos reservados.</p>
    <span class="fbot-tag">Gestão Inteligente para Pequenos Negócios</span>
  </div>
</footer>

<script>
// cursor
const cur=document.getElementById('cur'),cring=document.getElementById('cring');
document.addEventListener('mousemove',e=>{
  cur.style.left=e.clientX+'px';cur.style.top=e.clientY+'px';
  setTimeout(()=>{cring.style.left=e.clientX+'px';cring.style.top=e.clientY+'px';},65);
});
document.querySelectorAll('a,button').forEach(el=>{
  el.addEventListener('mouseenter',()=>{cur.style.width='18px';cur.style.height='18px';cring.style.width='52px';cring.style.height='52px';cring.style.opacity='.2';});
  el.addEventListener('mouseleave',()=>{cur.style.width='8px';cur.style.height='8px';cring.style.width='32px';cring.style.height='32px';cring.style.opacity='1';});
});

// nav scroll
const nav=document.getElementById('nav');
window.addEventListener('scroll',()=>nav.classList.toggle('s',scrollY>50));

// reveal
const io=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{
    if(e.isIntersecting){setTimeout(()=>e.target.classList.add('on'),i*80);io.unobserve(e.target);}
  });
},{threshold:.1});
document.querySelectorAll('.rev').forEach(el=>io.observe(el));

// smooth nav clicks
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click',e=>{
    const t=document.querySelector(a.getAttribute('href'));
    if(t){e.preventDefault();t.scrollIntoView({behavior:'smooth'});}
  });
});
</script>
</body>
</html>
