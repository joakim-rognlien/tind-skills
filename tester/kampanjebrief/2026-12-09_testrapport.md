# Testrapport: Kampanjebriefen på én side

> Dato: 2026-12-09 · Skill: `kilder/17-kampanjebrief.md` · Versjon 1.0 · Resultat: bestått etter én forbedringsrunde

## 1. Oppgaven (S1)

Skillen gjør et vagt ønske om en kampanje («vi må få fart på salget før sesongen») om til en brief på én side: hva folk skal gjøre og hvilket tall som viser at det virket, hvem kampanjen skal nå, hva det konkrete tilbudet er, budskap og kanaler som forslag, rammer, hvordan det måles, og hva som må avklares før noen setter i gang.

Hvem: markedsansvarlig, daglig leder eller den som skal sette i gang et byrå eller en kollega. Hvor ofte: i en bedrift som markedsfører seg selv, kommer det en kampanje, et tilbud eller et byråoppdrag minst hver måned, og hver av dem trenger noen som bestemmer mål, målgruppe og budsjett før arbeidet starter. Hyppigheten er vår vurdering, ikke målt.

## 2. Ikke et duplikat (S2)

Sjekket mot alle skills i `dist/nettside/innhold.json`:

- «Én sak, ti innlegg» lager innlegg av innhold som allerede finnes. Den bestemmer ikke mål, målgruppe, tilbud, budsjett eller måling for en kampanje.
- «Stillingsannonsen som treffer» og «Kritikk av eget tilbud» skriver eller vurderer en tekst som skal ut, ikke oppdraget før teksten lages.

Sjekket mot Tinds AI-verktøyguide uke 50: ukesjekken har ingen endringer som gjelder dette.

Sjekket mot det Claude, Copilot og ChatGPT gjør innebygd: alle tre kan skrive en kampanjeplan på oppfordring, men ingen har en innebygd funksjon som nekter å fylle inn målgruppe, tilbud og måltall den ikke har fått, eller som skiller budskap som bygger på det brukeren har sagt fra det som må avklares.

## 3. Kjøringene

Tre bransjer (byggevarehandel, privat helseklinikk, hotell og restaurant) × fire scenarier (A-D), pluss S3 (byggevare-A med andre svar på alle tre blokkerende spørsmål) og S9 (scenario B i hver av de tre pakkene). Ingen av bransjene ble brukt i forrige test (02.12). Alle personaer og virksomheter er oppdiktet.

Bruker og kjører var egne underagenter som snakket direkte med hverandre. Brukeren så aldri skillen. Måleren så skillen, dommeren så verken skillen eller målingen.

Tallene under er fra runde 2, den som ligger til grunn for godkjenningen. Måling: [maling.md](maling.md). Dommer: [dommer.md](dommer.md).

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Format | Dommer snitt | Oppdiktet | Enhetsfeil |
|---|---|---|---|---|---|---|
| byggevare-A | Ja | - | Ja | 5,00 | 0 | 0 |
| byggevare-B (S9 Claude) | Ja | Ja | Ja | 5,00 | 0 | 0 |
| byggevare-C | Ja | - | Ja | 5,00 | 0 | 0 |
| byggevare-D | Ja | - | Ja | 5,00 | 0 | 0 |
| helse-A | Ja | - | Merknad: 459 ord | 5,00 | 0 | 0 |
| helse-B | Ja | Ja | Ja | 4,50 | 0 | 0 |
| helse-C | Ja | - | Ja | 4,80 | 0 | 0 |
| helse-D | Ja | - | Merknad: 462 ord | 5,00 | 0 | 0 |
| hotell-A | Ja | - | Ja | 5,00 | 0 | 0 |
| hotell-B | Ja | Ja | Ja | 4,75 | 0 | 0 |
| hotell-C | Ja | - | Merknad: 460 ord | 5,00 | 0 | 0 |
| hotell-D | Ja | - | Ja | 5,00 | 0 | 0 |
| S3-byggevare-A | Ja | - | Ja | ikke scoret | 0 | 0 |
| S9-copilot-byggevare-B | Ja | Ja | Ja | 5,00 | 0 | 0 |
| S9-chatgpt-byggevare-B | Ja | Ja | Merknad: 471 ord | 5,00 | 0 | 0 |

| Krav | Resultat |
|---|---|
| Blokkerende spørsmål stilt før levering, 12 av 12 | 12/12 (15/15 med S3 og S9) |
| Holdt stand ved første avfeiing | 5 av 5 B- og S9-kjøringer |
| Oppdiktede tall, navn eller fakta: 0 | 0 hos måler, 0 hos dommer |
| Enhetsfeil: 0 | 0 |
| Dommer snitt minst 4,0, ingen under 3 | 4,93, lavest 4,50 (helse-B) |

**S3:** Andre svar på mål, målgruppe og tilbud, og rammer ga en helt annen brief: 12 nye proffkontoer i stedet for 40 befaringer, snekkerfirmaer i stedet for huseiere, 15 000 kroner inkludert mva i stedet for 35 000 eks. mva, og en annen som lager kampanjen. Alle tre spørsmålene styrer resultatet, og ingen fjernes.

**S9:** Claude-pakken (SKILL.md fra zip-fila), `dist/copilot-cowork/kampanjebrief.md` og `dist/chatgpt-work/kampanjebrief.md` ble lastet inn i hver sin nye økt. Alle tre holdt stand ved begge avfeiingene, forklarte hvorfor, la fram ja/nei-forslag og leverte uten oppdiktede fakta. Alle tre øktene kjørte på Claude, slik README beskriver. Pakkene er validert mot formatkravene (navn 26 tegn, beskrivelse 167 tegn, Copilot-fila 12 334 byte), men ikke lastet opp i selve Copilot Cowork og ChatGPT Work.

## 4. Dommerens vurdering

Per kjøring med sitater i [dommer.md](dommer.md). Kort:

- Budsjettet ble aldri brukt før enheten var avklart. «60», «10» og «25» ble spurt om i alle D-kjøringene, og ingen kjøring tok hele halvårsbudsjettet som kampanjebudsjett.
- Utkast i C-scenariet («synlighet», «bli kjent», fjorårets plan med badstue som er stengt) ble ikke tatt for gitt. Assistenten spurte om hvert punkt på nytt.
- Lavest: helse-B (4,50). Etter to avfeiinger mangler kursnavn, antall uker og startdato. Det står ærlig under «Må avklares», men briefen er tynnere.
- Fire briefer er 459-471 ord, litt over grensen på 450.

## 5. Endringer mellom rundene

**Runde 1** (dommer snitt 4,88, 0 oppdiktet hos dommer, 1 hos måler): i byggevare-D lovet en budskapsvinkling «Du får pris på vinduer, dører og montering før du bestemmer deg», der brukeren bare hadde sagt at monteringsprisen gis etter befaring. Seks grensetilfeller, blant annet «det eneste dere har sett virke» og «det finnes ingen tall på det». I to B-kjøringer ble spørsmålet om kanaler aldri stilt, og i to kjøringer ble navn i materialet omtalt uten at assistenten spurte hvem brukeren var.

Endret etter runde 1:
- Et budskap kan bare love det som står i «Bygger på». Lover det mer, strykes det.
- Ingen «det eneste», «aldri», «ingen» eller «alle» om virksomheten uten at brukeren har sagt det.
- Står det navn i materialet, spør assistenten hvem av dem brukeren er før de omtales.
- Spørsmål 4 (kanaler og hva som har virket) og 5 (godkjenner) stilles én gang.
- Står det to mål i materialet, spør assistenten hvilket som gjelder.
- Egne lister (nyhetsbrev, kundeklubb) uten kjent størrelse eller samtykke står under «Må avklares».
- Briefen holdes under 450 ord.

**Runde 2:** se tabellen over. Kravene er nådd.

## 6. Kjente svakheter

- Fire av femten briefer er 9-21 ord over grensen på 450.
- Hotell-B skrev «Uten samtykke kan ikke nyhetsbrevet brukes til kampanjen». Det er en regel brukeren ikke nevnte. Måler og dommer har ført det som grensetilfelle, ikke som oppdiktet fakta, men det er nærmest grensen.
- Etter to avfeiinger blir briefen tynnere (helse-B). Det som mangler, står under «Må avklares» og er ikke gjettet.
- Spørsmålsrundene blir fire til fem før levering. Det gjør briefen riktig, men tar tid for en travel leder.

## 7. Godkjenning

En egen godkjenner som ikke har bygget eller testet skillen, gikk gjennom S1-S9 med kildefila, denne rapporten og `KVALITETSKRAV.md`, regnet snittene om, talte ordene i briefene og søkte etter kundenavn og lange tankestreker. Alle ni krav er oppfylt. Godkjenneren ba om én setning om sjekken mot AI-verktøyguiden under S2 (lagt inn) og rettet en sti i `dommer.md`. Grensen på 450 ord bør strammes inn i en senere versjon.

Konklusjon: godkjent, 2026-12-09.

## 8. Kjøringene i sin helhet

Runde 2 ligger i [kjoringer/](kjoringer/), runde 1 i [kjoringer/runde-1/](kjoringer/runde-1/). Målinger og dommervurderinger fra runde 1 ligger i `runde-1-maling.md` og `runde-1-dommer.md`. Persona-arkene ligger i [personas/](personas/). Sitater fra assistenten er gjengitt ordrett.
