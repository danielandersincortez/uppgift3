# Bilddokumentation – ActiveZone

Kontrollerad 3 november 2026. Ansvarig för rapporten: Daniel Andersin Cortez.

## Filer och användning

| Fil | Format och viewBox | Filstorlek | Placering |
| --- | --- | --- | --- |
| images/traning-desktop.svg | SVG, 1200 × 1020 | 2 747 byte | Standardbild i startsidans picture |
| images/traning-mobil.svg | SVG, 700 × 760 | 2 747 byte | Startsidan, till och med 599 px |
| images/favicon.svg | SVG, 64 × 64 | 199 byte | Sidikon på verksamhetssidorna |

Filerna är kodskapade för webbplatsen. Inga externa fotografier används. Någon extern bildkälla, separat upphovsperson eller extern licens har inte registrerats. Något separat licensbesked för illustrationerna ingår inte i projektet.

## Bearbetning och export

Ingen manuell redigering i ett bildprogram är dokumenterad. Det finns därför inget genomförandedatum, ingen programversion, ingen inställningslogg eller något före/efterunderlag från sådan redigering. Originalen i leveransen är de kodskapade SVG-filerna själva. ViewBox anger en koordinatyta, inte rasterupplösning; någon JPEG-kvalitet är inte tillämplig på dessa filer.

Mobilfilen har en annan komposition med närmare utsnitt och förskjuten person. Desktopfilen ger mer plats åt gymmiljön. Skillnaden har skapats i koden. Picture väljer mobilfil vid en mediefråga på högst 599 px och desktopfil som standard. Alt-texten finns på bildens img-element i index.html. Lokala webbläsarkontroller verifierar bildval och inläsning.

## Slutsats

Kravet på separata responsiva bildversioner har tekniskt underlag. Kravet på verklig bildredigering är inte uppfyllt genom kodskapade illustrationer. Tomma arbetsfält har ersatts med denna faktiska status; inget nytt redigeringsarbete påstås vara utfört.
