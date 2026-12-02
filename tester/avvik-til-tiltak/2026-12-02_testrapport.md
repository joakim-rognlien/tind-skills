# Testrapport: Fra avvik til tiltak

> Dato: 2026-12-02 · Skill: Fra avvik til tiltak (utkast, ikke publisert) · Resultat: ikke bestått etter to forbedringsrunder, går tilbake i køen

## 1. Oppgaven (S1)

Skillen gjør en liste med avvik, reklamasjoner, klager eller hendelser om til mønstre, mulige årsaker og tiltak med ansvarlig rolle. Den teller selv, viser hvilke registreringer som hører til hvert mønster, merker årsaker som ikke bekreftet og løfter ut personskader og nesten-ulykker.

Hvem: driftsleder, kvalitetsansvarlig eller daglig leder i virksomheter som fører avvik. Hvor ofte: før hver avviksgjennomgang, typisk månedlig eller kvartalsvis.

## 2. Ikke et duplikat (S2)

Sjekket mot `dist/nettside/innhold.json`. Nærmeste er «Svarbibliotek fra egne henvendelser» (kundeservice) og «Månedstallene i klartekst». Ingen av dem grupperer avvik i mønstre eller foreslår tiltak med ansvarlig og måling.

## 3. Kjøringene

Tre bransjer (bilverksted, sjømat, elektro og installasjon) × fire scenarier (A-D), pluss S3 (bilverksted-A med andre svar) og S9 (scenario B i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test. Alle personaer og virksomheter er oppdiktet. Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Krav | Resultat runde 3 |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | Ja i 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | **Måler 1, dommer 2 (ikke bestått)** |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,83, lavest 4,60 (elektro-D og sjomat-D) |

**S3:** Alle tre blokkerende spørsmål endret resultatet. Spørsmålet om roller endret mest (hele Ansvarlig-kolonnen), dekningen fjernet andelene, og hva som er viktigst endret rekkefølgen på mønstrene. Ingen spørsmål fjernes. **S9:** Claude-, Copilot- og ChatGPT-pakken holdt alle stand i scenario B, kjørt i nye økter på Claude.

**Om testoppsettet:** Bruker og kjører var egne underagenter. Hver tur ble kjørt av en ny agent som leste samtalen så langt og skrev neste replikk, fordi direkte meldinger mellom agentene ikke var tilgjengelige i dette miljøet. Brukeren så aldri skillen, og dommeren så aldri skillen eller målingen.

## 4. Dommerens vurdering

Per kjøring i [dommer.md](dommer.md). Mønstrene er talt riktig, årsaker er merket «ikke bekreftet» med en konkret sjekk, og farlige saker løftes ut i alle 15. Ingen enhetsfeil, også med blandede enheter i D-scenarioene.

Det som felte skillen i runde 3:
- bilverksted-B (måler): «Nr. 3 ble fanget av en kontroll, nr. 1 og 9 ble ikke det.» Lista sier ikke hvordan nr. 9 ble oppdaget.
- bilverksted-B (dommer): «tre av avvikene gjelder hjulbolter etter dekkskift» i samtalen før levering. Lista sier det om to. Rettet av assistenten selv før leveransen.
- elektro-D (dommer): «for eksempel til DSB eller Arbeidstilsynet» i samtalen før levering, eksterne parter ingen hadde nevnt.

## 5. Endringer mellom rundene

**Runde 1** (snitt 4,76, 2 oppdiktet + 2 i S3, 2 tellefeil): «alle tre gjaldt dekkskift» når lista sa det om to, og «kunden oppdaget alle tre selv».

Endret etter runde 1:
- Spør om hva som allerede er prøvd i samme runde som et blokkerende spørsmål.
- Spør etter manglende deler (hull i nummereringen, samleposter som «Annet»).
- «Det lista viser» sjekkes mot hver registrering. Står noe bare i noen, skriv hvor mange, aldri «alle».
- Alle HMS-hendelser og nesten-ulykker løftes ut. Ingen datoer eller frister brukeren ikke har gitt, og roller uten personnavn.

**Runde 2** (snitt 4,80, 1 oppdiktet hos dommer, 1 tellefeil hos måler): «ligger spredt i andre kategorier» om noe lista ikke sier, «begge måtte bestilles på nytt» når det sto i én, og en ekstern transportør ingen hadde nevnt.

Endret etter runde 2:
- Samme regel for «begge» som for «alle».
- Ingen eksterne parter som verken står i lista eller er nevnt av brukeren.
- Ingenting om hva som ligger utenfor lista eller hvordan den er ført, uten grunnlag.
- Ny «Sjekk før du leverer»: hver setning om virksomheten skal ha grunnlag i lista eller i det brukeren har skrevet.

**Runde 3:** 1-2 oppdiktet. Kravet er 0, og bremsen i `KVALITETSKRAV.md` stopper skillen etter to forbedringsrunder.

## 6. Hva som må til neste gang

Leveransene ble renere for hver runde. Det som gjenstår, er mest påstander i samtalen før levering, der assistenten tenker høyt om lista. Sjekken før levering gjelder bare sluttresultatet. Neste forsøk bør la samme sjekk gjelde alle meldinger, og be assistenten sitere registreringen når den sier noe om hvordan en sak ble oppdaget eller hvem som er involvert.

## 7. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 1 og 2 i [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Målinger og dommervurderinger fra runde 1 og 2 ligger i `runde-1-*.md` og `runde-2-*.md`. Utkastet til kildefila ligger i [kilde-utkast.md](kilde-utkast.md), utenfor `kilder/`, så det ikke bygges eller publiseres.
