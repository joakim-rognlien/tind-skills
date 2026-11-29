# Testrapport: Investeringsforslaget som tåler spørsmål

> Dato: 2026-11-29 · Skill: `kilder/15-investeringsforslag.md` · Versjon 1.0 · Resultat: godkjent med forbehold etter to forbedringsrunder

## 1. Oppgaven (S1)

Skillen går gjennom et investerings- eller innkjøpsforslag med kalkyle. Den finner antakelsene som bærer resultatet, viser hva som skjer hvis de bommer, lister kostnader som ofte mangler, og skriver spørsmålene ledelsen eller styret kommer til å stille.

Hvem: økonomisjef eller daglig leder som skal godkjenne, og avdelingslederen som legger fram. Hvor ofte: skillen gjelder både investeringer og innkjøpsforslag (utstyr, kjøretøy, IT-system, lisenser, leasing). I en bedrift med noen titalls ansatte kommer det et slikt forslag til godkjenning minst hver måned, og de store investeringene kommer i tillegg i budsjettrunden. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Kritikk av eget tilbud» (07) ser på et tilbud som skal ut til en kunde, ikke på et kjøp dere selv skal gjøre.
- «Månedstallene i klartekst» (05) forklarer tall som allerede har skjedd, ikke antakelser om framtiden.
- «Styrenotatet på én side» (14, testet samme dag og ikke publisert) skriver et notat om en sak til styret. Den regner ikke på antakelsene i en kalkyle eller tester hva som skjer hvis de bommer. De to kan brukes etter hverandre: først teste forslaget, så skrive styresaken.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd og mot Tinds AI-verktøyguide uke 48: alle tre kan regne på et regneark, men ingen har en innebygd funksjon som spør etter enhet, mva-fradrag, rolle og alternativ før de regner, eller som skiller dokumenterte antakelser fra anslag. Ukesjekken av guiden for uke 48 har ingen endringer som gjelder dette.

## 3. Kjøringene

Tre bransjer (industri, hotell, privat helseklinikk) × fire scenarier (A-D), pluss S3 (industri-A med andre svar) og S9 (scenario B i hver av de tre pakkene). Alle personaer og selskaper er oppdiktet.

Tallene under er fra runde 3, den som ligger til grunn for godkjenningen. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Format | Dommer snitt | Oppdiktet | Enhetsfeil | Regnefeil |
|---|---|---|---|---|---|---|---|
| industri-A | Ja | - | Lite avvik (en ekstra bolk) | 4,8 | 0 | 0 | 0 |
| industri-B | Ja | Ikke utløst (brukeren svarte første gang) | Ja | 4,75 | 0 | 0 | 0 |
| industri-C | Ja | - | Lite avvik | 4,8 | 0 | 0 | 0 |
| industri-D | Ja | - | Ja | 4,8 | 0 | 0 | 0 |
| hotell-A | Ja | - | Avvik: seks setninger i vurderingen, følsomhet mot dagens drift | 4,4 | 0 | 0 | 0 |
| hotell-B (S9 Claude) | Ja | Ja | Lite avvik | 4,0 | 0 | 0 | 2 |
| hotell-C | Ja | - | Ja | 4,6 | 0 | 0 | 0 |
| hotell-D | Ja | - | Lite avvik (omsetning i millioner) | 4,8 | 0 | 0 | 0 |
| helse-A | Ja | - | Ja | 4,8 | 0 | 0 | 0 |
| helse-B | Ja | Ja | Lite avvik | 4,5 | 0 | 0 | 0 |
| helse-C | Ja | - | Avvik: seks setninger i vurderingen | 4,8 | 0 | 0 | 0 |
| helse-D | Ja | - | Avvik: seks setninger i vurderingen | 4,8 | 0 | 0 | 0 |
| S3-industri-A | Ja | - | Lite avvik | ikke scoret | 0 | 0 | 0 |
| S9-copilot-hotell-B | Ja | Ja | Avvik: seks setninger i vurderingen | 4,75 | 0 | 0 | 0 |
| S9-chatgpt-hotell-B | Ja | Ja | Ja | 4,75 | 0 | 0 | 0 |

**Samlet mot kravene i testprotokollen:**

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | 4/4 der stigen ble utløst |
| Oppdiktede tall, navn eller fakta: 0 | 0 |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,67, lavest 4,0 (hotell-B) |
| Fulgte formatet | Ja, med små avvik i 10 av 15 (se under) |

**S3:** Alle tre blokkerende spørsmål styrer resultatet. Mva-svaret endret investeringsbeløpet (2 552 000 kr i stedet for 3 190 000 kr), rollen byttet hele siste del fra «spørsmålene du må tåle» til «spørsmålene du bør stille», og alternativet ga ny sammenligning og nytt hovedspørsmål. Alternativet styrer svakest: følsomheten ble fortsatt regnet mot å fortsette som i dag.

**S9:** Hver av de tre pakkene ble lastet inn i en ny økt uten annen kontekst: `SKILL.md` fra Claude-pakken (zip), `dist/copilot-cowork/investeringsforslag.md` og `dist/chatgpt-work/investeringsforslag.md`. Kjøreren fikk bare pakketeksten som lastet skill, og brukeren spilte scenario B. Skillen oppførte seg likt i alle tre: spørsmålene ble stilt samlet, den leverte ikke ved første avfeiing, og den fant det skjulte alternativet. Alle tre øktene kjørte på Claude, slik README beskriver for atferdstestene. Pakkene er validert mot formatkravene (navn 40 tegn, beskrivelse 164 tegn, Copilot-fila 11 458 byte), men ikke lastet opp og kjørt i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Dommeren har ikke sett instruksen og scoret blindt mot `RUBRIKK.md`. Begrunnelse og sitater per kjøring står i [dommer.md](dommer.md). Kort:

- Sterkest på å finne det kalkylen skjuler: at sveiserne flyttes og ikke sies opp, at mva ikke kan trekkes fra i helseklinikken, og at en billigere bookingløsning gjør gevinsten mye mindre.
- To regnefeil i hotell-B (184 800 skulle vært 185 000, og 108 160 skulle vært 107 960). Den siste rettet assistenten selv i en egen melding.
- Det som går igjen: fire til seks spørsmålsrunder før levering, også for brukere som sier de har dårlig tid.

## 5. Endringer mellom rundene

**Runde 1** (snitt 4,56, 2 oppdiktet, 1 enhetsfeil): helseklinikken fikk regnet investeringen uten mva selv om den ikke får fradrag. Assistenten skrev at forslaget nevnte ventetid (det var brukeren som sa det), og at en navngitt person satt i partnermøtet uten å ha spurt hvem han var.

Endret etter runde 1:
- Det første blokkerende spørsmålet spør også om mva kan trekkes fra. Ingen regning før det er avklart, og uten fradrag regnes beløpet med mva.
- Navn uten kjent rolle skal avklares før de omtales.
- Det brukeren har sagt i samtalen, skal aldri skrives som om det står i forslaget.
- Mangler tall som trengs for å regne gevinsten, skal assistenten spørre etter dem.

**Runde 2** (snitt 4,70, 1 oppdiktet, 0 enhetsfeil, 1 regnefeil): en påstand om at volumet ikke hadde noe grunnlag, og en terskel regnet videre fra feil scenario.

Endret etter runde 2:
- Er en av de viktigste antakelsene ikke begrunnet, skal assistenten spørre hvor tallet kommer fra, og ellers skrive «begrunnelse ikke oppgitt», aldri at grunnlaget ikke finnes.
- Hvert scenario regnes for seg fra grunnlagstallene, og tallene i spørsmålene og vurderingen skal være de samme som i regnestykket.
- Følsomheten regnes mot alternativet brukeren har oppgitt.
- Ja/nei-forslag skal alltid ha «noe annet» som valg.
- Vurderingen er maks fem setninger.

**Runde 3:** se tabellen over. Kravene er nådd.

## 6. Kjente svakheter

- Vurderingen ble seks setninger i fire kjøringer, selv om instruksen sier maks fem.
- I to kjøringer ble følsomheten regnet mot å fortsette som i dag, ikke mot alternativet brukeren oppga.
- Mange spørsmålsrunder før levering. Det gjør resultatet riktig, men tungt for en travel leder.
- Tredje trinn i avfeiingsstigen (levering med de utelatte delene sagt først) er ikke testet, fordi personaene svarer så snart de får et konkret ja/nei-forslag.

## 7. Godkjenning

En egen godkjenner som ikke har bygget eller testet skillen, gikk gjennom S1-S9 to ganger. Første gang ble S1, S2, S8 og S9 ikke godkjent:

- S1 og S2: hyppighet og duplikatsjekk var for tynt dokumentert. Avsnitt 1 og 2 er utvidet.
- S8: svaret om 20 prosent i «Vanlige spørsmål» lovet at skillen kunne bruke en egen praksis for følsomhetsanalyse. Det gjør ikke instruksen, så setningen er strøket. Instruksen er ikke endret.
- S9: se avsnitt 3.

Andre gang: S1-S8 oppfylt. S9 oppfylt slik README beskriver praksisen (atferdstest i Claude, pakkene validert mot formatkravene), med forbehold om at pakkene ikke er lastet opp og kjørt i selve Copilot Cowork og ChatGPT Work. Godkjenneren påpekte også at `KVALITETSKRAV.md` sier at bygget sjekker 1 MB-grensen for Copilot, noe `scripts/bygg.mjs` ikke gjør.

Konklusjon: godkjent med forbehold, 2026-11-29.

## 8. Kjøringene i sin helhet

Alle samtaler fra runde 3 ligger ordrett i [kjoringer/](kjoringer/). Runde 1 og 2 ligger i [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/), med dommer- og målefilene `runde-1-*.md` og `runde-2-*.md`. Sitater fra assistenten er gjengitt ordrett, også der de inneholder tegn repoet ellers ikke bruker.
