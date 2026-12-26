---
titel: "FlashCUA laat een open AI-model een computer bedienen, twee keer zo snel als OpenAI"
url: https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/
bron: aitech
kind: aitech
gegenereerd: 2026-12-26T05:30:43
---

© the-decoder.com

Carnegie Mellon geeft FlashCUA vrij, open software voor computerbediening.

Qwen4-35B reageert in ongeveer 100 milliseconden per stap.

Het haalt 75,8 procent van de taken, Skydive 87,6 procent.

De makers raden productiegebruik nog af.

Snelheid als verkoopargument

Onderzoekers van Carnegie Mellon University hebben FlashCUA vrijgegeven, een systeem waarmee gangbare open beeld-taalmodellen een computer in real time bedienen, zonder speciale training. Het model Qwen4-35B-A3B antwoordt in ongeveer 100 milliseconden per stap op één Nvidia B300-chip. Volgens de makers is dat ruwweg twee keer zo snel als Skydive, de nieuwe computeragent van OpenAI. De prijs is precisie: op de test OSWorld-50 haalt de combinatie 75,8 procent, tegenover 87,6 procent voor Skydive in de standaardstand. Deepseek-V4.1-Flash evenaart de score van Skydive, maar heeft vier van die chips nodig. De code staat op GitHub onder de Apache 2.0-licentie.

Sneller dan het besturingssysteem

Opvallend is welk probleem de snelheid oplevert. De modellen zijn niet gewend aan dit tempo. Ze zien vertragingen van het besturingssysteem aan voor fouten, herhalen opdrachten of typen te vroeg. Instructies vooraf kunnen niet elke uitzondering afdekken, en modellen schrijven vaak lange denkketens in plaats van direct te handelen. Daarom raden de onderzoekers productiegebruik zonder verdere gespecialiseerde training af. Daarbij komt de rekening: het systeem is, in hun woorden, duur om te draaien. Een open model op een dure datacenterchip is dus vooralsnog iets voor onderzoekers en bedrijven met eigen hardware, niet voor de gewone laptop.

"Is expensive to run, obviously." (The Decoder over het systeem)

Waarom dit toch telt

Computergebruik geldt als de stap van een chatbot naar een assistent die zelf klikt en typt. Tot nu toe is wachten een van de ergernissen. Als open software de reactietijd halveert, wordt het aantrekkelijker om het zelf te hosten, met meer controle over gegevens. Maar de afstand van bijna twaalf procentpunten betekent dat er vaker iets misgaat. In dezelfde krant laat een DeepMind-test zien dat agents ook bij gewone kantoorklussen nog vaak struikelen.

Conclusie

FlashCUA bewijst dat slim ontwerp veel snelheid kan winnen zonder nieuw model. Betrouwbaarheid win je daarmee niet. Voorlopig is dit een interessant bouwblok, geen kant-en-klare werknemer: een snelle klik op de verkeerde knop is nog altijd een fout.

▶ YouTube

FlashCUA laat een open AI-model een computer bedienen, twee keer zo snel als OpenAI 2026

Bronnen:

 

the-decoder.com ↗
