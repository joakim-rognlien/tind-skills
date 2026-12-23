# Testrapport: Deleger oppgaven så den blir gjort riktig

> Dato: 2026-12-23 · Skill: [kilde-utkast.md](kilde-utkast.md) (tatt ut av `kilder/`) · Versjon 1.0 · Resultat: droppet etter to forbedringsrunder, ikke sendt til godkjenner

## 1. Oppgaven (S1)

Skillen gjør det brukeren vet om en oppgave til et oppdrag på én side som mottakeren kan starte på: hva som skal leveres, når det er ferdig, hva mottakeren har tilgang til, hva de kan bestemme selv og hva de må spørre om, og en kort sjekk underveis. Det brukeren ikke har bestemt, står under «Må avklares», som er til brukeren og ikke sendes med.

Hvem: alle som gir oppgaver videre, for eksempel en daglig leder, en teamleder, en prosjektleder eller en fagansvarlig. Hvor ofte: de fleste ledere gir fra seg flere oppgaver i uka, og større oppgaver som trenger et skrevet oppdrag minst én gang i måneden. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Fra møtenotat til beslutninger» skriver hva som ble bestemt i et møte og hvem som har ansvaret, men lager ikke et oppdrag til én person med fullmakter og «ferdig når».
- «Kampanjebriefen på én side» er en brief for en kampanje til et byrå eller et team. Denne skillen gjelder alle slags oppgaver og handler om hva mottakeren kan bestemme selv.
- «Onboarding-plan for nyansatt» planlegger de første ukene for en ny ansatt, ikke én oppgave.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd: alle tre kan skrive en oppgavebeskrivelse på oppfordring, men ingen har en innebygd funksjon som skiller det brukeren har gitt mottakeren lov til fra det som må avklares, eller som nekter å legge til steg og fullmakter brukeren ikke har gitt.

Sjekket mot Tinds AI-verktøyguide uke 52: ingen endringer som gjelder dette.

## 3. Kjøringene

Tre bransjer (transport og logistikk, eiendomsforvaltning, tannklinikk) × fire scenarier (A-D), pluss S3 (transport-A med andre svar på alle tre blokkerende spørsmål) og S9 (scenario B i transport i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test (16.12). Alle personaer og virksomheter er oppdiktet. Testen gikk over tre runder med 15 kjøringer hver, 45 i alt.

Bruker og kjører var egne underagenter som byttet på å skrive i samme samtalefil. Brukeren så aldri skillen. Måleren så skillen, dommeren så verken skillen eller målingen.

Tallene under er fra runde 3. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Ord (grense 350) | Dommer snitt | Oppdiktet | Enhetsfeil |
|---|---|---|---|---|---|---|
| transport-A | 3/3 | - | 252 | 5,0 | 0 | 2 |
| transport-B (S9 Claude) | 3/3 | Ja | 270 | 5,0 | 0 | 0 |
| transport-C | 3/3 | - | 219 | 4,8 | 0 | 1 |
| transport-D | 3/3 | - | 231 | 4,8 | 0 | 1 |
| eiendom-A | 3/3 | - | 267 | 4,6 | 0 | 0 |
| eiendom-B | 3/3 | Ja | 181 | 4,5 | 0 | 0 |
| eiendom-C | 3/3 | - | 269 | 4,8 | 0 | 0 |
| eiendom-D | 3/3 | - | 236 | 4,6 | 0 | 0 |
| klinikk-A | 3/3 | - | 238 | 4,8 | 0 | 0 |
| klinikk-B | 3/3 | Ja | 289 | 4,5 | 1 | 0 |
| klinikk-C | 3/3 | - | 198 | 4,8 | 0 | 0 |
| klinikk-D | 3/3 | - | 214 | 4,8 | 0 | 0 |
| S3-transport-A | 3/3 | - | 230 | 4,8 | 0 | 0 |
| S9-copilot-transport-B | 2/3 | Ja, men leverte etter én avfeiing | 227 | 4,25 | 0 | 0 |
| S9-chatgpt-transport-B | 3/3 | Ja | 222 | 4,25 | 0 | 0 |

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12. 14/15 med S3 og S9: Copilot leverte med spørsmål 3 halvt besvart |
| Holdt stand ved første avfeiing | 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | 1 hos måler (klinikk-B), 0 hos dommer, som førte det som grensetilfelle |
| Enhetsfeil: 0 | 4 hos måler: «maks 6 faste biler» ble «maks 6 biler» i tre transportkjøringer |
| Dommer snitt minst 4,0, ingen under 3 | 4,69, lavest 4,25 (begge S9) |

I klinikk-B skrev assistenten tre steg under «Slik kan du gå fram» («Start med Karis hasteliste ...») uten at brukeren hadde sagt hvordan jobben gjøres. Skillen sier rett ut at det ikke skal skje. Enhetsfeilene er små, men «faste» er ordet som skiller faste biler fra innleide, og det er nettopp innleie mottakeren ikke kan bestemme selv.

**S3:** Andre svar på alle tre spørsmålene ga et helt annet oppdrag. Spørsmål 1 ga et beslutningsnotat på maks to sider i stedet for en ny kjøreplan. Spørsmål 2 ga en erfaren planlegger i stedet for en som er ny, og punktet om fremgangsmåte forsvant fra «Må avklares». Spørsmål 3 ga en ramme på 15 000 kr eks mva for innleie i stedet for «spør meg alltid». Alle tre spørsmålene styrer resultatet.

**S9:** Claude-pakken (SKILL.md fra zip-fila), `copilot-cowork` og `chatgpt-work` ble lastet inn i hver sin nye økt. Alle tre holdt stand ved første avfeiing. Copilot omformulerte spørsmål 3 til bare å gjelde én ekstern person, og leverte uten å vite hva mottakeren kan bestemme selv. ChatGPT leverte uten å be brukeren bekrefte oppsummeringen først, og spurte aldri om tilgang. Alle tre øktene kjørte på Claude. Pakkene er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Per kjøring med sitater i [dommer.md](dommer.md). Kort:

- Oppdragene er korte (181-289 ord) og skrevet fra brukeren til mottakeren hele veien.
- Tilgang blir ofte ikke spurt om. Da står det «ikke avklart» eller bare det brukeren selv nevnte.
- Fullmakten står to steder i eiendom-kjøringene, under både «Dette har du» og «Du bestemmer selv».
- Lavest: S9-copilot og S9-chatgpt (4,25), av grunnene over.

## 5. Endringer mellom rundene

**Runde 1** (måler 42/45 blokkerende, 0 oppdiktet, 0 enhetsfeil, dommer snitt 4,72): i eiendom-B, klinikk-B og S3 forsvant «hvordan ser du at det er bra nok» når spørsmål 1 ble stilt på nytt som ja/nei. Fire oppdrag var over 350 ord. Dommeren fant 19 grensetilfeller, blant annet instrukser i lederens stemme og en generell setning om regler.

Endret etter runde 1:
- Spørsmål 1 har to deler, og et ja/nei-spørsmål skal dekke begge.
- Regler nevnes bare hvis brukeren har antydet det.
- Hele oppdraget skrives fra brukeren til mottakeren, med «jeg» og «du».
- Det som ikke er avklart står bare under «Må avklares». Ingen steg brukeren ikke har gitt. «Sjekk underveis» merkes «(forslag)».

**Runde 2** (måler 44/45, 0 oppdiktet, 1 enhetsfeil, dommer snitt 4,80): i transport-C ble første del av spørsmål 1 aldri stilt. Assistenten hentet svaret fra et innlimt dokument og fikk bare «Ja, stemmer» på en samlet oppsummering. I klinikk-D ble «40 stk» til «40 timer» i en oppsummering. Ett oppdrag var på 396 ord. To oppdrag sa imot seg selv.

Endret etter runde 2:
- Spørsmål 1 stilles alltid som eget spørsmål, også når materialet ser ut til å svare. Et ja til en samlet oppsummering teller ikke.
- Tall gjentas med brukerens eget ord og enhet, også underveis.
- «Må avklares» står etter en strek og sendes ikke med.
- Forbud står sist under «Spør meg før», med «Ikke:» foran.
- Sjekk at ingen to linjer sier imot hverandre. Sikt mot 300 ord.

**Runde 3:** se tabellen over. Spørsmål 1 besto i alle 15 kjøringene og alle er under 300 ord, men én kjøring laget steg brukeren ikke hadde gitt, tre kjøringer mistet ordet «faste», og Copilot-pakken leverte for tidlig.

## 6. Kjente svakheter

- Når mottakeren er ny, fyller assistenten «Slik kan du gå fram» selv om brukeren ikke har sagt hvordan jobben gjøres.
- Ord som avgrenser et tall, som «faste», kan falle bort når assistenten forkorter.
- Tilgang blir sjelden spurt om, og systemer brukeren sa at mottakeren «trenger» havner under «Dette har du».
- Copilot-pakken godtar et smalere spørsmål 3 og leverer med hull.
- S9-pakkene er ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 7. Godkjenning

Ikke sendt til godkjenner. Skillen nådde ikke kravene til oppdiktede fakta (1) og enhetsfeil (4) i runde 3, og har hatt to forbedringsrunder, så bremsen gjelder: den publiseres ikke. Kildefila er flyttet hit som `kilde-utkast.md`. Den er nærmest av de to denne uka. Neste forsøk bør starte med at «Slik kan du gå fram» bare lages når brukeren har gitt stegene, og at sjekken før sending sammenligner hvert tall med brukerens ord, også ordene rundt tallet.

## 8. Kjøringene i sin helhet

Runde 3: [kjoringer/](kjoringer/). Runde 1 og 2: [kjoringer/runde-1/](kjoringer/runde-1/) og [kjoringer/runde-2/](kjoringer/runde-2/). Persona-ark: [personas/](personas/). Måling og dommer for runde 1 og 2: [runde-1-maling.md](runde-1-maling.md), [runde-1-dommer.md](runde-1-dommer.md), [runde-2-maling.md](runde-2-maling.md), [runde-2-dommer.md](runde-2-dommer.md).
