# ActiveZone – webbplatsprojekt

Öppna `index.html` i webbläsaren. Projektet fungerar utan installation, internet, server eller byggsteg. Öppna hela mappen i Visual Studio Code för att redigera filerna. Live Server är frivilligt.

## Innehåll
- Åtta svenska verksamhetssidor och `rapport.html`.
- En gemensam `css/style.css` för verksamhetssidorna. Rapporten har egen inbäddad CSS enligt kursens undantag.
- Två separata lokala JPEG-bilder för desktop och mobil samt en favicon i SVG-format. PNG-original och tidigare SVG-illustrationer finns kvar som underlag.
- `dokumentation/` innehåller testprotokoll, bildarbetslogg och verifieringsresultat.

## Kvar före eventuell redovisning
1. Namn, kursuppgifter och uppdateringsdatum är ifyllda. Kontrollera att rapportens arbetsbeskrivning stämmer med ditt eget arbete och läs de angivna bokavsnitten.
2. Öppna bildmaterial i ett verkligt bildredigeringsprogram. Gör egna anpassningar och dokumentera före/efter, verktyg, inställningar, storlekar och rättigheter. Motiven är framtagna med ChatGPTs bildverktyg. Assistenten skapade mindre JPEG-versioner i Microsoft Paint 2026-12-09; detta är dokumenterat men räknas inte som Daniels egen manuella redigering.
3. Tre tänka-högt-test med verkliga personer har valts bort 2026-11-03. Det kravet är därför inte uppfyllt. De tekniska A1–A3 är inte mänskliga användartest.
4. Kontrollera HTML och CSS i kursens validatorer. De lokala testerna ersätter inte W3C-validering.
5. Läs själv de hänvisade boksidorna och rapporten. Lärarens invändning om självständigt arbete måste hanteras; tekniska rättningar visar inte att rapport eller kod har tagits fram självständigt. Kursen tillåter inte AI-genererad kod.
6. Webbplatsen är publicerad på https://uppgift3gym.netlify.app/ och källkoden finns på https://github.com/danielandersincortez/uppgift3. Senaste tekniska livekontroll genomförd 2026-12-10; se rapporten och dokumentation/publiceringskontroll-2026-12-10.json. Provning i andra webbläsare återstår.

## Formulär
Endast HTML och CSS används. Webbläsaren kontrollerar obligatoriska fält och e-postformat. Formuläret går tillbaka till kontakt.html och visar ett demomeddelande. Inga riktiga bokningar eller utskick sker. GET-fälten syns i URL:en: använd endast påhittade uppgifter, även under användartest.

## Design
Mobil först med brytpunkter 600 och 900 px, grid och flexbox, synliga menyer utan JavaScript, tangentbordsfokus och hopplänk. `picture` på startsidan växlar mellan separata kompositioner vid 599 px.

## Källor och begränsningar
Kurskrav: https://medieteknik.lnu.se/wt1/om/examination/#requirements
Rapportmall: https://medieteknik.lnu.se/wt1/downloads/rapport.zip

## Kurslitteratur som grund
Garrett, J. J. (2011), The Elements of User Experience, andra upplagan, New Riders. Rapportens resonemang om strategi, omfattning, struktur, navigation, informationsdesign och visuellt intryck har kontrollerats mot de uppladdade fotografierna av bokens text. Endast referenser som används i den aktuella rapporten finns i dess källförteckning.
Linnéuniversitetets uppgiftsanvisningar och examinationskrav styr redovisningen.

HTML-, CSS- och SVG-filerna har rensats från kodkommentarer 2026-11-01. Synligt sidinnehåll är kvar. Rapportens tidigare kompletteringsrutor har den 3 november ersatts med löpande text och faktisk status.

2026-11-03: Två listalternativ i kontaktformuläret rättade. Tre tekniska testomgångar A1–A3 via lokal HTTP-server genomförda och redovisade i rapporten. Mänskliga T1–T3 har valts bort och är inte genomförda. Rapporten innehåller Daniel Andersin Cortez och 1ME321 Webbteknik.

2026-11-03: Lokal slutgranskning med html-validate 10.0.0, css-tree 3.1.0 och axe-core 4.10.3. Nio HTML-filer utan rapporterade fel eller varningar. CSS-parser och Chrome accepterar kontrollerade deklarationer; verktygsbegränsningar finns i protokollet. Arton axe-körningar utan identifierade överträdelser; meddelandefältets kontrast är markerad som ofullständigt bedömd och färgerna har kontrollerats separat. Fokus, tangentbordsåtkomst och 200 procent rottext har förbättrats. Ingen extern W3C-validering har utförts enligt avgränsningen till lokal granskning.

2026-11-03: Rapportversion 0.3 utgår från den sparade rapporten i det öppna VS Code-projektet. Lokala borttagningar är bevarade. Samtliga sju ifyllnadsstycken och bildarbetsrutan har ersatts med saklig redovisning; oanvänd rutformatering har tagits bort. Bild- och testdokumentationen innehåller faktisk status i stället för tomma fält. Vid uppdateringen till version 0.3 påstods inte läsning av bokavsnittens fulltext, manuell bildredigering, mänskliga tester eller publicering vara genomförda.

2026-11-03: Rapportversion 0.4 dokumenterar den nya publiceringsadressen och livekontroll av nio sidor vid 350 och 1440 px. Netlifys tillagda skript skiljs från projektets egen HTML/CSS. Ingen uppladdning till externa validatorer har gjorts.

2026-11-30: Godkänt nytt bildmotiv infört lokalt: leende kvinna med hantel och tummen upp. Separat stående mobilversion, uppdaterad alt-text och omskrivet bildavsnitt i rapporten utifrån författarens egna motivval. Äldre testprotokoll gäller tidigare bilder.

2026-12-09: Webbversioner exporterade i Microsoft Paint med assistenthjälp. PNG-original bevarade. Rapportens resonemang om visuellt intryck kopplat till fotograferad boktext s. 38–39. Ingen extern validering har utförts.

2026-12-09: Ny lokal granskning av rapport, länkar, HTML, CSS, responsivt bildbyte och formulär. Se dokumentation/granskning-2026-12-09.json. Kursens föreskrivna validering kvarstår: den lokala Nu-validatorns Java-program blockerades av Windows programkontroll. Ändringarna är inte publicerade i denna omgång.

2026-12-10: Språk och uppgifter förtydligade i startsida, kontakt, gruppträning, om oss och rapport. Ny livekontroll före push av textändringarna: 45 vykontroller vid fem bredder, 18 interna resursadresser, responsivt bildbyte och demoformulär utan konstaterade fel. Netlify skriver om sidlänkar till adresser utan .html; rapportlänken är kontrollerad med detta i åtanke. Se publiceringskontroll-2026-12-10.json.

2026-12-10, avslutande justeringar: mobilens schema kan rullas utan sönderbrutna tider och veckodagar; faktaraden har fått en mobiluppställning, priskorten jämna rubrik-/pris-/knappositioner och Träning är markerat även på undersidor. Textens upprepade exempelmarkeringar minskade, medan projektets fiktiva karaktär och demoformulär framgår. Rapportens tekniska kontroller samlade i avsnitt 6 och källorna i avsnitt 7. Netlifys tillägg lämnas kvar enligt önskemål. Resultat i dokumentation/slutkontroll-2026-12-10.json.
