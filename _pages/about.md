---
layout: about
title: about
permalink: /
subtitle:

selected_papers: false # the selected publications block is hidden on the home page
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # the latest news are shown by the custom block below
latest_posts:
  enabled: false
---

{% include site_style.liquid %}
<style>
.post-header{display:none}
.hero{position:relative;margin:-3rem calc(50% - 50vw) 0;padding:clamp(28px,5vw,64px) max(5vw,16px) clamp(64px,8vw,96px);color:#fff;background:radial-gradient(900px 460px at 82% 18%,rgba(52,211,153,.30) 0,rgba(52,211,153,0) 60%),radial-gradient(700px 420px at 8% 90%,rgba(16,185,129,.28) 0,rgba(16,185,129,0) 60%),linear-gradient(135deg,#04131a 0%,#0c2a4a 45%,#0b4a46 100%);overflow:hidden}
.hero-deco{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.hero-deco .scan{animation:hscan 7s linear infinite}@keyframes hscan{0%{transform:translate(0,120px)}50%{transform:translate(1740px,120px)}50.01%{transform:translate(0,380px)}100%{transform:translate(1740px,380px)}}
body{background-image:radial-gradient(rgba(31,79,216,.07) 1px,transparent 1.4px);background-size:26px 26px}
.hero::after{content:"";position:absolute;inset:auto 0 -1px 0;height:60px;background:var(--global-bg-color);clip-path:ellipse(75% 100% at 50% 100%)}
.hero-in{position:relative;z-index:1;max-width:930px;margin:0 auto;display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr);gap:clamp(16px,4vw,48px);align-items:center}
.hero-where{display:inline-flex;align-items:center;gap:.5rem;font-size:.9rem;color:#cfdcff;margin:0 0 .9rem}
.hero-where i{color:#f5c518}
.hero h1{font:800 clamp(2.4rem,5.2vw,3.6rem)/1.02 Manrope,Inter,sans-serif;letter-spacing:-.03em;margin:0 0 .6rem;color:#fff;text-wrap:balance}
.hero h1 span{color:#f5c518}
.hero-role{font:600 clamp(1.02rem,1.8vw,1.2rem)/1.35 Manrope,Inter,sans-serif;color:#e6ecff;margin:0 0 .35rem}
.hero-sub{font-size:.95rem;color:#f5c518;margin:0 0 1rem}
.hero-lead{font-size:1.04rem;line-height:1.6;color:#d6e0ff;margin:0 0 1.5rem;max-width:34em}
.hero-cta{display:flex;flex-wrap:wrap;gap:.6rem}
.hero-cta a{display:inline-flex;align-items:center;gap:.5rem;min-height:44px;padding:.6rem 1.15rem;border-radius:999px;font-weight:600;font-size:.95rem;text-decoration:none!important;transition:transform .2s ease,background .2s ease}
.hero-cta .b1{background:#f5c518;color:#0a1a46}.hero-cta .b1:hover{background:#ffd84a;transform:translateY(-2px)}
.hero-cta .b2{border:1.5px solid rgba(52,211,153,.7);color:#fff}.hero-cta .b2,.hero-cta .b2 span,.hero-cta .b2:hover,.hero-cta .b2:focus{color:#fff !important;text-decoration:none}.hero-cta .b2:hover{background:rgba(255,255,255,.12);transform:translateY(-2px)}
.hero-art{width:100%;max-width:400px;height:auto;display:block;margin-left:auto;overflow:visible}
.hero-art .stars{transform-origin:220px 220px;animation:hspin 90s linear infinite}
@keyframes hspin{to{transform:rotate(360deg)}}
.hstats{position:relative;z-index:2;display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin:-46px 0 2.5rem;padding:0;list-style:none}
.hstats li{background:var(--global-card-bg-color);border:1px solid var(--global-divider-color);border-radius:16px;padding:1rem 1rem .95rem;box-shadow:0 10px 30px rgba(10,26,70,.14)}
.hstats b{display:block;font:800 2.1rem/1 Manrope,Inter,sans-serif;letter-spacing:-.03em;background:linear-gradient(90deg,#1f4fd8,#10b981);-webkit-background-clip:text;background-clip:text;color:transparent}
.hstats span{display:block;margin-top:.45rem;font-size:.84rem;line-height:1.35;color:var(--global-text-color)}
.sec-h{font:700 1.75rem/1.15 Manrope,Inter,sans-serif;letter-spacing:-.02em;margin:2.2rem 0 1rem;display:flex;align-items:center;gap:.6rem}
.sec-h::before{content:"";width:10px;height:10px;border-radius:50%;background:#f5c518;box-shadow:0 0 0 5px rgba(245,197,24,.22)}
.intro p{font-size:1.04rem;line-height:1.7}
.hnews{list-style:none;margin:0 0 1rem;padding:0;display:grid;gap:12px}
.hnews li{display:grid;grid-template-columns:140px minmax(0,1fr);gap:1rem;padding:1rem 1.1rem;border-radius:14px;background:var(--global-card-bg-color);border:1px solid var(--global-divider-color)}
.hnews .d{font-weight:700;color:var(--global-theme-color);white-space:nowrap}
.hnews p{margin:0}
.more-link{font-weight:600}
@media (max-width:767.98px){.hero-in{grid-template-columns:minmax(0,1fr)}.hero-art{max-width:300px;margin:0 auto;order:-1}.hstats{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media (max-width:575.98px){.hnews li{grid-template-columns:minmax(0,1fr);gap:.2rem}.hstats b{font-size:1.8rem}}
@media (prefers-reduced-motion:reduce){.hero-deco .scan{animation:none;opacity:0}.hero-art .kickleg animateTransform,.hero-art .punch animateTransform{display:none}.hero-art .stars{animation:none}.hero-cta a{transition:none}}
.hero h1{font-size:clamp(2.3rem,4.6vw,3.3rem)}
.hero h1 .age{display:inline-block;margin-left:.5rem;vertical-align:.6em;font:600 .9rem/1 Inter,sans-serif;letter-spacing:0;color:#cfe3ff;white-space:nowrap}
.hero h1 .age span{color:inherit;font:inherit;background:none;-webkit-text-fill-color:currentColor}
.hero h1 .age b{font-weight:800;color:#fff}
.hero-roleline{display:flex;align-items:center;gap:.8rem;margin:.15rem 0 .8rem}
.hero-roleline .hero-role{flex:0 1 auto}
.xp-total{flex:none;display:flex;flex-direction:column;align-items:center;justify-content:center;width:96px;height:96px;border-radius:50%;text-align:center;font:700 .68rem/1.15 Inter,sans-serif;color:#1a1300;background:#f5c518;box-shadow:0 6px 18px rgba(245,197,24,.3);padding:0 .6rem}
.xp-total b{font:800 1.75rem/1 Manrope,Inter,sans-serif;letter-spacing:-.03em;margin-bottom:.1rem}
@media(max-width:575.98px){.hero-roleline{gap:.6rem}.xp-total{width:78px;height:78px;font-size:.6rem;padding:0 .4rem}.xp-total b{font-size:1.4rem}}
.hero-role{display:inline-block;padding:.6em 1.4em .62em;margin:0 !important;border:0;border-radius:0;color:#fff !important;text-shadow:0 1px 3px rgba(20,0,40,.45);background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 600 140' preserveAspectRatio='none'%3E %3Cdefs%3E %3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='0.25'%3E %3Cstop offset='0' stop-color='%237c3aed'/%3E%3Cstop offset='.33' stop-color='%23db2777'/%3E%3Cstop offset='.66' stop-color='%232563eb'/%3E%3Cstop offset='1' stop-color='%23059669'/%3E %3C/linearGradient%3E %3Cfilter id='r' x='-5%25' y='-20%25' width='110%25' height='140%25'%3E %3CfeTurbulence type='fractalNoise' baseFrequency='0.035 0.9' numOctaves='3' seed='7' result='n'/%3E %3CfeDisplacementMap in='SourceGraphic' in2='n' scale='16' xChannelSelector='R' yChannelSelector='G'/%3E %3C/filter%3E %3C/defs%3E %3Cg filter='url(%23r)' fill='url(%23g)'%3E %3Cpath d='M14 30 C80 16 170 22 260 18 C360 13 470 20 586 26 C592 50 590 84 584 112 C470 124 360 118 250 124 C160 128 80 122 18 116 C8 92 6 56 14 30 Z'/%3E %3Cpath opacity='.55' d='M4 44 C120 36 260 40 420 34 C500 31 560 36 598 40 L596 54 C520 50 400 56 260 54 C150 53 70 56 6 60 Z'/%3E %3Cpath opacity='.45' d='M10 96 C140 92 300 100 460 94 C530 92 570 96 594 98 L592 108 C500 106 360 112 220 110 C120 109 50 108 12 108 Z'/%3E %3C/g%3E %3C/svg%3E") center/100% 100% no-repeat}
.page-about{display:flow-root}
.wip{position:relative;z-index:3;margin:-3rem calc(50% - 50vw) 0;padding:.55rem 16px;text-align:center;font:600 .9rem/1.3 Inter,sans-serif;color:#3b2f00;background:repeating-linear-gradient(135deg,#f5c518 0 22px,#ffd84a 22px 44px)}
.wip + .hero{margin-top:0}
.hstats li{border-top:3px solid #10b981}
.page-about{--sec-dot:#10b981;--sec-dot-glow:rgba(16,185,129,.22)}
</style>
<div class="page-about">
<section class="hero" aria-label="Introduction">
<svg class="hero-deco" viewBox="0 0 1440 560" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
<defs><pattern id="dg" width="28" height="28" patternUnits="userSpaceOnUse"><circle cx="2" cy="2" r="1.3" fill="#a7f3d0" fill-opacity=".18"/></pattern>
<linearGradient id="tl" x1="0" x2="1"><stop offset="0" stop-color="#34d399" stop-opacity="0"/><stop offset=".5" stop-color="#34d399" stop-opacity=".9"/><stop offset="1" stop-color="#34d399" stop-opacity="0"/></linearGradient></defs>
<rect width="1440" height="560" fill="url(#dg)"/>
<g fill="none" stroke="#34d399" stroke-opacity=".35" stroke-width="2"><path d="M0 70 H130.0 L160.0 110 H260"/><circle fill="#34d399" fill-opacity=".6" cx="260" cy="110" r="5"/><path d="M0 150 H90.0 L120.0 120 H180"/><circle fill="#34d399" fill-opacity=".6" cx="180" cy="120" r="5"/><path d="M0 300 H110.0 L140.0 350 H220"/><circle fill="#34d399" fill-opacity=".6" cx="220" cy="350" r="5"/><path d="M0 420 H150.0 L180.0 380 H300"/><circle fill="#34d399" fill-opacity=".6" cx="300" cy="380" r="5"/><path d="M1440 110 H1310.0 L1280.0 160 H1180"/><circle fill="#34d399" fill-opacity=".6" cx="1180" cy="160" r="5"/><path d="M1440 260 H1330.0 L1300.0 220 H1220"/><circle fill="#34d399" fill-opacity=".6" cx="1220" cy="220" r="5"/><path d="M1440 380 H1350.0 L1320.0 420 H1260"/><circle fill="#34d399" fill-opacity=".6" cx="1260" cy="420" r="5"/><path d="M1440 470 H1295.0 L1265.0 440 H1150"/><circle fill="#34d399" fill-opacity=".6" cx="1150" cy="440" r="5"/></g>
<g fill="none" stroke="#a78bfa" stroke-opacity=".35" stroke-width="2"><path d="M1329.4,87.0 L1300.0,104.0 L1270.6,87.0 L1270.6,53.0 L1300.0,36.0 L1329.4,53.0Z"/><path d="M1388.4,121.0 L1359.0,138.0 L1329.6,121.0 L1329.6,87.0 L1359.0,70.0 L1388.4,87.0Z"/><path d="M1329.4,155.0 L1300.0,172.0 L1270.6,155.0 L1270.6,121.0 L1300.0,104.0 L1329.4,121.0Z"/><path d="M144.2,484.0 L120.0,498.0 L95.8,484.0 L95.8,456.0 L120.0,442.0 L144.2,456.0Z"/><path d="M192.2,512.0 L168.0,526.0 L143.8,512.0 L143.8,484.0 L168.0,470.0 L192.2,484.0Z"/><path d="M95.6,529.0 L80.0,538.0 L64.4,529.0 L64.4,511.0 L80.0,502.0 L95.6,511.0Z"/></g>
<g fill="none" stroke="#f5c518" stroke-opacity=".35" stroke-width="2"><g transform="translate(1250 480)"><rect x="-34" y="-34" width="68" height="68" rx="8"/><rect x="-18" y="-18" width="36" height="36" rx="4"/><path d="M-20 -34 V-48 M-20 34 V48 M-34 -20 H-48 M34 -20 H48"/><path d="M-7 -34 V-48 M-7 34 V48 M-34 -7 H-48 M34 -7 H48"/><path d="M7 -34 V-48 M7 34 V48 M-34 7 H-48 M34 7 H48"/><path d="M20 -34 V-48 M20 34 V48 M-34 20 H-48 M34 20 H48"/></g></g>
<rect class="scan" x="-300" y="0" width="300" height="2" fill="url(#tl)"/>
</svg>
<div class="hero-in">
<div>
<p class="hero-where"><i class="fa-solid fa-location-dot"></i> Valeo.ai · Paris, France</p>
<h1>Serkan <span>Odabas</span><small class="age"><b class="age-n">36</b> <span data-i18n="k2">years old</span></small></h1><script>(function(){var b=new Date(1990,4,30),n=new Date(),a=n.getFullYear()-b.getFullYear();if(n.getMonth()<b.getMonth()||(n.getMonth()===b.getMonth()&&n.getDate()<b.getDate()))a--;document.querySelectorAll(".age-n").forEach(function(e){e.textContent=a});})();</script>
<div class="hero-roleline"><p class="hero-role" data-i18n="k3">Research &amp; Innovation Manager · AI Norms &amp; Regulation Engineer</p><span class="xp-total"><b>12+</b><span data-i18n="k4">years of experience</span></span></div>
<p class="hero-lead" data-i18n="k5">I connect AI research, industry and European regulation: building research partnerships, for-profit business development, winning public funding, protecting results and helping write the standards that AI systems will follow.</p>
<div class="hero-cta"><a class="b1" href="{{ '/expertise/' | relative_url }}"><span data-i18n="k6">See my expertise</span> <i class="fa-solid fa-arrow-right"></i></a><a class="b2" href="{{ '/news/' | relative_url }}"><span data-i18n="k7">Latest news</span></a><a class="b2" href="https://www.linkedin.com/in/serkan-odabas-774144113"><i class="fa-brands fa-linkedin"></i> LinkedIn</a><a class="b2 b-mail" href="#contact" data-u="serkan.od" data-d="hotmail.fr"><i class="fa-solid fa-envelope"></i> <span data-i18n="k8">Contact me</span></a></div><script>document.querySelectorAll(".b-mail").forEach(function(a){a.addEventListener("click",function(e){e.preventDefault();location.href="mailto:"+a.dataset.u+"@"+a.dataset.d;});});</script>
</div>
<svg class="hero-art" viewBox="0 0 440 440" role="img" aria-label="Portrait of Serkan Odabas inside a ring of gaming and AI icons and an AI network">
<defs><radialGradient id="hg" cx="50%" cy="50%" r="50%"><stop offset="0" stop-color="#34d399" stop-opacity=".55"/><stop offset="1" stop-color="#34d399" stop-opacity="0"/></radialGradient>
<clipPath id="hc"><circle cx="220" cy="220" r="132"/></clipPath></defs>
<circle cx="220" cy="220" r="215" fill="url(#hg)"/>
<g class="net" stroke="#9fb8ff" stroke-opacity=".38" stroke-width="1.4"><line x1="36.4" y1="114.0" x2="140.0" y2="81.4"/><line x1="36.4" y1="114.0" x2="201.3" y2="6.8"/><line x1="140.0" y1="81.4" x2="201.3" y2="6.8"/><line x1="140.0" y1="81.4" x2="302.5" y2="77.1"/><line x1="201.3" y1="6.8" x2="302.5" y2="77.1"/><line x1="201.3" y1="6.8" x2="401.9" y2="115.0"/><line x1="302.5" y1="77.1" x2="401.9" y2="115.0"/><line x1="302.5" y1="77.1" x2="379.4" y2="233.9"/><line x1="401.9" y1="115.0" x2="379.4" y2="233.9"/><line x1="401.9" y1="115.0" x2="395.3" y2="342.7"/><line x1="379.4" y1="233.9" x2="395.3" y2="342.7"/><line x1="379.4" y1="233.9" x2="276.8" y2="376.0"/><line x1="395.3" y1="342.7" x2="276.8" y2="376.0"/><line x1="395.3" y1="342.7" x2="183.2" y2="428.8"/><line x1="276.8" y1="376.0" x2="183.2" y2="428.8"/><line x1="276.8" y1="376.0" x2="106.9" y2="333.1"/><line x1="183.2" y1="428.8" x2="106.9" y2="333.1"/><line x1="183.2" y1="428.8" x2="17.2" y2="274.4"/><line x1="106.9" y1="333.1" x2="17.2" y2="274.4"/><line x1="106.9" y1="333.1" x2="64.0" y2="163.2"/><line x1="17.2" y1="274.4" x2="64.0" y2="163.2"/><line x1="17.2" y1="274.4" x2="36.4" y2="114.0"/><line x1="64.0" y1="163.2" x2="36.4" y2="114.0"/><line x1="64.0" y1="163.2" x2="140.0" y2="81.4"/><line x1="36.4" y1="114.0" x2="98.8" y2="150.0"/><line x1="201.3" y1="6.8" x2="207.7" y2="79.3"/><line x1="401.9" y1="115.0" x2="340.0" y2="150.7"/><line x1="395.3" y1="342.7" x2="335.7" y2="301.0"/><line x1="183.2" y1="428.8" x2="195.7" y2="357.8"/><line x1="17.2" y1="274.4" x2="86.1" y2="255.9"/></g>
<g class="dots" fill="#cfdcff"><circle cx="36.4" cy="114.0" r="7"/><circle cx="140.0" cy="81.4" r="5"/><circle cx="201.3" cy="6.8" r="5"/><circle cx="302.5" cy="77.1" r="7"/><circle cx="401.9" cy="115.0" r="5"/><circle cx="379.4" cy="233.9" r="5"/><circle cx="395.3" cy="342.7" r="7"/><circle cx="276.8" cy="376.0" r="5"/><circle cx="183.2" cy="428.8" r="5"/><circle cx="106.9" cy="333.1" r="7"/><circle cx="17.2" cy="274.4" r="5"/><circle cx="64.0" cy="163.2" r="5"/></g>
<g class="stars" fill="#f5c518">
<svg x="208.0" y="22.0" width="24" height="24" viewBox="0 0 640 512"><path d="M192 64C86 64 0 150 0 256S86 448 192 448H448c106 0 192-86 192-192s-86-192-192-192H192zM496 168a40 40 0 1 1 0 80 40 40 0 1 1 0-80zM392 304a40 40 0 1 1 80 0 40 40 0 1 1 -80 0zM168 200c0-13.3 10.7-24 24-24s24 10.7 24 24v32h32c13.3 0 24 10.7 24 24s-10.7 24-24 24H216v32c0 13.3-10.7 24-24 24s-24-10.7-24-24V280H136c-13.3 0-24-10.7-24-24s10.7-24 24-24h32V200z"/></svg>
<svg x="275.2" y="34.6" width="24" height="24" viewBox="0 0 576 512"><path d="M570.9 372.3c-11.3 14.2-38.8 24.3-38.8 24.3L327 470.2v-54.3l150.9-53.8c17.1-6.1 19.8-14.8 5.8-19.4-13.9-4.6-39.1-3.3-56.2 2.9L327 381.1v-56.4c23.2-7.8 47.1-13.6 75.7-16.8 40.9-4.5 90.9.6 130.2 15.5 44.2 14 49.2 34.7 38 48.9zm-224.4-92.5v-139c0-16.3-3-31.3-18.3-35.6-11.7-3.8-19 7.1-19 23.4v347.9l-93.8-29.8V32c39.9 7.4 98 24.9 129.2 35.4C424.1 94.7 451 128.7 451 205.2c0 74.5-46 102.8-104.5 74.6zM43.2 410.2c-45.4-12.8-53-39.5-32.3-54.8 19.1-14.2 51.7-24.9 51.7-24.9l134.5-47.8v54.5l-96.8 34.6c-17.1 6.1-19.7 14.8-5.8 19.4 13.9 4.6 39.1 3.3 56.2-2.9l46.4-16.9v48.8c-51.6 9.3-101.4 7.3-153.9-10z"/></svg>
<svg x="333.3" y="70.5" width="24" height="24" viewBox="0 0 512 512"><path d="M369.9 318.2c44.3 54.3 64.7 98.8 54.4 118.7-7.9 15.1-56.7 44.6-92.6 55.9-29.6 9.3-68.4 13.3-100.4 10.2-38.2-3.7-76.9-17.4-110.1-39C93.3 445.8 87 438.3 87 423.4c0-29.9 32.9-82.3 89.2-142.1 32-33.9 76.5-73.7 81.4-72.6 9.4 2.1 84.3 75.1 112.3 109.5zM188.6 143.8c-29.7-26.9-58.1-53.9-86.4-63.4-15.2-5.1-16.3-4.8-28.7 8.1-29.2 30.4-53.5 79.7-60.3 122.4-5.4 34.2-6.1 43.8-4.2 60.5 5.6 50.5 17.3 85.4 40.5 120.9 9.5 14.6 12.1 17.3 9.3 9.9-4.2-11-.3-37.5 9.5-64 14.3-39 53.9-112.9 120.3-194.4zm311.6 63.5C483.3 127.3 432.7 77 425.6 77c-7.3 0-24.2 6.5-36 13.9-23.3 14.5-41 31.4-64.3 52.8C367.7 197 427.5 283.1 448.2 346c6.8 20.7 9.7 41.1 7.4 52.3-1.7 8.5-1.7 8.5 1.4 4.6 6.1-7.7 19.9-31.3 25.4-43.5 7.4-16.2 15-40.2 18.6-58.7 4.3-22.5 3.9-70.8-.8-93.4zM141.3 43C189 40.5 251 77.5 255.6 78.4c.7.1 10.4-4.2 21.6-9.7 63.9-31.1 94-25.8 107.4-25.2-63.9-39.3-152.7-50-233.9-11.7-23.4 11.1-24 11.9-9.4 11.2z"/></svg>
<svg x="374.5" y="125.1" width="24" height="24" viewBox="0 0 24 24"><path d="M17.3041 3.541h-3.6718l6.696 16.918H24Zm-10.6082 0L0 20.459h3.7442l1.3693-3.5527h7.0052l1.3693 3.5528h3.7442L10.5363 3.5409Zm-.3712 10.2232 2.2914-5.9456 2.2914 5.9456Z"/></svg>
<svg x="393.2" y="190.8" width="24" height="24" viewBox="0 0 512 512">
<path d="M504 256c0 136.967-111.033 248-248 248S8 392.967 8 256 119.033 8 256 8s248 111.033 248 248zm-141.651-35.33c4.937-32.999-20.191-50.739-54.55-62.573l11.146-44.702-27.213-6.781-10.851 43.524c-7.154-1.783-14.502-3.464-21.803-5.13l10.929-43.81-27.198-6.781-11.153 44.686c-5.922-1.349-11.735-2.682-17.377-4.084l.031-.14-37.53-9.37-7.239 29.062s20.191 4.627 19.765 4.913c11.022 2.751 13.014 10.044 12.68 15.825l-12.696 50.925c.76.194 1.744.473 2.829.907-.907-.225-1.876-.473-2.876-.713l-17.796 71.338c-1.349 3.348-4.767 8.37-12.471 6.464.271.395-19.78-4.937-19.78-4.937l-13.51 31.147 35.414 8.827c6.588 1.651 13.045 3.379 19.4 5.006l-11.262 45.213 27.182 6.781 11.153-44.733a1038.209 1038.209 0 0 0 21.687 5.627l-11.115 44.523 27.213 6.781 11.262-45.128c46.404 8.781 81.299 5.239 95.986-36.727 11.836-33.79-.589-53.281-25.004-65.991 17.78-4.098 31.174-15.792 34.747-39.949zm-62.177 87.179c-8.41 33.79-65.308 15.523-83.755 10.943l14.944-59.899c18.446 4.603 77.6 13.717 68.811 48.956zm8.417-87.667c-7.673 30.736-55.031 15.12-70.393 11.292l13.548-54.327c15.363 3.828 64.836 10.973 56.845 43.035z"/>
</svg>
<svg x="386.9" y="258.9" width="24" height="24" viewBox="0 0 24 24"><g fill="none" stroke="#f5c518" stroke-width="3.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="6" cy="3.6" r="2.8" fill="#f5c518" stroke="none"/><path d="M7 7.5 L10 13.5 L8 22.5 M8.2 9.5 L3.5 13 M8.2 9.5 L13 7"/><path class="kickleg" d="M10 13.5 L22.5 9"><animateTransform attributeName="transform" type="rotate" values="70 10 13.5;70 10 13.5;-8 10 13.5;0 10 13.5;70 10 13.5" keyTimes="0;0.35;0.5;0.62;1" dur="2.2s" repeatCount="indefinite"/></path></g></svg>
<image href="{{ '/assets/img/ring/openai.png' | relative_url }}" x="355.2" y="318.9" width="26.4" height="26.4"/>
<image href="{{ '/assets/img/ring/nintendo.png' | relative_url }}" x="285.9" y="370.3" width="64.0" height="15.6"/>
<svg x="242.2" y="390.8" width="24" height="24" viewBox="0 0 512 512">
<path d="M499.1 6.3c8.1 6 12.9 15.6 12.9 25.7v72V368c0 44.2-43 80-96 80s-96-35.8-96-80s43-80 96-80c11.2 0 22 1.6 32 4.6V147L192 223.8V432c0 44.2-43 80-96 80s-96-35.8-96-80s43-80 96-80c11.2 0 22 1.6 32 4.6V200 128c0-14.1 9.3-26.6 22.8-30.7l320-96c9.7-2.9 20.2-1.1 28.3 5z"/>
</svg>
<svg x="173.8" y="390.8" width="24" height="24" viewBox="0 0 640 512"><path d="M192 64C86 64 0 150 0 256S86 448 192 448H448c106 0 192-86 192-192s-86-192-192-192H192zM496 168a40 40 0 1 1 0 80 40 40 0 1 1 0-80zM392 304a40 40 0 1 1 80 0 40 40 0 1 1 -80 0zM168 200c0-13.3 10.7-24 24-24s24 10.7 24 24v32h32c13.3 0 24 10.7 24 24s-10.7 24-24 24H216v32c0 13.3-10.7 24-24 24s-24-10.7-24-24V280H136c-13.3 0-24-10.7-24-24s10.7-24 24-24h32V200z"/></svg>
<svg x="110.1" y="366.1" width="24" height="24" viewBox="0 0 576 512"><path d="M570.9 372.3c-11.3 14.2-38.8 24.3-38.8 24.3L327 470.2v-54.3l150.9-53.8c17.1-6.1 19.8-14.8 5.8-19.4-13.9-4.6-39.1-3.3-56.2 2.9L327 381.1v-56.4c23.2-7.8 47.1-13.6 75.7-16.8 40.9-4.5 90.9.6 130.2 15.5 44.2 14 49.2 34.7 38 48.9zm-224.4-92.5v-139c0-16.3-3-31.3-18.3-35.6-11.7-3.8-19 7.1-19 23.4v347.9l-93.8-29.8V32c39.9 7.4 98 24.9 129.2 35.4C424.1 94.7 451 128.7 451 205.2c0 74.5-46 102.8-104.5 74.6zM43.2 410.2c-45.4-12.8-53-39.5-32.3-54.8 19.1-14.2 51.7-24.9 51.7-24.9l134.5-47.8v54.5l-96.8 34.6c-17.1 6.1-19.7 14.8-5.8 19.4 13.9 4.6 39.1 3.3 56.2-2.9l46.4-16.9v48.8c-51.6 9.3-101.4 7.3-153.9-10z"/></svg>
<svg x="59.6" y="320.1" width="24" height="24" viewBox="0 0 512 512"><path d="M369.9 318.2c44.3 54.3 64.7 98.8 54.4 118.7-7.9 15.1-56.7 44.6-92.6 55.9-29.6 9.3-68.4 13.3-100.4 10.2-38.2-3.7-76.9-17.4-110.1-39C93.3 445.8 87 438.3 87 423.4c0-29.9 32.9-82.3 89.2-142.1 32-33.9 76.5-73.7 81.4-72.6 9.4 2.1 84.3 75.1 112.3 109.5zM188.6 143.8c-29.7-26.9-58.1-53.9-86.4-63.4-15.2-5.1-16.3-4.8-28.7 8.1-29.2 30.4-53.5 79.7-60.3 122.4-5.4 34.2-6.1 43.8-4.2 60.5 5.6 50.5 17.3 85.4 40.5 120.9 9.5 14.6 12.1 17.3 9.3 9.9-4.2-11-.3-37.5 9.5-64 14.3-39 53.9-112.9 120.3-194.4zm311.6 63.5C483.3 127.3 432.7 77 425.6 77c-7.3 0-24.2 6.5-36 13.9-23.3 14.5-41 31.4-64.3 52.8C367.7 197 427.5 283.1 448.2 346c6.8 20.7 9.7 41.1 7.4 52.3-1.7 8.5-1.7 8.5 1.4 4.6 6.1-7.7 19.9-31.3 25.4-43.5 7.4-16.2 15-40.2 18.6-58.7 4.3-22.5 3.9-70.8-.8-93.4zM141.3 43C189 40.5 251 77.5 255.6 78.4c.7.1 10.4-4.2 21.6-9.7 63.9-31.1 94-25.8 107.4-25.2-63.9-39.3-152.7-50-233.9-11.7-23.4 11.1-24 11.9-9.4 11.2z"/></svg>
<svg x="29.1" y="258.9" width="24" height="24" viewBox="0 0 24 24"><path d="M17.3041 3.541h-3.6718l6.696 16.918H24Zm-10.6082 0L0 20.459h3.7442l1.3693-3.5527h7.0052l1.3693 3.5528h3.7442L10.5363 3.5409Zm-.3712 10.2232 2.2914-5.9456 2.2914 5.9456Z"/></svg>
<svg x="21.8" y="189.8" width="26" height="26" viewBox="0 0 24 24" overflow="visible">
<path d="M0.6 5.2 Q6 3.4 11.3 5.6 V20.4 Q6 18.3 0.6 20 Z"/>
<path d="M12.7 5.6 Q18 3.4 23.4 5.2 V20 Q18 18.3 12.7 20.4 Z"/>
<g stroke="#0b2236" stroke-opacity=".55" stroke-width=".9" stroke-linecap="round" fill="none">
<path d="M3 8.6 Q6 7.6 9.3 8.8 M3 11.6 Q6 10.6 9.3 11.8 M3 14.6 Q6 13.6 9.3 14.8"/>
<path d="M14.7 8.8 Q18 7.6 21 8.6 M14.7 11.8 Q18 10.6 21 11.6 M14.7 14.8 Q18 13.6 21 14.6"/>
</g>
<g transform="translate(12 0)">
<g>
<path fill="#fde68a" d="M0.7 5.6 Q6 3.4 11.4 5.2 V20 Q6 18.3 0.7 20.4 Z"/>
<animateTransform attributeName="transform" type="scale" values="1 1;1 1;-1 1;-1 1" keyTimes="0;0.35;0.75;1" dur="2.4s" repeatCount="indefinite" calcMode="spline" keySplines="0 0 1 1;.45 0 .55 1;0 0 1 1"/>
</g>
</g>
</svg>
<svg x="41.5" y="125.1" width="24" height="24" viewBox="0 0 448 512" overflow="visible"><g class="punch"><path d="M192 0c17.7 0 32 14.3 32 32V144H160V32c0-17.7 14.3-32 32-32zM64 64c0-17.7 14.3-32 32-32s32 14.3 32 32v80H64V64zm192 0c0-17.7 14.3-32 32-32s32 14.3 32 32v96c0 17.7-14.3 32-32 32s-32-14.3-32-32V64zm96 64c0-17.7 14.3-32 32-32s32 14.3 32 32v64c0 17.7-14.3 32-32 32s-32-14.3-32-32V128zm-96 88l0-.6c9.4 5.4 20.3 8.6 32 8.6c13.2 0 25.4-4 35.6-10.8c8.7 24.9 32.5 42.8 60.4 42.8c11.7 0 22.6-3.1 32-8.6V256c0 52.3-25.1 98.8-64 128v96c0 17.7-14.3 32-32 32H160c-17.7 0-32-14.3-32-32V401.6c-17.3-7.9-33.2-18.8-46.9-32.5L69.5 357.5C45.5 333.5 32 300.9 32 267V240c0-35.3 28.7-64 64-64h88c22.1 0 40 17.9 40 40s-17.9 40-40 40H128c-8.8 0-16 7.2-16 16s7.2 16 16 16h56c39.8 0 72-32.2 72-72z"/><animateTransform attributeName="transform" type="translate" values="0 0;0 0;-110 -40;-80 -30;0 0" keyTimes="0;0.4;0.5;0.6;1" dur="1.8s" begin="0.9s" repeatCount="indefinite"/></g></svg>
<image href="{{ '/assets/img/ring/openai.png' | relative_url }}" x="81.5" y="69.3" width="26.4" height="26.4"/>
<image href="{{ '/assets/img/ring/nintendo.png' | relative_url }}" x="120.8" y="38.8" width="64.0" height="15.6"/>
</g>
<circle cx="220" cy="220" r="140" fill="#fff" fill-opacity=".12"/>
<image href="{{ '/assets/img/prof_pic.jpg' | relative_url }}" x="88" y="88" width="264" height="264" clip-path="url(#hc)" preserveAspectRatio="xMidYMid slice"/>
<circle cx="220" cy="220" r="133" fill="none" stroke="#fff" stroke-width="5"/>
</svg>
</div>
</section>
<ul class="hstats">
<li><b>46+</b><span data-i18n="k9">public–private partnerships and consortium agreements, including CIFRE industrial PhD projects</span></li>
<li><b>40+</b><span data-i18n="k10">European projects set up, plus ANR and BPI projects</span></li>
<li><b>€42M</b><span data-i18n="k11">DAICES project coordinated for CHIPS JU, 40 organizations</span></li>
<li><b>40+</b><span data-i18n="k12">keynote presentations delivered</span></li>
</ul>
<h2 class="sec-h"><span data-i18n="k13">About</span></h2>
<div class="intro">
<p data-i18n="k14">My field is <strong>partnership, research, innovation, development and valorization / exploitation of results in AI R&amp;D</strong>. At <a href="https://www.valeo.com/en/valeo-ai">Valeo.ai</a>, Valeo’s AI research laboratory, I draft European AI standards within CEN-CENELEC JTC 21, support the compliance of AI systems with the AI Act, GDPR and Data Act, and build the partnerships and funded projects that connect Valeo with public research.</p>
<p data-i18n="k15">Before Valeo, I advised companies on R&amp;D funding at Ayming, managed technology transfer and start-up support at Inria, and set up national, European and industrial research projects at Sorbonne University. I studied European affairs at Aix-Marseille University and Galatasaray University, and work in French, Turkish, English and German.</p>
</div>
<h2 class="sec-h"><span data-i18n="k16">Experience</span></h2>
<style>
.xp{--xp-accent:#0f9d76;--xp-card:var(--global-card-bg-color,#fff);--xp-line:var(--global-divider-color,rgba(0,0,0,.1));--xp-muted:var(--global-text-color-light,#828282);list-style:none;margin:1rem 0 .5rem;padding:0;position:relative}
.xp-item{display:grid;grid-template-columns:150px 28px minmax(0,1fr);align-items:start;column-gap:14px;position:relative;padding-bottom:1.25rem}
.xp-item:last-child{padding-bottom:0}
.xp-logo{height:88px;border-radius:14px;background:#fff;display:flex;align-items:center;justify-content:center;padding:12px 16px;box-shadow:0 2px 6px rgba(0,0,0,.08),0 8px 24px rgba(0,0,0,.08);transition:transform .25s ease,box-shadow .25s ease}
.xp-logo img{max-width:100%;max-height:58px;width:auto;height:auto;display:block}
.xp-logo .xp-word{font:700 1.6rem/1 Roboto,sans-serif;color:#1d1d1f;letter-spacing:.02em}
.xp-logo .xp-word small{font-weight:400;color:#6b6b6b}
.xp-rail{position:relative;align-self:stretch}
.xp-rail::before{content:"";position:absolute;left:13px;top:0;bottom:-1.25rem;width:2px;background:linear-gradient(var(--xp-accent),var(--xp-line))}
.xp-item:last-child .xp-rail::before{bottom:auto;height:44px}
.xp-rail::after{content:"";position:absolute;left:6px;top:36px;width:16px;height:16px;border-radius:50%;background:var(--xp-card);border:4px solid var(--xp-accent);box-sizing:border-box}
.xp-card{background:var(--xp-card);border:1px solid var(--xp-line);border-left:4px solid var(--xp-accent);border-radius:10px;padding:.85rem 1rem;box-shadow:0 2px 5px rgba(0,0,0,.06);transition:transform .25s ease,box-shadow .25s ease}
.xp-item:hover .xp-card{transform:translateX(4px);box-shadow:0 8px 22px rgba(0,0,0,.12)}
.xp-item:hover .xp-logo{transform:scale(1.04);box-shadow:0 4px 10px rgba(0,0,0,.1),0 14px 30px rgba(0,0,0,.12)}
.xp-top{display:flex;flex-wrap:wrap;align-items:center;gap:.35rem .6rem;margin-bottom:.15rem}
.xp-role{font-weight:500;font-size:1.05rem;line-height:1.3}
.xp-date{background:var(--xp-accent);color:#fff;font-size:.72rem;font-weight:700;letter-spacing:.04em;text-transform:uppercase;padding:.2rem .6rem;border-radius:999px;white-space:nowrap}
.xp-org{color:var(--xp-muted);font-size:.9rem;margin:0 0 .35rem}
.xp-sum{margin:0 0 .5rem;font-size:.95rem}
.xp-tags{display:flex;flex-wrap:wrap;gap:.35rem;margin:0;padding:0;list-style:none}
.xp-tags li{font-size:.75rem;padding:.1rem .55rem;border:1px solid var(--xp-accent);color:var(--xp-accent);border-radius:999px;white-space:nowrap}
.xp-earlier{margin:1.2rem 0 2.5rem;padding:1.1rem 1.3rem 1rem;border-radius:16px;background:var(--global-card-bg-color,#fff);border:1px solid rgba(15,157,118,.2);border-left:4px solid #0f9d76;box-shadow:0 8px 22px rgba(4,19,26,.06)}
.xp-earlier h3{display:flex;align-items:center;gap:.5rem;margin:0 0 .8rem;font:700 .8rem/1 Inter,sans-serif;text-transform:uppercase;letter-spacing:.09em;color:#0f9d76}
.xp-earlier ul{list-style:none;margin:0;padding:0}
.xp-earlier li{display:grid;grid-template-columns:7.2rem 2rem 1fr;align-items:center;gap:.75rem;margin:0;padding:.6rem 0;border-top:1px dashed rgba(15,157,118,.22)}
.xp-earlier li:first-child{border-top:0;padding-top:.2rem}
.xe-yr{justify-self:start;padding:.28rem .65rem;border-radius:999px;font:700 .78rem/1 Manrope,Inter,sans-serif;white-space:nowrap;color:#0b6b51;background:rgba(15,157,118,.12)}
.xe-ic{width:2rem;height:2rem;display:grid;place-items:center;border-radius:10px;color:#fff;background:linear-gradient(135deg,#0c2a4a,#0f9d76);font-size:.85rem}
.xe-tx{display:flex;flex-direction:column;gap:.12rem;min-width:0}
.xe-tx strong{font:600 .97rem/1.3 Inter,sans-serif;color:var(--global-text-color,#111827)}
.xe-org{font-size:.86rem;line-height:1.4;color:var(--xp-muted)}
html[data-theme="dark"] .xe-yr{color:#6ee7b7}
@media(max-width:575.98px){.xp-earlier li{grid-template-columns:2rem 1fr;gap:.25rem .7rem}.xe-yr{grid-column:1/3}.xe-ic{grid-row:2}}
@media (max-width:575.98px){.xp-item{grid-template-columns:96px minmax(0,1fr);column-gap:12px}.xp-rail{display:none}.xp-logo{height:64px;padding:8px 10px;border-radius:10px}.xp-logo img{max-height:40px}.xp-logo .xp-word{font-size:1.15rem}.xp-tags li{white-space:normal}}
@media (prefers-reduced-motion:reduce){.xp-card,.xp-logo{transition:none}.xp-item:hover .xp-card,.xp-item:hover .xp-logo{transform:none}}
</style>
<ol class="xp">
<li class="xp-item"><div class="xp-logo"><img src="{{ '/assets/img/logos/valeoai.png' | relative_url }}" alt="Valeo.ai"></div><div class="xp-rail"></div><div class="xp-card"><div class="xp-top"><span class="xp-role" data-i18n="k73">Research &amp; Innovation Manager · AI Norms &amp; Regulation Engineer</span><span class="xp-date" data-i18n="k74">2023 – now</span></div><p class="xp-org" data-i18n="k75">Valeo · Valeo.ai research laboratory, Paris</p><p class="xp-sum" data-i18n="k76">Parascientific activities, collaboration and support to researchers. AI standards and regulation, public–private research partnerships, grants, IP and technology transfer.</p><ul class="xp-tags"><li>CEN-CENELEC JTC 21</li><li>AI Act</li><li>24+ PPPs</li><li>Horizon Europe</li><li>CIR</li></ul></div></li>
<li class="xp-item"><div class="xp-logo"><img src="{{ '/assets/img/logos/ayming.png' | relative_url }}" alt="Ayming"></div><div class="xp-rail"></div><div class="xp-card"><div class="xp-top"><span class="xp-role" data-i18n="k78">Innovation Finance Consultant</span><span class="xp-date" data-i18n="k79">2022 – 2023</span></div><p class="xp-org" data-i18n="k80">Ayming · Levallois-Perret</p><p class="xp-sum" data-i18n="k81">Innovation financing for clients in IT, banking, finance and insurance, from R&amp;D audits to funding files.</p><ul class="xp-tags"><li>CIR</li><li>CII</li><li>JEI</li><li data-i18n="k77">R&amp;D audits</li></ul></div></li>
<li class="xp-item"><div class="xp-logo"><img src="{{ '/assets/img/logos/inria.png' | relative_url }}" alt="Inria"></div><div class="xp-rail"></div><div class="xp-card"><div class="xp-top"><span class="xp-role" data-i18n="k83">Partnership &amp; Innovation Project Manager</span><span class="xp-date" data-i18n="k84">2020 – 2022</span></div><p class="xp-org" data-i18n="k85">Inria · Paris</p><p class="xp-sum" data-i18n="k86">Technology transfer, industrial partnerships, IP and licensing, and support for start-up creation.</p><ul class="xp-tags"><li>15+ CIFRE</li><li>ANR</li><li data-i18n="k82">Patents &amp; licensing</li><li>Inria Startup Studio</li></ul></div></li>
<li class="xp-item"><div class="xp-logo"><img src="{{ '/assets/img/logos/sorbonne.png' | relative_url }}" alt="Sorbonne Université"></div><div class="xp-rail"></div><div class="xp-card"><div class="xp-top"><span class="xp-role" data-i18n="k91">Project Manager · National, International, Private &amp; European Projects</span><span class="xp-date" data-i18n="k92">2017 – 2019</span></div><p class="xp-org" data-i18n="k93">Sorbonne University · Paris</p><p class="xp-sum" data-i18n="k94">Set-up and monitoring of national, European and industrial research projects.</p><ul class="xp-tags"><li data-i18n="k87">20 H2020 set-ups</li><li data-i18n="k88">~33% success rate</li><li data-i18n="k89">7 CIFRE funded</li><li data-i18n="k90">12+ ANR contracts</li></ul></div></li>
</ol>
<div class="xp-earlier"><h3><i class="fa-solid fa-clock-rotate-left"></i><span data-i18n="k101">Earlier</span></h3><ul><li><span class="xe-yr">2017</span><span class="xe-ic"><i class="fa-solid fa-landmark"></i></span><span class="xe-tx"><strong data-i18n="k95">Consultant</strong><span class="xe-org" data-i18n="k96">to a member of the Grand National Assembly of Turkey (Turkish Parliament)</span></span></li><li><span class="xe-yr">2015</span><span class="xe-ic"><i class="fa-solid fa-city"></i></span><span class="xe-tx"><strong data-i18n="k97">Policy &amp; partnerships support</strong><span class="xe-org" data-i18n="k98">Agglomeration Community of Draguignan, France</span></span></li><li><span class="xe-yr">2009 – 2012</span><span class="xe-ic"><i class="fa-solid fa-language"></i></span><span class="xe-tx"><strong data-i18n="k99">Freelance interpreter &amp; translator</strong><span class="xe-org" data-i18n="k100">Turkish · English · French</span></span></li></ul></div>
<style>
.life{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1rem;margin:0 0 1rem}
.life-card{border-radius:18px;padding:1.2rem 1.25rem 1.1rem;background:var(--global-card-bg-color,#fff);border:1px solid rgba(15,157,118,.22);box-shadow:0 10px 26px rgba(4,19,26,.07)}
.life-card h3{display:flex;align-items:center;gap:.6rem;margin:0 0 .9rem;font:700 1.15rem/1.2 Manrope,Inter,sans-serif}
.life-card h3 .ic{flex:none;width:38px;height:38px;display:grid;place-items:center;border-radius:12px;color:#fff;background:linear-gradient(135deg,#0c2a4a,#0f9d76);font-size:1rem}
.life-card h4{display:flex;align-items:center;gap:.45rem;margin:.75rem 0 .35rem;font:700 .82rem/1.2 Inter,sans-serif;text-transform:uppercase;letter-spacing:.06em;color:#0f9d76}
.life-card h4:first-of-type{margin-top:0}
.games{list-style:none;margin:0;padding:0;display:flex;flex-wrap:wrap;gap:.35rem}
.games li{margin:0;padding:.22rem .6rem;border-radius:999px;font:500 .82rem/1.3 Inter,sans-serif;background:rgba(15,157,118,.1);color:var(--global-text-color,#1f2937)}
.sports{list-style:none;margin:0;padding:0}
.sports li{display:grid;grid-template-columns:22px 1fr auto;align-items:center;gap:.2rem .6rem;margin:0 0 .8rem}
.sports i{color:#0f9d76;text-align:center}
.sports .nm{font:600 .95rem/1.2 Inter,sans-serif}
.sports .yr{font:700 .85rem/1 Manrope,Inter,sans-serif;color:#0f9d76}
.sports .bar{grid-column:2/4;height:7px;border-radius:9px;background:rgba(15,157,118,.12);overflow:hidden}
.sports .bar span{display:block;height:100%;border-radius:9px;background:linear-gradient(90deg,#0c2a4a,#10b981)}
.flags{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(44px,1fr));gap:.55rem}
.flags li{margin:0;position:relative}
.flags img{display:block;width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:6px;box-shadow:0 0 0 1px rgba(0,0,0,.08),0 3px 8px rgba(0,0,0,.12);transition:transform .15s}
.flags li:hover img,.flags li:focus img{transform:translateY(-3px) scale(1.08)}
.flags li::after{content:attr(data-name);position:absolute;left:50%;bottom:calc(100% + 6px);transform:translateX(-50%);white-space:nowrap;padding:.2rem .5rem;border-radius:6px;background:#04131a;color:#fff;font:500 .75rem/1.2 Inter,sans-serif;opacity:0;pointer-events:none;transition:opacity .15s;z-index:5}
.flags li:hover::after,.flags li:focus::after{opacity:1}
.life-count{margin:.8rem 0 0;font:600 .85rem/1.3 Inter,sans-serif;color:var(--global-text-color-light,#6b7280)}
html[data-theme="dark"] .life-card{border-color:rgba(52,211,153,.25)}
</style>
<h2 class="sec-h"><span data-i18n="k114">Beyond work</span></h2>
<div class="life"><div class="life-card"><h3><span class="ic"><i class="fa-solid fa-gamepad"></i></span><span data-i18n="k115">Console gaming</span></h3><h4><i class="fa-solid fa-chess-rook"></i><span data-i18n="k102">Strategy</span></h4><ul class="games"><li>Age of Empires</li><li>Geopolitical Simulator</li><li>Cossacks</li><li>Knights and Merchants</li></ul><h4><i class="fa-solid fa-hand-fist"></i><span data-i18n="k103">Fighting</span></h4><ul class="games"><li>Mortal Kombat</li><li>Tekken</li><li>Soulcalibur</li></ul><h4><i class="fa-solid fa-ghost"></i><span data-i18n="k104">Horror</span></h4><ul class="games"><li>The Evil Within</li><li>Outlast</li><li>Resident Evil</li></ul><h4><i class="fa-solid fa-dragon"></i><span data-i18n="k105">Role-playing</span></h4><ul class="games"><li>The Elder Scrolls V: Skyrim</li><li>GTA</li><li>Red Dead Redemption 2</li><li>Tomb Raider</li><li>Harry Potter</li></ul></div><div class="life-card"><h3><span class="ic"><i class="fa-solid fa-person-running"></i></span><span data-i18n="k116">Sport</span></h3><ul class="sports"><li><i class="fa-solid fa-user-ninja"></i><span class="nm" data-i18n="k106">Karate, Wado-ryu</span><span class="yr"><span data-i18n="k107">7 years</span></span><div class="bar"><span style="width:47%"></span></div></li><li><i class="fa-solid fa-shield-halved"></i><span class="nm" data-i18n="k108">Krav Maga</span><span class="yr"><span data-i18n="k109">7 years</span></span><div class="bar"><span style="width:47%"></span></div></li><li><i class="fa-solid fa-hand-fist"></i><span class="nm" data-i18n="k110">Thai boxing</span><span class="yr"><span data-i18n="k111">2 years</span></span><div class="bar"><span style="width:13%"></span></div></li><li><i class="fa-solid fa-dumbbell"></i><span class="nm" data-i18n="k112">Fitness</span><span class="yr"><span data-i18n="k113">15 years</span></span><div class="bar"><span style="width:100%"></span></div></li></ul></div><div class="life-card"><h3><span class="ic"><i class="fa-solid fa-plane"></i></span><span data-i18n="k117">Traveling</span></h3><ul class="flags"><li tabindex="0" data-name="United Kingdom" data-name-en="United Kingdom" data-name-fr="Royaume-Uni" data-name-tr="Birleşik Krallık"><img src="{{ '/assets/img/flags/gb.svg' | relative_url }}" alt="United Kingdom" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Wales" data-name-en="Wales" data-name-fr="Pays de Galles" data-name-tr="Galler"><img src="{{ '/assets/img/flags/gb-wls.svg' | relative_url }}" alt="Wales" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="United States" data-name-en="United States" data-name-fr="États-Unis" data-name-tr="Amerika Birleşik Devletleri"><img src="{{ '/assets/img/flags/us.svg' | relative_url }}" alt="United States" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Turkey" data-name-en="Turkey" data-name-fr="Turquie" data-name-tr="Türkiye"><img src="{{ '/assets/img/flags/tr.svg' | relative_url }}" alt="Turkey" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="France" data-name-en="France" data-name-fr="France" data-name-tr="Fransa"><img src="{{ '/assets/img/flags/fr.svg' | relative_url }}" alt="France" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Netherlands" data-name-en="Netherlands" data-name-fr="Pays-Bas" data-name-tr="Hollanda"><img src="{{ '/assets/img/flags/nl.svg' | relative_url }}" alt="Netherlands" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Spain" data-name-en="Spain" data-name-fr="Espagne" data-name-tr="İspanya"><img src="{{ '/assets/img/flags/es.svg' | relative_url }}" alt="Spain" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Greece" data-name-en="Greece" data-name-fr="Grèce" data-name-tr="Yunanistan"><img src="{{ '/assets/img/flags/gr.svg' | relative_url }}" alt="Greece" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Hungary" data-name-en="Hungary" data-name-fr="Hongrie" data-name-tr="Macaristan"><img src="{{ '/assets/img/flags/hu.svg' | relative_url }}" alt="Hungary" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Czech Republic" data-name-en="Czech Republic" data-name-fr="République tchèque" data-name-tr="Çekya"><img src="{{ '/assets/img/flags/cz.svg' | relative_url }}" alt="Czech Republic" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Switzerland" data-name-en="Switzerland" data-name-fr="Suisse" data-name-tr="İsviçre"><img src="{{ '/assets/img/flags/ch.svg' | relative_url }}" alt="Switzerland" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Austria" data-name-en="Austria" data-name-fr="Autriche" data-name-tr="Avusturya"><img src="{{ '/assets/img/flags/at.svg' | relative_url }}" alt="Austria" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Italy" data-name-en="Italy" data-name-fr="Italie" data-name-tr="İtalya"><img src="{{ '/assets/img/flags/it.svg' | relative_url }}" alt="Italy" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Germany" data-name-en="Germany" data-name-fr="Allemagne" data-name-tr="Almanya"><img src="{{ '/assets/img/flags/de.svg' | relative_url }}" alt="Germany" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Belgium" data-name-en="Belgium" data-name-fr="Belgique" data-name-tr="Belçika"><img src="{{ '/assets/img/flags/be.svg' | relative_url }}" alt="Belgium" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Slovenia" data-name-en="Slovenia" data-name-fr="Slovénie" data-name-tr="Slovenya"><img src="{{ '/assets/img/flags/si.svg' | relative_url }}" alt="Slovenia" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Singapore" data-name-en="Singapore" data-name-fr="Singapour" data-name-tr="Singapur"><img src="{{ '/assets/img/flags/sg.svg' | relative_url }}" alt="Singapore" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Malaysia" data-name-en="Malaysia" data-name-fr="Malaisie" data-name-tr="Malezya"><img src="{{ '/assets/img/flags/my.svg' | relative_url }}" alt="Malaysia" width="44" height="33" loading="lazy"></li><li tabindex="0" data-name="Indonesia" data-name-en="Indonesia" data-name-fr="Indonésie" data-name-tr="Endonezya"><img src="{{ '/assets/img/flags/id.svg' | relative_url }}" alt="Indonesia" width="44" height="33" loading="lazy"></li></ul><p class="life-count"><span data-i18n="k118">19 countries visited</span></p></div></div>
<script>(function(){function upd(l){document.querySelectorAll('.flags li').forEach(function(li){var n=li.getAttribute('data-name-'+l)||li.getAttribute('data-name-en');li.setAttribute('data-name',n);var im=li.querySelector('img');if(im)im.alt=n;});}
new MutationObserver(function(){upd(document.documentElement.lang&&document.documentElement.lang.slice(0,2)||'en')}).observe(document.documentElement,{attributes:true,attributeFilter:['lang']});upd((document.documentElement.lang||'en').slice(0,2));})();</script>
</div>
