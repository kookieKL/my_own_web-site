<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>YEShili — Move with Nature</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,600&family=DM+Sans:wght@300;400;500;700&family=Bebas+Neue&family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet">

<style>
/* ══════════════════════════════════════════
   RESET & TOKENS
══════════════════════════════════════════ */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;font-size:16px}
body{
  background:#080E09;
  color:#EEF2EE;
  font-family:'DM Sans',sans-serif;
  overflow-x:hidden;
  -webkit-font-smoothing:antialiased;
}
img,video{display:block;max-width:100%}
button,input{font-family:inherit}
a{color:inherit;text-decoration:none}
::-webkit-scrollbar{width:3px}
::-webkit-scrollbar-track{background:#080E09}
::-webkit-scrollbar-thumb{background:#3E7A50;border-radius:2px}

:root{
  /* Palette */
  --ink:       #080E09;
  --ink-mid:   #111A12;
  --ink-light: #1A2B1C;
  --forest:    #2A4A2E;
  --sage:      #3E7A50;
  --lime:      #8FD14F;
  --lime-dim:  #73B038;
  --snow:      #EEF2EE;
  --mist:      #94A894;
  --card:      #0E1A0F;

  /* Type */
  --ff-display: 'Cormorant Garamond', serif;
  --ff-title:   'Bebas Neue', sans-serif;
  --ff-body:    'DM Sans', sans-serif;
  --ff-serif:   'DM Serif Display', serif;

  /* Spacing */
  --gap:    1px;
  --pad-x:  clamp(1.5rem, 5vw, 6rem);
  --pad-section: clamp(4rem, 8vw, 8rem);
}

/* ══════════════════════════════════════════
   CURSOR
══════════════════════════════════════════ */
.cursor{
  position:fixed;width:8px;height:8px;
  background:var(--lime);border-radius:50%;
  pointer-events:none;z-index:9999;
  transform:translate(-50%,-50%);
  transition:width .25s,height .25s,opacity .25s;
  mix-blend-mode:exclusion;
}
.cursor-trail{
  position:fixed;width:32px;height:32px;
  border:1.5px solid rgba(143,209,79,.5);border-radius:50%;
  pointer-events:none;z-index:9998;
  transform:translate(-50%,-50%);
  transition:left .12s ease,top .12s ease,width .3s,height .3s;
}
.cursor.grow{width:24px;height:24px}
.cursor-trail.grow{width:56px;height:56px}
@media(hover:none){.cursor,.cursor-trail{display:none}}

/* ══════════════════════════════════════════
   NAVBAR
══════════════════════════════════════════ */
#nav{
  position:fixed;top:0;left:0;right:0;z-index:200;
  display:flex;align-items:center;justify-content:space-between;
  padding:1.35rem var(--pad-x);
  transition:background .4s, padding .4s, border-color .4s;
  border-bottom:1px solid transparent;
}
#nav.solid{
  background:rgba(8,14,9,.95);
  backdrop-filter:blur(18px);
  padding:1rem var(--pad-x);
  border-color:rgba(62,122,80,.15);
}

/* Logo */
.nav-logo{
  font-family:var(--ff-display);
  font-size:1.85rem;
  font-weight:300;
  letter-spacing:.04em;
  line-height:1;
  color:var(--snow);
  flex-shrink:0;
}
.nav-logo .YES{
  font-style:italic;
  font-weight:600;
  color:var(--lime);
  font-size:2rem;
}
.nav-logo .hili{
  font-style:normal;
  font-weight:300;
  color:var(--snow);
}

/* Nav links */
.nav-links{
  display:flex;gap:2.2rem;align-items:center;
}
.nav-links a{
  font-size:.72rem;font-weight:500;letter-spacing:.18em;
  text-transform:uppercase;color:rgba(238,242,238,.65);
  position:relative;transition:color .2s;
}
.nav-links a::after{
  content:'';position:absolute;bottom:-4px;left:0;width:0;height:1px;
  background:var(--lime);transition:width .3s;
}
.nav-links a:hover{color:var(--lime)}
.nav-links a:hover::after{width:100%}

/* Nav right */
.nav-right{display:flex;align-items:center;gap:.6rem}

.nav-icon{
  background:none;border:none;cursor:pointer;
  color:rgba(238,242,238,.65);padding:.45rem;
  display:flex;align-items:center;justify-content:center;
  transition:color .2s;position:relative;
}
.nav-icon:hover{color:var(--lime)}
.cart-count{
  position:absolute;top:2px;right:2px;
  background:var(--lime);color:var(--ink);
  width:16px;height:16px;border-radius:50%;
  font-size:.6rem;font-weight:700;
  display:flex;align-items:center;justify-content:center;
  opacity:0;transform:scale(0);transition:all .25s;
}
.cart-count.show{opacity:1;transform:scale(1)}

.btn-signin{
  background:transparent;border:1px solid rgba(62,122,80,.45);
  color:rgba(238,242,238,.75);padding:.52rem 1.1rem;
  font-size:.7rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;
  cursor:pointer;transition:all .2s;
}
.btn-signin:hover{border-color:var(--lime);color:var(--lime)}

.btn-login{
  background:var(--lime);border:none;color:var(--ink);
  padding:.55rem 1.3rem;
  font-size:.7rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;
  cursor:pointer;transition:all .2s;
  clip-path:polygon(0 0,calc(100% - 7px) 0,100% 7px,100% 100%,0 100%);
}
.btn-login:hover{background:var(--snow);transform:translateY(-1px)}

.hamburger{
  display:none;flex-direction:column;gap:5px;
  background:none;border:none;cursor:pointer;padding:4px;
}
.hamburger span{width:22px;height:1.5px;background:var(--snow);display:block;transition:all .3s}

/* ══════════════════════════════════════════
   MOBILE NAV
══════════════════════════════════════════ */
#mob-nav{
  position:fixed;inset:0;background:var(--ink);z-index:190;
  display:none;flex-direction:column;align-items:center;justify-content:center;
  gap:2.2rem;
}
#mob-nav.open{display:flex}
.mob-logo{
  position:absolute;top:1.5rem;left:var(--pad-x);
  font-family:var(--ff-display);font-size:1.6rem;font-weight:300;
}
.mob-logo .YES{font-style:italic;font-weight:600;color:var(--lime)}
.mob-close{
  position:absolute;top:1.5rem;right:var(--pad-x);
  background:none;border:none;color:var(--snow);font-size:1.6rem;cursor:pointer;
}
#mob-nav a{
  font-family:var(--ff-title);font-size:3.5rem;letter-spacing:.04em;
  color:var(--snow);transition:color .2s;
}
#mob-nav a:hover{color:var(--lime)}
.mob-actions{display:flex;gap:1rem;margin-top:1rem}
.mob-actions button{
  padding:.65rem 1.6rem;font-size:.75rem;font-weight:700;
  letter-spacing:.12em;text-transform:uppercase;cursor:pointer;
}

/* ══════════════════════════════════════════
   HERO
══════════════════════════════════════════ */
#hero{
  position:relative;min-height:100vh;
  display:flex;flex-direction:column;justify-content:flex-end;
  overflow:hidden;padding:0 var(--pad-x) clamp(3rem,6vh,5rem);
}
.hero-bg{position:absolute;inset:0;z-index:0}
.hero-bg img{
  width:100%;height:100%;object-fit:cover;
  filter:saturate(0.7);
  transform:scale(1.05);
  transition:transform 9s ease;
}
#hero:hover .hero-bg img{transform:scale(1)}
.hero-grad{
  position:absolute;inset:0;z-index:1;
  background:
    linear-gradient(to top, rgba(8,14,9,1) 0%, rgba(8,14,9,.55) 35%, rgba(8,14,9,.15) 70%),
    linear-gradient(to right, rgba(8,14,9,.6) 0%, transparent 60%);
}

.hero-content{position:relative;z-index:2;max-width:1000px}

.hero-label{
  display:inline-flex;align-items:center;gap:.8rem;
  font-size:.65rem;font-weight:700;letter-spacing:.38em;text-transform:uppercase;
  color:var(--lime);margin-bottom:1.6rem;
  opacity:0;animation:riseUp .8s .2s forwards;
}
.hero-label-line{width:28px;height:1px;background:var(--lime)}

.hero-h1{
  font-family:var(--ff-title);
  font-size:clamp(5.5rem,16vw,17rem);
  line-height:.86;
  letter-spacing:-.01em;
  color:var(--snow);
  margin-bottom:clamp(1.5rem,3vw,3rem);
  overflow:hidden;
}
.hero-h1 .row{display:block;overflow:hidden}
.hero-h1 .row span{
  display:inline-block;
  opacity:0;transform:translateY(105%);
  animation:charRise .8s cubic-bezier(.22,1,.36,1) forwards;
}
.hero-h1 .outline{
  color:transparent;
  -webkit-text-stroke:1.5px rgba(238,242,238,.3);
}
.hero-h1 .green{color:var(--lime)}

.hero-foot{
  display:flex;align-items:flex-end;justify-content:space-between;
  gap:2rem;flex-wrap:wrap;
  opacity:0;animation:riseUp .7s .95s forwards;
}
.hero-desc{max-width:380px}
.hero-desc p{
  font-size:1rem;font-weight:300;line-height:1.75;
  color:var(--mist);margin-bottom:1.8rem;
}
.hero-btns{display:flex;gap:1rem;flex-wrap:wrap}

.btn-main{
  display:inline-flex;align-items:center;gap:.6rem;
  background:var(--lime);color:var(--ink);
  padding:1rem 2.2rem;
  font-size:.77rem;font-weight:700;letter-spacing:.14em;text-transform:uppercase;
  border:none;cursor:pointer;transition:all .25s;
  clip-path:polygon(0 0,calc(100% - 10px) 0,100% 10px,100% 100%,0 100%);
}
.btn-main:hover{background:var(--snow);box-shadow:0 14px 36px rgba(143,209,79,.28);transform:translateY(-2px)}
.btn-main svg{transition:transform .25s}
.btn-main:hover svg{transform:translateX(4px)}

.btn-sec{
  display:inline-flex;align-items:center;gap:.6rem;
  background:transparent;color:var(--snow);
  padding:1rem 2.2rem;
  font-size:.77rem;font-weight:500;letter-spacing:.14em;text-transform:uppercase;
  border:1px solid rgba(238,242,238,.2);cursor:pointer;transition:all .25s;
}
.btn-sec:hover{border-color:var(--lime);color:var(--lime)}

.hero-kpi{display:flex;gap:2.5rem;flex-shrink:0}
.kpi{text-align:right}
.kpi-n{
  font-family:var(--ff-title);font-size:3rem;line-height:1;
  color:var(--snow);letter-spacing:.02em;
}
.kpi-l{
  font-size:.6rem;font-weight:500;letter-spacing:.2em;
  text-transform:uppercase;color:var(--mist);margin-top:2px;
}

.scroll-hint{
  position:absolute;bottom:2.5rem;right:var(--pad-x);z-index:2;
  display:flex;flex-direction:column;align-items:center;gap:.5rem;
  color:var(--mist);font-size:.6rem;letter-spacing:.22em;text-transform:uppercase;
}
.scroll-bar{
  width:1px;height:44px;
  background:linear-gradient(to bottom,var(--sage),transparent);
  animation:pulse-bar 1.6s ease-in-out infinite;
}
@keyframes pulse-bar{0%,100%{opacity:1;transform:scaleY(1)}50%{opacity:.3;transform:scaleY(.5)}}

/* ══════════════════════════════════════════
   TICKER
══════════════════════════════════════════ */
.ticker{
  background:var(--lime);overflow:hidden;padding:.85rem 0;
  flex-shrink:0;
}
.ticker-track{
  display:flex;width:max-content;
  animation:tick 22s linear infinite;
}
.ticker-item{
  font-family:var(--ff-title);font-size:1.05rem;letter-spacing:.1em;
  color:var(--ink);white-space:nowrap;
  padding:0 2.5rem;display:flex;align-items:center;gap:2.5rem;
}
.ticker-dot{font-size:.45rem;opacity:.45}
@keyframes tick{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ══════════════════════════════════════════
   BRAND STRIP
══════════════════════════════════════════ */
#brands{
  padding:3rem var(--pad-x);
  border-bottom:1px solid rgba(62,122,80,.12);
}
.brands-label{
  font-size:.6rem;font-weight:700;letter-spacing:.38em;text-transform:uppercase;
  color:var(--mist);text-align:center;margin-bottom:2rem;
}
.brands-row{
  display:flex;align-items:center;justify-content:center;
  gap:clamp(2rem,5vw,5rem);flex-wrap:wrap;
}
.brand-word{
  font-family:var(--ff-title);
  font-size:clamp(1rem,1.8vw,1.6rem);
  letter-spacing:.18em;
  color:rgba(148,168,148,.25);
  transition:color .35s;cursor:default;user-select:none;
}
.brand-word:hover{color:var(--snow)}

/* ══════════════════════════════════════════
   SECTION HEADERS (shared)
══════════════════════════════════════════ */
.sh{
  display:flex;align-items:flex-end;justify-content:space-between;
  padding:0 var(--pad-x);
  margin-bottom:2.5rem;
}
.sh-left .eye{
  font-size:.62rem;font-weight:700;letter-spacing:.38em;
  text-transform:uppercase;color:var(--lime);margin-bottom:.55rem;
}
.sh-left h2{
  font-family:var(--ff-title);
  font-size:clamp(2.8rem,6vw,6.5rem);
  line-height:.9;color:var(--snow);
}
.sh-right a{
  font-size:.7rem;font-weight:500;letter-spacing:.16em;text-transform:uppercase;
  color:var(--mist);display:flex;align-items:center;gap:.4rem;
  border-bottom:1px solid transparent;padding-bottom:2px;transition:all .2s;
}
.sh-right a:hover{color:var(--lime);border-color:var(--lime)}

/* ══════════════════════════════════════════
   FILTER BAR
══════════════════════════════════════════ */
.filter-row{
  display:flex;padding:0 var(--pad-x);
  margin-bottom:2rem;
  border-bottom:1px solid rgba(62,122,80,.15);
  overflow-x:auto;
  scrollbar-width:none;
}
.filter-row::-webkit-scrollbar{display:none}
.fb{
  background:none;border:none;cursor:pointer;
  padding:.75rem 1.5rem;
  font-size:.71rem;font-weight:500;letter-spacing:.16em;text-transform:uppercase;
  color:var(--mist);white-space:nowrap;
  position:relative;transition:color .2s;
}
.fb::after{
  content:'';position:absolute;bottom:-1px;left:0;right:100%;
  height:2px;background:var(--lime);transition:right .3s;
}
.fb.on{color:var(--snow)}
.fb.on::after{right:0}
.fb:hover{color:var(--snow)}

/* ══════════════════════════════════════════
   PRODUCT GRID
══════════════════════════════════════════ */
#catalog{padding:var(--pad-section) 0}

.pgrid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:var(--gap);
  background:rgba(62,122,80,.08);
  padding:0 var(--pad-x);
}

/* ── PRODUCT CARD ── */
.pc{
  background:var(--card);
  cursor:pointer;position:relative;overflow:hidden;
  transition:background .3s;
}
.pc:hover{background:#131F14}
.pc.big{grid-column:span 2;grid-row:span 2}
.pc.wide{grid-column:span 2}

.pc-img{
  overflow:hidden;position:relative;
  background:#0B1A0C;
  aspect-ratio:3/4;
}
.pc.big .pc-img{aspect-ratio:unset;height:580px}
.pc.wide .pc-img{aspect-ratio:16/9}

.pc-img img{
  width:100%;height:100%;object-fit:cover;
  transition:transform .65s cubic-bezier(.25,.46,.45,.94);
}
.pc:hover .pc-img img{transform:scale(1.07)}

.pc-tag{
  position:absolute;top:1rem;left:1rem;
  font-size:.58rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;
  padding:.24rem .6rem;
  clip-path:polygon(0 0,calc(100% - 4px) 0,100% 4px,100% 100%,0 100%);
}
.tag-new{background:var(--lime);color:var(--ink)}
.tag-sale{background:#E85D3D;color:#fff}
.tag-hit{background:var(--forest);color:var(--lime)}

.pc-wish{
  position:absolute;top:1rem;right:1rem;
  background:rgba(8,14,9,.75);backdrop-filter:blur(4px);
  border:1px solid rgba(62,122,80,.3);
  width:36px;height:36px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;color:var(--mist);font-size:1rem;
  opacity:0;transform:translateY(-6px);transition:all .3s;
}
.pc:hover .pc-wish{opacity:1;transform:translateY(0)}
.pc-wish:hover,.pc-wish.wished{color:#E85D3D;border-color:#E85D3D}

.pc-hover-bar{
  position:absolute;bottom:0;left:0;right:0;
  background:rgba(143,209,79,.96);
  padding:.8rem 1rem;
  display:flex;align-items:center;justify-content:center;gap:.5rem;
  font-size:.68rem;font-weight:700;letter-spacing:.14em;text-transform:uppercase;
  color:var(--ink);
  transform:translateY(100%);transition:transform .32s cubic-bezier(.22,1,.36,1);
}
.pc:hover .pc-hover-bar{transform:translateY(0)}

.pc-info{padding:1.1rem 1.2rem 1.5rem}
.pc-brand{
  font-size:.58rem;font-weight:700;letter-spacing:.28em;
  text-transform:uppercase;color:var(--sage);margin-bottom:.28rem;
}
.pc-name{font-size:.88rem;font-weight:500;color:var(--snow);margin-bottom:.2rem;line-height:1.3}
.pc-mat{font-size:.73rem;color:var(--mist);margin-bottom:.7rem}
.pc-prices{display:flex;align-items:center;gap:.65rem}
.pc-price{font-family:var(--ff-title);font-size:1.25rem;letter-spacing:.03em;color:var(--snow)}
.pc-old{font-size:.78rem;color:var(--mist);text-decoration:line-through}
.pc-discount{
  font-size:.6rem;font-weight:700;color:var(--ink);
  background:var(--lime);padding:.1rem .4rem;
}

/* ══════════════════════════════════════════
   EDITORIAL SPLIT
══════════════════════════════════════════ */
#editorial{
  display:grid;grid-template-columns:1fr 1fr;
  min-height:65vh;
}
.ed-img{position:relative;overflow:hidden;min-height:520px}
.ed-img img{
  width:100%;height:100%;object-fit:cover;
  transition:transform 7s ease;transform:scale(1.05);
}
#editorial:hover .ed-img img{transform:scale(1)}
.ed-shade{
  position:absolute;inset:0;
  background:linear-gradient(to right,rgba(8,14,9,.35),transparent);
}

.ed-body{
  background:var(--ink-light);
  display:flex;flex-direction:column;justify-content:center;
  padding:clamp(3rem,7vw,7rem) clamp(2rem,6vw,6rem);
}
.ed-eye{
  font-size:.62rem;font-weight:700;letter-spacing:.38em;text-transform:uppercase;
  color:var(--lime);margin-bottom:1.4rem;
  display:flex;align-items:center;gap:.8rem;
}
.ed-eye::before{content:'';width:24px;height:1px;background:var(--lime)}
.ed-h2{
  font-family:var(--ff-title);
  font-size:clamp(3rem,5.5vw,6rem);
  line-height:.88;color:var(--snow);
  margin-bottom:1.5rem;
}
.ed-h2 em{color:var(--lime);font-style:normal}
.ed-p{
  font-size:.95rem;font-weight:300;line-height:1.8;
  color:var(--mist);max-width:400px;margin-bottom:2.2rem;
}
.ed-pills{display:flex;flex-direction:column;gap:.9rem;margin-bottom:2.4rem}
.pill{
  display:flex;align-items:center;gap:.9rem;
  font-size:.83rem;color:var(--snow);
}
.pill-icon{
  width:38px;height:38px;flex-shrink:0;
  border:1px solid rgba(62,122,80,.35);
  display:flex;align-items:center;justify-content:center;
  font-size:1.1rem;
}

/* ══════════════════════════════════════════
   COLLECTIONS
══════════════════════════════════════════ */
#collections{padding:var(--pad-section) 0}
.coll-grid{
  display:grid;
  grid-template-columns:2fr 1fr 1fr;
  grid-template-rows:auto auto;
  gap:var(--gap);
  padding:0 var(--pad-x);
  background:rgba(62,122,80,.06);
}
.cc{
  position:relative;overflow:hidden;cursor:pointer;
  min-height:360px;display:flex;align-items:flex-end;padding:2.2rem;
}
.cc:first-child{grid-row:span 2;min-height:auto}
.cc img{
  position:absolute;inset:0;width:100%;height:100%;object-fit:cover;
  transition:transform .65s ease;transform:scale(1.04);
}
.cc:hover img{transform:scale(1)}
.cc-veil{
  position:absolute;inset:0;
  background:linear-gradient(to top,rgba(8,14,9,.88) 0%,rgba(8,14,9,.08) 55%);
  transition:background .3s;
}
.cc:hover .cc-veil{background:linear-gradient(to top,rgba(8,14,9,.94) 0%,rgba(8,14,9,.15) 55%)}
.cc-text{position:relative;z-index:2}
.cc-eye{
  font-size:.58rem;font-weight:700;letter-spacing:.3em;text-transform:uppercase;
  color:var(--lime);margin-bottom:.35rem;
}
.cc-name{
  font-family:var(--ff-title);
  font-size:clamp(1.5rem,2.5vw,2.8rem);
  line-height:1;color:var(--snow);margin-bottom:.7rem;
}
.cc-cta{
  font-size:.65rem;font-weight:500;letter-spacing:.14em;text-transform:uppercase;
  color:var(--lime);display:inline-flex;align-items:center;gap:.4rem;
  opacity:0;transform:translateY(6px);transition:all .3s;
}
.cc:hover .cc-cta{opacity:1;transform:translateY(0)}

/* ══════════════════════════════════════════
   FEATURE STRIP
══════════════════════════════════════════ */
#features{
  display:grid;grid-template-columns:repeat(4,1fr);
  border-top:1px solid rgba(62,122,80,.12);
  border-bottom:1px solid rgba(62,122,80,.12);
  background:var(--ink-mid);
}
.feat{
  padding:2.4rem var(--pad-x);
  border-right:1px solid rgba(62,122,80,.1);
  display:flex;align-items:flex-start;gap:1rem;
}
.feat:last-child{border-right:none}
.feat-ico{font-size:1.5rem;flex-shrink:0;margin-top:.1rem}
.feat-name{font-size:.82rem;font-weight:700;color:var(--snow);margin-bottom:.25rem}
.feat-desc{font-size:.72rem;color:var(--mist);line-height:1.5}

/* ══════════════════════════════════════════
   FOOTER
══════════════════════════════════════════ */
#footer{background:#050B06;padding:5rem var(--pad-x) 2.5rem}
.footer-grid{
  display:grid;grid-template-columns:2.2fr 1fr 1fr 1fr;
  gap:clamp(2rem,5vw,5rem);margin-bottom:4rem;
}
.foot-brand{}
.foot-logo-text{
  font-family:var(--ff-display);font-size:2rem;font-weight:300;
  letter-spacing:.04em;display:block;margin-bottom:1rem;
}
.foot-logo-text .YES{font-style:italic;font-weight:600;color:var(--lime)}
.foot-tag{font-size:.82rem;color:var(--mist);line-height:1.75;max-width:230px;margin-bottom:1.6rem}
.foot-socials{display:flex;gap:.6rem}
.soc{
  width:36px;height:36px;border:1px solid rgba(62,122,80,.25);
  display:flex;align-items:center;justify-content:center;
  color:var(--mist);font-size:.75rem;font-weight:700;letter-spacing:.06em;
  transition:all .2s;
}
.soc:hover{border-color:var(--lime);color:var(--lime)}

.foot-col-title{
  font-size:.6rem;font-weight:700;letter-spacing:.32em;
  text-transform:uppercase;color:var(--sage);margin-bottom:1.1rem;
}
.foot-list{list-style:none;display:flex;flex-direction:column;gap:.6rem}
.foot-list a{
  font-size:.82rem;color:var(--mist);transition:color .2s;
}
.foot-list a:hover{color:var(--snow)}

.foot-bottom{
  border-top:1px solid rgba(62,122,80,.1);
  padding-top:2rem;
  display:flex;justify-content:space-between;align-items:center;
}
.foot-copy{font-size:.68rem;color:rgba(148,168,148,.3)}
.foot-legal{display:flex;gap:1.5rem}
.foot-legal a{
  font-size:.68rem;color:rgba(148,168,148,.3);transition:color .2s;
}
.foot-legal a:hover{color:var(--mist)}

/* ══════════════════════════════════════════
   PRODUCT MODAL
══════════════════════════════════════════ */
.ov{
  position:fixed;inset:0;background:rgba(0,0,0,.75);
  backdrop-filter:blur(10px);z-index:500;
  display:flex;align-items:center;justify-content:center;
  padding:1.5rem;
  opacity:0;pointer-events:none;transition:opacity .35s;
}
.ov.open{opacity:1;pointer-events:all}

.pm{
  background:var(--ink-light);
  max-width:900px;width:100%;
  display:grid;grid-template-columns:1.1fr 1fr;
  max-height:90vh;overflow:hidden;position:relative;
  border:1px solid rgba(62,122,80,.18);
  transform:translateY(28px) scale(.98);
  transition:transform .38s cubic-bezier(.22,1,.36,1);
}
.ov.open .pm{transform:translateY(0) scale(1)}

.pm-img{overflow:hidden;background:#0B1A0C}
.pm-img img{width:100%;height:100%;object-fit:cover;min-height:500px}

.pm-x{
  position:absolute;top:1rem;right:1rem;
  background:rgba(5,11,6,.8);backdrop-filter:blur(4px);
  border:1px solid rgba(62,122,80,.3);
  width:36px;height:36px;color:var(--snow);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;font-size:1rem;z-index:10;transition:all .2s;
}
.pm-x:hover{background:var(--lime);color:var(--ink);border-color:var(--lime)}

.pm-body{
  padding:2.4rem 2.2rem;overflow-y:auto;
  display:flex;flex-direction:column;
  scrollbar-width:thin;scrollbar-color:var(--sage) transparent;
}
.pm-brand{
  font-size:.58rem;font-weight:700;letter-spacing:.3em;text-transform:uppercase;
  color:var(--lime);margin-bottom:.35rem;
}
.pm-name{
  font-family:var(--ff-title);font-size:2.1rem;
  line-height:1;color:var(--snow);margin-bottom:.3rem;
}
.pm-mat{font-size:.78rem;color:var(--mist);margin-bottom:1.2rem}
.pm-prices{display:flex;align-items:center;gap:.9rem;margin-bottom:1.1rem}
.pm-pr{font-family:var(--ff-title);font-size:2.4rem;color:var(--lime)}
.pm-old{font-size:.9rem;color:var(--mist);text-decoration:line-through}
.pm-desc{font-size:.83rem;line-height:1.72;color:var(--mist);margin-bottom:1.6rem}

.pm-label{
  font-size:.6rem;font-weight:700;letter-spacing:.2em;
  text-transform:uppercase;color:var(--sage);margin-bottom:.65rem;
}
.pm-sizes{display:flex;gap:.4rem;flex-wrap:wrap;margin-bottom:1.6rem}
.sz{
  min-width:46px;height:44px;padding:0 .5rem;
  border:1px solid rgba(62,122,80,.22);background:none;
  font-size:.78rem;font-weight:500;color:var(--mist);
  cursor:pointer;transition:all .2s;
  font-family:var(--ff-body);
}
.sz:hover,.sz.on{
  background:var(--lime);color:var(--ink);
  border-color:var(--lime);font-weight:700;
}

.pm-btns{display:flex;flex-direction:column;gap:.65rem;margin-top:auto;padding-top:1rem}
.pm-order{
  background:var(--lime);color:var(--ink);border:none;
  padding:1.05rem;font-size:.78rem;font-weight:700;
  letter-spacing:.14em;text-transform:uppercase;cursor:pointer;
  transition:all .2s;font-family:var(--ff-body);
}
.pm-order:hover{background:var(--snow)}
.pm-cart{
  background:transparent;color:var(--snow);
  padding:.9rem;font-size:.75rem;font-weight:500;
  letter-spacing:.12em;text-transform:uppercase;
  border:1px solid rgba(238,242,238,.18);cursor:pointer;
  transition:all .2s;font-family:var(--ff-body);
}
.pm-cart:hover{border-color:var(--lime);color:var(--lime)}

/* ══════════════════════════════════════════
   CART DRAWER
══════════════════════════════════════════ */
.cart-ov{
  position:fixed;inset:0;background:rgba(0,0,0,.65);
  backdrop-filter:blur(8px);z-index:600;
  opacity:0;pointer-events:none;transition:opacity .3s;
}
.cart-ov.open{opacity:1;pointer-events:all}

.cart-drawer{
  position:fixed;top:0;right:0;bottom:0;
  width:min(480px,100vw);
  background:var(--ink-mid);
  border-left:1px solid rgba(62,122,80,.18);
  display:flex;flex-direction:column;
  transform:translateX(100%);
  transition:transform .42s cubic-bezier(.22,1,.36,1);
  z-index:601;
}
.cart-ov.open .cart-drawer{transform:translateX(0)}

.cart-head{
  display:flex;align-items:center;justify-content:space-between;
  padding:1.6rem 1.8rem;
  border-bottom:1px solid rgba(62,122,80,.15);
  flex-shrink:0;
}
.cart-title{
  font-family:var(--ff-title);font-size:1.8rem;
  letter-spacing:.04em;color:var(--snow);
}
.cart-head-right{display:flex;align-items:center;gap:.5rem}
.cart-count-tag{
  background:var(--lime);color:var(--ink);
  font-size:.62rem;font-weight:700;
  padding:.18rem .5rem;
}
.cart-close-btn{
  background:none;border:none;color:var(--mist);
  font-size:1.3rem;cursor:pointer;transition:color .2s;padding:.3rem;
}
.cart-close-btn:hover{color:var(--snow)}

.cart-items{
  flex:1;overflow-y:auto;padding:1.2rem 1.8rem;
  scrollbar-width:thin;scrollbar-color:var(--sage) transparent;
}
.cart-empty{
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  height:100%;gap:1rem;color:var(--mist);text-align:center;
}
.cart-empty-ico{font-size:3rem;opacity:.3}
.cart-empty p{font-size:.85rem;max-width:200px;line-height:1.6}

.cart-item{
  display:grid;grid-template-columns:80px 1fr auto;gap:1rem;
  padding:1rem 0;border-bottom:1px solid rgba(62,122,80,.1);
  align-items:start;
}
.cart-item-img{
  width:80px;height:100px;overflow:hidden;background:#0B1A0C;flex-shrink:0;
}
.cart-item-img img{width:100%;height:100%;object-fit:cover}
.ci-brand{font-size:.58rem;font-weight:700;letter-spacing:.22em;text-transform:uppercase;color:var(--sage);margin-bottom:.2rem}
.ci-name{font-size:.85rem;font-weight:500;color:var(--snow);margin-bottom:.2rem}
.ci-size{font-size:.72rem;color:var(--mist);margin-bottom:.6rem}
.ci-price{font-family:var(--ff-title);font-size:1.2rem;color:var(--snow)}
.ci-remove{
  background:none;border:none;color:var(--mist);
  cursor:pointer;font-size:1rem;padding:.2rem;
  transition:color .2s;align-self:start;
}
.ci-remove:hover{color:#E85D3D}

/* ── CART FOOTER ── */
.cart-foot{
  padding:1.5rem 1.8rem;
  border-top:1px solid rgba(62,122,80,.15);
  flex-shrink:0;
}
.cart-subtotal-row{
  display:flex;justify-content:space-between;align-items:center;
  margin-bottom:.5rem;
}
.cart-subtotal-label{font-size:.72rem;font-weight:500;letter-spacing:.1em;text-transform:uppercase;color:var(--mist)}
.cart-subtotal-val{font-family:var(--ff-title);font-size:1.5rem;color:var(--snow)}

.discount-row{
  display:flex;justify-content:space-between;align-items:center;
  margin-bottom:1.2rem;padding:.7rem .9rem;
  background:rgba(143,209,79,.07);
  border:1px solid rgba(143,209,79,.18);
  display:none;
}
.discount-row.show{display:flex}
.discount-label{font-size:.72rem;color:var(--lime);display:flex;align-items:center;gap:.4rem}
.discount-val{font-family:var(--ff-title);font-size:1.3rem;color:var(--lime)}

.cart-divider{height:1px;background:rgba(62,122,80,.15);margin-bottom:1.2rem}

.total-row{
  display:flex;justify-content:space-between;align-items:center;
  margin-bottom:1.5rem;
}
.total-label{font-size:.75rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--snow)}
.total-val{font-family:var(--ff-title);font-size:2rem;color:var(--lime)}

/* Pay buttons */
.pay-section{display:flex;flex-direction:column;gap:.7rem}
.pay-section p{
  font-size:.65rem;font-weight:700;letter-spacing:.2em;
  text-transform:uppercase;color:var(--mist);margin-bottom:.2rem;
}

.btn-pay-full{
  width:100%;background:var(--lime);color:var(--ink);border:none;
  padding:1.1rem;font-size:.8rem;font-weight:700;
  letter-spacing:.14em;text-transform:uppercase;cursor:pointer;
  transition:all .2s;font-family:var(--ff-body);
  display:flex;align-items:center;justify-content:center;gap:.6rem;
}
.btn-pay-full:hover{background:var(--snow);transform:translateY(-1px)}

.btn-pay-card{
  width:100%;background:transparent;color:var(--snow);
  border:1px solid rgba(62,122,80,.35);
  padding:1.05rem;font-size:.8rem;font-weight:600;
  letter-spacing:.14em;text-transform:uppercase;cursor:pointer;
  transition:all .2s;font-family:var(--ff-body);
  display:flex;align-items:center;justify-content:center;gap:.7rem;
}
.btn-pay-card:hover{border-color:var(--lime);color:var(--lime)}
.discount-badge{
  background:var(--lime);color:var(--ink);
  font-size:.58rem;font-weight:700;padding:.15rem .45rem;
}

/* ══════════════════════════════════════════
   AUTH MODAL
══════════════════════════════════════════ */
.auth-ov{
  position:fixed;inset:0;background:rgba(0,0,0,.8);
  backdrop-filter:blur(12px);z-index:700;
  display:flex;align-items:center;justify-content:center;padding:1.5rem;
  opacity:0;pointer-events:none;transition:opacity .3s;
}
.auth-ov.open{opacity:1;pointer-events:all}

.auth-box{
  background:var(--ink-light);width:100%;max-width:430px;
  border:1px solid rgba(62,122,80,.2);overflow:hidden;
  transform:translateY(22px);transition:transform .38s cubic-bezier(.22,1,.36,1);
  position:relative;
}
.auth-ov.open .auth-box{transform:translateY(0)}

.auth-top{
  background:var(--ink);
  padding:2rem 2.2rem 1.5rem;
  border-bottom:1px solid rgba(62,122,80,.15);
}
.auth-logo{
  font-family:var(--ff-display);font-size:1.7rem;font-weight:300;
  letter-spacing:.04em;margin-bottom:1.2rem;
}
.auth-logo .YES{font-style:italic;font-weight:600;color:var(--lime)}
.auth-tabs{
  display:flex;margin:0 -2.2rem;padding:0 2.2rem;
  border-bottom:1px solid rgba(62,122,80,.18);
}
.at{
  background:none;border:none;padding:.6rem 1.1rem;
  font-size:.7rem;font-weight:700;letter-spacing:.14em;text-transform:uppercase;
  cursor:pointer;color:var(--mist);position:relative;transition:color .2s;
  font-family:var(--ff-body);
}
.at::after{
  content:'';position:absolute;bottom:-1px;left:0;right:100%;
  height:2px;background:var(--lime);transition:right .3s;
}
.at.on{color:var(--snow)}
.at.on::after{right:0}

.auth-form{padding:1.8rem 2.2rem}
.auth-panel{display:none}
.auth-panel.on{display:block}
.af{margin-bottom:.95rem}
.af label{
  display:block;font-size:.6rem;font-weight:700;
  letter-spacing:.2em;text-transform:uppercase;
  color:var(--sage);margin-bottom:.38rem;
}
.af input{
  width:100%;padding:.78rem 1rem;
  background:rgba(8,14,9,.7);
  border:1px solid rgba(62,122,80,.22);
  font-size:.88rem;color:var(--snow);outline:none;
  transition:border-color .2s;font-family:var(--ff-body);
}
.af input:focus{border-color:var(--lime)}
.af input::placeholder{color:rgba(148,168,148,.35)}
.auth-submit{
  width:100%;background:var(--lime);color:var(--ink);border:none;
  padding:1rem;font-size:.78rem;font-weight:700;
  letter-spacing:.15em;text-transform:uppercase;
  cursor:pointer;transition:background .2s;margin-top:.5rem;
  font-family:var(--ff-body);
}
.auth-submit:hover{background:var(--snow)}
.auth-note{
  font-size:.72rem;color:var(--mist);text-align:center;margin-top:.9rem;
}
.auth-note a{color:var(--lime)}
.auth-x{
  position:absolute;top:1rem;right:1rem;
  background:none;border:none;color:var(--mist);
  font-size:1.2rem;cursor:pointer;transition:color .2s;
}
.auth-x:hover{color:var(--snow)}

/* ══════════════════════════════════════════
   ORDER SUCCESS MODAL
══════════════════════════════════════════ */
.order-ov{
  position:fixed;inset:0;background:rgba(0,0,0,.82);
  backdrop-filter:blur(14px);z-index:800;
  display:flex;align-items:center;justify-content:center;padding:1.5rem;
  opacity:0;pointer-events:none;transition:opacity .35s;
}
.order-ov.open{opacity:1;pointer-events:all}
.order-box{
  background:var(--ink-light);
  border:1px solid rgba(62,122,80,.25);
  max-width:460px;width:100%;padding:3rem 2.5rem;text-align:center;
  transform:scale(.94);transition:transform .38s cubic-bezier(.22,1,.36,1);
  position:relative;
}
.order-ov.open .order-box{transform:scale(1)}
.order-icon{font-size:3.5rem;margin-bottom:1.2rem}
.order-title{
  font-family:var(--ff-title);font-size:2.2rem;
  color:var(--snow);margin-bottom:.6rem;letter-spacing:.04em;
}
.order-sub{font-size:.88rem;color:var(--mist);line-height:1.7;margin-bottom:1.8rem}
.order-detail{
  background:rgba(143,209,79,.07);
  border:1px solid rgba(143,209,79,.2);
  padding:1.1rem 1.4rem;margin-bottom:2rem;text-align:left;
}
.od-row{
  display:flex;justify-content:space-between;
  padding:.35rem 0;font-size:.82rem;
  border-bottom:1px solid rgba(62,122,80,.1);
}
.od-row:last-child{border-bottom:none;font-weight:700}
.od-row span:first-child{color:var(--mist)}
.od-row span:last-child{color:var(--snow);font-family:var(--ff-title);font-size:1rem}
.order-x{
  position:absolute;top:1rem;right:1rem;
  background:none;border:none;color:var(--mist);
  font-size:1.2rem;cursor:pointer;transition:color .2s;
}
.order-x:hover{color:var(--snow)}

/* ══════════════════════════════════════════
   TOAST
══════════════════════════════════════════ */
.toast{
  position:fixed;bottom:2.5rem;right:2.5rem;z-index:900;
  background:var(--ink-light);
  border:1px solid rgba(62,122,80,.3);
  border-left:3px solid var(--lime);
  padding:1rem 1.5rem;
  font-size:.8rem;font-weight:500;
  max-width:340px;
  transform:translateY(80px) scale(.96);opacity:0;
  transition:transform .38s cubic-bezier(.22,1,.36,1),opacity .3s;
  pointer-events:none;
}
.toast.show{transform:translateY(0) scale(1);opacity:1}
.toast-inner{display:flex;align-items:center;gap:.8rem}
.toast-ico{font-size:1.2rem;flex-shrink:0}
.toast-msg{line-height:1.5}

/* ══════════════════════════════════════════
   SCROLL REVEAL
══════════════════════════════════════════ */
.rv{opacity:0;transform:translateY(28px);transition:opacity .75s ease,transform .75s ease}
.rv.in{opacity:1;transform:translateY(0)}
.rv-l{opacity:0;transform:translateX(-30px);transition:opacity .7s ease,transform .7s ease}
.rv-l.in{opacity:1;transform:translateX(0)}
.rv-r{opacity:0;transform:translateX(30px);transition:opacity .7s ease,transform .7s ease}
.rv-r.in{opacity:1;transform:translateX(0)}

/* ══════════════════════════════════════════
   KEYFRAMES
══════════════════════════════════════════ */
@keyframes riseUp{to{opacity:1;transform:translateY(0)}}
@keyframes charRise{to{opacity:1;transform:translateY(0)}}

/* ══════════════════════════════════════════
   RESPONSIVE
══════════════════════════════════════════ */
@media(max-width:1100px){
  .pgrid{grid-template-columns:repeat(3,1fr)}
  .pc.big{grid-column:span 2}
}
@media(max-width:860px){
  .nav-links{display:none}
  .btn-signin,.btn-login{display:none}
  .hamburger{display:flex}
  .pgrid{grid-template-columns:repeat(2,1fr)}
  .pc.big,.pc.wide{grid-column:span 2}
  #editorial{grid-template-columns:1fr}
  .ed-img{max-height:340px}
  .coll-grid{grid-template-columns:1fr 1fr}
  .cc:first-child{grid-row:span 1}
  #features{grid-template-columns:1fr 1fr}
  .footer-grid{grid-template-columns:1fr 1fr;gap:2rem}
  .pm{grid-template-columns:1fr}
  .pm-img img{min-height:240px}
}
@media(max-width:580px){
  .pgrid{grid-template-columns:1fr 1fr}
  .coll-grid{grid-template-columns:1fr}
  #features{grid-template-columns:1fr}
  .feat{border-right:none;border-bottom:1px solid rgba(62,122,80,.1)}
  .footer-grid{grid-template-columns:1fr}
  .foot-bottom{flex-direction:column;gap:1rem;text-align:center}
  .hero-kpi{gap:1.5rem}
  .hero-foot{flex-direction:column;align-items:flex-start}
  .scroll-hint{display:none}
  .kpi-n{font-size:2.2rem}
  .cart-drawer{width:100vw}
}
@media(prefers-reduced-motion:reduce){
  *{animation-duration:.01ms!important;transition-duration:.01ms!important}
}
</style>
</head>
<body>

<!-- ══ CUSTOM CURSOR ══ -->
<div class="cursor" id="cur"></div>
<div class="cursor-trail" id="trail"></div>

<!-- ══════════════════════════════════════════
     NAVBAR
══════════════════════════════════════════ -->
<nav id="nav">
  <a href="#" class="nav-logo">
    <span class="YES">YES</span><span class="hili">hili</span>
  </a>

  <div class="nav-links">
    <a href="#catalog">Коллекция</a>
    <a href="#collections">Сезоны</a>
    <a href="#editorial">О бренде</a>
    <a href="#footer">Контакты</a>
  </div>

  <div class="nav-right">
    <button class="nav-icon" id="wishlist-btn" title="Избранное">
      <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
        <path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/>
      </svg>
    </button>
    <button class="nav-icon" id="cart-nav-btn" title="Корзина" onclick="openCart()">
      <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
        <path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/>
        <path d="M16 10a4 4 0 01-8 0"/>
      </svg>
      <span class="cart-count" id="cart-count">0</span>
    </button>
    <button class="btn-signin" onclick="openAuth('signin')">Sign In</button>
    <button class="btn-login" onclick="openAuth('login')">Log In</button>
    <button class="hamburger" id="hamburger">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<!-- ══ MOBILE NAV ══ -->
<div id="mob-nav">
  <div class="mob-logo"><span class="YES">YES</span><span style="font-weight:300">hili</span></div>
  <button class="mob-close" id="mob-close">✕</button>
  <a href="#catalog" onclick="closeMob()">Коллекция</a>
  <a href="#collections" onclick="closeMob()">Сезоны</a>
  <a href="#editorial" onclick="closeMob()">О бренде</a>
  <a href="#footer" onclick="closeMob()">Контакты</a>
  <div class="mob-actions">
    <button style="background:transparent;border:1px solid rgba(62,122,80,.5);color:var(--snow);"
      onclick="closeMob();openAuth('signin')">Sign In</button>
    <button style="background:var(--lime);border:none;color:var(--ink);"
      onclick="closeMob();openAuth('login')">Log In</button>
  </div>
</div>

<!-- ══════════════════════════════════════════
     HERO
══════════════════════════════════════════ -->
<section id="hero">
  <div class="hero-bg">
    <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=1920&q=85" alt="YEShili hero" loading="eager"/>
  </div>
  <div class="hero-grad"></div>

  <div class="hero-content">
    <div class="hero-label">
      <span class="hero-label-line"></span>
      Коллекция Весна — Лето 2025
    </div>

    <h1 class="hero-h1">
      <span class="row" id="hr1"></span>
      <span class="row outline" id="hr2"></span>
      <span class="row green" id="hr3"></span>
    </h1>

    <div class="hero-foot">
      <div class="hero-desc">
        <p>Одежда и обувь, рождённые в диалоге с природой. Органика, переработка и дизайн, который остаётся.</p>
        <div class="hero-btns">
          <a href="#catalog" class="btn-main">
            Смотреть коллекцию
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
          </a>
          <a href="#editorial" class="btn-sec">О бренде</a>
        </div>
      </div>

      <div class="hero-kpi">
        <div class="kpi"><div class="kpi-n">600+</div><div class="kpi-l">Товаров</div></div>
        <div class="kpi"><div class="kpi-n">18K</div><div class="kpi-l">Клиентов</div></div>
        <div class="kpi"><div class="kpi-n">4.9★</div><div class="kpi-l">Рейтинг</div></div>
      </div>
    </div>
  </div>

  <div class="scroll-hint">
    <div class="scroll-bar"></div>
    <span>Scroll</span>
  </div>
</section>

<!-- ══ TICKER ══ -->
<div class="ticker">
  <div class="ticker-track" id="ticker-track">
    <div class="ticker-item">НОВАЯ КОЛЛЕКЦИЯ <span class="ticker-dot">●</span> ЭКОМАТЕРИАЛЫ <span class="ticker-dot">●</span> MOVE WITH NATURE <span class="ticker-dot">●</span> YESHILI 2025 <span class="ticker-dot">●</span> БЕСПЛАТНАЯ ДОСТАВКА <span class="ticker-dot">●</span> ВОЗВРАТ 30 ДНЕЙ <span class="ticker-dot">●</span> ОРГАНИЧЕСКИЙ ХЛОПОК <span class="ticker-dot">●</span></div>
    <div class="ticker-item">НОВАЯ КОЛЛЕКЦИЯ <span class="ticker-dot">●</span> ЭКОМАТЕРИАЛЫ <span class="ticker-dot">●</span> MOVE WITH NATURE <span class="ticker-dot">●</span> YESHILI 2025 <span class="ticker-dot">●</span> БЕСПЛАТНАЯ ДОСТАВКА <span class="ticker-dot">●</span> ВОЗВРАТ 30 ДНЕЙ <span class="ticker-dot">●</span> ОРГАНИЧЕСКИЙ ХЛОПОК <span class="ticker-dot">●</span></div>
  </div>
</div>

<!-- ══ BRANDS ══ -->
<section id="brands">
  <div class="brands-label">Материалы и партнёры</div>
  <div class="brands-row">
    <div class="brand-word">TENCEL™</div>
    <div class="brand-word">REPREVE®</div>
    <div class="brand-word">GOTS</div>
    <div class="brand-word">ECOVERO™</div>
    <div class="brand-word">BLUESIGN®</div>
  </div>
</section>

<!-- ══════════════════════════════════════════
     CATALOG
══════════════════════════════════════════ -->
<section id="catalog">
  <div class="sh rv">
    <div class="sh-left">
      <div class="eye">Ассортимент</div>
      <h2>Каталог</h2>
    </div>
    <div class="sh-right">
      <a href="#">Все товары
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
    </div>
  </div>

  <div class="filter-row rv" id="filter-row">
    <button class="fb on" data-f="all">Все</button>
    <button class="fb" data-f="clothes">Одежда</button>
    <button class="fb" data-f="shoes">Обувь</button>
    <button class="fb" data-f="new">Новинки</button>
    <button class="fb" data-f="sale">Скидки</button>
  </div>

  <div class="pgrid" id="pgrid"></div>
</section>

<!-- ══════════════════════════════════════════
     EDITORIAL
══════════════════════════════════════════ -->
<section id="editorial">
  <div class="ed-img rv-l">
    <img src="https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=1000&q=80" alt="О бренде" loading="lazy"/>
    <div class="ed-shade"></div>
  </div>
  <div class="ed-body">
    <div class="ed-eye rv">Философия бренда</div>
    <h2 class="ed-h2 rv">Природа<br><em>диктует</em><br>силуэт</h2>
    <p class="ed-p rv">YEShili — «зелёный» по-казахски. Каждое изделие создаётся с нулевым ущербом: переработанные волокна, природные красители, честное производство.</p>
    <div class="ed-pills rv">
      <div class="pill"><div class="pill-icon">🌿</div><span>100% экологичные материалы</span></div>
      <div class="pill"><div class="pill-icon">♻️</div><span>Производство без отходов</span></div>
      <div class="pill"><div class="pill-icon">🌍</div><span>Carbon-neutral доставка с 2023</span></div>
    </div>
    <div class="rv">
      <a href="#catalog" class="btn-main">
        Исследовать коллекцию
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════════
     COLLECTIONS
══════════════════════════════════════════ -->
<section id="collections">
  <div class="sh rv">
    <div class="sh-left">
      <div class="eye">Сезонные серии</div>
      <h2>Коллекции</h2>
    </div>
    <div class="sh-right">
      <a href="#">Смотреть все
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
    </div>
  </div>
  <div class="coll-grid rv">
    <div class="cc">
      <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=900&q=80" alt="Forest Drift" loading="lazy"/>
      <div class="cc-veil"></div>
      <div class="cc-text">
        <div class="cc-eye">Весна 2025</div>
        <div class="cc-name">Forest Drift</div>
        <a href="#catalog" class="cc-cta">Смотреть <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
      </div>
    </div>
    <div class="cc">
      <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=700&q=80" alt="Stone Edit" loading="lazy"/>
      <div class="cc-veil"></div>
      <div class="cc-text">
        <div class="cc-eye">Лето 2025</div>
        <div class="cc-name">Stone Edit</div>
        <a href="#catalog" class="cc-cta">Смотреть <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
      </div>
    </div>
    <div class="cc">
      <img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?w=700&q=80" alt="Dark Canopy" loading="lazy"/>
      <div class="cc-veil"></div>
      <div class="cc-text">
        <div class="cc-eye">Осень 2025</div>
        <div class="cc-name">Dark Canopy</div>
        <a href="#catalog" class="cc-cta">Смотреть <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg></a>
      </div>
    </div>
  </div>
</section>

<!-- ══ FEATURES ══ -->
<section id="features">
  <div class="feat rv"><div class="feat-ico">🚚</div><div><div class="feat-name">Бесплатная доставка</div><div class="feat-desc">От 5 000 ₽ по всей России и СНГ</div></div></div>
  <div class="feat rv"><div class="feat-ico">↩️</div><div><div class="feat-name">Возврат 30 дней</div><div class="feat-desc">Без вопросов и лишних бумаг</div></div></div>
  <div class="feat rv"><div class="feat-ico">🌱</div><div><div class="feat-name">Эко-производство</div><div class="feat-desc">Сертификат GOTS, нулевые отходы</div></div></div>
  <div class="feat rv"><div class="feat-ico">🛡️</div><div><div class="feat-name">Гарантия качества</div><div class="feat-desc">Ручная проверка каждого изделия</div></div></div>
</section>

<!-- ══════════════════════════════════════════
     FOOTER
══════════════════════════════════════════ -->
<footer id="footer">
  <div class="footer-grid">
    <div class="foot-brand">
      <a href="#" class="foot-logo-text"><span class="YES">YES</span><span>hili</span></a>
      <p class="foot-tag">Одежда и обувь в диалоге с природой. Move with Nature.</p>
      <div class="foot-socials">
        <a href="#" class="soc">ig</a>
        <a href="#" class="soc">tg</a>
        <a href="#" class="soc">vk</a>
        <a href="#" class="soc">yt</a>
      </div>
    </div>
    <div>
      <div class="foot-col-title">Магазин</div>
      <ul class="foot-list">
        <li><a href="#catalog">Коллекция</a></li>
        <li><a href="#collections">Сезоны</a></li>
        <li><a href="#">Новинки</a></li>
        <li><a href="#">Распродажа</a></li>
      </ul>
    </div>
    <div>
      <div class="foot-col-title">Помощь</div>
      <ul class="foot-list">
        <li><a href="#">Доставка</a></li>
        <li><a href="#">Возврат</a></li>
        <li><a href="#">Размеры</a></li>
        <li><a href="#">FAQ</a></li>
      </ul>
    </div>
    <div>
      <div class="foot-col-title">Контакты</div>
      <ul class="foot-list">
        <li><a href="mailto:hi@yeshili.com">hi@yeshili.com</a></li>
        <li><a href="tel:+78001234567">8 800 123-45-67</a></li>
        <li><a href="#">Instagram</a></li>
        <li><a href="#">Telegram</a></li>
      </ul>
    </div>
  </div>
  <div class="foot-bottom">
    <div class="foot-copy">© 2025 YEShili. Все права защищены.</div>
    <div class="foot-legal">
      <a href="#">Конфиденциальность</a>
      <a href="#">Оферта</a>
      <a href="#">Cookies</a>
    </div>
  </div>
</footer>

<!-- ══════════════════════════════════════════
     PRODUCT MODAL
══════════════════════════════════════════ -->
<div class="ov" id="prod-ov" onclick="closeProdOv(event)">
  <div class="pm">
    <button class="pm-x" onclick="closeProd()">✕</button>
    <div class="pm-img"><img id="pm-img" src="" alt=""/></div>
    <div class="pm-body">
      <div class="pm-brand" id="pm-brand"></div>
      <div class="pm-name" id="pm-name"></div>
      <div class="pm-mat" id="pm-mat"></div>
      <div class="pm-prices">
        <div class="pm-pr" id="pm-price"></div>
        <div class="pm-old" id="pm-old"></div>
      </div>
      <div class="pm-desc" id="pm-desc"></div>
      <div class="pm-label">Выберите размер</div>
      <div class="pm-sizes" id="pm-sizes"></div>
      <div class="pm-btns">
        <button class="pm-order" onclick="orderNow()">🛍 Заказать сейчас</button>
        <button class="pm-cart" onclick="addToCart()">+ Добавить в корзину</button>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════
     CART DRAWER
══════════════════════════════════════════ -->
<div class="cart-ov" id="cart-ov" onclick="closeCartOv(event)">
  <div class="cart-drawer" id="cart-drawer">
    <div class="cart-head">
      <div class="cart-title">Корзина</div>
      <div class="cart-head-right">
        <span class="cart-count-tag" id="cart-tag">0</span>
        <button class="cart-close-btn" onclick="closeCart()">✕</button>
      </div>
    </div>

    <div class="cart-items" id="cart-items">
      <div class="cart-empty" id="cart-empty">
        <div class="cart-empty-ico">🛒</div>
        <p>Корзина пуста. Добавьте что-нибудь из коллекции.</p>
      </div>
    </div>

    <div class="cart-foot" id="cart-foot" style="display:none">
      <div class="cart-subtotal-row">
        <span class="cart-subtotal-label">Сумма товаров</span>
        <span class="cart-subtotal-val" id="subtotal-val">0 ₽</span>
      </div>

      <div class="discount-row" id="discount-row">
        <span class="discount-label">
          🏷 Скидочная карта  —20%
        </span>
        <span class="discount-val" id="discount-val">−0 ₽</span>
      </div>

      <div class="cart-divider"></div>

      <div class="total-row">
        <span class="total-label">Итого</span>
        <span class="total-val" id="total-val">0 ₽</span>
      </div>

      <div class="pay-section">
        <p>Способ оплаты</p>
        <button class="btn-pay-full" id="btn-pay-full" onclick="checkout('full')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><rect x="1" y="4" width="22" height="16" rx="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>
          Оплатить полную сумму
        </button>
        <button class="btn-pay-card" id="btn-pay-card" onclick="checkout('discount')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M20 12V22H4V12"/><path d="M22 7H2v5h20V7z"/><path d="M12 22V7"/><path d="M12 7H7.5a2.5 2.5 0 010-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 000-5C13 2 12 7 12 7z"/></svg>
          Скидочная карта  <span class="discount-badge">−20%</span>
        </button>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════
     AUTH MODAL
══════════════════════════════════════════ -->
<div class="auth-ov" id="auth-ov" onclick="closeAuthOv(event)">
  <div class="auth-box">
    <button class="auth-x" onclick="closeAuth()">✕</button>
    <div class="auth-top">
      <div class="auth-logo"><span class="YES">YES</span><span style="font-weight:300">hili</span></div>
      <div class="auth-tabs">
        <button class="at on" data-a="signin" onclick="switchAuth('signin')">Sign In</button>
        <button class="at" data-a="login" onclick="switchAuth('login')">Log In</button>
      </div>
    </div>
    <div class="auth-form">
      <div class="auth-panel on" id="ap-signin">
        <div class="af"><label>Email</label><input type="email" placeholder="you@example.com"/></div>
        <div class="af"><label>Пароль</label><input type="password" placeholder="••••••••"/></div>
        <button class="auth-submit" onclick="submitAuth('Добро пожаловать в YEShili!')">Войти</button>
        <div class="auth-note">Нет аккаунта? <a href="#" onclick="switchAuth('login');return false">Создать</a></div>
      </div>
      <div class="auth-panel" id="ap-login">
        <div class="af"><label>Имя</label><input type="text" placeholder="Ваше имя"/></div>
        <div class="af"><label>Email</label><input type="email" placeholder="you@example.com"/></div>
        <div class="af"><label>Пароль</label><input type="password" placeholder="Минимум 8 символов"/></div>
        <button class="auth-submit" onclick="submitAuth('Аккаунт создан! Добро пожаловать.')">Создать аккаунт</button>
        <div class="auth-note">Уже есть аккаунт? <a href="#" onclick="switchAuth('signin');return false">Войти</a></div>
      </div>
    </div>
  </div>
</div>

<!-- ══ ORDER SUCCESS ══ -->
<div class="order-ov" id="order-ov">
  <div class="order-box">
    <button class="order-x" onclick="closeOrder()">✕</button>
    <div class="order-icon">✅</div>
    <div class="order-title">Заказ оформлен!</div>
    <div class="order-sub" id="order-sub">Спасибо за покупку. Детали заказа отправлены на ваш email.</div>
    <div class="order-detail" id="order-detail"></div>
    <button class="btn-main" onclick="closeOrder();closeCart()" style="width:100%;justify-content:center">
      Продолжить покупки
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
    </button>
  </div>
</div>

<!-- ══ TOAST ══ -->
<div class="toast" id="toast">
  <div class="toast-inner">
    <span class="toast-ico" id="toast-ico">✓</span>
    <span class="toast-msg" id="toast-msg"></span>
  </div>
</div>

<!-- ══════════════════════════════════════════
     JAVASCRIPT
══════════════════════════════════════════ -->
<script>
/* ─────────────────────────────────────────
   HERO TITLE ANIMATION
───────────────────────────────────────── */
(function(){
  const rows = [
    {id:'hr1', text:'MOVE',   delay:0.08},
    {id:'hr2', text:'WITH',   delay:0.55},
    {id:'hr3', text:'NATURE', delay:1.0 }
  ];
  rows.forEach(r => {
    const el = document.getElementById(r.id);
    r.text.split('').forEach((ch, i) => {
      const s = document.createElement('span');
      s.textContent = ch === ' ' ? '\u00A0' : ch;
      s.style.animationDelay = (r.delay + i * 0.075) + 's';
      el.appendChild(s);
    });
  });
})();

/* ─────────────────────────────────────────
   PRODUCT DATA
───────────────────────────────────────── */
const PRODUCTS = [
  {
    id:1, cat:'clothes', isNew:false, isSale:true, isBig:true,
    brand:'YEShili', name:'Forest Oversized Coat',
    mat:'Переработанная шерсть 80% / Кашемир 20%',
    priceNum:28900, oldPriceNum:38000,
    price:'28 900 ₽', oldPrice:'38 000 ₽',
    tag:'SALE', tagClass:'tag-sale',
    desc:'Пальто оверсайз из смеси переработанной шерсти и кашемира. Прямой силуэт, потайная застёжка, глубокие боковые карманы. Натуральный краситель Sage Green.',
    sizes:['XS','S','M','L','XL'],
    img:'https://images.unsplash.com/photo-1539109136881-3be0616acf4b?w=900&q=80'
  },
  {
    id:2, cat:'shoes', isNew:true, isSale:false, isBig:false,
    brand:'YEShili', name:'Trail Runner Low',
    mat:'Кукурузное волокно / Натуральная резина',
    priceNum:14500, oldPriceNum:null,
    price:'14 500 ₽', oldPrice:null,
    tag:'NEW', tagClass:'tag-new',
    desc:'Кроссовки из биоразлагаемого кукурузного волокна. Подошва из натуральной резины, пробковая стелька, нулевые токсины.',
    sizes:['38','39','40','41','42','43','44'],
    img:'https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=700&q=80'
  },
  {
    id:3, cat:'clothes', isNew:true, isSale:false, isBig:false,
    brand:'YEShili', name:'Moss Utility Jacket',
    mat:'Органический хлопок GOTS',
    priceNum:19200, oldPriceNum:null,
    price:'19 200 ₽', oldPrice:null,
    tag:'NEW', tagClass:'tag-new',
    desc:'Тактическая куртка из органического хлопка с сертификатом GOTS. Восемь карманов, съёмный капюшон, водоотталкивающая обработка.',
    sizes:['S','M','L','XL','XXL'],
    img:'https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=700&q=80'
  },
  {
    id:4, cat:'shoes', isNew:false, isSale:true, isBig:false,
    brand:'YEShili', name:'Stone Loafer',
    mat:'Яблочная кожа AppleSkin™',
    priceNum:11800, oldPriceNum:15500,
    price:'11 800 ₽', oldPrice:'15 500 ₽',
    tag:'SALE', tagClass:'tag-sale',
    desc:'Лоферы из яблочной кожи — инновационного материала из отходов фруктовой промышленности. Подошва из натурального каучука.',
    sizes:['36','37','38','39','40','41','42'],
    img:'https://images.unsplash.com/photo-1525966222134-fcfa99b8ae77?w=700&q=80'
  },
  {
    id:5, cat:'clothes', isNew:false, isSale:false, isBig:false,
    brand:'YEShili', name:'Canopy Puffer Vest',
    mat:'REPREVE® из переработанных бутылок',
    priceNum:12600, oldPriceNum:null,
    price:'12 600 ₽', oldPrice:null,
    tag:null, tagClass:'',
    desc:'Жилет-пуховик с наполнителем из переработанного PET. Лёгкий, тёплый, упаковывается в собственный карман.',
    sizes:['XS','S','M','L','XL'],
    img:'https://images.unsplash.com/photo-1491553895911-0055eca6402d?w=700&q=80'
  },
  {
    id:6, cat:'shoes', isNew:true, isSale:false, isBig:false,
    brand:'YEShili', name:'Bark Chelsea Boot',
    mat:'Переработанная кожа / Пробка',
    priceNum:17900, oldPriceNum:null,
    price:'17 900 ₽', oldPrice:null,
    tag:'NEW', tagClass:'tag-new',
    desc:'Ботинки Chelsea из переработанной кожи. Резинки по бокам, скрытый каблук 4 см, пробковая стелька с памятью.',
    sizes:['38','39','40','41','42','43'],
    img:'https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=700&q=80'
  },
  {
    id:7, cat:'clothes', isNew:false, isSale:false, isBig:false,
    brand:'YEShili', name:'Drift Rib Knit',
    mat:'Мериносовая шерсть Mulesing-free',
    priceNum:9600, oldPriceNum:null,
    price:'9 600 ₽', oldPrice:null,
    tag:null, tagClass:'',
    desc:'Рельефный свитер из шерсти мериноса без стресса для животных. Органические красители, удлинённый крой.',
    sizes:['XS','S','M','L','XL','XXL'],
    img:'https://images.unsplash.com/photo-1576871337622-98d48d1cf531?w=700&q=80'
  },
  {
    id:8, cat:'shoes', isNew:false, isSale:true, isBig:false,
    brand:'YEShili', name:'Grove High Sneaker',
    mat:'Конопляный холст / Вулканизированная резина',
    priceNum:10200, oldPriceNum:13400,
    price:'10 200 ₽', oldPrice:'13 400 ₽',
    tag:'SALE', tagClass:'tag-sale',
    desc:'Высокие кроссовки из конопляного холста — самого прочного и дышащего натурального текстиля. Классическая вулканизированная подошва.',
    sizes:['38','39','40','41','42','43','44','45'],
    img:'https://images.unsplash.com/photo-1608256246200-53e635b5b65f?w=700&q=80'
  }
];

/* ─────────────────────────────────────────
   CART STATE
───────────────────────────────────────── */
let cart = [];
let currentProd = null;
let currentSize = null;

function cartTotal() {
  return cart.reduce((s, i) => s + i.priceNum, 0);
}
function fmt(n) {
  return n.toLocaleString('ru-RU') + ' ₽';
}
function updateCartBadge() {
  const n = cart.length;
  const cc = document.getElementById('cart-count');
  const ct = document.getElementById('cart-tag');
  cc.textContent = n;
  ct.textContent = n;
  cc.classList.toggle('show', n > 0);
}

/* ─────────────────────────────────────────
   RENDER PRODUCTS
───────────────────────────────────────── */
function renderProducts(filter) {
  const grid = document.getElementById('pgrid');
  grid.innerHTML = '';
  let list = PRODUCTS;
  if (filter === 'clothes') list = PRODUCTS.filter(p => p.cat === 'clothes');
  else if (filter === 'shoes')   list = PRODUCTS.filter(p => p.cat === 'shoes');
  else if (filter === 'new')     list = PRODUCTS.filter(p => p.isNew);
  else if (filter === 'sale')    list = PRODUCTS.filter(p => p.isSale);

  list.forEach((p, idx) => {
    const big = p.isBig && filter === 'all' && idx === 0;
    const div = document.createElement('div');
    div.className = 'pc rv' + (big ? ' big' : '');
    const disc = p.oldPriceNum
      ? `<span class="pc-discount">-${Math.round((1 - p.priceNum/p.oldPriceNum)*100)}%</span>`
      : '';
    div.innerHTML = `
      <div class="pc-img" onclick="openProd(${p.id})">
        <img src="${p.img}" alt="${p.name}" loading="lazy"/>
        ${p.tag ? `<span class="pc-tag ${p.tagClass}">${p.tag}</span>` : ''}
        <button class="pc-wish" onclick="event.stopPropagation();toggleWish(this,${p.id})">♡</button>
        <div class="pc-hover-bar">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
          Быстрый просмотр
        </div>
      </div>
      <div class="pc-info">
        <div class="pc-brand">${p.brand}</div>
        <div class="pc-name">${p.name}</div>
        <div class="pc-mat">${p.mat}</div>
        <div class="pc-prices">
          <span class="pc-price">${p.price}</span>
          ${p.oldPrice ? `<span class="pc-old">${p.oldPrice}</span>` : ''}
          ${disc}
        </div>
      </div>`;
    grid.appendChild(div);
  });
  observeReveal();
}

/* ─────────────────────────────────────────
   FILTER
───────────────────────────────────────── */
document.getElementById('filter-row').addEventListener('click', e => {
  const btn = e.target.closest('.fb');
  if (!btn) return;
  document.querySelectorAll('.fb').forEach(b => b.classList.remove('on'));
  btn.classList.add('on');
  renderProducts(btn.dataset.f);
});

/* ─────────────────────────────────────────
   PRODUCT MODAL
───────────────────────────────────────── */
function openProd(id) {
  currentProd = PRODUCTS.find(p => p.id === id);
  currentSize = null;
  if (!currentProd) return;
  document.getElementById('pm-img').src = currentProd.img;
  document.getElementById('pm-brand').textContent = currentProd.brand;
  document.getElementById('pm-name').textContent = currentProd.name;
  document.getElementById('pm-mat').textContent = currentProd.mat;
  document.getElementById('pm-price').textContent = currentProd.price;
  document.getElementById('pm-old').textContent = currentProd.oldPrice || '';
  document.getElementById('pm-desc').textContent = currentProd.desc;
  document.getElementById('pm-sizes').innerHTML = currentProd.sizes
    .map(s => `<button class="sz" onclick="pickSz(this,'${s}')">${s}</button>`).join('');
  document.getElementById('prod-ov').classList.add('open');
  document.body.style.overflow = 'hidden';
}
function pickSz(el, s) {
  document.querySelectorAll('.sz').forEach(b => b.classList.remove('on'));
  el.classList.add('on');
  currentSize = s;
}
function closeProd() {
  document.getElementById('prod-ov').classList.remove('open');
  document.body.style.overflow = '';
}
function closeProdOv(e) { if (e.target.id === 'prod-ov') closeProd(); }

function orderNow() {
  if (!currentSize) { showToast('⚠️', 'Выберите размер'); return; }
  addToCartItem();
  closeProd();
  openCart();
}
function addToCart() {
  if (!currentSize) { showToast('⚠️', 'Выберите размер'); return; }
  addToCartItem();
  closeProd();
}
function addToCartItem() {
  cart.push({
    id: Date.now(),
    prodId: currentProd.id,
    brand: currentProd.brand,
    name: currentProd.name,
    size: currentSize,
    price: currentProd.price,
    priceNum: currentProd.priceNum,
    img: currentProd.img
  });
  updateCartBadge();
  renderCart();
  showToast('✓', `${currentProd.name} (${currentSize}) добавлен в корзину`);
}

/* ─────────────────────────────────────────
   WISHLIST
───────────────────────────────────────── */
function toggleWish(btn, id) {
  btn.classList.toggle('wished');
  const p = PRODUCTS.find(x => x.id === id);
  const wished = btn.classList.contains('wished');
  btn.textContent = wished ? '♥' : '♡';
  showToast(wished ? '♥' : '✕', wished ? `${p.name} в избранном` : `${p.name} убран из избранного`);
}

/* ─────────────────────────────────────────
   CART DRAWER
───────────────────────────────────────── */
function openCart() {
  document.getElementById('cart-ov').classList.add('open');
  document.body.style.overflow = 'hidden';
  renderCart();
}
function closeCart() {
  document.getElementById('cart-ov').classList.remove('open');
  document.body.style.overflow = '';
}
function closeCartOv(e) { if (e.target.id === 'cart-ov') closeCart(); }

function renderCart() {
  const itemsEl = document.getElementById('cart-items');
  const emptyEl = document.getElementById('cart-empty');
  const footEl  = document.getElementById('cart-foot');

  if (cart.length === 0) {
    emptyEl.style.display = 'flex';
    footEl.style.display = 'none';
    itemsEl.innerHTML = '';
    itemsEl.appendChild(emptyEl);
    updateCartBadge();
    return;
  }

  emptyEl.style.display = 'none';
  footEl.style.display = 'block';

  // Items
  itemsEl.innerHTML = '';
  cart.forEach(item => {
    const div = document.createElement('div');
    div.className = 'cart-item';
    div.innerHTML = `
      <div class="cart-item-img"><img src="${item.img}" alt="${item.name}" loading="lazy"/></div>
      <div>
        <div class="ci-brand">${item.brand}</div>
        <div class="ci-name">${item.name}</div>
        <div class="ci-size">Размер: ${item.size}</div>
        <div class="ci-price">${item.price}</div>
      </div>
      <button class="ci-remove" onclick="removeCartItem(${item.id})" title="Удалить">✕</button>`;
    itemsEl.appendChild(div);
  });

  // Totals
  const sub = cartTotal();
  const disc = Math.round(sub * 0.20);
  document.getElementById('subtotal-val').textContent = fmt(sub);
  document.getElementById('discount-val').textContent = '−' + fmt(disc);
  document.getElementById('total-val').textContent = fmt(sub);
  updateCartBadge();
}

function removeCartItem(id) {
  cart = cart.filter(i => i.id !== id);
  renderCart();
}

/* ─────────────────────────────────────────
   CHECKOUT
───────────────────────────────────────── */
function checkout(mode) {
  if (cart.length === 0) { showToast('⚠️','Корзина пуста'); return; }

  const sub  = cartTotal();
  const disc = Math.round(sub * 0.20);
  const total = mode === 'discount' ? sub - disc : sub;
  const items = cart.length;

  // Show discount row briefly for 'full' too
  const dr = document.getElementById('discount-row');
  if (mode === 'discount') {
    dr.classList.add('show');
    document.getElementById('total-val').textContent = fmt(total);
  }

  // Build order detail
  const detail = document.getElementById('order-detail');
  const sub_text = mode === 'discount'
    ? `<div class="od-row"><span>Сумма товаров</span><span>${fmt(sub)}</span></div>
       <div class="od-row"><span>Скидка карты −20%</span><span style="color:var(--lime)">−${fmt(disc)}</span></div>`
    : `<div class="od-row"><span>Сумма товаров</span><span>${fmt(sub)}</span></div>`;
  detail.innerHTML = `
    ${sub_text}
    <div class="od-row"><span>Доставка</span><span>Бесплатно</span></div>
    <div class="od-row"><span>Товаров</span><span>${items} шт.</span></div>
    <div class="od-row"><span>К оплате</span><span>${fmt(total)}</span></div>`;

  document.getElementById('order-sub').textContent = mode === 'discount'
    ? `Скидочная карта применена. Вы сэкономили ${fmt(disc)}!`
    : 'Спасибо за покупку! Детали отправлены на email.';

  // Clear cart
  cart = [];
  renderCart();
  closeCart();

  // Show success
  document.getElementById('order-ov').classList.add('open');
}

function closeOrder() {
  document.getElementById('order-ov').classList.remove('open');
  document.getElementById('discount-row').classList.remove('show');
  document.getElementById('total-val').textContent = '0 ₽';
}

/* ─────────────────────────────────────────
   AUTH
───────────────────────────────────────── */
function openAuth(tab) {
  document.getElementById('auth-ov').classList.add('open');
  document.body.style.overflow = 'hidden';
  switchAuth(tab);
}
function closeAuth() {
  document.getElementById('auth-ov').classList.remove('open');
  document.body.style.overflow = '';
}
function closeAuthOv(e) { if (e.target.id === 'auth-ov') closeAuth(); }
function switchAuth(tab) {
  document.querySelectorAll('.at').forEach(t => t.classList.toggle('on', t.dataset.a === tab));
  document.querySelectorAll('.auth-panel').forEach(p => p.classList.toggle('on', p.id === 'ap-' + tab));
}
function submitAuth(msg) {
  closeAuth();
  showToast('✓', msg);
}

/* ─────────────────────────────────────────
   TOAST
───────────────────────────────────────── */
let toastTimer;
function showToast(ico, msg) {
  const el = document.getElementById('toast');
  document.getElementById('toast-ico').textContent = ico;
  document.getElementById('toast-msg').textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 3800);
}

/* ─────────────────────────────────────────
   SCROLL REVEAL
───────────────────────────────────────── */
function observeReveal() {
  const els = document.querySelectorAll('.rv:not(.in), .rv-l:not(.in), .rv-r:not(.in)');
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (e.isIntersecting) {
        setTimeout(() => e.target.classList.add('in'), i * 60);
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.07 });
  els.forEach(el => io.observe(el));
}

/* ─────────────────────────────────────────
   NAV SCROLL
───────────────────────────────────────── */
window.addEventListener('scroll', () => {
  document.getElementById('nav').classList.toggle('solid', window.scrollY > 60);
}, { passive: true });

/* ─────────────────────────────────────────
   CURSOR
───────────────────────────────────────── */
(function() {
  const cur   = document.getElementById('cur');
  const trail = document.getElementById('trail');
  if (!cur) return;
  document.addEventListener('mousemove', e => {
    cur.style.left   = e.clientX + 'px';
    cur.style.top    = e.clientY + 'px';
    trail.style.left = e.clientX + 'px';
    trail.style.top  = e.clientY + 'px';
  }, { passive: true });
  document.querySelectorAll('a, button, .pc, .cc').forEach(el => {
    el.addEventListener('mouseenter', () => { cur.classList.add('grow'); trail.classList.add('grow'); });
    el.addEventListener('mouseleave', () => { cur.classList.remove('grow'); trail.classList.remove('grow'); });
  });
})();

/* ─────────────────────────────────────────
   MOBILE NAV
───────────────────────────────────────── */
document.getElementById('hamburger').addEventListener('click', () => {
  document.getElementById('mob-nav').classList.add('open');
  document.body.style.overflow = 'hidden';
});
document.getElementById('mob-close').addEventListener('click', closeMob);
function closeMob() {
  document.getElementById('mob-nav').classList.remove('open');
  document.body.style.overflow = '';
}

/* ─────────────────────────────────────────
   WISHLIST BTN
───────────────────────────────────────── */
document.getElementById('wishlist-btn').addEventListener('click', () => {
  showToast('♥', 'Избранное пока пусто. Добавляйте товары!');
});

/* ─────────────────────────────────────────
   INIT
───────────────────────────────────────── */
renderProducts('all');
observeReveal();
</script>
</body>
</html>
