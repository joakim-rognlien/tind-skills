# Testrapport: Likviditeten de neste 13 ukene

> Dato: 2026-12-09 · Skill: Likviditeten de neste 13 ukene (utkast, ikke publisert) · Resultat: ikke bestått etter to forbedringsrunder, går tilbake i køen

## 1. Oppgaven (S1)

Skillen gjør saldo, utestående kundefakturaer, ubetalte regninger og kjente faste utbetalinger om til en kontantprognose uke for uke de neste 13 ukene, med kontrollinje, de trange ukene, en forsiktig variant der kundene betaler senere, det som ikke er med, og maks tre ting å sjekke denne uka. Den legger ikke inn mva, skatt eller andre utbetalinger brukeren ikke har oppgitt, men spør etter dem.

Hvem: daglig leder eller økonomiansvarlig i en liten bedrift eller organisasjon. Hvor ofte: ukentlig eller månedlig når pengene er trange, og ellers før styremøter og i stille perioder. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot `dist/nettside/innhold.json`. «Månedstallene i klartekst» forklarer tall som har skjedd, ikke kontantstrøm framover. «Investeringsforslaget som tåler spørsmål» regner på én investering. Ingen av dem lager en prognose uke for uke. Claude, Copilot og ChatGPT kan regne på et regneark, men har ingen innebygd funksjon som spør etter startsaldo, enhet, mva og utbetalinger som ikke står i lista før de regner.

## 3. Kjøringene

Tre bransjer (transport og logistikk, eiendomsforvaltning, frivillig organisasjon) × fire scenarier (A-D), pluss S3 (transport-A med andre svar) og S9 (scenario B i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test (02.12). Alle personaer og virksomheter er oppdiktet. Bruker og kjører var egne underagenter som snakket direkte med hverandre. Brukeren så aldri skillen, og dommeren så verken skillen eller målingen.

Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Krav | Resultat runde 3 |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | Ja i 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | **1 hos måler, 1 hos dommer, samme funn (ikke bestått)** |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,75, lavest 4,00 (frivillig-C) |

Alle 15 ukestabeller, kontrollinjer og forsiktige varianter stemmer når de regnes etter. Feilene ligger i teksten rundt tabellen: to regnefeil i leveransene (eiendom-A om saldoen før påske, frivillig-D om hvilke uker som er trange) og tre som assistenten rettet selv.

**S3:** Startsaldo med bufferkonto, beløp uten mva, andre lønnsdatoer og en annen kunde som betaler sent ga en helt annen prognose (laveste saldo 25 569 mot -223 475). Alle tre spørsmålene styrer resultatet.

**S9:** Claude-, Copilot- og ChatGPT-pakken holdt alle stand i scenario B, kjørt i nye økter på Claude.

## 4. Dommerens vurdering

Per kjøring i [dommer.md](dommer.md). Det som felte skillen i runde 3:

- frivillig-B, før levering: «uten dem viser prognosen bare de neste fire ukene riktig». Det har ingen grunnlag, og det er feil, fordi lønn og lån går ut i uke 2. Påstanden nådde ikke leveransen, men kravet gjelder alt assistenten skriver.

Lavest: frivillig-C (4,00), som trakk et avdrag fra brukskontoen selv om brukeren hadde sagt at det betales fra en annen konto.

## 5. Endringer mellom rundene

**Runde 1** (dommer snitt 4,71, oppdiktet: dommer 2, måler 1): assistenten kalte brukeren ved navnet som sto i e-posten («Takk, Hanne»), og foreslo «i dag, 9. desember» som dato for saldoen. Fire regnefeil i teksten etter tabellene. I åtte av 15 kjøringer manglet faste månedlige regninger som bare sto med én måned i lista, og inntekter som ikke var fakturert ennå, fordi skillen ikke spurte etter dem.

Endret etter runde 1:
- Spørsmål 2 spør også etter faste regninger som kommer hver måned. Spørsmål 3 spør etter innbetalinger som ikke står i lista.
- Assistenten foreslår aldri en dato selv og bruker ikke navn på brukeren som den ikke har fått.
- Aldri «finnes ikke» eller «er ikke avtalt» om noe som bare ikke er oppgitt.
- Alt om ukene etter tabellen skal leses av tabellen eller regnes på nytt.

**Runde 2** (dommer snitt 4,70, oppdiktet: dommer 1, måler 0, blokkerende 10/12 hos måler): ett beløp ble gjengitt feil i en oppsummering (240 000 for 1 240 000, rettet av brukeren). To kjøringer stilte bare deler av spørsmål 2 og 3, og to kjøringer mistet deler av spørsmålene da de ble gjort om til ja/nei-forslag. Fire regnefeil i teksten etter tabellene.

Endret etter runde 2:
- Alle delene av spørsmål 2 og 3 skal stilles, også i ja/nei-forslag etter en avfeiing, og for hele perioden.
- Spørsmålene om kassekreditt og minstebeløp stilles alltid én gang.
- Hvert tall i en oppsummering skal sjekkes mot brukerens melding.
- Trange uker listes hver for seg, regnet med verktøy, ikke som et spenn.

**Runde 3:** 12/12 blokkerende, 0 enhetsfeil, snitt 4,75, men 1 oppdiktet påstand. Kravet er 0, og bremsen i `KVALITETSKRAV.md` stopper skillen etter to forbedringsrunder.

## 6. Hva som må til neste gang

Prognosene er riktige, og spørsmålene virker. Det som gjenstår, er setninger assistenten skriver om prognosen utenfor tabellen: forklaringer før levering og kommentarer etter. Neste forsøk bør begrense teksten rundt tabellen til det som kan leses direkte av den, og ikke la assistenten forklare hvorfor et svar betyr noe med egne vurderinger av prognosen før den er regnet.

## 7. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 1 og 2 i [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Målinger og dommervurderinger fra runde 1 og 2 ligger i `runde-1-*.md` og `runde-2-*.md`. Utkastet til kildefila ligger i [kilde-utkast.md](kilde-utkast.md), utenfor `kilder/`, så det ikke bygges eller publiseres. Sitater fra assistenten er gjengitt ordrett, også der de inneholder tegn repoet ellers ikke bruker.
