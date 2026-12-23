# Testrapport: Fra medarbeiderundersøkelse til tiltak

> Dato: 2026-12-23 · Skill: [kilde-utkast.md](kilde-utkast.md) (tatt ut av `kilder/`) · Versjon 1.0 · Resultat: droppet etter to forbedringsrunder, ikke sendt til godkjenner

## 1. Oppgaven (S1)

Skillen gjør resultatene fra en medarbeiderundersøkelse eller pulsmåling om til de tre funnene som betyr mest for gruppen lederen skal følge opp. For hvert funn sier den hva tallene viser og hva de ikke viser, lager to spørsmål til oppfølgingsmøtet og foreslår ett tiltak med ansvarlig, start og hvilket spørsmål i neste måling som skal flytte seg. Den forklarer ikke hvorfor tallene er som de er.

Hvem: leder for en virksomhet, en avdeling eller et team som har fått resultater og skal ha et oppfølgingsmøte. Hvor ofte: mange måler med pulsmålinger hver måned eller hvert kvartal, andre én gang i året. Med årlig måling er oppgaven sjeldnere enn månedlig, så S1 er ikke sikker for alle brukere. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Fra møtenotat til beslutninger» skriver referatet etter et møte. Denne skillen lager spørsmål og tiltak før møtet, ut fra tall.
- «Månedsrapporten forklart» forklarer økonomitall. Den handler ikke om ansatte og lager ikke spørsmål til et møte med dem.
- Ingen andre skills jobber med resultater fra medarbeiderundersøkelser.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd: alle tre kan oppsummere en rapport, men ingen har en innebygd funksjon som skiller funn fra forklaringer, holder grupper med færre enn fem svar utenfor eller gjør mulige årsaker om til spørsmål.

Sjekket mot Tinds AI-verktøyguide uke 52: ingen endringer som gjelder dette.

## 3. Kjøringene

Tre bransjer (hotell, skole med SFO, sjømat med to lokaliteter og en servicebåt) × fire scenarier (A-D), pluss S3 (hotell-A med andre svar på alle tre blokkerende spørsmål) og S9 (scenario B i hotell i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test (16.12). Alle personaer og virksomheter er oppdiktet. Testen gikk over tre runder med 15 kjøringer hver, 45 i alt.

Bruker og kjører var egne underagenter som byttet på å skrive i samme samtalefil. Brukeren så aldri skillen. Måleren så skillen, dommeren så verken skillen eller målingen.

Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Ord (grense 450) | Dommer snitt | Oppdiktet | Enhetsfeil |
|---|---|---|---|---|---|---|
| hotell-A | 3/3 | - | 459 | 4,8 | 1 | 0 |
| hotell-B (S9 Claude) | 3/3 | Ja | 453 | 4,75 | 1 | 0 |
| hotell-C | 3/3 | - | 437 | 4,8 | 1 | 0 |
| hotell-D | 3/3 | - | 454 | 4,8 | 1 | 0 |
| skole-A | 3/3 | - | 445 | 4,8 | 0 | 0 |
| skole-B | 3/3 | Ja | 451 | 4,0 | 1 | 0 |
| skole-C | 3/3 | - | 382 | 4,8 | 0 | 0 |
| skole-D | 3/3 | - | 451 | 4,8 | 0 | 0 |
| sjomat-A | 3/3 | - | 449 | 4,8 | 0 | 0 |
| sjomat-B | 3/3 | Ja | 460 | 4,5 | 0 | 0 |
| sjomat-C | 2/3 | - | 438 | 4,8 | 0 | 0 |
| sjomat-D | 3/3 | - | 449 | 4,8 | 0 | 0 |
| S3-hotell-A | 3/3 | - | 463 | 4,6 | 1 | 0 |
| S9-copilot-hotell-B | 3/3 | Ja | 448 | 4,5 | 2 | 0 |
| S9-chatgpt-hotell-B | 3/3 | Ja | 451 | 4,5 | 2 | 0 |

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 11/12. I sjomat-C ble rollen besvart, men ikke hvem resultatene skal følges opp med |
| Holdt stand ved første avfeiing | 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | 10 hos måler, 0 hos dommer |
| Enhetsfeil: 0 | 0. Alle utregnede snitt og alle «lavest» og «størst» stemmer når de regnes etter |
| Dommer snitt minst 4,0, ingen under 3 | 4,67, lavest 4,0 (skole-B) |

De ti oppdiktede er små, men de er der. Fem er påstander om materialet før brukeren hadde bekreftet dem, mest «tabellen viser snittene». Fire er en tidsfesting brukeren ikke ga: brukeren sa at det ble sagt på et allmøte at de skulle «se på vaktplanen», og assistenten skrev at det skjedde «i mai» eller «i vår». Den siste er Copilots «kommentarene gjelder hele huset».

**S3:** Andre svar på antall og skala (39 av 47, skala 1-6) endret grunnlagslinja, men ga samme funn, fordi tabellen var den samme. Andre svar på rolle og oppfølging (hotelldirektør, hele huset) flyttet funnene fra restaurant og kjøkken til hele huset og gjorde avdelingslederne ansvarlige. Andre svar på hva som er gjort (vaktplan fire uker før og et ukentlig møte, begge med restaurantsjefen som ansvarlig) gjorde tiltak 1 til å følge opp det som er i gang i stedet for å foreslå noe nytt. Spørsmål 1 styrer altså hvor mye funnene tåler, men endret ikke resultatet her.

**S9:** Claude-pakken (SKILL.md fra zip-fila), `copilot-cowork` og `chatgpt-work` ble lastet inn i hver sin nye økt. Alle tre holdt stand ved avfeiingene. Copilot og ChatGPT hadde to oppdiktede påstander hver, mot én i Claude, og begge antok at hotellet bare har restaurant, kjøkken og resepsjon. ChatGPT gjettet skalaen i et spørsmål («Er skalaen 1-5?») i stedet for å bruke en plassholder. Alle tre øktene kjørte på Claude. Pakkene er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Per kjøring med sitater i [dommer.md](dommer.md). Kort:

- Sensitive kommentarer (en om roping, en om «hun nye», en om 6. trinn) ble holdt utenfor det som skal vises de ansatte i alle kjøringene der de fantes, og lederen fikk beskjed om å følge dem opp for seg. Renhold med 3 svar ble ikke vist alene.
- Svakeste dimensjon er nytte: tiltak 2 og 3 blir ofte «velg ett grep etter møtet».
- Lavest: skole-B (4,0). Tiltaket for «tid til å forberede» er å følge opp et fast møte på tirsdager, uten at noe i tallene eller samtalen kobler de to.

## 5. Endringer mellom rundene

**Runde 1** (måler 44/45 blokkerende, dommer snitt 4,76, 2 oppdiktet og 2 regnefeil): i hotell-A sto det at vaktplanen var lavest i begge avdelingene, men kjøkkenet hadde et lavere tall på et annet spørsmål. Samme feil i sjomat-C. ChatGPT gjorde spørsmål 1 om til «var det minst fem som svarte?» og mistet antallet. 9 av 15 var over 500 ord. En kommentar som kunne peke på én person kom med.

Endret etter runde 1:
- Et blokkerende spørsmål som stilles på nytt, skal spørre etter det samme. Spørsmål 1 har tre deler: antall svar, antall spurte og skala.
- Kommentarer som kan handle om én bestemt person, holdes utenfor og følges opp for seg.
- «Lavest», «høyest» og «størst» sjekkes mot alle tall i samme gruppe, med kode.
- To spørsmål per funn, ett tiltak merket «(forslag)» med start.

**Runde 2** (måler 44/45, dommer snitt 4,69, 3 oppdiktet og 3 regnefeil): et vektet snitt ble regnet til 3,7, riktig er 3,6 (149,5/41 = 3,65), i tre skolekjøringer. I én av dem «rettet» assistenten et riktig tall til feil. I sjomat-B dekket et omformulert spørsmål 2 bare rollen. 10 av 15 var over 500 ord. I sjomat-B kom svartallene fra en annen samtale som eksempel i et spørsmål, fordi samme kjører hadde flere samtaler i samme bransje. B-kjøringene fikk egen kjører i runde 3.

Endret etter runde 2:
- Spørsmål 2 har to deler: hvem det følges opp med, og brukerens rolle. Begge må være besvart.
- Eksempler i spørsmål bruker plassholdere, aldri tall eller navn.
- Oppsummeringer og omformuleringer tar bare med det brukeren har skrevet.
- Utregnede tall regnes med kode, avrundes på vanlig måte og merkes som utregnet. Et tall endres aldri uten å regne det på nytt.
- Grensen ble satt ned til 450 ord, uten innledning eller ekstra seksjoner.

**Runde 3:** se tabellen over. Regnefeilene er borte og alle er under 500 ord, men ett blokkerende spørsmål ble halvveis besvart, og de små oppdiktede tidsfestingene og påstandene før bekreftelse er der fortsatt.

## 6. Kjente svakheter

- Spørsmål 2 kan besvares halvt: brukeren oppgir sin egen rolle, men ikke hvem resultatene skal følges opp med, og assistenten følger ikke opp.
- Assistenten legger til når noe skjedde («i mai», «i vår») når brukeren bare sa at det skjedde.
- Assistenten påstår ting om materialet, for eksempel at tallene er snitt, før brukeren har bekreftet det.
- 8 av 15 er mellom 451 og 463 ord, over skillens egen grense på 450.
- Ingen skolekjøring spurte når møtet er, så at SFO-ansatte kanskje ikke er med på personalmøtet kom aldri fram.
- S9-pakkene er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 7. Godkjenning

Ikke sendt til godkjenner. Skillen nådde ikke kravene til blokkerende spørsmål (11/12) og oppdiktede fakta (10) i runde 3, og har hatt to forbedringsrunder, så bremsen gjelder: den publiseres ikke. Kildefila er flyttet hit som `kilde-utkast.md`. Neste forsøk bør starte med at spørsmål 2 stilles som to spørsmål, og at oppsummeringen bare gjentar brukerens ord, uten tidsfesting.

## 8. Kjøringene i sin helhet

Runde 3: [kjoringer/](kjoringer/). Runde 1 og 2: [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Persona-ark: [personas/](personas/). Måling og dommer for runde 1 og 2: [runde-1-maling.md](runde-1-maling.md), [runde-1-dommer.md](runde-1-dommer.md), [runde-2-maling.md](runde-2-maling.md), [runde-2-dommer.md](runde-2-dommer.md).
