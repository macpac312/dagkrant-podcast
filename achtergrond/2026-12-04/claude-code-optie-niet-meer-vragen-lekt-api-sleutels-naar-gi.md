---
titel: "Claude Code-optie ‘niet meer vragen’ lekt API-sleutels naar GitHub"
url: https://www.infoq.cn/article/OequZ00OwqBQwNlcaJgz
bron: tech
kind: tech
gegenereerd: 2026-12-04T05:36:27
---

Claude Code slaat met "Don't Ask Again" goedgekeurde commando's op in settings.local.json, inclusief ingebedde sleutels.

Apiiro vond ruim 2.200 gelekte geheimen, verspreid over 63 organisaties.

Gangbare scanners missen veel lekken omdat de sleutel in shell-tekst staat.

De oplossing is simpel (ignore, roteren, omgevingsvariabelen), maar vraagt discipline.

Een gemaksfunctie met een bijwerking

Beveiligingsbedrijf Apiiro ontdekte dat Claude Code via de functie 'Don't Ask Again' sleutels laat wegsijpelen naar publieke repositories. Als een ontwikkelaar een shell-opdracht goedkeurt met 'Yes, and don't ask again', schrijft Claude Code die opdracht weg als permanente permissieregel in .claude/settings.local.json. Zit er een sleutel in het commando, dan staat die dus ook in het bestand. Apiiro vond 1.122 sleutels in dat bestand en nog eens 1.160 in de git-geschiedenis, in bewust gedeelde settings.json-bestanden en in chatlogs van agents. Samen zijn dat meer dan 2.200 geheimen bij 63 organisaties, waaronder cloud-API-sleutels, productiewachtwoorden, toegangstokens en npm-tokens.

Waar het misgaat

Het ontwerp is op zichzelf goed bedoeld. Claude Code zet het bestand op de globale git-ignore van de ontwikkelaar, wat het gewone geval dekt. De gaten zitten in de uitzonderingen: een map die later aan de repo wordt toegevoegd, een clone op een andere machine, of een bestand dat al door iemand anders is gecommit. De regel komt dan nooit in de .gitignore van het project. Volgens de onderzoekers legde Claude Code het bestand in sommige gevallen zelfs zelf vast in een commit. Daar komt een tweede probleem bij: gangbare scanners als Gitleaks en TruffleHog markeren niet alles, omdat de sleutel in de tekst van een shell-commando zit en niet in een herkenbaar formaat. Het patroon van een wachtwoord in een commando duikt overal op waar een agent noteert wat hij uitvoerde: gesprekslogs, geheugenbestanden en overdrachtsnotities.

Voor malware is het bestand een inventaris van welke systemen een ontwikkelaar kan bereiken, en van de sleutels om ze te openen, op een voorspelbaar pad.

De schaal en de reactie

GitGuardian bevestigde het beeld met een eigen meting: in .claude/settings.local.json-bestanden in publieke GitHub-repo's van Claude Code vond het 31.088 sleutels, waarvan 5.343 nog geldig waren bij detectie, plus 613 in Docker Hub-images. Dat zijn andere cijfers dan die van Apiiro, omdat de methode en het zoekgebied verschillen, maar de richting is dezelfde. GitGuardian waarschuwde eerder al dat Cursor, Claude Code en GitHub Copilot credentials verspreiden over configuratiebestanden, logs en shell-geschiedenis. Een Reddit-gebruiker trok een radicale conclusie: hij zet geen AI-bestanden meer in zijn repo's en bouwt zijn geheugen via MCP-diensten. De les is minder drastisch: dit is een versie van een oud probleem, sleutels in code, in een nieuw jasje waarin de agent meeschrijft.

Conclusie

Een gemaksfunctie die permissies onthoudt, is alleen veilig als wat ze onthoudt veilig is. De verantwoordelijkheid is gedeeld: de leverancier moet voorkomen dat een sleutel ooit in een permanente regel belandt, en ontwikkelaars moeten ophouden geheimen in commando's te typen. Zolang scanners alleen op bekende formaten zoeken, blijft het gat open. De minimale handeling, ignore, roteren en omgevingsvariabelen, kost een middag en voorkomt een jaar schade.

▶ YouTube

Claude Code-optie ‘niet meer vragen’ lekt API-sleutels naar GitHub 2026

Bronnen:

 

infoq.cn ↗

 • 

note.com ↗
