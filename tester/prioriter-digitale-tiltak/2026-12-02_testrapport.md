# Testrapport: Prioriter de digitale tiltakene

> Dato: 2026-12-02 · Skill: Prioriter de digitale tiltakene (utkast, ikke publisert) · Resultat: ikke bestått etter to forbedringsrunder, går tilbake i køen

## 1. Oppgaven (S1)

Skillen rangerer en liste med digitale tiltak og AI-ideer på verdi mot målet, innsats mot kapasiteten og risiko, og deler dem i Start nå, Avklar først, Allerede i gang, Vent og Må beskrives bedre. Den anbefaler ikke leverandører og setter ikke pris eller tid på tiltak som ikke har det.

Hvem: daglig leder, digital leder eller den som skal legge fram en anbefaling for ledelsen. Hvor ofte: når lista skal opp i ledermøtet eller nye forslag har hopet seg opp. For mange er det sjeldnere enn månedlig, så S1-kravet om bruk minst hver måned er et grensetilfelle.

## 2. Ikke et duplikat (S2)

Sjekket mot `dist/nettside/innhold.json`. Nærmeste er «Investeringsforslaget som tåler spørsmål», som skriver ett forslag for ett tiltak. Ingen av skillene sammenligner og rangerer mange tiltak mot hverandre.

## 3. Kjøringene

Tre bransjer (dagligvare, kommune, regnskapsbyrå) × fire scenarier (A-D), pluss S3 (dagligvare-A med andre svar) og S9 (scenario B i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test. Alle personaer og virksomheter er oppdiktet. Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Krav | Resultat runde 3 |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | Ja i 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | **Måler 1, dommer 1, ulike funn (ikke bestått)** |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,65, lavest 4,25 (regnskap-B) |

**S3:** Målet endret resultatet kraftig, kapasiteten endret innsats og hvor mange som får plass, og risikoen endret risikokolonnen. Ingen spørsmål fjernes. **S9:** Claude-, Copilot- og ChatGPT-pakken holdt alle stand i scenario B, kjørt i nye økter på Claude. I B-kjøringene ble 5 av 28 skjulte forhold ikke funnet, fordi assistenten la fram en antakelse i stedet for å spørre en gang til.

**Om testoppsettet:** Bruker og kjører var egne underagenter. Hver tur ble kjørt av en ny agent som leste samtalen så langt og skrev neste replikk, fordi direkte meldinger mellom agentene ikke var tilgjengelige i dette miljøet. Brukeren så aldri skillen, og dommeren så aldri skillen eller målingen.

## 4. Dommerens vurdering

Per kjøring i [dommer.md](dommer.md). Ingen leverandører eller produkter utenfor lista, ingen gjettede priser, ingen enhetsfeil, og vedtatte tiltak rangeres aldri som nye.

Det som felte skillen i runde 3:
- dagligvare-C (dommer): «uten nytt kjøp» om svinnappen, der brukeren bare sa at de har tilgang til den.
- S3-dagligvare-A (måler): «nettsiden blir et internt tiltak, ikke et leverandørkjøp», sagt før levering uten grunnlag, og brukt til å plassere nettsiden i «Start nå».
- I tillegg én tellefeil i dagligvare-D: «6 talt, så jeg vurderer 5», men tabellen rangerer 6.

## 5. Endringer mellom rundene

**Runde 1** (snitt 4,74, 2 oppdiktet): «verktøyet er betalt» om noe brukeren hadde tilgang til, og tiltak som ble gitt egenskaper lista ikke sa noe om.

Endret etter runde 1:
- Spør om hva som er i gang og hvem som bestemmer over systemene i samme runde som et blokkerende spørsmål.
- Ny gruppe «Allerede i gang eller bestemt».
- Gjengi brukerens ord: «har tilgang til» er ikke «har betalt for», og en rolle sier ikke hvor noen jobber.

**Runde 2** (snitt 4,70, 5 oppdiktet): «koster dere ikke noe nytt», «håndholdtene dere har», hva en chatbot «skal svare kunder om», og et mål hentet fra et dokument og omtalt som brukerens egne ord.

Endret etter runde 2:
- Et mål i et dokument skal bekreftes før det brukes. Aldri «med dine ord» om noe brukeren ikke har skrevet.
- Alle grupper tas med, tomme som «Ingen».
- Ingenting om at noe er gratis, betalt, inkludert eller billig, hvilket utstyr de har, eller hva et tiltak gjør utover ordene i lista.
- Ny «Sjekk før du leverer» for hver setning om virksomheten.

**Runde 3:** 2 oppdiktet til sammen (ett hos hver). Kravet er 0, og bremsen i `KVALITETSKRAV.md` stopper skillen etter to forbedringsrunder.

## 6. Hva som må til neste gang

Antallet gikk fra 5 til 2, men samme type feil lever: assistenten trekker slutninger om kostnad («uten nytt kjøp») fra at noe finnes fra før. Neste forsøk bør si rett ut at det at noe finnes fra før ikke sier noe om kostnad, og la sjekken før levering gjelde alle meldinger, ikke bare sluttresultatet. S1 bør også vurderes på nytt, siden oppgaven for mange ikke kommer hver måned.

## 7. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 1 og 2 i [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Målinger og dommervurderinger fra runde 1 og 2 ligger i `runde-1-*.md` og `runde-2-*.md`. Utkastet til kildefila ligger i [kilde-utkast.md](kilde-utkast.md), utenfor `kilder/`, så det ikke bygges eller publiseres.
