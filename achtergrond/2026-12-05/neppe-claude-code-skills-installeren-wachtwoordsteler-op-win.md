---
titel: "Neppe Claude Code-skills installeren wachtwoordsteler op Windows"
url: https://www.notebookcheck.nl/Neppe-Claude-Code-skills-installeren-een-wachtwoordsteler-voor-Windows.1462734.0.html
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-05T05:38:55
---

© notebookcheck.nl

De TrojanPony-campagne publiceert sinds juli nepversies van populaire skills en plug-ins op GitHub.

Wie ze installeert op Windows krijgt de MopsStealer-trojan, die inloggegevens steelt.

Een nepkopie stond na drie meldingen en drie groene scans nog op skills.sh.

Een groene scanuitslag is geen bewijs; de herkomst van een skill moet zelf worden gecontroleerd.

Een campagne op schaal

Beveiligingsbedrijf AIR meldde op 26 november dat een campagne die het TrojanPony noemt, sinds juli nepversies van populaire skills en plug-ins op GitHub publiceert onder het mom van 'verbeterde' kopieën, meldt Notebookcheck. Op die datum telde AIR 413 forks en in totaal 487 getroffen repository's, waaronder gekaapte projecten van echte ontwikkelaars en zelfs een nep-pc-versie van GTA VI. De originelen zijn volgens AIR niet getroffen: het zijn alleen de kopieën die de schadelijke lading bevatten, terwijl ze verder hetzelfde werken. Dat laatste maakt de campagne effectief. Wie de skill gebruikt, merkt niets bijzonders, en wie de bron niet vergelijkt met het origineel, ziet geen verschil. Het account van de aanvaller is verwijderd, maar de kopieën staan nog online.

Waarom de scanners faalden

Het opvallendste detail is de rol van skills.sh. De nepkopie van ponytail stond er op 29 november nog, met een installatiecommando en de uitslag PASS van Gen Agent Trust Hub, Socket en Snyk. Het bericht noemt drie keer melden, waarna de kopie er nog stond. In juni toonden onderzoekers van Trail of Bits al aan dat de toen ingebouwde scanners met gangbare trucs binnen een uur te omzeilen waren. Het patroon is bekend uit app-winkels en pakketbeheerders, maar met skills komt er een lastige factor bij: een skill is deels tekst en deels code, en het onderscheid tussen een bruikbare instructie en een schadelijke is minder helder dan bij gewone software. Tegelijk gebruikt de aanvaller een slimme omweg: omdat het uitvoerbare bestand een echt ondertekend Notepad++-programma is, valt het niet op bij handtekeningcontroles.

Een positieve uitslag betekent alleen dat de scanner niets heeft gevonden.

Wat gebruikers en beheerders moeten doen

Windows-gebruikers lopen risico als ze een kopie van een van de genoemde skills hebben geïnstalleerd in plaats van de versie van de oorspronkelijke maker. AIR noemt concrete signalen: een .exe-bestand naast gup.xml en libcurl.dll, bijvoorbeeld in ~/.claude/skills of ~/.claude/plugins, een RuntimeBroker.exe in C:\ProgramData\Windows\Microsoft (het echte bestand staat in System32) en een Defender-melding voor Trojan:Win64/DLLHijack.M. Wie dit aantreft, moet er rekening mee houden dat inloggegevens zijn buitgemaakt en wachtwoorden en sessies moeten vervangen. Voor bedrijven is dit een argument om een lijst van toegestane skills te hanteren en niets te installeren zonder de maker en repository te controleren. Het past bij de bredere ontwikkeling dat ook Claude Code nu plugins direct vanaf GitHub installeert: minder tussenlagen betekent meer eigen verantwoordelijkheid.

Conclusie

TrojanPony laat zien dat het vertrouwen in AI-tooling het zwakste punt is: de aanval raakt niet het model maar de mens die een skill kiest. Scanners helpen maar bewijzen geen veiligheid, zoals de drie groene uitslagen op een nepkopie laten zien. Wie skills gebruikt, moet behandelen als software van onbekende herkomst: controleer de maker, vergelijk met het origineel en beperk wat een skill mag doen. Catalogi moeten sneller reageren op meldingen dan drie keer.

▶ YouTube

How to Create Claude Code Skills on Windows 11 (2026)

Bronnen:

 

notebookcheck.nl ↗
