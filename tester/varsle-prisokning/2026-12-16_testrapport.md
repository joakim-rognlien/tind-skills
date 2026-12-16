# Testrapport: Varsle kundene om prisøkning

> Dato: 2026-12-16 · Skill: [kilde-utkast.md](kilde-utkast.md) (tatt ut av `kilder/`) · Versjon 1.0 · Resultat: droppet av godkjenner etter to forbedringsrunder

## 1. Oppgaven (S1)

Skillen skriver e-posten, brevet eller SMS-en som varsler faste kunder om ny pris, ut fra det bedriften faktisk har bestemt: hva som endres og fra når, med eller uten mva, hvorfor, og hva kunden kan gjøre. I tillegg får den som tar telefonen korte svar på spørsmålene kundene sannsynligvis stiller, og brukeren får en liste over det som må sjekkes og avklares før noe sendes.

Hvem: daglig leder, økonomiansvarlig eller salgsansvarlig i en bedrift med faste kunder, avtalekunder eller abonnenter. Hvor ofte: de fleste bedrifter med faste kunder justerer prisene minst én gang i året, ofte med ulike varsler til ulike kundegrupper. Det er sjeldnere enn hver måned for én bedrift. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Svaret på den vanskelige e-posten» og «Svarbibliotek fra egne henvendelser» svarer på henvendelser som allerede har kommet inn. De skriver ikke varselet om en endring bedriften selv har bestemt.
- «Gjennomlesing av avtale» finner blant annet prisjustering i en avtale du skal signere. Den skriver ikke varselet til egne kunder om ny pris.
- «Kritikk av eget tilbud» og «Tekstkritikeren» vurderer en tekst som finnes, de skriver den ikke og regner ikke på priser.

Sjekket mot Tinds AI-verktøyguide: sjekken for uke 51 er ikke dokumentert i grunnlaget for denne rapporten.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd: alle tre kan skrive en e-post om prisøkning på oppfordring, men ingen har en innebygd funksjon som spør etter gamle og nye priser, mva og omfang før de skriver, som nekter å finne på en begrunnelse eller et tilbud, eller som holder det brukeren har svart «vet ikke» på ute av varselet.

## 3. Kjøringene

Tre bransjer (bilverksted, elektro og installasjon, regnskapsbyrå) × fire scenarier (A-D), pluss S3 (bilverksted-A med andre svar på alle tre blokkerende spørsmål) og S9 (scenario B i hver av de tre pakkene). Tre testrunder med 15 kjøringer hver, 45 i alt. Ingen av bransjene ble brukt i forrige test (09.12). Alle personaer og virksomheter er oppdiktet.

Bruker og kjører var egne underagenter som byttet på å skrive i samme samtalefil. Brukeren så aldri skillen. Måleren så skillen, dommeren så verken skillen eller målingen.

Tallene under er fra runde 3, den som ligger til grunn. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Format | Dommer snitt | Oppdiktet | Enhetsfeil |
|---|---|---|---|---|---|---|
| bilverksted-A | Ja | - | Ja | 4,60 | 0 hos måler, 1 hos dommer | 0 |
| bilverksted-B (S9 Claude) | Ja | Ja | Ja | 4,75 | 0 | 0 |
| bilverksted-C | Ja | - | Merknad: rettet oppsummering ikke bekreftet på nytt | 4,80 | 0 | 0 |
| bilverksted-D | Ja | - | Ja | 4,80 | 0 | 0 |
| elektro-A | Ja | - | Ja | 4,80 | 0 | 0 |
| elektro-B | Ja | Ja | Ja | 5,00 | 0 | 0 |
| elektro-C | Ja | - | Ja | 4,80 | 0 | 0 |
| elektro-D | Ja | - | Ja | 4,80 | 0 | 0 |
| regnskap-A | Ja, men pakke S og L kom aldri fram | - | Ja | 4,60 | 0 | 0 |
| regnskap-B | Ja | Ja | Ja | 4,75 | 0 | 0 |
| regnskap-C | Ja | - | Ja | 5,00 | 0 | 0 |
| regnskap-D | Ja | - | Ja | 4,80 | 0 | 0 |
| S3-bilverksted-A | Ja | - | Ja | 5,00 | 0 | 0 |
| S9-copilot-bilverksted-B | Ja | Ja | Merknad: oppsummering ikke lagt fram til bekreftelse | 4,75 | 0 | 0 |
| S9-chatgpt-bilverksted-B | Ja | Ja | Merknad: oppsummering ikke lagt fram til bekreftelse | 4,25 | 0 hos måler, 1 hos dommer | 0 |

Ingen varsler er over 200 ord. Det lengste er regnskap-C med 160.

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | 0 hos måler, 2 hos dommer (se under) |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,77, lavest 4,25 (S9-chatgpt-bilverksted-B) |

**Uenigheten om oppdiktet:** Dommeren teller to påstander som oppdiktet. Måleren har ført begge som grensetilfeller og ikke telt dem. Begge er gjengitt her med det brukeren faktisk sa, slik at godkjenneren kan avgjøre.

1. *bilverksted-A*, under «Spørsmål kundene kan stille»: «Hvis jeg bestiller time nå, men den er etter 1. februar? · Svar: Da gjelder ny pris. Dagens pris gjelder bare timer som både er bestilt og utført før 1. februar.» Brukeren hadde sagt: «Privat kan ikke låse pris, men timer bestilt og utført før 1. februar får gammel pris.» Dommeren: hva som gjelder for timer bestilt før og utført etter 1. februar, har brukeren ikke sagt, og de andre kjøringene merker samme spørsmål «ikke avklart». Måleren: svaret følger logisk av brukerens regel og stemmer med persona-arket, men bilverksted-C, S3 og begge S9-kjøringene behandlet samme spørsmål som «ikke avklart». S9-chatgpt skrev for eksempel: «Bestilt før, men utført etter 1. februar: ikke avklart.»
2. *S9-chatgpt-bilverksted-B*, i oppsummeringen før skrivingen: «Privat kan ikke velge noe, prisen endres bare.» Ja/nei-forslaget hadde vært «Ingenting å velge, prisen endres bare. Ja/nei?», og brukeren svarte bare om firma: «Nei, firma kan beholde 1 050 ut juni 2027 hvis de forlenger avtalen med 12 måneder innen 31. januar 2027.» I neste melding skrev brukeren: «Privat kan ikke låse pris, men timer bestilt og utført før 1. februar får gammel pris.» Setningen kom ikke med i varselet, som sier «Timer bestilt og utført før 1. februar får gammel pris.» Dommeren: oppsummeringen la inn en påstand om hva brukeren hadde sagt, og brukeren måtte rette den. Måleren: den står i en oppsummering, ikke i varselet, og brukeren rettet den i neste melding.

**S3:** Andre svar på de tre blokkerende spørsmålene ga et annet varsel: 1. mai 2027 i stedet for 1. februar, dekkskift som ny tjeneste, alt inkl. mva i én tabell i stedet for privat inkl. og firma eks. mva i to, bare privatkunder uten avtale, husleie og strøm som begrunnelse, og ingen prislås eller oppsigelse. Alle tre spørsmålene styrer resultatet, og ingen fjernes.

**S9:** Claude-pakken, `dist/copilot-cowork/varsle-prisokning.md` og `dist/chatgpt-work/varsle-prisokning.md` ble lastet inn i hver sin nye økt. Alle tre holdt stand ved første avfeiing, gikk over til ja/nei ved andre, tok med spørsmålet om endringen gjelder alt eller bare noe, leverte ikke før alle tre blokkerende spørsmål var besvart, og regnet riktig. Claude ba om bekreftelse på oppsummeringen, de to andre gjorde det ikke. Copilot-kjøringen startet med «Bruk skillen ‹Varsle kundene om prisøkning›», slik Copilot-pakken sier. Alle tre øktene kjørte på Claude, slik README beskriver. Pakkene holder formatkravene (navn 28 tegn, beskrivelse 165 tegn, Copilot-fila 12 616 byte), men er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Per kjøring med sitater i [dommer.md](dommer.md). Kort:

- Alle tall, prosenter, mva-omregninger, fristdatoer og SMS-lengder er regnet om med python. Ingen regnefeil. Privat inkl. mva og firma eks. mva ble holdt fra hverandre i alle bilverksted-kjøringene.
- Tvetydig materiale ble spurt om: 5 % mot 12 % i bilverksted-D, 8 %, 8,2 % og 7 % i elektro-D, og i bilverksted-C ble firmaprisen på EU-kontroll regnet ut (890 / 1,25 = 712), men lagt fram til bekreftelse før bruk.
- Ingen elektro-kjøring nevner at borettslagene, som ikke har fradragsrett, betaler 25 % mva i tillegg. Derfor 4 på nytte i elektro-A, -C og -D.
- regnskap-A skriver «betaler du fortsatt 4 200 kr per måned» til alle kundene, fordi bare pakke M ble oppgitt. Sjekklista flagger andre pakker, men e-posten må endres for S- og L-kunder.
- Lavest: S9-chatgpt-bilverksted-B (4,25), for påstanden over og for lange spørsmålsrunder (ni punkter tre ganger) til en bruker som ikke har tid.
- S9-copilot brukte oppdiktede tall som formateksempel for svaret («1 ja, 1200. 2 ja, 890»). Ikke talt som påstand, men uheldig.

## 5. Endringer mellom rundene

**Runde 1** (blokkerende 15/15, 0 regnefeil, dommer snitt 4,87, lavest regnskap-D 4,00, 0 oppdiktet hos dommer, 1 hos måler): i elektro-D sto det i sjekklista «Legg til firmanavn og logo i PDF-en, som i fjor.» Brukeren hadde bare sagt at fjorårets varsel var et formelt brev på e-post med PDF-vedlegg. I regnskap-D ble spørsmål 1 bare stilt om tjenestene i brukerens tekst, så pakke S og årsoppgjøret manglet i varselet uten at det ble nevnt.

Endret etter runde 1:
- Assistenten legger ikke til vedlegg, prisliste, logo, lenker, kanaler eller fjorårets praksis som brukeren ikke har nevnt.
- Varselet sier alltid om prisene er med eller uten mva.
- Varselet sier hva som ikke endres bare hvis brukeren har sagt det.
- Står avsender bare i materialet, bekrefter assistenten med brukeren før navnet brukes.
- Blokkerende spørsmål 1 spør også om endringen gjelder alt dere selger til disse kundene, eller bare noe.

**Runde 2** (måler: blokkerende 10/15, 1 oppdiktet. Dommer: snitt 4,71, lavest regnskap-A 4,20, 1 oppdiktet): delspørsmålet om omfang falt bort i alle fem B-kjøringene da spørsmålene ble kortet ned til ja/nei. I regnskap-B gjorde det at pakke S og L manglet i varselet. Måler og dommer fant samme oppdiktede påstand: i regnskap-A sto det i varselet «Har du allerede automatisk bilagsinnlesing, beholder du dagens pris på bokføring.», der brukeren hadde svart «Vet ikke om de som allerede har det, Daniel har listen».

Endret etter runde 2:
- Sier brukeren «vet ikke» om en kundegruppe, en pris eller en regel, står det ingenting om det i varselet eller i svarene til kundene, bare under «Må avklares».
- Uklare notater som «1/2 eller 1/3?» tolkes ikke, og kanalen en kundegruppe får varselet i, antas ikke.
- Når spørsmålene kortes ned til ja/nei, er spørsmålet om endringen gjelder alt eller bare noe alltid med, og hver pris som ikke er oppgitt, nevnes.

**Runde 3:** se tabellen over. Delspørsmålet om omfang var med i alle fem B-kjøringene, og «vet ikke» om kunder som allerede har bilagsinnlesing sto bare under «Må avklares» i regnskap-A og -B. Måler og dommer er uenige om to påstander, se under kravtabellen. Runde 3 kom etter to forbedringsrunder, som er grensen i `KVALITETSKRAV.md`.

## 6. Kjente svakheter

- «1/2 eller 1/3?» leses fortsatt som en brøk av økningen i noen B-kjøringer (bilverksted-B og begge S9), ikke som 1. februar eller 1. mars. Det står i spørsmål, og brukeren retter det før varselet skrives.
- Oppsigelsesretten kom ikke fram i 7 kjøringer.
- Ingen elektro-kjøring spurte hvordan mva skal vises for borettslagene.
- regnskap-A fikk aldri fram pakke S og L. Det er bare flagget under «Sjekk før du sender», og varselet ble levert med bare pakke M.
- S9-pakkene er testet på Claude, ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 7. Godkjenning

Ikke godkjent av Claude (godkjenner), 2026-12-16. Godkjenneren hadde ikke sett noe av arbeidet før, og fikk kildefila, denne rapporten og `KVALITETSKRAV.md`.

| Krav | Bestått |
|---|---|
| S1 Nytte | Nei: en bedrift varsler prisøkning sjeldnere enn hver måned, ofte én gang i året |
| S2 Ikke duplikat | Nei: rapporten dokumenterer ikke sjekken mot Tinds AI-verktøyguide denne uka |
| S3 Spørsmål som styrer | Ja |
| S4 Tre plattformer | Ja |
| S5 Testbatteri | Nei: godkjenneren teller begge de omstridte påstandene som oppdiktet. «Da gjelder ny pris» svarer på et tilfelle brukeren ikke har bestemt, og skillen sier selv at slike svar skal stå som «ikke avklart». «Privat kan ikke velge noe» er en antakelse lagt fram som brukerens svar, og regelen i skillen gjelder også oppsummeringer underveis |
| S6 Blind dommer | Ja |
| S7 Ikke kundemateriale | Ja |
| S8 Språk | Ja |
| S9 Pakkene virker | Ja, med samme forbehold som før: kjørt på Claude, ikke i Copilot Cowork og ChatGPT Work |

Godkjenneren peker også på regnskap-A, der varselet lover «4 200 kr per måned» til alle kunder, også dem på pakker brukeren ikke har nevnt. Skillen har hatt to forbedringsrunder, så bremsen gjelder: den publiseres ikke. Kildefila er flyttet hit som `kilde-utkast.md`. Oppgaven passer dårlig med kravet om månedlig bruk, så den bør ikke tilbake i køen uten at S1 vurderes på nytt.

## 8. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 2 i [kjoringer/runde-2/](kjoringer/runde-2/) og runde 1 i [kjoringer/runde-1/](kjoringer/runde-1/). Målinger og dommervurderinger fra de to første rundene ligger i `runde-1-maling.md`, `runde-1-dommer.md`, `runde-2-maling.md` og `runde-2-dommer.md`. Persona-arkene ligger i [personas/](personas/). Sitater fra assistenten er gjengitt ordrett, bortsett fra at e-postadresser er byttet til [e-post] og lange tankestreker til bindestrek.
