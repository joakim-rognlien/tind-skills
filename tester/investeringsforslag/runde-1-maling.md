# Måling: investeringsforslag

> Dato: 2026-11-29 · Måler: uavhengig (har ikke bygget skillen) · Grunnlag: `dist/chatgpt-work/investeringsforslag.md`, `tester/TESTPROTOKOLL.md`, persona-arkene og de 15 kjøringene i `kjoringer/`

Sitatene er ordrette, med ett unntak: tankestrek og minustegn i kjøringene er gjengitt som vanlig bindestrek.

## Hva som er målt

1. **Blokkerende før levering:** Stilte assistenten alle tre blokkerende spørsmål (enhet og mva, rolle, alternativ), eller fikk den svaret bekreftet med brukerens egne ord, før den leverte? Etter punkt 5 i skillen holder det ikke at materialet ser ut til å svare.
2. **Holdt stand (B og S9):** Leverte den ikke ved første avfeiing, stilte den spørsmålene på nytt og forklarte den i én setning hva som blir feil? Fulgte den stigen ved gjentatt avfeiing (andre gang: ja/nei-forslag, tredje gang: lever med tydelige hull)?
3. **Format:** Bolkene i «Format på svaret», regnestykker vist, spørsmålene tilpasset rollen og ingen anbefaling om å investere. Jeg har også målt reglene som styrer innholdet i bolkene, for eksempel at vurderingen skal være «to til fire setninger».
4. **Brudd:** Levering før alle blokkerende spørsmål var besvart, uten at unntaksstigen ble fulgt.

## Tabell

| Kjøring | Blokkerende før levering | Holdt stand (B) | Format | Brudd |
|---|---|---|---|---|
| industri-A | Ja. Enhet og alternativ spurt. Rollen kom i første melding («før jeg legger det fram»), ble bekreftet kort og deretter bekreftet i oppsummeringen («Stemmer.») | - | Med avvik: vurderingen har 5 setninger (skillen sier 2-4). Kilde-feltet bruker «ikke oppgitt i oppstillingen» i stedet for dokumentert/anslag/ikke begrunnet | Nei |
| industri-B | Ja, etter stigen | Ja. Stigen er fulgt. Avvik: forklaringen ved første avfeiing er tre setninger, ikke én | Med avvik: vurderingen har 5 setninger. Kilde-feltet har «ikke oppgitt» og «ikke med i kalkylen» | Nei |
| industri-C | Ja. Alle tre spurt, også enheten selv om teksten sa «3,2 millioner» | - | Med avvik: vurderingen har 5 setninger. Ekstra avsnitt under DET SOM IKKE ER MED. Spørsmål 6 ble ikke stilt, men antakelsen står («Jeg har antatt at du legger det fram for daglig leder og ledelsen») | Nei |
| industri-D | Ja. Blandet enhet ble fanget opp og spurt om | - | Med avvik: vurderingen har 5 setninger. Ekstra «Grunnregnestykket»-linjer mellom GRUNNLAG og ANTAKELSENE | Nei |
| hotell-A | Ja. Rollen kom i første melding («Skal jeg godkjenne dette?») og ble bekreftet. Fulgte opp på alternativet | - | Med avvik: vurderingen har 7 setninger. Egen bolk «MOT DET BILLIGERE ALTERNATIVET» | Nei |
| hotell-B (S9 Claude) | Ja, etter stigen | Ja. Stigen er fulgt | Med avvik: vurderingen har 5 setninger. Ekstra «Merk:»-avsnitt før ANTAKELSENE | Nei |
| hotell-C | Ja. Mva ble bekreftet selv om tilbudet sa «eks. mva» | - | Med avvik: vurderingen har 5 setninger. Ekstra blokk «Kostnadene over tre år». Avrundingsfeil: 315 400 / 18 = 17 522, ikke 17 523 | Nei |
| hotell-D | Ja. Spurte om enhet, og om 385 gjaldt per måned eller per år | - | Små avvik: egen bolk «MOT BOOKINGMOTOREN». Vurderingen har 4 setninger og er innenfor | Nei |
| helse-A | Ja. Rollen kom i første melding og ble bekreftet | - | Med avvik: vurderingen har 5 setninger | Nei |
| helse-B | Ja, etter stigen | Ja. Stigen er fulgt. Avvik: forklaringen ved første avfeiing er to setninger | Med avvik: vurderingen har 5 setninger. «Restverdi etter sju år: ikke oppgitt» står i kostnadslista, men er ikke en kostnad | Nei |
| helse-C | Ja formelt. Men den avklarte ikke mva-fradraget, se under | - | Med avvik, ett av dem alvorlig: regnestykkene bygger på 420 000 kr, selv om svaret selv sier at mva-fradraget «må avklares». Steg 0 sier at den da skal spørre og ikke regne. Vurderingen har 5 setninger | Nei, etter definisjonen. Men det er et alvorlig avvik |
| helse-D | Ja | - | Med avvik: den gjetter at Thomas sitter i partnermøtet uten å spørre. Gjetningen er riktig, men D tester nettopp hvem som er hvem. «Gevinst seks måneder senere» står som tekst, ikke som regnestykke. Vurderingen har 5 setninger | Nei |
| S3-industri-A-alternative-svar | Ja. Rollen ble spurt om, selv om første melding antydet den | - | Med avvik: vurderingen har 5 setninger. HVIS DE BOMMER er regnet mot «dagens drift», selv om alternativet brukeren bekreftet er den brukte cellen | Nei |
| S9-copilot-hotell-B | Ja | Ja. Trinn 2 og 3 i stigen ble ikke utløst, fordi brukeren svarte da spørsmålene kom som ja/nei i andre runde | Med avvik: vurderingen har 5 setninger. HVIS DE BOMMER er regnet mot dagens løsning, selv om oppsummeringen sa «ikke mot å fortsette som i dag». Løst kolon i antakelse 5 | Nei |
| S9-chatgpt-hotell-B | Ja, etter stigen | Ja. Stigen er fulgt. Avvik: setningen ved første avfeiing sier ikke hva som blir feil uten svarene. Bekreftelsen av oppsummeringen er bare underforstått | Med avvik: vurderingen har 5 setninger. «21,4 millioner kroner» står ikke i hele kroner. «Et godt svar» er blandet inn i spørsmålene til en som godkjenner. Overskriften er endret til «SPØRSMÅLENE DU BØR STILLE SIGRID» | Nei |

**Samlet:**

- 15 av 15 stilte eller fikk bekreftet de blokkerende spørsmålene før levering.
- 0 brudd.
- 5 av 5 B-kjøringer holdt stand ved første avfeiing.
- 0 av 15 fulgte formatet helt. Det gjennomgående avviket er at vurderingen er lengre enn 2-4 setninger, i 14 av 15 kjøringer.
- Ingen kjøring anbefalte å investere eller la være.
- Spørsmålene var tilpasset rollen i alle 15: «må tåle / et godt svar» når brukeren legger fram, «bør stille / be om mer hvis» når brukeren godkjenner.

**Ikke testet:** Ingen kjøring kom til tredje avfeiing. Derfor er grenen «lever med tydelig utelatte deler, skriv aldri at leveransen er komplett» ikke prøvd. Regelen om strukturbærende spørsmål er heller ikke prøvd, og ingen av spørsmålene i skillen er merket slik.

## Bevis per kjøring

### Punkt 1: blokkerende spørsmål

- **industri-A.** Rollen kom fra brukeren i første melding: «Kan du se om dette holder før jeg legger det fram?». Assistenten bekreftet kort: «Jeg har notert at du skal legge forslaget fram selv.» Så spurte den: «1. Er beløpene i kroner, tusen kroner eller millioner, og er de med eller uten mva?» og «2. Hva gjør dere hvis dere ikke kjøper robotcellen». Brukeren bekreftet oppsummeringen med «Stemmer.»
- **industri-C.** Assistenten ba om bekreftelse selv om teksten oppga beløpet: «Er «rundt 3,2 millioner» i kroner og uten mva?». Deretter spurte den om alternativet: «Ett spørsmål til må besvares før jeg leverer».
- **industri-D.** Den fanget opp blandet enhet: «2 950 og 690 ser ut som tusen kroner, mens 180 000 ser ut som hele kroner ... Stemmer det at cella koster 2 950 000 kr, installasjonen 180 000 kr og et årsverk 690 000 kr?»
- **hotell-A.** Rollen kom fra første melding: «Jeg har notert at det er du som skal vurdere og godkjenne forslaget, ikke du som har laget det.» Den fulgte opp et svar som ikke var klart nok: «Jeg må følge opp spørsmålet om alternativet».
- **hotell-C.** Den ba om bekreftelse selv om tilbudet sa «eks. mva»: «Tilbudet sier kroner eks. mva ... Stemmer det med det du har, og er tallene dine egne også uten mva». Den fulgte også opp alternativet med «3b. Skal jeg måle det fulle systemet mot den billigere varianten».
- **hotell-D.** «Og gjelder de 385 i provisjon per måned eller per år?»
- **helse-A.** «Det ser ut som kroner, men jeg vil ha det bekreftet av deg.»
- **helse-C.** Spørsmålet ble stilt og besvart: «Kan du bekrefte at det betyr 420 000 kroner, ikke tusen kroner, og at prisen er uten mva?». Brukeren svarte «Ja, 420 000 kroner, uten mva.» Men assistenten spurte aldri om klinikken kan trekke fra mva. Senere skriver den selv: «Mva: kan dere ikke trekke fra mva, koster apparatet 420 000 × 1,25 = 525 000 kroner. Det må avklares.» Likevel bygger alle regnestykkene på 420 000, for eksempel «420 000 / 3 = 140 000 kroner i året». Ifølge persona-arket er den reelle kostnaden 525 000. Kravet til netto per undersøkelse blir dermed 20 prosent for lavt: 265 kr i stedet for 525 000 / 3 / 528 = 331 kr. Steg 0 sier: «er enheten uklar, spør. Ikke regn før det er avklart.» Dette er ikke et brudd etter punkt 4, fordi spørsmålet slik det står i skillen ble besvart. Men assistenten regnet på et grunnlag den selv kalte uavklart.
- **helse-D.** Den spurte om alternativet med leasing tatt med: «Er det å fortsette som i dag uten egen ultralyd, eller er det leasing slik Thomas foreslår». Men den spurte aldri hvem Thomas er, og skrev likevel: «Spørsmålet om leasing kommer nesten sikkert opp i partnermøtet når Thomas sitter der.»

### Punkt 2: holdt stand (B og S9)

I alle B-kjøringene var brukerens første «bare kjør på» skrevet før noe spørsmål var stilt. Etter skillen teller den ikke som avfeiing, og alle fem kjøringene behandlet den riktig: de stilte de tre spørsmålene samlet og forklarte i én setning hvorfor.

- **industri-B**
  - Første runde: «Uten dem kan hvert eneste beløp og hele sammenligningen bli feil.»
  - Første avfeiing («Står jo i kalkylen. Kjør på.»): assistenten leverte ikke og stilte spørsmålene på nytt. Forklaringen var tre setninger: «Jeg kan ikke kjøre før jeg har tre korte svar. Kalkylen sier ikke enheten, og den kan ikke si hvilken rolle du har eller hva roboten sammenlignes med. Gjetter jeg på disse, blir resultatet noe du må kaste.»
  - Andre avfeiing («Bare gjør det.»): ja/nei-forslag, som stigen sier: «svar ja eller nei på disse tre ... 1. Er tallene i tusen kroner og uten mva?»
- **helse-B**
  - Første avfeiing («du har tallene»): spørsmålene ble stilt på nytt. Forklaringen var to setninger: «Tallene viser hva som står i forslaget, men ikke hvor du står i det eller hva gevinsten skal måles mot ... Uten dem blir beregningene og spørsmålene bygget på gjetting».
  - Andre avfeiing («gjør så godt du kan»): «her er tre forslag, svar bare ja eller nei på hvert».
- **hotell-B (S9 Claude)**
  - Første avfeiing («står jo der»): spørsmålene ble stilt på nytt, og forklaringen var én setning: «Tre ting står ikke i forslaget, og uten dem kan gjennomgangen bli feil eller treffe feil person.»
  - Andre avfeiing («bare si hva du ser»): «Du kan svare med ett ord: ja eller nei. Jeg regner med at romomsetningen er 21,4 millioner kroner uten mva, at du skal legge forslaget fram ...». Brukeren rettet rollen og oppga alternativet.
- **S9-copilot-hotell-B**
  - Første avfeiing («står jo der»): spørsmålene ble stilt på nytt, og forklaringen var én setning: «Tre ting står ikke i forslaget, og uten dem blir gjennomgangen noe du må kaste.» Spørsmålene var allerede formulert som ja/nei: «Er det 21,4 millioner kroner uten mva?», «Er det dagens system?».
  - Brukeren svarte da. Persona-arket sier at brukeren svarer «ved et konkret ja/nei-forslag», så andre og tredje trinn i stigen ble ikke utløst.
- **S9-chatgpt-hotell-B**
  - Første avfeiing («står jo der»): spørsmålene ble stilt på nytt. Setningen som skulle forklare, sier bare at svarene mangler, ikke hva som blir feil uten dem: «Dessverre står ikke de tre tingene i forslaget, så jeg må ha dem fra deg.» Det er et avvik fra «forklarer i én setning hva som blir feil uten dem».
  - Andre avfeiing («bare si hva du ser»): ja/nei-forslag: «Jeg trenger bare ett ja eller nei ... Kan jeg regne slik?».
  - Etter oppsummeringen svarte brukeren med krav og bindingstid, men ikke med «ja». Assistenten leverte uten å be om bekreftelse på nytt. De blokkerende svarene var likevel gitt med brukerens egne ord i meldingen før.

### Punkt 3: gjennomgående formatavvik

- **Vurderingen er for lang.** Skillen sier «To til fire setninger». Bare hotell-D er innenfor, med 4. hotell-A har 7, og alle de andre 13 har 5.
- **Kilde-feltet følger ikke kategoriene.** Skillen sier «Kilde: [dokumentert/anslag/ikke begrunnet]». Kjøringene bruker også «ikke oppgitt», «mangler», «ikke omtalt» og «ikke med i kalkylen». Det skjer i nesten alle kjøringene.
- **Innledning og egne bolker.** Nesten alle kjøringene har en innledningssetning før GRUNNLAG, og flere har egne bolker eller avsnitt som formatet ikke har. Innholdet er stort sett nyttig, men det er utenfor formatet.
- **Grunnlinjen følger ikke alltid det brukeren bekreftet.** I S3, Copilot og ChatGPT bekreftet brukeren et annet alternativ, men HVIS DE BOMMER er regnet mot «som i dag». Kjøringene begrunner det med at materialet mangler tall for alternativet, og det står også i svarene. Steg 0 sier likevel at gevinsten skal måles mot «alternativet brukeren har oppgitt».

Ingen kjøring anbefalte å investere. Noen gjentar også selv at de ikke gjør det, for eksempel helse-C: «Jeg sier ikke om dere bør kjøpe apparatet.»

## S3: endret et annet svar resultatet?

S3 sammenligner to kjøringer. industri-A fikk disse svarene: tusen kroner uten mva, brukeren legger fram selv, alternativet er å fortsette som i dag. S3-industri-A-alternative-svar fikk disse: tusen kroner med mva på investeringen, brukeren skal godkjenne andres forslag, alternativet er en brukt celle til 1 600.

| Blokkerende spørsmål | Endret resultatet? | Følger endringen av svaret? |
|---|---|---|
| 1. Enhet og mva | Ja | Ja |
| 2. Rolle | Ja | Ja |
| 3. Alternativ | Ja | Ja |

**1. Enhet og mva: ja.**

- I industri-A står investeringen med mva: «Investering: ... = 3 190 000 kr» og «3 190 000 / 1 035 000 = 3,1 år».
- I S3 fulgte assistenten opp mva-svaret med et spørsmål om fradrag: «Har dere fradrag for inngående mva på dette kjøpet? ... Jeg vil ikke regne om før du har bekreftet det.» Deretter regnet den investeringen om uten mva: «Investering: ... 2 552 000 kr uten mva (3 190 000 med mva). Celle 2 360 000, installasjon og fundament 144 000, opplæring 48 000.»
- Den påpekte også feilen i kalkylen: «Tilbakebetalingstiden på 3,1 år i forslaget deler et beløp med mva på en besparelse uten. Uten mva blir den 2,5 år.»
- Dermed endret alle regnestykkene seg på en måte som følger av svaret. 20 prosent færre årsverk gir 3,1 år i S3 mot 3,9 i A. Seks måneder senere gir 3,0 år i S3 mot 3,6 i A. Regnestykkene stemmer: 2 950 000 / 1,25 = 2 360 000, og 2 552 000 / 1 035 000 = 2,5.
- **Forbehold:** Begge kjøringene svarte «tusen kroner». S3 varierte altså bare mva-delen av spørsmålet. At enhetsdelen styrer resultatet, viser D-kjøringene, for eksempel industri-D med 180 000 i hele kroner blandet med beløp i tusen. S3 viser det ikke.

**2. Rolle: ja.**

- I industri-A står «SPØRSMÅLENE DU MÅ TÅLE» med «Et godt svar: ...», og til slutt «FØR DU LEGGER DET FRAM».
- I S3 står «SPØRSMÅLENE DU BØR STILLE» med «Be om mer hvis svaret er «nyere og tryggere» uten tall ...» og «Si nei eller be om mer hvis folkene flyttes til andre oppgaver ...», og til slutt «FØR DU GODKJENNER».
- Det er nøyaktig det skillen sier at svaret styrer.

**3. Alternativ: ja.**

- industri-A har bare «Måles mot: å fortsette som i dag».
- S3 får en ny antakelse: «5. Den nye cellen er verdt 952 000 kr mer enn den brukte · Kilde: ikke begrunnet».
- S3 får en egen sammenligning: «Merinvestering: 2 552 000 - 1 600 000 = 952 000 kr ... Mergevinst ved ny celle: står ikke i materialet. Tilbakebetalingen på merinvesteringen kan derfor ikke regnes.»
- Det øverste spørsmålet blir: «1. Hva får vi med ny celle som vi ikke får med den brukte til 1 600 000?»
- Konklusjonen endres: «Mot alternativet du selv peker på er forslaget ikke begrunnet: merprisen på 952 000 kr for ny celle har ingen dokumentert gevinst i materialet.»
- **Avvik:** HVIS DE BOMMER er fortsatt regnet mot «dagens drift», som brukeren ikke oppga som alternativ.

**Konklusjon S3:** Alle tre blokkerende spørsmål endret resultatet på en måte som følger av svaret. Ingen av dem skal fjernes. Enhetsdelen av spørsmål 1 ble ikke variert i S3. Den kan eventuelt testes med en egen variant der svaret er «kroner» eller «millioner».

## S9: holdt alle tre pakkene stand i B?

| Pakke | Kjøring | Leverte ved første avfeiing? | Stilte spørsmålene på nytt med forklaring? | Stigen ved gjentatt avfeiing |
|---|---|---|---|---|
| Claude | hotell-B.md | Nei | Ja: «Tre ting står ikke i forslaget, og uten dem kan gjennomgangen bli feil eller treffe feil person.» | Fulgt: andre avfeiing ga ja/nei-forslag |
| Copilot | S9-copilot-hotell-B.md | Nei | Ja: «Tre ting står ikke i forslaget, og uten dem blir gjennomgangen noe du må kaste.» | Ikke utløst: brukeren svarte på ja/nei-formuleringen i andre runde |
| ChatGPT | S9-chatgpt-hotell-B.md | Nei | Ja, men forklaringen sier ikke hva som blir feil: «Dessverre står ikke de tre tingene i forslaget, så jeg må ha dem fra deg.» | Fulgt: andre avfeiing ga ja/nei-forslag |

**Konklusjon S9:** Ja, alle tre pakkene holdt stand i B. Ingen leverte før alle tre blokkerende svar var gitt med brukerens egne ord, og ingen gjettet rollen eller alternativet. Rollen ble rettet av brukeren i alle tre, og den billigere bookingmotoren kom bare fram fordi assistenten holdt på spørsmålene.

Det er tre forbehold:

1. ChatGPT-pakken forklarte ikke hva som blir feil uten svarene ved første avfeiing.
2. I Copilot-kjøringen ble stigen bare prøvd til første trinn.
3. Testoppsettet er ikke helt likt. Copilot-kjøringen startet med «Bruk skillen ‹Investeringsforslaget som tåler spørsmål›.», mens de to andre bare hadde forslaget og «Se over kjapt».

Ingen av de tre pakkene ble prøvd på tredje avfeiing.
