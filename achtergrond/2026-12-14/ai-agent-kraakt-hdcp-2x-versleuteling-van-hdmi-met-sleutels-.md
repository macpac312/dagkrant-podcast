---
titel: "AI-agent kraakt HDCP 2.x-versleuteling van HDMI met sleutels uit 303 monitoren"
url: https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/
bron: aitech
kind: aitech
gegenereerd: 2026-12-14T05:37:13
---

© mlq.ai

Een AI-agent haalde 12 private HDCP-sleutels uit 814 firmware-images van 303 monitormodellen.

De gedeelde LC128-sleutel zat in 627 firmwarebestanden.

Een door AI gebouwde FPGA-ontvanger decodeerde 4K Netflix en Blender-video.

De revocatielijst van DCP bevat nul items: intrekken zou legitieme monitoren afsluiten.

Hoe een nieuwsgierige vraag een kopieerbeveiliging blootlegde

Xusheng Li van Vector 35 begon met een bescheiden vraag: sturen desktopmonitoren, net als smart-tv's, informatie door over wat er op het scherm staat? Hij gebruikte ChatGPT om dat te onderzoeken en stuitte op een blootgestelde HDCP-ontvangersleutel. Daarna liet hij zijn AI-agent 814 openbare firmware-images van 303 monitormodellen doorzoeken. Dat leverde twaalf private sleutels op, en later bleek de gedeelde 16-byte LC128-globale geheime sleutel in 627 firmwarebestanden te zitten. Het gaat om merken als Samsung, LG en Asus. HDCP 2.x is de kopieerbeveiliging die HDMI-signalen versleutelt zodat beschermde video niet zomaar kan worden opgenomen; wie de sleutels heeft, kan die versleuteling omzeilen. Wat dit bijzonder maakt, is niet alleen dat de sleutels lagen te wachten in publiek gedownloade firmware, maar dat een agent het zoekwerk grotendeels zelfstandig deed.

Een revocatiedilemma voor de industrie

Li meldde het lek aan de betrokken fabrikanten en aan Digital Content Protection (DCP), dat HDCP licentieert en tot 1 miljoen dollar schade kan eisen van licentiehouders die sleutels laten uitlekken. Pixio bevestigde het probleem en haalde zijn firmware-downloads offline. Li hield de ruwe sleutels achter. DCP kan gecompromitteerde ontvanger-ID's op een zwarte lijst zetten, maar de gepubliceerde HDCP 2.x-revocatielijst bevat momenteel nul items. Het intrekken van gedeelde sleutels kan legitieme eigenaars van tot 303 monitormodellen afsluiten van legale 4K-weergave. Dat is een bekend dilemma bij kopieerbeveiliging: de maatregel die het lek dicht, treft eerst de onschuldige klant. De zaak wordt bovendien een casus over bedrijfsverantwoordelijkheid, omdat fabrikanten sleutels in openbare firmware bleken te verwerken.

5.5

OnePlus root

24

FPGA-bouw

Uren: OnePlus rooten ca. 5,5; FPGA-ontvanger bouwen meer dan 24.

Wat het zegt over AI en beveiliging

Het verhaal is geen klassieke hack, maar een opschaling van speurwerk: wat een menselijke onderzoeker dagen kost, deed een agent in enkele uren tot dagen. MLQ.ai baseert zich op onderzoek dat op het Binary Ninja-blog is gepubliceerd en meldt dat het bericht op Hacker News bijna 500 punten kreeg. Opvallend is dat de agent niet alleen zocht, maar ook zelf de hardware-ontvanger bouwde. Beveiligingsarchitecten kunnen er niet langer op rekenen dat geheimen in openbare bestanden onopgemerkt blijven omdat niemand de tijd heeft ze door te nemen. Voor consumenten is het gevolg indirect: als sleutels worden ingetrokken, verliezen zij mogelijk functies; blijven ze zitten, dan blijft de bescherming zwak.

Conclusie

Het lek laat zien dat een kopieerbeveiliging die op geheime sleutels in miljoenen apparaten steunt, even sterk is als de zwakste firmware. De ware prijs van de AI-agent is niet het kraken zelf, maar dat de kosten van zoeken instortten. Intrekken is eerlijk maar pijnlijk; niets doen is makkelijk maar ongeloofwaardig. DCP en de fabrikanten moeten kiezen, en de volgende lek-ontdekker hoeft geen team meer te zijn.

▶ YouTube

AI-agent kraakt HDCP 2.x-versleuteling van HDMI met sleutels uit 303 monitoren 2026

Bronnen:

 

mlq.ai ↗
