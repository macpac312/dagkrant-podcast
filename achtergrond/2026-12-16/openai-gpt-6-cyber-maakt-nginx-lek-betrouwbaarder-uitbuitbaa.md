---
titel: "OpenAI: GPT-6 Cyber maakt NGINX-lek betrouwbaarder uitbuitbaar"
url: https://openai.com/index/dynamic-weird-machine-programming
bron: aitech
kind: aitech
gegenereerd: 2026-12-16T05:34:18
---

© openai.com

OpenAI toont met GPT-6 Cyber dat een NGINX HTTP/2-kwetsbaarheid betrouwbaarder uitbuitbaar is dan gedacht.

Bij "dynamic weird machine programming" past het model zijn payload live aan op de toestand van het doelwit.

In de tests behaalde het model in elke poging code-uitvoering waar een conventionele exploit steeds faalde.

Verdedigers moeten AI-testen in hun triage opnemen en CVSS-scores herzien waar het bewijs dat rechtvaardigt.

Het einde van de "te moeilijk om uit te buiten"-aanname

OpenAI-onderzoeker Dave Aitel beschrijft hoe een redeneermodel een live heap-corruptie-exploit aanstuurt. Het doelwit was een kwetsbaarheid in de HTTP/2-implementatie van NGINX, de webserver die een groot deel van het internet draait. Tot nu toe gold bij beveiligingsteams dat sommige geheugenfouten te lastig waren om betrouwbaar uit te buiten: wie een proof of concept wilde ombouwen naar een werkende exploit, moest rekening houden met verschillen tussen versies, configuraties, de taalruntime en het besturingssysteem eronder, proxy's ervoor en een heap-indeling die verandert met het verkeer. Dat kostte weken of maanden van deskundige menselijke tijd, of was onmogelijk omdat de toestand van het doelwit op afstand niet te modelleren was. OpenAI presenteert het onderzoek uitdrukkelijk als verdedigend: het doel is verdedigers laten weten dat sommige kwetsbaarheden urgenter zijn dan hun huidige beoordeling suggereert.

Wat dit voor triage betekent

De kern voor verdedigers is dat betrouwbaarheid, niet alleen aanwezigheid, het risico bepaalt. OpenAI stelt dat AI de betrouwbaarheid van exploits verhoogt. Het bedrijf adviseert AI-ondersteund testen op te nemen in kwetsbaarheidsbeoordeling en CVSS-scores te herzien waar het bewijs op hogere uitbuitbaarheid wijst. De achtergrond: toen OpenAI bijna twee jaar geleden begon met Aardvark, bleek het vinden van bugs makkelijker dan het valideren ervan. Een verdediger moet weten of een bevinding echt is, wat een aanvaller ermee kan en hoe snel te handelen. Aardvark groeide uit tot Codex Security, nu onderdeel van Daybreak. Het onderzoek past daarin: het levert bewijs over uitbuitbaarheid.

Sommige kwetsbaarheden die beveiligingsteams te moeilijk vonden om uit te buiten, kunnen nu betrouwbaar uitbuitbaar zijn met AI. Verdedigers moeten heroverwegen hoe ze uitbuitbaarheid beoordelen. — OpenAI (vrij vertaald)

Dubbel gebruik en de prijs van openheid

Dit is het klassieke dual-use-dilemma. OpenAI deelt de techniek om verdedigers te waarschuwen, maar dezelfde kennis helpt aanvallers die toegang hebben tot krachtige modellen. Voor Nederlandse organisaties die NGINX draaien betekent dit vooral dat patchen van HTTP/2-kwetsbaarheden minder lang mag wachten, ook als de officiële CVSS-score gematigd lijkt. Wel is voorzichtigheid geboden: het gaat om OpenAI's eigen testomgeving, niet om aanvallen in het wild, en het aantal trials en de precieze condities blijven buiten het bronmateriaal.

Conclusie

De les is niet dat NGINX plotseling onveilig is, maar dat de bewijslast verschuift. "Te moeilijk om uit te buiten" is geen verdediging meer zodra een model de moeilijkheid wegneemt. Prioriteren op basis van theoretische complexiteit is daarmee achterhaald; wie triage doet, moet zelf met AI testen wat er in de praktijk mogelijk is, voordat een tegenstander dat doet.

▶ YouTube

OpenAI: GPT-6 Cyber maakt NGINX-lek betrouwbaarder uitbuitbaar 2026

Bronnen:

 

openai.com ↗
