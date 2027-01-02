---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

Something between an observer and a computational astrophysicist. 


## About me

<p>Olá! My name is Arthur Silva Magalhães, and I am currently pursuing my Ph.D. in Astrophysics at the Nicolaus Copernicus Astronomical Center of the Polish Academy of Sciences (CAMK PAN). My supervisor is Dr. Abbas Askar, and I am member of the MOnte Carlo Cluster simulAtor [(MOCCA) group](https://camk.pl/moccacode/), using Monte Carlo method to simulate star clusters! You can read more about it on the [Research]({{ '/research/' | relative_url }}) section. </p>

<p>I received my B.Sc. (2023, Physics) and M.Sc. (2026, Astronomy) degrees from São Paulo University (USP), under the supervision of Prof. Jane Gregorio-Hetem. During this time I worked on the observational characterization of open (very) young stellar clusters, using photometric (infrared and optical) + astrometric (Gaia DR3) data. Check out my [master's thesis](https://repositorio.usp.br/item/003328149)- available on PT-BR only. During my master's I had an exchange semester at Uppsala University, working under the supervision of Prof. Andreas Korn, on the analysis of VLT FLAMES-UVES data for probing atomic diffusion on the globular cluster NGC 6397.</p>
								
<p>As you can see, my passion is *star clusters*. Which I have worked in many fronts: photometry, spectrocopy, simulations. Both with young open clusters to old globular clusters. If it is related with clusters, I am in :) </p>

<p>I am a proud Brazilian, and altough I have lived in São Paulo for most of my twenties, I was born and grew up in the best brazilian city of all time, [*Belo Horizonte*](https://en.wikipedia.org/wiki/Belo_Horizonte) (which is the capital of Minas Gerais state - also the best state). Apart from academia, I am passionate about a number of subjects and have many hobbies, where you can find more about [here]({{ '/hobbies/' | relative_url }}). Finally, I take a greate share of pleasure in writing and talking about science and academia, in [Outreach]({{ '/outreach/' | relative_url }}) you can check out some of my latest projects (including my [YouTube channel](https://www.youtube.com/@ArthurMagalhaesAstro)). </p>

<p>If you are ever in Warsaw and wants to grab a beer, please do let me know! I am always down for one. </p>


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}

## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

