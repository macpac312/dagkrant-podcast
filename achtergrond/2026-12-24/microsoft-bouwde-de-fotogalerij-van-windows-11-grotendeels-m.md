---
titel: "Microsoft bouwde de fotogalerij van Windows 11 grotendeels met AI-agents"
url: https://www.windowslatest.com/2026/12/24/microsoft-used-claude-to-rebuild-a-built-in-windows-11-app-as-a-web-app-not-native-winui-and-part-of-its-code-is-called-vibephotos/
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-24T05:28:47
---

© windowslatest.com

Microsoft zegt dat agents vooral de voorkant van de nieuwe galerij schreven.

Het project begon in Claude Code en verschoof in mei naar GitHub Copilot.

Agents brachten herstelde fouten terug; mensen moesten kennis vastleggen en goedkeuren.

De galerij is een webapp, terwijl de foto-editor juist native werd.

Een Windows-app als proefterrein

Toen Satya Nadella in april 2025 zei dat twintig tot dertig procent van de code bij Microsoft door AI werd geschreven, klonk dat voor velen als marketing. Nu is er een concreet voorbeeld. Microsoft erkent in een blog dat de voorkant van de galerij in de Foto's-app van Windows 11 voornamelijk door AI-agents is geschreven. Het team begon in Claude Code en ging in mei over op GitHub Copilot, met modellen van Anthropic en OpenAI. De bestaande gegevenslaag bleef staan; herbouwd werd wat gebruikers zien en aanraken. Onderzoeksjournalist Mayank Parmar van Windows Latest trof in de C++-code bovendien de naam VibePhotos aan.

Snel, maar niet vanzelf

De versnelling is opvallend. Eind 2024 moest volgens Microsoft een engineer de agent bij elke stap leiden en mislukten grote taken. Begin 2026 stond een versie van Foto's klaar op basis van de webapp van OneDrive, toen het team tijdens een hackathon in maart besloot opnieuw te beginnen. Binnen een week draaide er een werkende app. Tegelijk toont het verslag de grenzen: functies werden tijdelijk geschrapt om aan prestaties en betrouwbaarheid te werken. ‘Een keer de code herstellen was niet genoeg’, schreef het team; ook wat de volgende agent moet weten, moest op papier.

Commits na vijf weken

1.021

SQL-bestanden in de app

72

Teruggevonden commentaren

179

Cijfers uit Microsofts blog en Windows Latest.

‘We begonnen in Claude Code en gingen in mei over op GitHub Copilot’, schrijven de Microsoft-managers over hun eigen werkwijze.

Wat dit zegt over software maken

Dat Microsoft voor een eigen Windows-onderdeel webtechniek kiest, steekt bij liefhebbers van native apps. Of AI die keuze stuurde, is niet vastgesteld, en Windows Latest wijst op de ironie dat Microsoft in mei juist een WinUI-plugin voor AI-assistenten uitbracht. Voor de sector is het belangrijker dat het werk verschuift: minder typen, meer instructies, controle en vastgelegde kennis. Elders in deze krant beschrijft xAI iets vergelijkbaars met zeven agentprojecten en twee mensen. Voor gebruikers telt uiteindelijk maar één ding: of de app sneller en betrouwbaarder is, en dat is uit een blog niet af te lezen.

Wat er onder de motorkap zit

Windows Latest ging de app zelf na. De galerij blijkt te draaien in WebView2, tekent het fotoraster met WebGL en bestaat uit losse HTML-pagina's voor Galerij, Albums en Personen. Microsoft zegt dat de kern geen UI-framework gebruikt, op enkele gedeelde onderdelen na. In de SQL-bestanden vond de onderzoeker commentaar als de waarschuwing om een blok niet te hergebruiken voor het algemene mapfilter. Zulke regels zijn precies het soort kennis dat een volgende agent nodig heeft. Een kleine maar veelzeggende aanwijzing: documentatie is niet langer alleen voor collega's, maar ook voor de machine die hun werk overneemt.

Conclusie

Dit is geen bewijs dat agents zelfstandig software bouwen, wel dat ze de productie van code goedkoop maken. De dure kant verhuist naar geheugen en toezicht: weten wat niet opnieuw stuk mag. Wie dat verwaarloost, krijgt snel veel code en langzaam een goed product.

▶ YouTube

Microsoft bouwde de fotogalerij van Windows 11 grotendeels met AI-agents 2026

Bronnen:

 

windowslatest.com ↗
