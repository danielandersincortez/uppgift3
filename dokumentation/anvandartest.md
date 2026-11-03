# Testdokumentation – ActiveZone

Uppdaterad 3 november 2026. Rapportförfattare: Daniel Andersin Cortez.

## Mänskliga tester T1–T3

Den 3 november beslutades att avstå från tänka-högt-tester med andra människor av tidsskäl. T1, T2 och T3 har inte genomförts. Genomförandedatum, samtycke, deltagarenheter, autentiska observationer, citat, uppgiftsutfall och deltagarreflektioner saknas därför. Beslutsdatumet är inte ett genomförandedatum. Kravet på tre verkliga deltagare för VG är inte uppfyllt.

## Planerade uppgifter

1. Hitta vilket stöd en ny besökare får vid första gymbesöket.
2. Hitta priset för gym och gruppass samt uppsägningsvillkoren.
3. Hitta ett lugnare gruppass med dag och tid.
4. Prova kontaktvägen och önska introduktion med påhittade formuläruppgifter.

Planen finns kvar som metodunderlag. Den är inte en redovisning av genomförda deltagartester.

## Genomförd teknisk kontroll A1–A3

Den 3 november 2026 kontrollerades motsvarande fyra uppgifter automatiserat i Chrome via lokal HTTP-server, med simulerade visningsytor på 350, 900 respektive 1440 px. A1–A3 är tre tekniska omgångar, inte tre människor eller fysiska enheter. Resultaten redovisas utförligt i rapport.html och tekniska-tester-2026-11-03.json.

Kontrollerna hittade introduktionsinformationen, pris och uppsägningstext samt schemats lugnare pass. Tomma obligatoriska formulärfält och felaktig e-post avvisades. Ett giltigt demoförsök visade demomeddelandet. Två felaktigt uppmärkta listalternativ rättades: Gym samt 10.00–12.00. Efter rättning gick båda att välja och deras värden följde med formulärförsöket.

## Reflektion och begränsning

En synlig sida kan fungera delvis trots felaktig HTML eftersom webbläsaren försöker reparera uppmärkningen. Därför behövs både kodgranskning och kontroll av viktiga val. Automationen följer bestämda vägar och visar att funktionerna är åtkomliga i de provade förutsättningarna. Den visar inte hur en ny användare hittar, förstår priser eller upplever designen. Inga mänskliga testresultat eller ändringar baserade på sådana resultat påstås.
