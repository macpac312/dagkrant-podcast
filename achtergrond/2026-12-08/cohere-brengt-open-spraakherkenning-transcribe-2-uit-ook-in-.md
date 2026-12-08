---
titel: "Cohere brengt open spraakherkenning Transcribe 2 uit, ook in 'nano'-versie"
url: https://simonwillison.net/2026/Dec/7/transcribe-2/
bron: aitech
kind: aitech
gegenereerd: 2026-12-08T05:34:37
---

© simonwillison.net

Cohere bracht Transcribe 2 uit: een volledig en een ‘nano’-model, beide onder Apache 2.0.

Het volledige model is 4,32 GB, het nano-model slechts 933 MB.

Simon Willison liet Claude Opus 5.5 een web-app voor live transcriptie bouwen, grotendeels via zijn telefoon.

Live transcriptie zit niet in de modellen, maar komt uit slimme aansturing: pauzes detecteren en herverwerken.

Open modellen voor spraak

Cohere heeft Transcribe 2 uitgebracht, een familie spraak-naar-tekstmodellen: een volledige versie en een kleine ‘nano’-variant. Beide staan onder de open Apache 2.0-licentie, wat commercieel gebruik en aanpassing toestaat. De modellen scoren goed op de OpenASR-ranglijst van Hugging Face. Het verschil tussen de twee is vooral grootte: het volledige model is 4,32 GB, het nano-model 933 MB. Dat kleinere model past op apparaten waar een model van vier gigabyte lastig is. Cohere draait zelf een live demo, maar Simon Willison bouwde er een eigen web-app voor, die opgenomen en geüploade audio tegen een of beide modellen kan testen.

Nano

Volledig

0,93

4,32

Opslaggrootte: nano is ruim vier keer kleiner.

Een project via de telefoon

Opvallend is hoe de app tot stand kwam. Willison las het nieuws op zijn telefoon en startte via Claude Code Remote Control een sessie op zijn MacBook Pro. Claude Opus 5.5 installeerde het model en zocht uit hoe het te draaien. Na enkele iteraties, bijna allemaal via de telefoon en met een voorbeeldweergave via Tailscale, werkte het. De beste functie is live transcriptie, die de modellen zelf niet ondersteunen. Claude bedacht een omweg: kleine pauzes detecteren en alles vanaf het begin tot die pauze verwerken, en het fragment steeds opnieuw verwerken tot een plafond van 20 seconden. De prijs is dat woorden achteraf wijzigen. Het voorbeeld in de bron: ‘ocean’ wordt ‘oceonography’ wanneer het langere fragment de eerste gok corrigeert.

Live transcriptie wordt niet direct door de modellen ondersteund, maar zit in hoe je ze aanstuurt. — parafrase van Simon Willison

Wat dit zegt over open AI en tooling

Het verhaal draait om twee ontwikkelingen. Ten eerste worden goede open spraakmodellen steeds kleiner en dus makkelijker lokaal te draaien, wat privacygevoelige toepassingen mogelijk maakt. Ten tweede kan een capabele AI-assistent een bruikbare interface bouwen, wat de drempel om modellen te testen verlaagt. Tegelijk blijft het gevaar van lokale AI-toepassingen dat ze schijnzekerheid geven: live tekst die achteraf wijzigt, is niet geschikt voor situaties waar elk woord moet kloppen. In dezelfde krant verschijnt een onderzoek waarin een derde van de klanten van een cyberbeveiliger een kritiek lek bleek te hebben, met een AI-hacktool. Open modellen en toegankelijke tooling werken voor goede en slechte doeleinden. Dat is geen argument tegen openheid, wel tegen naïviteit.

Conclusie

Transcribe 2 is vooral interessant omdat het formaat en de licentie samenkomen: klein genoeg voor eigen hardware, open genoeg voor eigen producten. Dat de live-modus uit een omweg komt in plaats van uit het model zelf, laat zien dat de volgende stap in spraak-AI minder in de modellen zit dan in wat ontwikkelaars eromheen bouwen.

▶ YouTube

Cohere brengt open spraakherkenning Transcribe 2 uit, ook in 'nano'-versie 2026

Bronnen:

 

simonwillison.net ↗
