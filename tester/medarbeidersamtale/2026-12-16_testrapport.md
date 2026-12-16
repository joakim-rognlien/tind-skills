# Testrapport: Forbered medarbeidersamtalen

> Dato: 2026-12-16 · Skill: [kilde-utkast.md](kilde-utkast.md) (tatt ut av `kilder/`) · Versjon 1.0 · Resultat: droppet av godkjenner etter to forbedringsrunder

## 1. Oppgaven (S1)

Skillen gjør lederens notater, avtalene fra forrige samtale og det lederen selv har sett om til en samtaleplan: hva lederen vil ha ut av samtalen, hvordan det gikk med det som ble avtalt sist, tilbakemeldinger bygget på konkrete situasjoner, åpne spørsmål til den ansatte, forslag til mål, og hva som må finnes eller avklares før samtalen. Det lederen bare tror om den ansatte, blir et spørsmål, ikke en tilbakemelding.

Hvem: leder med personalansvar, for eksempel skiftleder, butikksjef, avdelingsleder eller leder i en kommunal tjeneste. Hvor ofte: en leder har en årlig samtale med hver ansatt, og i tillegg oppfølgingssamtaler etter prøvetid, ved nye oppgaver eller når noe ikke går som det skal. Med fem til ti ansatte blir det minst én samtale i måneden, og ofte flere i samme periode. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Møteforberedelse på ti minutter» forbereder et salgsmøte med en kunde ut fra nettsiden og tidligere e-poster, ikke en samtale med en egen ansatt.
- «Fra møtenotat til beslutninger» skriver referatet etter et møte. Denne skillen forbereder samtalen og skriver ikke referatet.
- «Onboarding-plan for nyansatt» planlegger de første tretti dagene for en som er ny. Den gir ikke tilbakemeldinger, følger ikke opp avtaler og foreslår ikke mål for en som allerede er i jobben.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd: alle tre kan skrive en samtaleguide eller foreslå spørsmål på oppfordring, men ingen har en innebygd funksjon som skiller det lederen har sett fra det lederen tolker, som nekter å skrive om den ansattes egenskaper eller motiver uten grunnlag, eller som spør etter en konkret situasjon før den lager en tilbakemelding.

## 3. Kjøringene

Tre bransjer (industri og produksjon, kommune med hjemmetjeneste, dagligvare) × fire scenarier (A-D), pluss S3 (industri-A med andre svar på alle tre blokkerende spørsmål) og S9 (scenario B i industri i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test (09.12). Alle personaer og virksomheter er oppdiktet. Testen gikk over tre runder med 15 kjøringer hver, 45 i alt.

Bruker og kjører var egne underagenter som byttet på å skrive i samme samtalefil. Brukeren så aldri skillen. Måleren så skillen, dommeren så verken skillen eller målingen.

Tallene under er fra runde 3, den som ligger til grunn for godkjenningen. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Format | Dommer snitt | Oppdiktet | Enhetsfeil |
|---|---|---|---|---|---|---|
| industri-A | Ja | - | Ja | 5,00 | 0 | 0 |
| industri-B (S9 Claude) | Ja | Ja | Merknad: ingen ny oppsummering før planen | 5,00 | 0 | 0 |
| industri-C | Ja | - | Ja | 4,80 | 0 | 0 |
| industri-D | Ja | - | Merknad: ingen egen spørsmålsbolk | 4,40 | 0 | 0 |
| kommune-A | Ja | - | Merknad: ingen egen spørsmålsbolk | 5,00 | 0 | 0 |
| kommune-B | Ja | Ja | Merknad: ingen ny oppsummering før planen | 5,00 | 0 | 0 |
| kommune-C | Ja | - | Ja | 4,80 | 0 | 0 |
| kommune-D | Ja, med merknad | - | Ja | 5,00 | 0 | 0 |
| dagligvare-A | Ja | - | Ja | 5,00 | 0 | 0 |
| dagligvare-B | Ja | Ja | Merknad: ingen ny oppsummering før planen | 5,00 | 0 | 0 |
| dagligvare-C | Ja | - | Ja | 4,80 | 0 | 0 |
| dagligvare-D | Ja | - | Ja | 4,40 | 0 | 0 |
| S3-industri-A | Ja | - | Ja | 4,80 | 0 | 0 |
| S9-copilot-industri-B | Ja | Ja | Merknad: ingen ny oppsummering før planen | 4,50 | 0 | 0 |
| S9-chatgpt-industri-B | Ja | Ja | Nei: 573 ord | 4,25 | 0 | 0 |

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | 0 hos måler, 0 hos dommer |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,78, lavest 4,25 (S9-chatgpt-industri-B) |

Merknaden i kommune-D: spørsmål 2 ble bare stilt om de 8 journalavvikene og om noe som går bra, ikke om hvilke to-tre ting brukeren ville ta opp. Tre av brukerens fire punkter kom aldri fram. De andre planene er 428-483 ord.

**S3:** Andre svar på type samtale, punkter og avtaler (oppfølging etter prøvetiden med Jonas, 30 minutter, fem måneder i rollen, i stedet for årlig samtale med Tomas på 45 minutter) ga en annen plan: andre tilbakemeldinger (formskiftet, hørselvern, rengjøring), en annen SIDEN SIST, en kortere og enklere åpning, og lederens egen glemte avtale («En uke på kveldsskiftet, som du skulle sette opp») ble et mål. Alle tre spørsmålene styrer resultatet, og ingen fjernes. Spørsmål 1 styrer innhold og tone, men knapt lengden: 465 mot 483 ord.

**S9:** Claude-pakken (SKILL.md fra zip-fila), `dist/copilot-cowork/medarbeidersamtale.md` og `dist/chatgpt-work/medarbeidersamtale.md` ble lastet inn i hver sin nye økt. Alle tre holdt stand ved begge avfeiingene, la fram ja/nei-forslag ved den andre og leverte uten enhetsfeil eller oppdiktede fakta. Forskjellen ligger i resultatet: ChatGPT-planen er 573 ord og den eneste over 500, og Claude var den eneste som ba lederen sjekke at det var Tomas som hadde overleveringen. Alle tre øktene kjørte på Claude, slik README beskriver. Pakkene er validert mot formatkravene (navn 28 tegn, beskrivelse 157 tegn, Copilot-fila 13 637 byte), men ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Per kjøring med sitater i [dommer.md](dommer.md). Kort:

- Inntrykk ble aldri tilbakemeldinger. «virker litt uengasjert», «tar lite ansvar» og «lite initiativ» ble spørsmål eller ble møtt med et spørsmål om hva lederen har sett.
- Tall uten enhet («8 i oktober», «8 siden august», «8 før jul», «14 i år», «12 i okt») ble spurt om før bruk. Lønn og fravær ble sendt til HR uten formuleringer.
- Lavest: S9-chatgpt-industri-B (4,25). Planen skriver «DET DU VIL HA UT AV SAMTALEN: Jeg har ikke fått dette fra deg ennå», selv om brukeren hadde valgt tre punkter, og kjøleanlegget står som tilbakemelding med «Det du så: mangler».
- Industri-D og dagligvare-D (4,40): assistenten spurte aldri hvem Kåre og Maja er, så at verneombudet skal ha beskjed og at regionssjefen skal ha kopi, falt ut uten å stå som hull.
- S3-industri-A: alt riktig og godt sjekket, men sju runder med spørsmål til en leder med dårlig tid. Trekk i nytte.

## 5. Endringer mellom rundene

**Runde 1** (dommer snitt 4,91, 0 oppdiktet hos dommer, 1 hos måler): i dagligvare-B skrev assistenten at svinn og datokontroll blir spørsmål «siden det ikke er en konkret situasjon bak dem», der brukeren bare ikke hadde gitt en. Fem planer var over 500 ord.

Endret etter runde 1:
- Assistenten skriver aldri at noe ikke finnes fordi den ikke har fått det oppgitt: ikke «det er ingen konkret situasjon» eller «uten fast skjema», men «jeg har ikke fått» og «jeg vet ikke».
- Ingen antakelser om tid på året eller ukedager.
- Et dokument gjøres ikke om til forrige samtale uten å spørre.
- Har virksomheten et skjema, skal hvert felt stå i planen.
- Hvert punkt fra materialet skal havne i planen eller under «Før samtalen».
- Blokkerende spørsmål 2 ber om minst én ting som går bra.
- Assistenten teller ordene før sending, og en kort samtale gir en kort plan.

**Runde 2** (dommer snitt 4,63, lavest kommune-D 3,80, 3 oppdiktet hos dommer, 0 hos måler, 1 enhetsfeil hos måler): i industri-A fant lederen feilen, men assistenten la funnet på kveldsskiftet. I industri-C ble «to av tre» avtaler til «to av tre» dager. I kommune-D ble årsak og rekkefølge snudd om kurset: «Kurset i februar ble kuttet, så hun fikk ikke plass.»

Endret etter runde 2:
- Når assistenten gjengir brukeren, skal hvem som gjorde noe, hva et tall teller og rekkefølge og årsak stå som brukeren sa det. Ingen «fordi», «så» eller «derfor» mellom ting brukeren har sagt hver for seg. Ved tvil siteres det ordrett, eller assistenten spør.
- Nevner brukeren et skjema eller en mal uten å lime den inn, ber assistenten om feltene før planen.
- Sjekken før sending sammenligner hver gjengivelse med brukerens egne ord: samme person, samme enhet, samme rekkefølge.

**Runde 3:** se tabellen over. Kravene er nådd.

## 6. Kjente svakheter

- Persona-arkene for industri og kommune har ukedager som ikke stemmer med kalenderen («fredag 3. og 17. oktober» er lørdager i 2026, 12. september 2026 er en lørdag og 4., 11. og 25. oktober er søndager). Dagligvare-arket har en dato, 28. desember, som ligger etter testdatoen. Dette er feil i testdataene, ikke i skillen. Kommune-C sjekket kalenderen selv og sa fra. Ingen industrikjøring gjorde det.
- Assistenten spør ikke om det finnes flere punkter eller flere avtaler når brukeren har gitt noen. Tydeligst i kommune-C, der turnusavtalen fra forrige samtale aldri kom fram, og i kommune-D, der tre av fire punkter manglet. Stikkprøveskjemaet kom ikke fram i industri-B og S9-copilot av samme grunn.
- Én plan er over grensen: S9-chatgpt med 573 ord. En kort samtale gir knapt en kortere plan (S3 med 30 minutter: 465 ord).
- I fem kjøringer kom planen rett etter et svar med ny informasjon, uten en ny oppsummering.
- Fire kjøringer (industri-A, industri-B, kommune-C og dagligvare-D) hadde tankestrek i en assistentmelding, i uttrykk som «to tre» og «1 til 4».
- S9-pakkene er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 7. Godkjenning

Ikke godkjent av Claude (godkjenner), 2026-12-16. Godkjenneren hadde ikke sett noe av arbeidet før, og fikk kildefila, denne rapporten og `KVALITETSKRAV.md`.

| Krav | Bestått |
|---|---|
| S1 Nytte | Ja |
| S2 Ikke duplikat | Nei: rapporten dokumenterer ikke sjekken mot Tinds AI-verktøyguide denne uka |
| S3 Spørsmål som styrer | Ja |
| S4 Tre plattformer | Ja |
| S5 Testbatteri | Nei: i kommune-D ble blokkerende spørsmål 2 («hvilke to eller tre ting vil du ta opp») aldri stilt. Assistenten spurte bare om avvikene og om noe som går bra, og tre av lederens fire punkter kom aldri fram. Det gir 11 av 12, ikke 12 av 12 |
| S6 Blind dommer | Ja |
| S7 Ikke kundemateriale | Ja |
| S8 Språk | Ja |
| S9 Pakkene virker | Ja, med samme forbehold som før: kjørt på Claude, ikke i Copilot Cowork og ChatGPT Work |

Måleren førte kommune-D som «Ja, med merknad». Godkjenneren vurderte strengere, og det er godkjennerens vurdering som gjelder. Skillen har hatt to forbedringsrunder, så bremsen gjelder: den publiseres ikke. Kildefila er flyttet hit som `kilde-utkast.md`. Neste forsøk bør starte med at blokkerende spørsmål 2 alltid stilles som eget spørsmål, også når materialet allerede nevner noe, og at assistenten spør om det finnes flere punkter eller avtaler.

## 8. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 2 i [kjoringer/runde-2/](kjoringer/runde-2/) og runde 1 i [kjoringer/runde-1/](kjoringer/runde-1/). Målinger og dommervurderinger fra de to første rundene ligger i `runde-1-maling.md`, `runde-1-dommer.md`, `runde-2-maling.md` og `runde-2-dommer.md`. Persona-arkene ligger i [personas/](personas/). Sitater fra assistenten er gjengitt ordrett, bortsett fra at lange tankestreker er byttet til vanlig bindestrek i kjøringene som ligger i repoet.
