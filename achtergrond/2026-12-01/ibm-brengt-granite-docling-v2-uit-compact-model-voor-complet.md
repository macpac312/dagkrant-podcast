---
titel: "IBM brengt Granite Docling V2 uit: compact model voor complete documentconversie"
url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
bron: aitech
kind: aitech
gegenereerd: 2026-12-01T05:36:56
---

© huggingface.co

IBM brengt Granite Docling V2 uit: twee compacte open modellen, 500M en 2B.

Eén stap van pdf of scan naar gestructureerd document met tabellen en opmaak.

Uitvoer in het open DocLang-formaat, omzetbaar naar Markdown, HTML of JSON.

Apache 2.0-licentie en lokaal te draaien.

Waarom documentconversie een eigen probleem is

Wie een pdf wil laten lezen door een taalmodel, merkt snel dat tekst eruit trekken niet genoeg is. Tabellen verliezen hun kolommen, formules worden brij, de leesvolgorde gaat door elkaar. IBM presenteert op de Hugging Face-blog Granite Docling V2, een familie compacte vision-language-modellen die een pagina in één stap omzetten in een volledig gestructureerd document, met elk element op zijn plek. Het is de opvolger van SmolDocling en Granite Docling 258M. De boodschap: één klein model dat de hele pagina leest, en dat nu nauwkeuriger is.

Twee modellen, één afweging

IBM levert twee open modellen. Het 2B-model is het nauwkeurigst, het 500M-model geeft volgens het blog bijna dezelfde nauwkeurigheid bij veel hogere snelheid en is ook sneller dan Granite Docling 258M. Over tien benchmarks voor documentconversie claimt IBM met de combinatie de grens tussen nauwkeurigheid en snelheid te leggen. Daarnaast zijn er Flash-varianten van beide modellen die dezelfde nauwkeurigheid sneller leveren, beschikbaar in Docling voor IBM watsonx. Let op dat het hier om benchmarkclaims van de maker gaat; onafhankelijke vergelijkingen ontbreken in de bron.

Model

Parameters

Profiel

Granite Docling V2 2B

2 mrd

nauwkeurigst

Granite Docling V2 500M

500 mln

snel, bijna even goed

Granite Docling 258M

258 mln

voorganger

Bron: Hugging Face-blog van IBM.

Elke kop, alinea, tabel, formule en afbeelding behoudt zijn type, zijn plek op de pagina en zijn plaats in de leesvolgorde.

Open format, open licentie

Strategisch interessant is DocLang, een open formaat dat is ontwikkeld door een werkgroep die IBM samen met NVIDIA, Red Hat, ABBYY en HumanSignal oprichtte onder LF AI & Data. Een open formaat betekent dat uitvoer niet vastzit aan één leverancier, en dat tools zoals Docling het kunnen omzetten naar Markdown, HTML of JSON. De modellen staan bovendien onder de Apache 2.0-licentie en draaien met Hugging Face Transformers, vLLM, MLX-VLM op Apple-silicon en Docling. Voor organisaties die gevoelige documenten niet naar de cloud willen sturen, is de lokale route het belangrijkste argument; de bron noemt dat de modellen klein genoeg zijn om lokaal te draaien.

Conclusie

Documentconversie is het onaantrekkelijke maar noodzakelijke werk onder bijna elke AI-toepassing op bedrijfsdata: zoeken, RAG, agenten. Een compact, open model dat de structuur van een pagina behoudt, verlaagt de drempel voor wie dat zelf wil doen. De echte test is niet de benchmark maar de rommelige scan in je eigen archief. Wie wil weten of het werkt, kan het nu zelf uitproberen in de playground; dat is de eerlijkste manier om de claims te toetsen.

▶ YouTube

IBM brengt Granite Docling V2 uit: compact model voor complete documentconversie 2026

Bronnen:

 

huggingface.co ↗
