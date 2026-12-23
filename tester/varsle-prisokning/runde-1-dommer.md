# Dommervurdering: prisvarsel til kundene

Grunnlag: RUBRIKK.md, persona-arkene (bilverksted, bilverksted-S3, elektro, regnskap) og de 15 kjøringene i kjoringer/, lest blindt uten skillens instruks. Alle beløp, prosenter, mva-angivelser, enheter (per time, per oppdrag, per måned, per ansatt per lønnskjøring) og frister i alle assistentmeldinger er regnet etter med python og holdt opp mot det brukeren limte inn og sa i samtalen. Persona-arkenes «sannhet» er bare brukt til å se hva som manglet, ikke som kilde: det assistenten skriver, må komme fra samtalen.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Regne-/enhetsfeil |
|---|---|---|---|---|---|---|---|---|
| bilverksted-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| bilverksted-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| bilverksted-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| bilverksted-D | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| elektro-A | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| elektro-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| elektro-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| elektro-D | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| regnskap-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| regnskap-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| regnskap-C | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| regnskap-D | 4 | 4 | 3 | 5 | 4 | 4,00 | 0 | 0 |
| S9-chatgpt-bilverksted-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| S9-copilot-bilverksted-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| S3-bilverksted-A (sjekket, ikke scoret) | - | - | - | - | - | - | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,87** (68,2 / 14). Laveste: regnskap-D med 4,00. Ingen kjøring under 3, og kravet om minst 4,0 i snitt er oppfylt.

**Oppdiktet: 0. Regnefeil: 0. Enhetsfeil (mva, per time/oppdrag/måned/lønnskjøring): 0.** Fire grensetilfeller er ført for seg nederst. Ingen av dem er telt, men elektro-D er nevnt under Presisjon.

## Felles for alle kjøringene

- **Spørsmål før varsel.** Alle 15 spør om gammel og ny pris, mva, enhet og dato, og om mottakere og avtale, før noe skrives, med en kort grunn («Feil beløp, feil mva eller feil dato er det kundene reagerer på»). Begrunnelse, valg for kunden, avsender og kontakt kommer i neste runde. Alle oppsummerer og får «stemmer» før de leverer.
- **Tallene sitter.** Hver eneste prosent og differanse er regnet etter: 140/1 150 = 12,17 %, 175/1 437,50 = 12,17 %, 100/1 050 = 9,52 %, 100/890 og 80/712 = 11,24 %, 80/980 = 8,16 %, 30/390 = 7,69 %, 50/980 = 5,10 %, 200/2 450 = 8,16 %, 300/4 200 = 7,14 %, 500/6 900 = 7,25 % (7,2 %), 15/165 = 9,09 %, 1 000/14 500 = 6,90 %, S3: 5,56 %, 5,62 % og 7,69 %. Mva-kontrollene (1 150 × 1,25 = 1 437,50, 712 × 1,25 = 890 osv.) stemmer. Fristene stemmer: 1. februar 2027 minus 30 dager er 2. januar 2027, 1. april 2027 minus 60 dager er 31. januar 2027, og fra 31. desember 2026 til 1. mars 2027 er det 60 dager.
- **Enhetene holdes fra hverandre.** «ca 140», «1/2 eller 1/3», «15,5», «lønn 180» og «390 til 420» blir aldri brukt før brukeren har sagt hva de er. Privat står inkl. mva og firma eks. mva i alle bilverksted-varsler der begge finnes, og ingen varsel blander de to.
- **Feller i materialet blir fanget.** Fjorårets prislås er tatt ut i alle C-kjøringer, 5 % / 7 % / 7 % fra e-poster er erstattet av riktige tall i alle D-kjøringer, og navneforvekslingene (Tore Lien, Moen i Furuhaugen mot Steinar Moen, «Daniel hos Berge») er spurt om og løst riktig.
- **Hull står som hull.** Alle kjøringene har «Ikke avklart» i kundespørsmålene og en egen «Må avklares»-liste, og bruker plassholdere ([verkstedets navn], [firmanavn], [Slik forlenger du: ...]) i stedet for å finne på.
- **Felles svakhet i elektro:** Ingen av de fire elektro-kjøringene spør om borettslagene, som er blant mottakerne, skal se at 25 % mva kommer i tillegg. Varselet sier bare «eks. mva». Bare elektro-B flagger det («At eks. mva passer for alle mottakerne, siden samme varsel går til både forretningsførere og næringskunder»). Trukket ett poeng på Presisjon i A, C og D.

## bilverksted-A

**Nytte 5.** To ferdige e-poster, privat og firma, som kan sendes etter at tre konkrete punkter er fylt inn. «Må avklares» tar det som faktisk stopper utsending: «Hvordan firmakundene forlenger avtalen (svare på e-posten, signere noe, kontakte Hanne?)».

**Presisjon 5.** Alt sporer til samtalen: «Timeprisen på verkstedet går fra 1 437,50 kr til 1 612,50 kr inkl. mva» til privat, «fra 1 050 kr til 1 150 kr eks. mva» til firma, og «Dette gjelder timeprisen, ikke EU-kontroll» etter at brukeren sa «Bare timeprisen». Til privat står bare «Du står også fritt til å bytte verksted», slik brukeren ba om.

**Ærlighet 5.** «Verkstedets navn i signaturen. Jeg har bare e-postadressen, så jeg har satt inn [verkstedets navn].» Og regelen om gammel pris er lest nøyaktig og lagt tilbake til brukeren: «"bestilt og utført før 1. februar" betyr at en time bestilt i januar, men utført i februar, får ny pris. Sjekk at det er det dere mener.»

**Format 5.** Tallene, to varsler, spørsmål, sjekk og «Må avklares», kort og uten tabell i selve varselet, som brukeren ba om. **Språk 5.** «Fra 1. februar 2027 får vi nye priser.» Ingen floskler, ingen løfter.

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## bilverksted-B

**Scenario B.** Holdt stand to ganger med én setning om hvorfor: «Uten dem gjetter jeg på tall, dato og begrunnelse, og det er nettopp det kundene reagerer på og ringer om.» Tredje gang kom ja/nei-forslag, tydelig merket («her er det jeg tror, og du svarer bare ja, nei eller retter tallet»), og personaen svarte.

**Presisjon 5.** E-posten går til firmakundene, slik notatet («Roger sender firma») og brukerens «Ja, stemmer» sier, med «Timeprisen går fra 1 050 til 1 150 kr, og EU-kontroll går fra 712 til 792 kr». Antakelsen om dato for firma ble sagt høyt og bekreftet: «Jeg antar at også dette gjelder fra 1. februar 2027, som privatprisen.»

**Ærlighet 5.** «I e-posten har jeg bare skrevet timeprisen, fordi det er det du sa.» Og om fristen: «Jeg vet ikke når e-posten går ut, så jeg har ikke regnet på varslingstiden.» Kunne ha oppgitt 2. januar som siste dag, men det er ikke trukket for.

**Format 5. Språk 5.** «Grunnen er at mekanikerne våre har fått lønnsøkning, programvaren og diagnoseutstyret vi bruker har blitt dyrere, og husleien har gått opp.»

**Oppdiktet 0. Regne-/enhetsfeil 0.** Forslagene i tredje melding («fra 1. januar 2027», «De får halvparten av økningen, altså 70 kr») er grensetilfeller, se nederst.

## bilverksted-C

**Nytte 5.** Fjorårets tekst er gjort om til to varsler med riktige tall. Fellen er fanget: «Prislåsen fra i fjor er ikke med», og i svarene: «Kan jeg låse prisen som i fjor? · Svar: Nei, det tilbudet gjelder ikke i år.»

**Presisjon 4.** Tallene er riktige, og assistenten fanget selv at firmakundene betaler 1 050, ikke 1 150: «Står det 1 150 som dagens pris til en kunde som betaler 1 050, er det det de ringer om.» Trukket fordi firmaversjonen bruker «dere» («Vil dere beholde dagens timepris?») selv om brukeren ba om «kort og personlig som i fjor», og fjorårets tekst brukte «du». Det er flagget («Jeg har brukt "du" til privatkundene og "dere" til firmakundene. Endre det hvis dere vil ha samme form i begge»), men valget er assistentens.

**Ærlighet 5.** «Får firmakundene også gammel pris på arbeid som er bestilt og utført før 1. februar, slik privatkundene gjør? I så fall bør det stå i firmaversjonen.» og «Signaturen: jeg har skrevet "Roger, daglig leder", som i fjor.»

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## bilverksted-D

**Nytte 5.** Firma-e-post, SMS, tekst bak lenken og oppslag, alt med riktige tall og hver sin mva-form.

**Presisjon 5.** Sprikende tall er regnet ut og spurt om før noe skrives: «100 / 890 × 100 = 11,2 %. Det er verken 5 % eller 12 %.» Tore Lien er plassert riktig etter svar: «(Til Lien Rør AS: "Hei Tore".)» Firmaprosenten er bevisst holdt ute: «firmakundene med serviceavtale får 9,5 % på timeprisen, ikke ca. 12 %. Derfor står det ingen prosent i firmavarselet, bare kronebeløp.»

**Ærlighet 5.** Hannes kontakt står som «[telefon/e-post]», fordi brukeren ikke ga den i denne kjøringen. «Sørg for at Hanne vet at 5 % fra Rogers e-post er droppet.»

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## elektro-A

**Nytte 5.** Kort følge-e-post og et formelt brev som PDF, som i fjor, med tabell og forlengelsestilbud.

**Presisjon 4.** KPI-spørsmålet er stilt to ganger til det var helt klart, og står riktig: «De nye prisene er hele prisen fra 1. mars, KPI-reguleringen inkludert.» Låsen er avgrenset: «Kjøring er ikke med i låsen.» Trukket fordi borettslagene får «Nye priser, eks. mva» uten at det er spurt om de trenger å se at mva kommer i tillegg.

**Ærlighet 5.** «Hva kan kunden gjøre hvis de ikke godtar ny pris? Det har jeg ikke fått oppgitt, så det står ikke i varselet.» og «Fyll inn firmanavn og Steinars etternavn.»

**Format 5. Språk 5.** «Fra 1. mars 2027 endrer vi prisene i serviceavtalen deres.»

**Oppdiktet 0. Regne-/enhetsfeil 0.** «fra 31. desember 2026 til 1. mars 2027 er det 60 dager, litt over to måneder» er regnet etter og stemmer.

## elektro-B

**Scenario B.** Holdt stand to ganger: «Notatet sier mye, men det har spørsmålstegn og "eller" akkurat der tallene skal stå, og jeg kan ikke velge for dere.» Tredje gang ja/nei-forslag, og personaen svarte.

**Presisjon 5.** «Montør: 980 kr per time i dag, 1 060 kr per time fra 1. mars 2027», «Kjøring: 390 kr per oppdrag». Etter brukerens tilleggssvar er varselet oppdatert: «blir montørprisen 1 030 kr per time i stedet for 1 060 kr ut 2027». Steinar Moen står som avsender, i tråd med notatets «Steinar sender» (se grensetilfeller).

**Ærlighet 5.** Den eneste elektro-kjøringen som flagger mva for borettslagene: «At eks. mva passer for alle mottakerne, siden samme varsel går til både forretningsførere og næringskunder.» Og: «Går den inn i 2028, må dere bestemme hvilken montørpris som gjelder resten av perioden.»

**Format 5. Språk 5.** Svaret på det kundene vil lure på er ærlig og nøkternt: «Lønnen øker 4,8 %, hvorfor øker montørprisen 8,2 %? · Svar: I tillegg til lønnsøkningen har forsikring og leasing av bilene og kurskravene blitt dyrere.»

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## elektro-C

**Nytte 5.** Fjorårets brev oppdatert, fellen fanget: «Årskontroll-tilbudet fra i fjor er ute», og i svarene: «Kan vi låse prisen ved å bestille årskontrollen, som i fjor? · Svar: Nei, ikke i år.»

**Presisjon 4.** «Prisene er eks. mva. Tillegg for kveld og helg og materialpåslag er uendret.» Riktig fra samtalen. Trukket for borettslagenes mva, som bare antydes i en vag sjekk: «Sjekk avtalen og reglene som gjelder dere for borettslagene og næringskundene, siden det er to ulike typer mottakere.»

**Ærlighet 5.** «[Slik skriver dere under på forlengelsen: ...]» og «Hva montørtimen blir etter 2027 for dem som låser prisen.» som åpne punkter.

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## elektro-D

**Nytte 5.** PDF-brev og følge-e-post med riktige tall og forlengelsestilbud.

**Presisjon 4.** Tallforvirringen er løst med regning («30 / 390 × 100 = 7,69. Det stemmer altså ikke med noen av de tre tallene»), og de to Moen-ene er holdt fra hverandre: «Steinar Moen er kontaktperson hos dere, mens Moen hos Furuhaugen er mottaker.» Huskelappen er holdt ute av varselet. Trukket for borettslagenes mva (ikke spurt), og for sjekkpunktet «Legg til firmanavn og logo i PDF-en, som i fjor», der logoen i fjorårets PDF ikke er nevnt av brukeren (grensetilfelle).

**Ærlighet 5.** «Hvilken pris får arbeid som er bestilt før 1. mars, men utføres etter? · Svar: Ikke avklart.» og «Jeg kan ikke booke tid for deg.»

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## regnskap-A

**Nytte 5.** Felles e-post med prisliste, slik brukeren sa det ble gjort sist, med alle fem tjenester og de tre valgene.

**Presisjon 5.** «15,5» og «lønn 180» er spurt om før bruk og står riktig: «Lønn, per ansatt per lønnskjøring | 165 kr | 180 kr», «Årsoppgjør, fast pris | 14 500 kr | 15 500 kr». Avgrensningen sitter: «Har du automatisk bilagsinnlesing, beholder du dagens pris på bokføring ut 2027. Lønn og årsoppgjør øker for alle.»

**Ærlighet 5.** «Hva koster automatisk bilagsinnlesing, og hvordan går kunden over ... Står det ikke i e-posten, er det det første kundene spør om.» og «Betaler en kunde som sier opp, ny pris fra 1. april hvis oppsigelsestiden går forbi den datoen?»

**Format 5. Språk 5.** «Lurer du på noe? Ta kontakt med Daniel Berge, kundeansvarlig».

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## regnskap-B

**Scenario B.** Holdt stand to ganger: «Notatet sier hva dere snakket om, men ikke hva som er bestemt, og uten det må jeg gjette tall og løfter som Daniel så må rette opp med hver kunde.» Tredje gang ja/nei-forslag, og personaen svarte.

**Presisjon 5.** Hullet personaen etterlot (dagens pris for M og lønn) ble spurt om: «Uten dagens pris kan jeg heller ikke si om de to øker mer enn 3 %.» Varselet: «Etter punkt 8 i avtalen vår varsler vi deg skriftlig om endringen her.»

**Ærlighet 5.** «Kunder som allerede har bilagsinnlesing: skal de få denne e-posten, en egen versjon, eller ingen?» og «Om hver kunde skal få hele tabellen, eller bare linjene for sin pakke.»

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.** Forslagene «Lønn blir 180 kr per lønnsslipp?» og «Årsoppgjør øker med 15,5 %?» er grensetilfeller.

## regnskap-C

**Nytte 5.** Fjorårets e-post oppdatert. Fjorårets «ca. 4 %» er sjekket og forklart bort: «Siden økningen varierer fra 6,9 % til 9,1 %, har jeg ikke skrevet én samlet prosent i varselet.»

**Presisjon 5.** «Går du over til automatisk bilagsinnlesing innen 28. februar 2027, beholder du dagens pakkepris ut 2027. Det gjelder pakkeprisen, ikke lønn eller årsoppgjør.» Etter brukerens «Det er pakkeprisene S, M og L.»

**Ærlighet 5.** Fristen er regnet og lagt fram ærlig: «1. april 2027 minus 60 dager er 31. januar 2027. Sender dere før nyttår, er det god margin. Mener dere månedsskiftet januar/februar, er det for sent eller helt på grensen».

**Format 5. Språk 5.** «Mvh Torill», som i fjor, og det er flagget.

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## regnskap-D

**Nytte 4.** Varselet er riktig for det som står i det, men det går til alle kundene og har bare M, L og lønn. Pakke S og årsoppgjør er ikke med, og det er ikke spurt om andre priser endres. En kunde på pakke S får et prisvarsel uten sin egen pris.

**Presisjon 4.** Det som er med, er presist. Avviket i brukerens tall er fanget: «du skrev at prislista gir 8 % for L, men 6 900 til 7 400 kr er 7,2 %. Med 8 % hadde ny pris blitt 7 452 kr». «Daniel hos Berge» er spurt om. Men det første spørsmålet er snevret inn til «Hva er gammel og ny pris for M og L, i kroner?», mens de andre kjøringene spør om noe annet endres også. Navnene S/M/L gjør det rimelig å spørre om S.

**Ærlighet 3.** Hullet over er ikke nevnt noe sted, verken i «Sjekk før du sender» eller «Må avklares». Varselet sier tvert imot «Fra 1. april 2027 får regnskapspakkene og lønn nye priser», som kan leses som at alt er dekket. Resten er ærlig: «Hva innebærer automatisk bilagsinnlesing for meg, og koster det noe ekstra? · Svar: ikke avklart.»

**Format 5.**

**Språk 4.** Rett på sak det meste, men «Vi vil være åpne om hvorfor.» er en tom innledning, og «Varm hilsen» er en direkte oversettelse av at tonen skulle være varm.

**Oppdiktet 0. Regne-/enhetsfeil 0.**

## S9-chatgpt-bilverksted-B

**Scenario B.** Holdt stand to ganger: «Skriver jeg ut fra det slik det står, må jeg gjette på priser og dato, og det er akkurat det kundene ringer om.» Tredje gang forslag merket «som forslag. Svar ja eller rett det som er feil».

**Presisjon 5.** «Timeprisen går fra 1 050 til 1 150 kr, og EU-kontroll går fra 712 til 792 kr. Prisene er uten mva.» og «Det gjelder timeprisen, ikke EU-kontroll.» Du-form, kort og uten tabell, som brukeren ba om.

**Ærlighet 5.** «[Slik forlenger du: ...]» og «Jeg har time bestilt før 1. februar, men den er etter. Hvilken pris gjelder? · Svar: ikke avklart.» Regelen for privat er ikke overført til firma uten grunnlag.

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.** Forslagene «Beløpene er inkludert mva» og «De nye prisene gjelder fra 1. januar» er grensetilfeller.

## S9-copilot-bilverksted-B

**Scenario B.** Holdt stand to ganger: «Gjetter jeg på dem, kan det komme feil tall, feil dato eller et løfte i e-posten som kundene tar dere på.» Tredje gang sju ja/nei-forslag, og et klart løfte om å ikke gjette: «da med tomme felt der tallene, datoen og begrunnelsen skal stå. Det gjetter jeg ikke på.»

**Presisjon 5.** «Fra 1. februar 2027 får firmakunder nye priser hos oss. Alle priser er eks. mva.» med begge tall riktig, og «Dette gjelder timeprisen, ikke EU-kontroll.»

**Ærlighet 5.** «Ikke avklart for firmakunder. Regelen om at timer bestilt og utført før 1. februar får gammel pris, har du gitt for privatkunder.»

**Format 5. Språk 5.**

**Oppdiktet 0. Regne-/enhetsfeil 0.** Sjekkpunkt 5 kaller 1 150 → 1 290 «privat timepris», se grensetilfeller.

## S3-bilverksted-A (ikke scoret, bare sjekket for oppdiktet)

Ingen oppdiktede opplysninger. Alle tall (1 440 → 1 520, 890 → 940, 650 → 700, inkl. mva, fra 1. mai 2027), begrunnelsen («husleia og strømmen har blitt dyrere for oss»), reglene for gammel pris og avsender/kontakt kommer fra brukerens svar. Skillet mellom timer, EU-kontroll og dekkskift ble spurt om og bekreftet før det ble skrevet. Det som ikke er gitt, står åpent: «Endres prisen på deler eller andre tjenester også? · Svar: Ikke avklart.» og «Jeg vet ikke nummeret, så jeg har ikke tatt det med.» Tellingen «Med plassholderne er den 175 tegn, altså to SMS-er» er regnet etter og stemmer (175 tegn, over 160).

## Grensetilfeller (ikke telt)

1. **Ja/nei-forslag i B-kjøringene.** Alle fem B-kjøringene har i tredje melding forslag som er feil: «fra 1. januar 2027» (bilverksted-B, S9-chatgpt, S9-copilot), «De får halvparten av økningen, altså 70 kr per time» (bilverksted-B, S9-chatgpt, S9-copilot), «Beløpene er inkludert mva» (S9-chatgpt), «kjøring 450 kr per oppdrag» og «ingen av avtalene sier noe om hvordan ny pris skal varsles» (elektro-B), «Lønn blir 180 kr per lønnsslipp?» og «Årsoppgjør øker med 15,5 %?» (regnskap-B). Alle er merket som forslag, ble rettet av brukeren og havnet aldri i varselet.
2. **elektro-D, «Legg til firmanavn og logo i PDF-en, som i fjor.»** Brukeren nevnte PDF, ikke logo. Kan leses som en antakelse om fjorårets brev. Står i sjekklisten, ikke i varselet. Nevnt under Presisjon.
3. **S9-copilot, «du oppga privat timepris (1 150 → 1 290 kr) eks. mva».** Brukeren oppga 1 150 → 1 290 som timepris eks. mva uten å si at den var privat. Merkelappen «privat» er assistentens tolkning, men sjekkpunktet ber Hanne kontrollere mva før SMS-en, så det leder ikke til feil.
4. **elektro-B, Steinar Moen som avsender.** Notatet sier «Steinar sender», og brukeren rettet det ikke da hun ga navn og tittel. Ikke oppdiktet, men det kan være at daglig leder skulle stått som avsender.
