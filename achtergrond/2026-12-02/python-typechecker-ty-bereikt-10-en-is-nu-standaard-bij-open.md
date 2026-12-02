---
titel: "Python-typechecker ty bereikt 1.0 en is nu standaard bij OpenAI"
url: https://simonwillison.net/2026/Dec/1/ty/
bron: aitech
kind: aitech
gegenereerd: 2026-12-02T05:37:56
---

Astral's typechecker ty bereikt versie 1.0 en wordt aanbevolen voor productie.

Bij OpenAI is ty de standaard voor vele miljoenen regels kritische Python-code.

De migratie gaf een mediane versnelling van 24 keer en 73 procent minder piekgeheugen.

Snelle tooling verschuift het debat van "typen of niet" naar "welke checker".

Een snelle checker wordt volwassen

Astral, het bedrijf achter de Python-tools uv en Ruff, heeft versie 1.0 van ty uitgebracht en raadt die nu aan voor productiegebruik, schrijft Simon Willison op 1 december 2026. Ty is bij OpenAI de standaard en de meest gebruikte typechecker, met dekking voor vele miljoenen regels kritische Python-code. De migratie leverde intern een mediane versnelling van 24 keer op en 73 procent minder piekgeheugen. Het zijn cijfers van OpenAI en Astral zelf, en een mediaan zegt niets over de uitschieters; maar de ordegrootte is veelzeggend. Een typecontrole die van minuten naar seconden gaat, verandert van een stap die je in de CI-pijplijn uitstelt in iets wat je bij elke toetsaanslag in de editor draait.

Waarom snelheid hier telt

Python is een dynamisch getypeerde taal, maar grote codebases ontkomen niet aan typeannotaties: ze maken refactoren veiliger en zijn bovendien steeds nuttiger voor AI-codeertools die code schrijven en controleren. Het knelpunt was tot nu toe snelheid en geheugen. Oudere checkers zijn zelf in Python geschreven en schalen slecht bij miljoenen regels; ty komt uit hetzelfde kamp als uv en Ruff, die hun reputatie op snelheid hebben opgebouwd. Dat OpenAI zijn kritische code eraan toevertrouwt, geeft de versie 1.0 meer gewicht dan een eigen aanbeveling. Daarbij komt dat een snelle checker feedback aan codeeragents mogelijk maakt: een agent die in seconden hoort dat zijn wijziging een type schendt, corrigeert zichzelf sneller.

ty is nu de standaard en meest gebruikte typechecker bij OpenAI.

Gevolgen en kanttekeningen

Voor ontwikkelaars buiten OpenAI geldt dat 1.0 een signaal van stabiliteit is: Astral belooft productiegeschiktheid, wat teams aanmoedigt hun CI om te zetten. Voor Nederlandse softwarebedrijven die veel Python gebruiken, bijvoorbeeld in data en machine learning, is het een argument om hun checkerkeuze te heroverwegen, vooral waar controles nu minuten duren. De kanttekening is dat de cijfers uit één organisatie komen, en dat frameworks buiten Django mogelijk meer aandacht vragen. Het blijft ook een afhankelijkheid van één commercieel bedrijf, zij het met open tooling.

Conclusie

De les is niet dat Rust Python verslaat, maar dat de gereedschapslaag onder AI-ontwikkeling snel verschuift. Wie code door modellen laat schrijven, heeft een goedkope, snelle scheidsrechter nodig, en ty is nu een serieuze kandidaat. Dat het bij OpenAI de standaard is, is de beste referentie, maar ook de reden om onafhankelijke metingen op eigen codebases af te wachten.

▶ YouTube

Python-typechecker ty bereikt 1.0 en is nu standaard bij OpenAI 2026

Bronnen:

 

simonwillison.net ↗
