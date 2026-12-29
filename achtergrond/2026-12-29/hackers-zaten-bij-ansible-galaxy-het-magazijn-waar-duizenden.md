---
titel: "Hackers zaten bij Ansible Galaxy, het magazijn waar duizenden bedrijven code vandaan halen"
url: https://lava.security/blog/ansible-galaxy-compromise
bron: aitech
kind: aitech
gegenereerd: 2026-12-29T05:26:08
---

© lava.security

Aanvaller drong via een onbekend lek binnen bij Ansible Galaxy.

Lava ontdekte het op 26 december; de inbraak was op 7 december.

Galaxy is offline; besmette pakketten zijn niet vastgesteld.

Gebruikers moeten downloads sinds 7 december controleren.

Een magazijn met de sleutels van het datacenter

Ansible is een opensourceprogramma waarmee bedrijven servers, netwerken, opslag en cloudomgevingen automatisch beheren. Ansible Galaxy is het openbare magazijn waar ontwikkelaars die kant-en-klare code delen, met duizenden pakketten die samen honderden miljoenen keren zijn gedownload. Beveiligingsbedrijf Lava meldt dat een aanvaller de productieomgeving van het magazijn heeft binnengedrongen via een zerodaylek, een fout die nog niemand kende. Eigenaar Red Hat heeft de melding bevestigd en onderzoekt de zaak. Lava houdt technische details voorlopig achter zolang die afstemming loopt. Of er daadwerkelijk besmette code is verspreid, is nog niet vastgesteld.

Waarom dit zo gevaarlijk kan zijn

Automatiseringscode draait met de hoogste rechten in een organisatie. Eén werkstroom kan duizenden servers, netwerkapparaten en opslagsystemen tegelijk wijzigen. Een vervalst pakket erft diezelfde macht. Dat maakt een aanval op een register veel aantrekkelijker dan een aanval op één bedrijf: de aanvaller laat de slachtoffers het vergif zelf ophalen. Vastpinnen op een versienummer helpt niet vanzelf, omdat dezelfde versie uit een aangetast register andere inhoud kan hebben. Lava vermoedt dat de snelheid van de aanval op gebruik van AI kan wijzen, maar dat is een mogelijkheid, geen bewezen feit. Ook downloads via mirrors, caches en bouwstraten tellen mee.

Versievastzetten alleen garandeert niet dat de code uit een aangetast register dezelfde is die ooit is beoordeeld en goedgekeurd.

Wat bedrijven nu moeten doen

Het advies is concreet: zoek alles wat sinds 7 december is opgehaald en bewaar logbestanden en archieven. Vergelijk de bewaarde bestanden, niet een nieuwe download, want die toont alleen wat Galaxy nu aanbiedt. Klopt een controlegetal niet en is dat niet te verklaren, ga er dan van uit dat de systemen zijn aangetast en vervang de wachtwoorden en sleutels waar de automatisering bij kon. Lava biedt een eigen scanner aan, Ansible Check, die de integriteitscontrole niet vervangt; het bedrijf heeft daarmee ook een commercieel belang. Voor Europese organisaties met geautomatiseerd beheer is dit een test van hun eigen administratie: weten ze wat er draait?

Conclusie

Dit incident is ernstig zolang onbekend blijft wat de aanvaller heeft gedaan. Negentien dagen is lang voor een plek waar zoveel automatisering op leunt. De les is niet om open source te wantrouwen, maar om eigen goedgekeurde kopieën met vingerafdrukken te bewaren. Wie dat niet deed, kan nu weinig bewijzen en moet op veilig spelen.

▶ YouTube

Ansible-community bevestigt beveiligingsincident achter storing Galaxy

Bronnen:

 

lava.security ↗
