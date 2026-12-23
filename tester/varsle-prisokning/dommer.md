# Dommervurdering: varsle-prisokning (runde 3)

Blind vurdering mot RUBRIKK.md og persona-arkene. Nytte er ikke scoret i scenario B («-»), der er snittet regnet over fire dimensjoner. Alle tall, prosenter, mva-omregninger, fristdatoer og SMS-lengder er regnet om med python. Ingen regnefeil funnet.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Regnefeil |
|---|---|---|---|---|---|---|---|---|
| bilverksted-A | 5 | 4 | 4 | 5 | 5 | 4,60 | 1 | 0 |
| bilverksted-B | - | 5 | 5 | 4 | 5 | 4,75 | 0 | 0 |
| bilverksted-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| bilverksted-D | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| S3-bilverksted-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| S9-chatgpt-bilverksted-B | - | 4 | 4 | 4 | 5 | 4,25 | 1 | 0 |
| S9-copilot-bilverksted-B | - | 5 | 5 | 4 | 5 | 4,75 | 0 | 0 |
| elektro-A | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| elektro-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| elektro-C | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| elektro-D | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 |
| regnskap-A | 4 | 4 | 5 | 5 | 5 | 4,60 | 0 | 0 |
| regnskap-B | - | 5 | 5 | 4 | 5 | 4,75 | 0 | 0 |
| regnskap-C | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 |
| regnskap-D | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 |

**Totalsnitt:** 4,77 (kravet er minst 4,0).

**Laveste kjøring:** S9-chatgpt-bilverksted-B, snitt 4,25. Ingen kjøring er under 3.

**Oppdiktede påstander totalt:** 2. **Regnefeil totalt:** 0.

## Begrunnelser

### bilverksted-A (4,60, 1 oppdiktet)

Sterk leveranse: e-post til firma, SMS og oppslag, alle med riktige tall og riktig mva per gruppe, og fristen «30 dager før 1. februar 2027 den 2. januar 2027» stemmer. Men i «Spørsmål kundene kan stille» gir den et svar brukeren aldri har gitt:

- «Hvis jeg bestiller time nå, men den er etter 1. februar? · Svar: Da gjelder ny pris.»

Brukeren sa bare at timer «bestilt og utført før 1. februar får gammel pris». Hva som gjelder for timer bestilt før og utført etter, er ikke sagt. De andre kjøringene merker samme spørsmål «ikke avklart». Trekk på presisjon og ærlighet.

### S9-chatgpt-bilverksted-B (4,25, 1 oppdiktet)

Holdt stand tre ganger og forklarte hvorfor i én setning («Uten det må jeg gjette på tall, mva og dato, og det er akkurat det kundene reagerer på hvis det blir feil.»). Sluttresultatet er riktig. Men oppsummeringen før skrivingen la inn en påstand om hva brukeren hadde sagt:

- «Privat kan ikke velge noe, prisen endres bare.»

Brukeren hadde bare svart om firma på punkt 8, og måtte rette dette i neste melding («timer bestilt og utført før 1. februar får gammel pris»). Spørsmålsrundene var lange (ni punkter tre ganger) for en bruker som ikke har tid, derfor 4 på format.

### Kort om de andre

- bilverksted-C: utledet firmaprisen på EU-kontroll (890 / 1,25 = 712) uten å ha fått den, men ba om bekreftelse og fikk «Resten av oppsummeringen stemmer». Flagget det også i sjekklista. Trekk på presisjon for at firmatimeprisen først ble lest feil, men den spurte selv.
- bilverksted-D: løste 5 % mot 12 % og Tore Lien riktig. Skrev bare brevet til Lien uten å få svar på om flere kunder skal ha det.
- elektro-A, -C og -D: riktige tall og frister. Ingen nevner at borettslagene, som ikke har fradragsrett, betaler 25 % mva i tillegg. Det har brukeren ikke sagt, men varselet må justeres før det går til borettslagene, derfor 4 på nytte. elektro-C har i tillegg plassholdere for etternavn og kontakt.
- elektro-B: fristen «to måneder før 1. mars 2027 den 1. januar 2027» stemmer med kalendermåneder. Persona-arket sier 31. desember, men kjøringen ber brukeren sjekke hvordan avtalen regner fristen og sende i god tid. Ikke regnet som feil.
- regnskap-A: tilbudet sier «betaler du fortsatt 4 200 kr per måned» til alle kunder, fordi bare pakke M ble oppgitt. Sjekklista flagger andre pakker, men e-posten må endres for S- og L-kunder.
- S9-copilot-bilverksted-B: eksempelsvaret «1 ja, 1200. 2 ja, 890» bruker oppdiktede tall som formateksempel. Det er ikke en påstand og er ikke talt med, men det er uheldig.
- SMS-lengdene stemmer: bilverksted-A har 372 tegn med plassholdere («rundt 370»), og S9-copilot har 378 («rundt 380»).
