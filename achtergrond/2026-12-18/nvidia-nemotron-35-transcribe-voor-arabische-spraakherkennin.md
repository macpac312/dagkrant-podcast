---
titel: "Nvidia Nemotron 3.5 Transcribe: voor Arabische spraakherkenning telt de taal van de prompt"
url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
bron: aitech
kind: aitech
gegenereerd: 2026-12-18T05:37:33
---

© huggingface.co

Arabische instructie geeft 19,9% lagere WER op de SADA-testset (6.189 clips).

Instructievolgend model: spraakencoder plus taalmodel dat op tekstinstructie reageert.

Engelse prompt gaf in één geval Tamil-schrift; Arabisch gaf een correct transcript.

Deel van de vergelijking draaide op andere hardware; replicatie ontbreekt.

De taal van de opdracht telt

Een Hugging Face-blog onderzoekt Arabische spraakherkenning met Nvidia's Nemotron 3.5 Transcribe en laat zien dat de taal waarin de prompt is geschreven uitmaakt. Op de 6.189 clips van de SADA-testset lag de word error rate (WER) 19,9 procent lager met de Arabische instructie dan met een Engelse. Op een opname produceerde de Engelse prompt zelfs tekst in Tamil-schrift, terwijl de Arabische prompt een transcript opleverde dat na normalisatie overeenkwam met de referentie. Ook een vergelijking over alle zes testsets van de Open Universal Arabic ASR Leaderboard liet lagere foutpercentages zien met de Arabische instructie, al draaiden de Engelse en Arabische runs op verschillende hardware. Dat laatste is een kanttekening: de uitkomst is geen volledig gecontroleerde vergelijking over alle sets. De SADA-vergelijking hield audio, modelgewichten, decodering en scorer constant; alleen de instructie veranderde.

100

Engelse prompt

80,1

Arabische prompt

Index: WER Engelse prompt = 100 (19,9% lager met Arabisch).

Waarom Arabisch dit zichtbaar maakt

Arabisch kent een brede variatie tussen Modern Standaard Arabisch en regionale dialecten, terwijl een referentietranscript ook keuzes vastlegt over spelling, haperingen, getallen en code-switching. Een verkeerd schrift ziet iedereen meteen; subtielere verschillen vragen een vaste scorer. De Open Universal Arabic ASR Leaderboard bundelt zes testsets uit SADA, Common Voice 18.0, MASC (schoon en ruizig), MGB-2 en Casablanca, samen 46.757 clips en ruwweg zestig uur audio. De blogauteurs benadrukken dat zowel de taal van de instructie als de formulering bijdroegen aan de verbetering. Dat maakt dit meer dan een eigenaardigheid: een instructievolgend spraakmodel gedraagt zich als een taalmodel, en de taal van de opdracht stuurt de uitkomst.

Gevolgen en perspectieven

Voor ontwikkelaars betekent het dat promptsjablonen per taal getest moeten worden; één Engelse standaardprompt voor alle talen is een verborgen kwaliteitsverlies. Dat sluit aan bij bredere AI-ontwikkelingen die deze dagen langskomen: Mistral lanceert kleinere, snelle modellen, Murati's Thinking Machines presenteert een realtime stem- en videomodel, en Nvidia profiteert op de beurs. Spraakherkenning is geen aparte categorie meer maar onderdeel van multimodale taalmodellen waarin instructie en taal samenhangen. De aantekening blijft dat dit één blog is, met een eigen opzet en verschillende hardware in een deel van de vergelijking; onafhankelijke replicatie ontbreekt.

Conclusie

De les is bescheiden maar nuttig: bij meertalige spraakmodellen is de prompt geen ruis maar configuratie. Wie Arabisch transcribeert, doet er goed aan de instructie in het Arabisch te schrijven en dit per dataset te meten. Of het effect even groot is voor andere talen en modellen, blijft een open vraag voor vervolgonderzoek.

▶ YouTube

Nvidia Nemotron 3.5 Transcribe: voor Arabische spraakherkenning telt de taal van de prompt 2026

Bronnen:

 

huggingface.co ↗
