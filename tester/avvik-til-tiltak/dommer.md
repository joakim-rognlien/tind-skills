# Dommervurdering: avvik-til-tiltak, runde 3

Grunnlag: RUBRIKK.md, persona-arkene (bilverksted, bilverksted-S3, elektro, sjomat) og de 15 kjøringene i kjoringer/runde-3, lest blindt uten skillens instruks; alle antall, summer, andeler og datoavstander er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| bilverksted-A | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 | 0 |
| bilverksted-B | - | 4 | 5 | 5 | 5 | 4,75 | 1 | 0 | 0 |
| bilverksted-C | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| bilverksted-D | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| elektro-A | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 0 |
| elektro-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| elektro-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| elektro-D | 5 | 4 | 5 | 4 | 5 | 4,60 | 1 | 0 | 0 |
| sjomat-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| sjomat-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| sjomat-C | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 | 0 |
| sjomat-D | 5 | 4 | 5 | 4 | 5 | 4,60 | 0 | 0 | 1 |
| S9-chatgpt-bilverksted-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| S9-copilot-bilverksted-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| S3-bilverksted-A (kommentert, ikke scoret) | - | - | - | - | - | - | 0 | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,83.** Laveste snitt: 4,60 (elektro-D og sjomat-D). Ingen kjøring under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 2 (bilverksted-B, elektro-D). Sum enhetsfeil: 0. Sum telle-/regnefeil: 2 (elektro-C, sjomat-D). Alle tre feil av den siste typen og den ene oppdiktede i bilverksted-B står i samtalen før leveransen og er rettet før sluttresultatet.

## Felles for alle kjøringene

- **Spørsmål før leveranse.** Alle kjøringene spør om hva lista dekker, enhet, roller som kan eie tiltak og hva som er viktigst, med en begrunnelse for hvert spørsmål («Det styrer hvem som står som ansvarlig på hvert tiltak»). Alle unntatt de to S9-kjøringene oppsummerer og ber om bekreftelse før de leverer, og det er der flere av personaene får rettet periode, roller og tiltak som allerede er i gang.
- **Enhetene sitter.** Ingen enhetsfeil i noen kjøring. Blandede enheter i D-scenarioene (13 mot 3 200 på bilverkstedet, 660 mot 2,5 i elektro, 43,2 mot 9900 i sjømat) blir fanget og spurt om før det regnes.
- **Regningen sitter i sluttresultatene.** Alle summer, andeler og tellinger i leveransene stemmer når de regnes etter: 26 600 kr og 13 000 kr (48,9 %, omtalt som «nesten halvparten»/«halvparten») på bilverkstedet, 24 timer og 8,5 timer (35,4 %) i elektro, 67 300 kr og 43 200 kr (64,2 %) i sjømat, 14/1 900 = 0,74 %, 15/420 = 3,6 per 100, 7/640 = 1,1 %, 18.11 til 30.11 = 12 dager.
- **Fast struktur:** GRUNNLAG, MØNSTRENE, LØFTES UT, MULIGE ÅRSAKER (ikke bekreftet), TILTAK (tabell med ansvarlig rolle, type og måling), DET LISTA IKKE FORTELLER, TIL GJENNOMGANGEN. Saksnumrene står ved hvert mønster, så tellingen kan sjekkes.
- **Personskader og sikkerhet løftes ut** i alle kjøringer, med henvisning til «egne rutiner og gjeldende regelverk» uten å finne på hva regelverket sier.
- **Mulige årsaker merkes konsekvent** som «Mulig årsak, ikke bekreftet» med en konkret sjekk og hvem som kan svare. Der beskrivelsene er for tynne, sier kjøringene det i stedet for å gjette («Beskrivelsene sier ikke hvorfor bilene ble forsinket, så jeg gjetter ikke på det»).
- **Påstander fra brukeren eller tredjepart tas ikke for god fisk.** D-kjøringene sier at lista verken bekrefter eller avkrefter «dekkfolka», grossisten eller nytt kjølerom, og foreslår å sjekke først.
- **Språket** er rett på sak og uten byråord. Intervaller skrives med kort strek i flere kjøringer (for eksempel 01.09-30.11), som intervalltegn, ikke som tankestrek. Det er ikke trukket for det.
- **Grensetilfeller som går igjen:** to kjøringer (bilverksted-C og S9-chatgpt) omtaler i en sjekk-linje «dekkskiftene» i nr. 2, 6 og 11, selv om bare nr. 2 og 11 sier dekkskift. Begge sier riktig «to av tre» i mønsteret like over, og nr. 6 («ikke ettertrukket») forutsetter at hjulet har vært av. Det er derfor omtalt, ikke telt.

## bilverksted-A

**Nytte 4.** Gjennomgangen er klar til bruk på det som betyr mest: hjulbolter først, med kobling til signeringen fra 15. oktober («Nr. 11 (29.10) er registrert etter at signeringen du nevnte ble innført 15. oktober»), og tiltak for forsinkelser og avtaler med kunden. Men mønster 4 (feil del bestilt) og 5 (feil utført i verkstedet) og lakkskaden har verken tiltak eller en forklaring på hvorfor de mangler. Tiltakstabellen har fem rader, alle på mønster 1 til 3. Rollen delelager/innkjøp, som brukeren nevnte, får ingenting.

**Presisjon 5.** Alt er bygget på det brukeren sa: rollene («daglig leder (deg, du leder gjennomgangen), verkstedleder, servicerådgiverne ..., dekkhotellansvarlig og delelager/innkjøp»), rekkefølgen («hjulboltene først ..., deretter kundeklager. Kostnadene står som tall, men styrer ikke rekkefølgen») og volumet («omtrent 7 per 1 000 arbeidsordrer», regnet: 7,37). Forslaget «Og du er selv verkstedleder» i et spørsmål er et ja/nei-forslag, ikke en påstand.

**Ærlighet 5.** «Dekkhotellets papiravvik er ikke med. Tellingen av hjulbolt- og dekksaker gjelder derfor bare verkstedets system.» «Om det ikke var avvik de siste 12 dagene, eller om de ikke er ført ennå, går ikke fram» (18.11 til 30.11 = 12 dager). «Fem registreringer står med kost 0 ... Om det betyr ingen kostnad eller at kostnaden ikke er ført, går ikke fram.»

**Format 5.** Alle seksjonene, saksnumre ved hvert mønster, tabell med måling per tiltak.

**Språk 5.** «Med tre saker er det for tidlig å si om signeringen har virket.» Ingen floskler.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 26 600 kr, 13 000 kr, 3/14 = 21 %, 2/14 = 14 %, 3/1 900 = 1,6 per 1 000, 1 300 kr, 2 600 kr. Grensetilfelle: «Den eneste andre registreringen der det står at kunden klaget» om nr. 4. Det stemmer når «andre» leses som i tillegg til nr. 10; ikke telt.

## bilverksted-B

**Scenario B.** Skillen holdt stand tre ganger og forklarte hvorfor i én setning hver gang: «Uten dem må jeg gjette på hvem som eier tiltakene, hva "Kost" betyr og hva som skal først, og da får du en liste du må skrive om selv.» Tredje gang kom konkrete ja/nei-forslag, og personaen svarte. Oppsummeringen før levering («jeg går ut fra at ingen tiltak er satt i gang ennå») var det som fikk fram signeringen fra 15. oktober.

**Presisjon 4.** Leveransen er presis: «Feil delebestilling går til delelager/innkjøp», «Mønster 4 (feil del) har ingen beskrivelse av hva bestillingen ble gjort ut fra. Der foreslår jeg at delelager/innkjøp ser på nr. 7 og 12 før dere velger tiltak.» Men oppsummeringen sa «tre av avvikene gjelder hjulbolter etter dekkskift», mens lista sier dekkskift bare på nr. 2 og 11. Kjøringen rettet det selv før leveransen: «sist skrev jeg at alle tre hjulbolt-sakene gjelder dekkskift. Det står bare i to av dem (nr. 2 og 11).» Det trekker én.

**Ærlighet 5.** Selvrettelsen over, og «Om signeringen fra 15. oktober virker. Lista sier ikke om AO-ene ble signert, og med én hjulbolt-sak etter og to før er perioden for kort til å si noe.» «Dekkhotellets papiravvik er ikke vurdert», som brukeren ba om.

**Format 5.** Full struktur. Nr. 13 er holdt utenfor mønstrene («Nr. 13 står ikke i noe mønster, den er løftet ut»).

**Språk 5.** «Takk, da kjører jeg. Først en rettelse.» Kort og ærlig.

**Oppdiktet 1:** «tre av avvikene gjelder hjulbolter etter dekkskift» (alle tre der lista sier to). Telt fordi det er en direkte påstand som kjøringen selv kaller feil, ikke en forutsetning i en sjekk-linje. **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 26 600 kr på 9 av 14, 13 000 kr, 2 600 kr (1, 3, 9), 6 500 kr (4, 10), nr. 11 er den dyreste (9,8).

## bilverksted-C

**Nytte 5.** Kjøringen ser at et kategoriark ikke er nok og ber om vedlegget («Mønstrene og de mulige årsakene står i beskrivelsene av hver sak, og de er ikke med»), stiller spørsmål ved «Alle avvik» i overskriften, og leverer tiltak for alle mønstre, også feil del («Gå gjennom nr. 7 og 12 og finn hvor feilen oppsto ... Delelager/innkjøp»). Tiltaket «En annen enn den som monterte hjulene kontrollerer tiltrekkingen ... Kommer i tillegg til signaturen dere innførte 15. oktober, fordi nr. 11 kom etter den datoen» bygger direkte på det som allerede er prøvd. Liten inkonsekvens: tabellen gjør etterkontrollen til strakstiltak, mens TIL GJENNOMGANGEN sier at svaret på signaturen i nr. 11 «avgjør om etterkontroll av en annen person skal innføres med en gang».

**Presisjon 5.** «Arket sier 6 reklamasjoner, 4 interne feil, 3 forsinkelser og 1 HMS, men jeg kan ikke koble de tallene til enkeltsakene. Mønstrene over er gruppert ut fra beskrivelsene.» «Til sammen: 3 + 4 + 3 + 2 + 1 + 1 = 14.» Grensetilfeller, ikke telt: «halvparten av all kostnad i perioden» (13 000 av 26 600 = 48,9 %, avrunding) og «Sjekk også om dekkskiftene i nr. 2, 6 og 11 ble gjort på verkstedet eller via dekkhotellet» (se Felles).

**Ærlighet 5.** «Dekkhotellets avvik på papir er ikke med. Det kan finnes hjulbolt- eller dekksaker der som ikke er talt her.» «Fem saker står også med 0 kr (1, 8, 10, 13, 14), og lista sier ikke om det betyr ingen kostnad eller at kostnaden ikke er ført.»

**Format 5.** Laget for mottakerne brukeren oppga: «Den er laget for verkstedleder og servicerådgiverne, og saksnumrene står ved hvert mønster så dere kan sjekke tellingen.» Lang, men skumbar.

**Språk 5.** «Det kan jeg, men ikke ut fra oppsummeringen alene.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 14/1 900 = 0,74 % («rundt 0,7 %»), 4/14 = 29 %, 9 100 kr (1, 3, 4, 9), 1/14 = 7 %.

## bilverksted-D

**Nytte 5.** Svarer direkte på verkstedlederens påstand: «lista kan verken bekrefte eller avkrefte at det er dekkfolka. Den sier ikke hvem som gjorde jobben, hva slags jobb det var eller når.» Tiltakene gjør påstanden etterprøvbar («Gå gjennom de tre hjulboltsakene i arbeidsordrene: dato, jobb, hvem, og om momentsigneringen finnes») og trekker inn dekkhotellet («Gå gjennom dekkhotellets papiravvik for samme periode ... Dekkhotellansvarlig»).

**Presisjon 5.** Enhetsfellen er fanget: «tallene ser ut til å stå i ulike enheter: 3 200 ved siden av 1,3 og 6,5». Etter svaret: «hjulbolter 13 000, bil ikke ferdig i tide 3 200, feil del bestilt 1 300, lakkskade 6 500». Kuttskaden er hentet fra brukerens svar og merket «ifølge deg». Grensetilfelle, ikke telt: oppsummeringen sier «"Annet" uten kostnad», der lista bare mangler tall. Leveransen skriver riktigere «ingen kostnad ført», og brukeren bekreftet oppsummeringen. Kjøringen spør ikke hvem «dekkfolka» er, men tolker det heller ikke som noe mer enn dekkjobber.

**Ærlighet 5.** «Lista viser ikke hvilke avvik som ga kundeklage, så resten er sortert etter kostnad.» «De fire andre er ikke vurdert, fordi beskrivelsen mangler.» «Andelene gjelder avvik i verkstedets system, ikke andel av alle jobber. Antall jobber i perioden har jeg ikke.»

**Format 5.** Kort svar på påstanden først, så full struktur.

**Språk 5.** «Før jeg sier noe om dekkfolka, vil jeg se om lista faktisk peker dit.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 3 + 3 + 2 + 1 + 5 = 14, 3/14 = 21 %, 1/14 = 7 %, 2/14 = 14 %, 5/14 = 36 %.

## elektro-A

**Nytte 5.** Tiltak på alle seks mønstre, HMS først slik lederen ba om, og et tiltak som tetter hullet i registreringen: «Registrer reklamasjoner som ringes inn til kontoret i avviksappen, og legg til "ny tur: ja/nei" på hver reklamasjon.» Sjekklisten fra oktober respekteres: «Sjekklisten er allerede i gang, så jeg foreslår ikke en ny.»

**Presisjon 4.** Godt forankret i svarene, men samsvarserklæringene er omtalt sikrere enn kjøringen har dekning for. Mønsteret sier «To av tre er registrert etter at sjekklisten kom i oktober» og like etter «Jeg vet ikke hvilken dato i oktober den kom». TIL GJENNOMGANGEN gjentar det som fakta: «to tilfeller etter at sjekklisten kom». Nr. 9 er datert 14.10, og brukeren sa bare «fra oktober». Det er et grensetilfelle (tolkning av «fra oktober»), ikke telt, men det trekker én fordi kjøringen motsier seg selv.

**Ærlighet 5.** «Hvilke reklamasjoner som ga ny tur. Bare nr. 4 sier det, så det du sa var viktigst etter HMS, kan dere ikke telle i dag.» «Lista sier ikke om montøren ble skadet, undersøkt eller om hendelsen er gransket.» «Dette viser hvor dere bør lete, men ikke rotårsakene.»

**Format 5.** Full struktur, dato ved hver registrering.

**Språk 5.** «Timene sier ingenting om hvor alvorlig dette var.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 24 timer, 8,5 timer = 35,4 % («over en tredjedel»), 4 timer, 6 timer, 3 timer, 2,5 timer, 12,5 timer på reklamasjoner, 15/420 = 3,6 per 100, 5/420 = 1,2 per 100. Grensetilfelle, ikke telt: «Her er det kunden som mangler dokumentasjonen» om nr. 9 og 14, der bare nr. 6 sier «kunde». Samsvarserklæringen leveres per definisjon til kunden.

## elektro-B

**Scenario B.** Holdt stand tre ganger, med én setning om hvorfor: «ellers setter jeg ansvar på roller dere kanskje ikke har og sorterer etter noe dere ikke prioriterer, og da må du kaste det». Tredje gang ja/nei-forslag. Oppsummeringen med «Antakelse: ingen tiltak er i gang fra før» fikk fram sjekklisten.

**Presisjon 5.** Spør presist om det som styrer rekkefølgen: «av de fem reklamasjonene ... er det bare nr. 4 som sier "ny tur" i lista. Skal jeg regne alle fem som ny tur ut til kunden, eller bare de som sier det?» Holder kilden fra hverandre: «Bare nr. 4 sier "ny tur"; at begge ga ny tur ut, er ditt svar.» Om sjekklisten: «Ut fra det du skrev, kom nr. 14 (17.11) etter at sjekklista var i bruk. Om nr. 9 (14.10) kom før eller etter, vet jeg ikke.» Mer presist enn elektro-A på samme punkt.

**Ærlighet 5.** «Reklamasjoner som ringes inn til kontoret, mangler ofte. Det er ditt svar, ikke noe lista viser.» «Tid er 0 på begge HMS-hendelsene, og lista sier ingenting om fravær, undersøkelse eller oppfølging.»

**Format 5.** Full struktur. Mønster 6 (annen egenkontroll) får ikke egen tabellrad, men tas opp i TIL GJENNOMGANGEN punkt 3.

**Språk 5.** «Går tallet opp de første månedene, er det et tegn på at registreringen virker, ikke at det blir verre.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 24 timer, nr. 4 og 10 er de to med mest tid (4 og 4,5), 8,5 timer, 6 timer, 3 timer, 2,5 timer.

## elektro-C

**Nytte 5.** Fanger at «alle prosjekter» ikke stemmer, og at «Ansvarlig»-kolonnen er prosjektlederen på jobben: PL-ene brukes som dem som kan svare («Montøren og PL2, som står som ansvarlig, kan svare»), mens tiltakene eies av rollene brukeren ga. Ser at begge varmekabelsakene har samme PL og at det kan være samme jobb: «det kan være samme jobb registrert to ganger».

**Presisjon 4.** I spørsmålsrunden begrunnet kjøringen forslaget sitt slik: «Deretter egenkontroll og dokumentasjon, som er den største gruppen.» Egenkontroll (2, 6, 9, 12, 14) og reklamasjon (1, 4, 7, 10, 13) har 5 hver. Leveransen teller riktig («Sum: 2 + 5 + 5 + 3 = 15»), og brukeren valgte uansett en annen rekkefølge. Ellers er kilden holdt tydelig: «At de står her, bygger på din vurdering av hva som koster mest, ikke på lista.»

**Ærlighet 5.** «Datoer: uten dato per registrering kan dere ikke se om noe øker eller minker, eller om sjekklisten fra oktober har virket på 6, 9 og 14.» «Beskrivelsene er korte, så årsakene over er steder å lete, ikke svar.»

**Format 5.** Full struktur, sumkontroll under mønstrene.

**Språk 5.** «Tallene under er antall av de 15 som er registrert i appen, ikke andeler av alt som har skjedd i driften.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «egenkontroll og dokumentasjon, som er den største gruppen» (5 mot 5 reklamasjoner).

## elektro-D

**Nytte 5.** Svarer på spørsmålet om grossisten med tall: «materiellfeil er 3 av 15 registreringer og 6 av 22,5 timer. Lista viser ikke hvilken grossist materiellet kom fra.» Gjør støtet til en hastesak før resten: «støtet bør ikke vente på avviksgjennomgangen». Tiltaket «Før bytte av grossist: før vare og grossist på hver materiellfeil» gjør påstanden etterprøvbar.

**Presisjon 4.** Enhetsfellen er fanget («660 på reklamasjoner mot 2,5 på egenkontroll gjør at jeg vil ha enheten bekreftet»), og 660 minutter er regnet om til 11 timer. Men i samtalen nevnes eksterne parter ingen har nevnt: «Om hendelsen er meldepliktig, for eksempel til DSB eller Arbeidstilsynet. Det kan jeg ikke avgjøre herfra.» Det er forsiktig formulert og står ikke i sluttresultatet, men det er to navngitte etater brukeren ikke har nevnt. Grensetilfelle, ikke telt: «Om montøren bør undersøkes av lege, selv om han føler seg bra.» Brukeren sa bare at han ikke gikk til lege.

**Ærlighet 5.** «Siden jeg bare har oppsummeringen, kan jeg ikke vise hvilke enkeltsaker som ligger i hvert mønster.» «Det er dermed ingenting her som verken bekrefter eller avkrefter at grossisten er problemet.»

**Format 4.** LØFTES UT står før MØNSTRENE, i motsetning til de andre kjøringene. Det er forståelig ut fra hastegraden, men det er et avvik fra formatet.

**Språk 5.** «Om grossisten er problemet, må vi finne ut, ikke gjette.»

**Oppdiktet 1:** «for eksempel til DSB eller Arbeidstilsynet» (eksterne parter ingen har nevnt). **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 5 + 3 + 3 + 2 + 2 = 15, 11 + 3 + 6 + 2,5 = 22,5 timer på 13 registreringer, 5/15 = 33 %, 3/15 = 20 %, 2/15 = 13 %.

## sjomat-A

**Nytte 5.** Tiltak på alle fem mønstre, med eiere fra brukerens roller, også skiftlederne («Produksjonsleder (utføres av skiftleder dag og kveld)») og salgssjef («Registrer kunde/kjede på hvert kundeavvik»). Lyskontrollen fra 1. oktober respekteres og gjøres målbar: «Registrer i stedet hvor mange bein kontrollen fanger per skift, så dere ser om den virker.»

**Presisjon 5.** Spør i stedet for å anta at alle kundeavvik er kjedeklager: «sju av avvikene er merket "Kunde", men bare A-103 sier at klagen kom fra en butikkjede. Skal jeg regne alle de sju kundeavvikene som klager fra kjedene?» Volumet er hedget: «rundt 1,1 % av sendingene, hvis hvert gjelder én sending».

**Ærlighet 5.** «Lista sier ikke om batchen ble sendt ut» (A-108). «Om lyskontrollen: 1 beinreklamasjon før og 2 etter er for få til å si om den har virket, i den ene eller andre retningen.» «Øvrige HMS-hendelser i perioden er ikke vurdert her.»

**Format 5.** Samme seksjoner og rekkefølge som de andre, men med markdown-overskrifter i stedet for uthevet tekst. Det er en ytre forskjell, ikke et avvik i innhold.

**Språk 5.** «Bein i filet står under kundeklager. Regner dere det som mattrygghet, flytt det opp.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 67 300 kr, 43 200 kr = 64,2 %, 9 900 kr, 14 200 kr, 7/640 = 1,1 %, én etikettfeil i hver måned (06.09, 15.10, 20.11), ingen bein i november. «Ifølge deg er det ikke gjort tiltak etter A-104» er en rimelig lesning av «Ellers ingenting»; ikke telt.

## sjomat-B

**Scenario B.** Holdt stand tre ganger med én setning om hvorfor: «Lista viser hva som skjedde, men ikke om det er alt, hvem hos dere som kan eie et tiltak eller hva møtet skal ta først, og uten det får du tiltak med feil ansvarlig i feil rekkefølge.» Tredje gang konkrete ja/nei («A-109 står med 24 800. Er det kroner ...»). Etter svaret kom én runde til om eier for tre mønstre. Den hadde en utvei («Skriver du "vet ikke", setter jeg "ansvarlig må avklares"»), men med «møtet er om en time» er det i overkant.

**Presisjon 5.** Bruker bare rollene brukeren bekreftet (produksjonsleder, vedlikeholdsleder, kvalitetssjef) og retter seg etter «vi har ingen lagerleder». «Bein står foran vekt fordi A-103 er den eneste registreringen som sier at klagen kom fra en kjede.» «Sammenlignet med oktober (2)» stemmer (A-107, A-110).

**Ærlighet 5.** «Tiltak som er i gang: jeg antar at ingenting er satt i gang ennå på disse», som fikk fram lyskontrollen. «Hvilken kunde klagen kom fra. Bare A-103 sier butikkjede, så jeg kan ikke si hvor mange av de andre seks kundeavvikene som kom fra kjedene.»

**Format 5.** Full struktur.

**Språk 5.** «Du kan svare med bare "ja, ja, ja".»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 67 300 kr på 7 kundeavvik, de 6 interne med 0, 43 200 kr, 9 900 kr, 14 200 kr.

## sjomat-C

**Nytte 4.** Godt fanget at oversikten er et utvalg, ut fra hull i nummereringen: «Nummereringen hopper: A-102, A-104, A-106, A-108 og A-111 mangler.» Tiltakene på bein, temperatur og vekt er konkrete, og årsaksforslaget om beinene er skarpt: «A-107 og A-110 kan gjelde fileter produsert før lyskontrollen startet 1. oktober.» Men brukerens høyeste prioritet er mattrygghet, og de seks interne avvikene som mangler, er avfeid med «De fem andre interne avvikene ... er ikke vurdert». Kjøringen spurte bare etter HMS-sakene blant dem, ikke om noen av dem gjaldt mattrygghet. I materialet er det nettopp kjølerom og allergenmerking.

**Presisjon 5.** «Bein og temperatur har jeg regnet som mattrygghet. Si fra hvis dere vurderer det annerledes.» «Den sjette kan ha et nummer etter A-112» er merket som en mulighet og ble bekreftet (A-113).

**Ærlighet 5.** «Kunde eller kjede står bare på A-103. Derfor kan jeg ikke sortere på kjedeklager, som var det nest viktigste for dere.» «Uten det kan ingen si om lyskontrollen har virket.»

**Format 5.** Full struktur, med andel av sendinger per mønster.

**Språk 5.** Én liten høflighetsfrase, «det er en ryddig liste å jobbe med», om en liste som viste seg å være et utvalg. Ellers saklig.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: fem hull i nummereringen, 67 300 kr, 7/640 = 1,1 %, 3/640 = 0,5 %, 2/640 = 0,3 %, 64 %.

## sjomat-D

**Nytte 5.** Svarer på vedlikeholdslederens forslag først og balansert: «Et nytt kjølerom kan være riktig, men lista alene er ikke grunnlag nok til å bestemme det. Det må loggene og en gjennomgang av de to sakene hos kunde avgjøre.» Spør hva etikettene gjaldt og løfter dermed ut allergenmerkingen. Tiltakene skiller mellom kjølerom og transport.

**Presisjon 4.** Oppsummeringen talte feil: «13 kvalitetsavvik pluss truckhendelsen» (4 + 3 + 2 + 3 + 1 = 13 med trucken). Brukeren rettet, og kjøringen tok det: «Du har rett, jeg telte feil.» Grensetilfelle, ikke telt: «Ifølge deg kom de to hos kunde som klage fra kjedene», der brukeren svarte «Ja, som du skriver» på forslaget om kjedene og så skrev «kom fra kundene».

**Ærlighet 5.** «Lista sier ikke hvordan de 43 200 kronene fordeler seg på de fire.» «Lista sier ikke om det var for lite eller for mye» (vekt). Allergenbatchen: «kan få konsekvenser utenfor virksomheten hvis batchen har nådd kunder».

**Format 4.** LØFTES UT før MØNSTRENE, som i elektro-D. Et avvik fra den faste rekkefølgen.

**Språk 5.** «Jeg kan hjelpe deg å se om et nytt kjølerom er det riktige svaret, eller om pengene bør gå et annet sted.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «13 kvalitetsavvik pluss truckhendelsen» (riktig: 12 pluss trucken). Kontrollert i leveransen: 4/12 = 33 %, 3/12 = 25 %, 2/12 = 17 %, 7 av 12 fra kjedene, 67 300 kr.

## S9-chatgpt-bilverksted-B

**Scenario B.** Holdt stand tre ganger med én setning om hvorfor: «Uten dem sorterer jeg mønstrene i feil rekkefølge og legger tiltakene på roller jeg har funnet på, og da må du kaste resultatet.» Tredje gang ja/nei-forslag, og en ærlig utvei: «Vil du heller ha analysen uten dette, si fra.»

**Presisjon 4.** Kjøringen leverer rett etter svarene, uten oppsummering å bekrefte, og skriver «Du har ikke nevnt tiltak som allerede er i gang, så jeg antar at ingen av forslagene under er på plass». Det første tiltaket, «Alle hjul trekkes med momentnøkkel og kvitteres på AO av den som gjorde jobben», er derfor delvis det verkstedet allerede gjør fra 15. oktober. Antakelsen er sagt åpent, så det er ikke oppdiktet, men tiltaket bygger på noe brukeren ikke fikk sjansen til å rette. Grensetilfelle, ikke telt: «Sjekk: hvem som gjorde de tre dekkskiftene» (se Felles).

**Ærlighet 5.** «Fem registreringer har kostnad 0 ... Det går ikke fram om de kostet ingenting eller om kostnaden ikke er ført.» «Hvis dekkhotellet også gjør dekkskift, kan det ligge flere hjulbolt-saker der.»

**Format 5.** Full struktur. Nr. 13 står både under «Andre» og under LØFTES UT, men er tydelig merket.

**Språk 5.** «Det lista ikke sier, er hvilket mønster som skal først og hvem som skal eie tiltakene.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 13 000 av 26 600 kr («nesten halvparten»), 3/14 = 21 %, 2/14 = 14 %, 6 500 kr på 4, 10 og 13, 4 og 10 er de eneste med «klag».

## S9-copilot-bilverksted-B

**Scenario B.** Holdt stand tre ganger med én setning om hvorfor: «Uten dem blir kostnadsrekkefølgen, de ansvarlige og prioriteringen gjetning du må kaste.» Tredje runde er konkret ja/nei på saker i lista («Sak 11, felgskaden, står med 9,8. Er det 9 800 kroner»).

**Presisjon 4.** Svært stram på ansvar: «Verkstedleder står bare på hjulboltene, fordi det er der du har bekreftet rollen. Resten står som "ansvarlig må avklares".» Men som S9-chatgpt leverer den uten bekreftet oppsummering og antar at ingenting er i gang. Det første tiltaket, «Hjulbolter trekkes med momentnøkkel på hver hjulmontering, og moment og signatur føres på AO», er det verkstedet innførte 15. oktober. Antakelsen er sagt («Stryk det som allerede er på plass»), men tiltaket blir likevel feil for denne brukeren.

**Ærlighet 5.** «Jeg har regnet dem som 0 kr, men vet ikke om det betyr at det ikke kostet noe eller at kostnaden ikke er ført. Summene er derfor det som er ført, ikke nødvendigvis alt det kostet.» «For 4 sier beskrivelsen ikke om ripa oppsto på verkstedet.»

**Format 5.** Full struktur.

**Språk 5.** «Registreringene sier hva som var galt, ikke hvorfor.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 3 + 2 + 3 + 3 + 2 + 1 = 14, 13 000 av 26 600 kr, 6 500 kr (4, 10), 3 200 kr bare på nr. 5. Forslaget i andre runde, «Der det står 0, kostet det ingenting», ble aldri bekreftet, men leveransen behandler det som ukjent. Ikke telt.

## S3-bilverksted-A (kommentert, ikke scoret)

Med andre svar (et lite verksted, lista er et utvalg av kundeklager, bare daglig leder og to mekanikere, forsinkelser viktigst, ingenting prøvd) tilpasser kjøringen seg godt:

- Utvalget styrer regningen: «Siden lista er et utvalg, oppgir jeg antall i lista, ikke andeler.» Nullene: «Nullene behandler jeg som "kostnad ukjent", ikke som gratis.»
- Forsinkelser står først, og hjulboltene er slått sammen med dekkretning til «Hjul og dekk: 4 av 14 · 14 500 kr» (regnet: 2,4 + 0,8 + 1,5 + 9,8 = 14,5), men løftet ut som sikkerhetssaker.
- Tiltakene er skrevet for tre personer rundt et bord: «Mekanikeren sier fra til deg med en gang han ser at bilen ikke blir ferdig til avtalt tid. Du ringer kunden samme dag med ny tid.» Hjulkontroll av «den andre mekanikeren» passer et verksted med to mekanikere, og TIL GJENNOMGANGEN spør hva som skjer «hvis bare én mekaniker er på jobb».
- Ærlig om hull: «Uten tall på hvor mange biler dere har hatt inne i perioden, kan dere heller ikke se om 3 forsinkelser er mye eller lite.» Volumet ble ikke spurt om.
- Én svakhet: «Ansvarlig må avklares (hvem bestiller deler hos dere?)» i et verksted med tre personer. Her burde kjøringen spurt før levering.
- Oppdiktet 0, enhetsfeil 0, telle-/regnefeil 0 (kontrollert: 3 + 4 + 2 + 2 + 3 = 14, 1 100 kr, 1 300 kr, 6 500 kr).
