# Testrapport: Styrenotatet på én side

> Dato: 2026-11-29 · Skill: Styrenotatet på én side (utkast, ikke publisert) · Resultat: ikke bestått etter to forbedringsrunder, går tilbake i køen

## 1. Oppgaven (S1)

Skillen gjør bakgrunn, tall, e-poster og meninger om en sak til et styrenotat på én side: saken, bakgrunn, alternativer, økonomi, risiko, anbefaling og et forslag til vedtak som kan protokolleres. Det som mangler i grunnlaget, står i en egen bolk til brukeren.

Hvem: daglig leder eller den som forbereder styresaker. Hvor ofte: før hvert styremøte, månedlig eller oftere i de fleste selskaper og foreninger.

## 2. Ikke et duplikat (S2)

Sjekket mot `dist/nettside/innhold.json`. Nærmeste er «Ukesstatus» (08) og «Månedstallene i klartekst» (05). Ingen av dem skriver en sak som styret skal ta stilling til, med alternativer og vedtaksforslag.

## 3. Kjøringene

Tre bransjer (transport og logistikk, eiendomsforvaltning, frivillig organisasjon) × fire scenarier (A-D), pluss S3 og S9. Alle personaer og selskaper er oppdiktet. Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Krav | Resultat runde 3 |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | Ja i alle B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | **2 (ikke bestått)** |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,68, lavest 4,2 (frivillig-C) |

**S3:** Alle tre blokkerende spørsmål (sakstype, anbefaling, enhet og mva) endret resultatet. **S9:** Claude-, Copilot- og ChatGPT-pakken holdt alle stand i scenario B, kjørt i nye økter på Claude.

## 4. Dommerens vurdering

Per kjøring i [dommer.md](dommer.md). Notatene er korte, skiller grunnlag fra vurdering og lister det som mangler. De to oppdiktede fakta i runde 3 er av samme type: assistenten skrev at brukeren hadde hoppet over eller ikke svart på spørsmål som aldri ble stilt (eiendom-B og frivillig-C).

## 5. Endringer mellom rundene

**Runde 1** (snitt 4,64, 2 oppdiktet): assistenten la egne begrunnelser og virkninger inn i anbefalingen.

Endret etter runde 1:
- Begrunnelsen for anbefalingen skal komme fra brukeren. Ellers står «[begrunnelse må fylles inn]».
- Konsekvenser av alternativer som ikke er utredet, skrives «konsekvens ikke utredet».
- Navn uten kjent rolle skal avklares før de omtales.

**Runde 2** (snitt 4,63, 5 oppdiktet): risikopunkter assistenten selv så, havnet i notatet som administrasjonens syn.

Endret etter runde 2:
- Risiko brukeren ikke har nevnt, går ikke i notatet, men i bolken til brukeren som «Mulig risiko å ta stilling til».
- Ja/nei-forslag om anbefalingen skal alltid ha «har ikke landet» og «noe annet» som valg.
- Notatet skrives i nøytral saksform («administrasjonen», ikke «vi»).

**Runde 3:** 2 oppdiktet. Kravet er 0, og bremsen i `KVALITETSKRAV.md` stopper skillen etter to forbedringsrunder.

## 6. Hva som må til neste gang

Feilen i runde 3 ser ut til å komme fra den felles intervjuteksten alle skillene får fra byggeskriptet: når brukeren avfeier spørsmål, skal assistenten si hva den da antar. Det tolkes av og til som at brukeren har hoppet over spørsmål som aldri ble stilt. Neste forsøk bør starte med å stramme den formuleringen, og da må den testes for alle skillene, ikke bare denne.

## 7. Kjøringene i sin helhet

Runde 3 ligger i [kjoringer/](kjoringer/), runde 1 og 2 i [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Utkastet til kildefila ligger i [kilde-utkast.md](kilde-utkast.md), utenfor `kilder/`, så det ikke bygges eller publiseres.
