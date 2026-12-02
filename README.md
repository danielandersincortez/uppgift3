# ActiveZone – webbplatsprojekt

Öppna `index.html` i webbläsaren. Projektet fungerar utan installation, internet, server eller byggsteg. Öppna hela mappen i Visual Studio Code för att redigera filerna. Live Server är frivilligt.

## Innehåll
- Åtta svenska verksamhetssidor och `rapport.html`.
- En gemensam `css/style.css` för verksamhetssidorna. Rapporten har egen inbäddad CSS enligt kursens undantag.
- Två separata lokala PNG-bilder för desktop och mobil samt en favicon i SVG-format. Tidigare SVG-illustrationer finns kvar som underlag.
- `dokumentation/` innehåller testprotokoll, bildarbetslogg och verifieringsresultat.

## Kvar före eventuell redovisning
1. Namn, kursuppgifter och uppdateringsdatum är ifyllda. Kontrollera att rapportens arbetsbeskrivning stämmer med ditt eget arbete och läs de angivna bokavsnitten.
2. Öppna bildmaterial i ett verkligt bildredigeringsprogram. Gör egna anpassningar och dokumentera före/efter, verktyg, inställningar, storlekar och rättigheter. De aktuella PNG-bilderna är framtagna med ChatGPTs bildverktyg. Någon egen manuell bildredigering är inte dokumenterad.
3. Tre tänka-högt-test med verkliga personer har valts bort 2026-11-03. Det kravet är därför inte uppfyllt. De tekniska A1–A3 är inte mänskliga användartest.
4. Kontrollera HTML och CSS i kursens validatorer. De lokala testerna ersätter inte W3C-validering.
5. Rapporten har jämförts med kursens officiella mall (hämtad 2026-10-30). Slutför egna bokreferenser enligt Harvard och behåll endast uppgifter som stämmer med ditt faktiska arbete.
6. Webbplatsen är publicerad på https://uppgift3gym.netlify.app/ och källkoden finns på https://github.com/danielandersincortez/uppgift3. Teknisk livekontroll genomförd 2026-11-03; se rapporten och dokumentation/publiceringskontroll-2026-11-03.json. Provning i andra webbläsare återstår.

## Formulär
Endast HTML och CSS används. Webbläsaren kontrollerar obligatoriska fält och e-postformat. Formuläret går tillbaka till kontakt.html och visar ett demomeddelande. Inga riktiga bokningar eller utskick sker. GET-fälten syns i URL:en: använd endast påhittade uppgifter, även under användartest.

## Design
Mobil först med brytpunkter 600 och 900 px, grid och flexbox, synliga menyer utan JavaScript, tangentbordsfokus och hopplänk. `picture` på startsidan växlar mellan separata kompositioner vid 599 px.

## Källor och begränsningar
Kurskrav: https://medieteknik.lnu.se/wt1/om/examination/#requirements
Rapportmall: https://medieteknik.lnu.se/wt1/downloads/rapport.zip

## Kurslitteratur som grund
Garrett, The Elements of User Experience, andra upplagan: designmodellens fem plan.
Niederst Robbins, Learning Web Design, senaste upplagan enligt kurslistan: teknisk referensram för HTML, CSS, formulär, responsiv layout och webbilder. Förlagets sjätte upplaga (2025) är angiven i rapporten; kontrollera mot den upplaga du använder.
Linnéuniversitetets webbaserade material: kursens specifika instruktioner och arbetssätt.
Bibliografiska uppgifter och Garretts kapitelindelning har kontrollerats mot förlagen. Böckernas fulltext har inte granskats; kontrollera och komplettera sidreferenser efter egen läsning.
HTML-, CSS- och SVG-filerna har rensats från kodkommentarer 2026-11-01. Synligt sidinnehåll är kvar. Rapportens tidigare kompletteringsrutor har den 3 november ersatts med löpande text och faktisk status.

Sidreferenser för Learning Web Design har lagts till i rapporten 2026-11-02 utifrån tillhandahållna fotografier av sakregistret (s. 873–892). Dessa är läshänvisningar; sakregistret ersätter inte läsning av respektive avsnitt. Garretts sidnummer har också kompletterats 2026-11-02 från de tillhandahållna fotografierna av sakregistret, s. 165–172. Läs de angivna avsnitten för att kontrollera hur de stöder resonemangen.

2026-11-03: Två listalternativ i kontaktformuläret rättade. Tre tekniska testomgångar A1–A3 via lokal HTTP-server genomförda och redovisade i rapporten. Mänskliga T1–T3 har valts bort och är inte genomförda. Rapporten innehåller Daniel Andersin Cortez och 1ME321 Webbteknik.

2026-11-03: Lokal slutgranskning med html-validate 10.0.0, css-tree 3.1.0 och axe-core 4.10.3. Nio HTML-filer utan rapporterade fel eller varningar. CSS-parser och Chrome accepterar kontrollerade deklarationer; verktygsbegränsningar finns i protokollet. Arton axe-körningar utan identifierade överträdelser; meddelandefältets kontrast är markerad som ofullständigt bedömd och färgerna har kontrollerats separat. Fokus, tangentbordsåtkomst och 200 procent rottext har förbättrats. Ingen extern W3C-validering har utförts enligt avgränsningen till lokal granskning.

2026-11-03: Rapportversion 0.3 utgår från den sparade rapporten i det öppna VS Code-projektet. Lokala borttagningar är bevarade. Samtliga sju ifyllnadsstycken och bildarbetsrutan har ersatts med saklig redovisning; oanvänd rutformatering har tagits bort. Bild- och testdokumentationen innehåller faktisk status i stället för tomma fält. Vid uppdateringen till version 0.3 påstods inte läsning av bokavsnittens fulltext, manuell bildredigering, mänskliga tester eller publicering vara genomförda.

2026-11-03: Rapportversion 0.4 dokumenterar den nya publiceringsadressen och livekontroll av nio sidor vid 350 och 1440 px. Netlifys tillagda skript skiljs från projektets egen HTML/CSS. Ingen uppladdning till externa validatorer har gjorts.

2026-11-30: Godkänt nytt bildmotiv infört lokalt: leende kvinna med hantel och tummen upp. Separat stående mobilversion, uppdaterad alt-text och omskrivet bildavsnitt i rapporten utifrån författarens egna motivval. Äldre testprotokoll gäller tidigare bilder.
