---
layout: page
title: news
permalink: /news/
description: Projects and programmes I have recently joined or coordinated.
nav: true
nav_order: 4
---

{% include site_style.liquid %}
<style>
:root,html[data-theme="light"],html[data-theme="dark"]{--global-theme-color:#e11d48;--global-hover-color:#e11d48}
.band.noir{background:radial-gradient(700px 380px at 85% 20%,rgba(225,29,72,.45),rgba(225,29,72,0) 60%),linear-gradient(135deg,#000 0%,#111 60%,#2a0710 100%)}
.band.noir h1 span{color:#e11d48}
.news-list{list-style:none;margin:0;padding:0;display:grid;gap:14px}
.news-list li{display:grid;grid-template-columns:170px minmax(0,1fr);gap:1rem;padding:1.1rem 1.2rem;border-radius:14px;background:#0b0b0b;color:#f4f4f5;border-left:5px solid #e11d48;box-shadow:0 8px 24px rgba(0,0,0,.18)}
.news-list li a{color:#fb7185}
.news-date{font:800 1rem/1.3 Manrope,Inter,sans-serif;color:#e11d48;white-space:nowrap;text-transform:capitalize}
.news-text p{margin:0}
.news-list .news-text,.news-list .news-text p,.news-list .news-text span,.news-list .news-text strong,.news-list .news-text abbr{color:#ff4d61 !important}
.news-list .news-text a{color:#ff9aa6 !important;text-decoration:underline}
.news-img{display:block;width:100%;max-width:280px;margin-top:.9rem;border-radius:10px;border:2px solid #e11d48;transition:transform .2s}
.news-img{cursor:zoom-in}.news-img:hover{transform:scale(1.03)}
.lightbox{position:fixed;inset:0;z-index:2000;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:.8rem;padding:24px;background:rgba(0,0,0,.88);cursor:zoom-out;animation:lbin .2s ease}
.lightbox img{max-width:min(1400px,94vw);max-height:84vh;border-radius:10px;box-shadow:0 20px 60px rgba(0,0,0,.6)}
.lightbox p{margin:0;color:#e4e4e7;font-size:.9rem;text-align:center;max-width:60em}
.lightbox button{position:absolute;top:14px;right:18px;width:44px;height:44px;border:0;border-radius:50%;background:rgba(255,255,255,.15);color:#fff;font-size:1.6rem;line-height:1;cursor:pointer}
@keyframes lbin{from{opacity:0}to{opacity:1}}
@media (max-width:575.98px){.news-list li{grid-template-columns:minmax(0,1fr);gap:.3rem}}
.band-art .pulse{transform-origin:110px 150px;animation:npulse 2.4s ease-out infinite}
@keyframes npulse{0%{opacity:.9;transform:scale(.6)}100%{opacity:0;transform:scale(1.4)}}
@media (prefers-reduced-motion:reduce){.band-art .pulse{animation:none}.lightbox{animation:none}}
</style>
<section class="band noir"><svg class="band-bg" viewBox="0 0 1440 560" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
<g stroke="#e11d48" stroke-opacity=".35" stroke-width="2"><path d="M60 0 V560"/><path d="M240 0 V560"/><path d="M420 0 V560"/><path d="M600 0 V560"/><path d="M780 0 V560"/><path d="M960 0 V560"/><path d="M1140 0 V560"/><path d="M1320 0 V560"/></g>
<g fill="#fff" fill-opacity=".06"><rect x="60" y="60" width="220" height="10" rx="5"/><rect x="60" y="90" width="160" height="10" rx="5"/><rect x="1100" y="420" width="240" height="10" rx="5"/><rect x="1100" y="450" width="170" height="10" rx="5"/><rect x="700" y="500" width="200" height="10" rx="5"/></g></svg><div class="band-in"><div><h1><span data-i18n="k152">news</span><span>.</span></h1><p class="lead" data-i18n="k153">Recent talks, projects and events.</p></div><svg class="band-art" viewBox="0 0 340 300" role="img" aria-label="A newspaper and a broadcast signal">
<g transform="translate(130 50) rotate(4)"><rect width="190" height="210" rx="10" fill="#fafafa"/><rect x="18" y="18" width="154" height="26" rx="4" fill="#e11d48"/>
<rect x="18" y="58" width="70" height="60" rx="4" fill="#27272a"/><path d="M100 64h72M100 80h72M100 96h60M100 112h72M18 136h154M18 152h154M18 168h120M18 184h154" stroke="#a1a1aa" stroke-width="6" stroke-linecap="round"/></g>
<circle cx="110" cy="150" r="20" fill="#e11d48"/>
<circle class="pulse" cx="110" cy="150" r="46" fill="none" stroke="#e11d48" stroke-width="6"/>
<path d="M60 100 a70 70 0 0 0 0 100 M40 80 a100 100 0 0 0 0 140" fill="none" stroke="#fff" stroke-width="7" stroke-linecap="round" stroke-opacity=".9"/>
<rect x="104" y="170" width="12" height="90" rx="6" fill="#fff"/>
</svg></div></section>
<ul class="news-list">
{% assign news_items = site.news | sort: "date" | reverse %}
{% for item in news_items %}
<li><span class="news-date" data-date="{{ item.date | date: "%Y-%m" }}">{{ item.date | date: "%B %Y" }}</span><div class="news-text"><div data-lang="en">{{ item.content }}</div><div data-lang="fr" hidden><p>{{ item.fr }}</p></div><div data-lang="tr" hidden><p>{{ item.tr }}</p></div>{% if item.image %}<img class="news-img" src="{{ item.image | relative_url }}" alt="{{ item.image_alt }}" loading="lazy" tabindex="0" role="button">{% endif %}</div></li>
{% endfor %}
</ul>
