---
titel: "Nachtelijke claude -p stopt bij limiet: zo vind en hervat je de run"
url: https://note.com/fair_bonobo9598/n/n4f4771ad1170?hl=en
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-07T05:36:25
---

© note.com

Een geplande claude -p-run kan ’s nachts stoppen met ‘You’ve hit your session limit’.

In een chatvenster hervat Claude zelf na de reset, maar claude -p wacht volgens meldingen niet.

Er zijn twee limieten, 5-uurs en wekelijks, gedeeld door chat en Claude Code.

Bouw het hervatten in het startscript, niet in het model.

Het probleem: een run die stopt zonder te wachten

Wie een nachtelijke taak met 

claude -p

 laat draaien en ’s ochtends het logbestand opent, ziet soms als laatste regel: ‘You’ve hit your session limit · resets …’. In een interactief chatvenster gaat het gesprek na de reset vanzelf door, maar volgens gebruikersmeldingen eindigt een claude -p-run gewoon, zonder te wachten. Een ontwikkelaar beschrijft op note.com hoe je zo’n gestopte run herkent, wanneer je opnieuw probeert en hoe je verder gaat waar de run ophield. Hij onderscheidt drie soorten informatie: wat hij zelf probeerde op Windows 11 met Claude Code 2.1.303, wat hij vond in officiële documentatie, en zijn eigen oordeel. Eerlijk meldt hij dat geen van zijn twee proefruns daadwerkelijk tegen een limiet aanliep; het limietgedrag komt uit documentatie en gebruikersrapporten. Zijn advies is dat het veiliger is om de vervolgactie aan de kant van het startscript in te richten.

De regels van de limiet

Het Claude Help Center maakt onderscheid tussen een 5-uurslimiet en een wekelijkse limiet. Pro en Max hebben beide, de Ultra-plan heeft een wekelijkse limiet en geverifieerde Ultra-accounts hebben geen 5-uurslimiet. De limieten worden gedeeld door Claude en Claude Code: al het gebruik van beide telt voor hetzelfde tegoed. De officiële foutlijst noemt vier situaties. Claude Code doet geen verdere verzoeken tot het getoonde resetmoment, de 5-uurs en wekelijkse limiet gelden voor alle modellen, dus wisselen helpt niet, Opus- en Sonnet-limieten gelden alleen voor hun modelfamilie, en gebruik wordt tegelijk op beide limieten geboekt. Wie in één keer een grote taak draait, kan zo de weekruimte uitputten voordat het 5-uursvenster reset. Dat verklaart waarom nachtelijke batchwerk zo gevoelig is: het is groot, het loopt onbeheerd en het deelt tegoed met je dagelijkse chat.

Veiliger is het om het vervolg aan de kant van het startscript in te richten, niet te rekenen op automatisch hervatten.

Wat dit betekent voor geplande workflows

Het onderwerp raakt aan een groter debat over AI-kosten en -capaciteit. Microsoft claimt dat Copilot Fusion tot 67 procent goedkoper per taak is dan Claude Code, met $4,13 per taak in de Coding Agent Index, en het gratis open model Qwen4 evenaart Sonnet 5.5 op een boekhoudtest tegen een fractie van de kosten. Een ontwikkelaar ontdekte bovendien dat Claude eigen tokens gebruikt voor bugrapporten aan Anthropic. Voor wie abonnementen inzet als batchcapaciteit speelt dat telkens mee: tegoed is schaars, gedeeld en niet altijd zichtbaar. Tegelijk bewegen klanten richting eigen omgevingen, nu Claude via AWS AI Factories on-premises komt. De waarschuwing van de auteur blijft staan: lees limietgedrag niet in als gegarandeerd, want zijn eigen proefruns raakten de limiet niet.

Conclusie

Een geplande claude -p-run is een proces zonder toezicht, en dus moet het zelf met een einde omgaan. Wie de laatste logregel controleert, het resetmoment respecteert en werk herhaalbaar maakt, verandert een nachtelijke mislukking in een vertraging. Het advies is concreet: ga niet uit van doorlopen, bouw de wachtlus in je script en houd je tegoed in de gaten, zeker als chat en batch hetzelfde potje delen.

▶ YouTube

Claude Gebruikslimieten: Hoe je ze nooit meer bereikt (2026)

Bronnen:

 

note.com ↗
