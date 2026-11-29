---
titel: "Anthropic lanceert Claude Ship: agents die code reviewen, verbeteren en goedkeuren"
url: https://cyberpress.org/anthropic-launches-claude-ship-ai-agents/
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-11-29T05:39:41
---

Claude Ship (bèta) laat Claude Code pull requests openen, reviewen, repareren en goedkeuren.

Je start het met /ship; beheerders op Team en Enterprise kunnen het repository-breed aanzetten.

Goedkeuring is niet mergen: bestaande rechten en branch-regels beslissen wat erin komt.

De beleidssyntax is niet gepubliceerd; beveiligers moeten de grenzen zelf toetsen.

Van assistent naar agent

Anthropic heeft Claude Ship in bèta geïntroduceerd. Daarmee gaat Claude Code van interactieve programmeerhulp naar een agent die pull requests reviewt, feedback verwerkt en wijzigingen goedkeurt voor zover het beleid van een organisatie dat toestaat. De aankondiging via het ClaudeDevs-account richt zich op het werk tussen het schrijven van code en het geaccepteerd krijgen ervan. Anthropic zegt dat ontwikkelaars code even snel moeten kunnen opleveren als ze die schrijven, met behoud van repository-rechten en branch-regels. Je gebruikt het door Claude Code te updaten en /ship te draaien, via de opdrachtregel en de desktopapp. Op Team en Enterprise kunnen beheerders het voor een hele repository inschakelen, zodat teams niet per ontwikkelaar hoeven te starten.

Goedkeuren is geen mergen

Het meest betekenisvolle onderscheid is dat tussen goedkeuring en merge. Anthropic benadrukt dat bestaande permissies en branch-regels bepalen wat daadwerkelijk wordt samengevoegd, dus Claudes ‘ja’ is geen vrijbrief. Het goedkeuringsbeleid staat in de repository, vergeleken met een slimmere CODEOWNERS. Tegelijk publiceert de aankondiging geen syntax, bestandsnaam of matchingvoorwaarden, zoals het bronstuk benadrukt. Beheerders kunnen dus nauwelijks afleiden hoe afdwinging werkt bij gevoelige bestanden of uitzonderingsroutes. Daar komt een oud probleem bij: wie pull-requestinhoud ongecontroleerd verwerkt in workflows, geeft aanvallers een route naar uitvoerbare invoer. Onderzoek naar cross-workflow privilege escalation laat zien hoe vertrouwensgrenzen in CI/CD kunnen falen. Dat is context en geen aanwijzing voor een zwakte in Claude Ship, maar het geeft de plekken aan waar een geautomatiseerde reviewer extra zorgvuldig moet zijn.

De goedkeuring is geen onbeperkte merge-bevoegdheid: bestaande permissies en branch-regels bepalen wat uiteindelijk mergt. — Anthropic, samengevat door Cyberpress

Wat dit voor teams en de sector betekent

Voor ontwikkelteams is de belofte tijdwinst: de reviewachterstand is vaak de rem op doorlooptijd. Het risico is dat een lus waarin een model code schrijft, reviewt en goedkeurt, zijn eigen blinde vlekken versterkt. Dat sluit aan bij het bericht dat insiders bij OpenAI en Anthropic zich zorgen maken over het controleren van steeds capabelere modellen, en bij de Britse AISI die vond dat veiligheidstests van monitors minder zeggen dan gedacht. Naast de desktop-artifacts die dezelfde week verschenen laat Ship zien dat Anthropic Claude steeds meer rechten laat uitoefenen op systemen van gebruikers. Wie het inzet, doet er goed aan menselijke goedkeuring te behouden voor beschermde paden en de feitelijke merge-rechten strak in te richten.

Conclusie

Claude Ship is minder een revolutie in code schrijven dan in wie het laatste woord heeft. De techniek is de makkelijke helft; de moeilijke helft is beleid: wat mag een agent goedkeuren, en wat blijft mensenwerk? Zolang Anthropic de syntax en de uitzonderingen niet openbaar maakt, is voorzichtig inzetten op beperkte repositories de verstandige route.

▶ YouTube

Anthropic lanceert Claude Ship: agents die code reviewen, verbeteren en goedkeuren 2026

Bronnen:

 

cyberpress.org ↗
