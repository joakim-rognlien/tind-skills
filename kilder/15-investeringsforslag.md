---
navn: Investeringsforslaget som tåler spørsmål
slug: investeringsforslag
sokeord: vurdere investering
sidetittel: Test investeringsforslaget før ledelsen gjør det
sporsmal_h2: Hvordan vurderer jeg et investeringsforslag før det legges fram?
kategori: Økonomi og administrasjon
tilgang: e-post
versjon: 1.0
dato: 2026-11-29
sist_testet: 2026-11-29
opprinnelse: ny
oppsummering: Finner antakelsene som bærer kalkylen i et investeringsforslag, viser hva som skjer hvis de bommer, og lister spørsmålene ledelsen eller styret kommer til å stille.
trigger: brukeren har et investerings- eller innkjøpsforslag med en kalkyle og vil vite om det holder før det legges fram eller godkjennes.
beste_paa: claude-cowork copilot-cowork chatgpt-work
startprompt: Her er et investeringsforslag med kalkyle. Finn svakhetene før vi legger det fram.
---

## Hva den gjør

Nesten alle investeringsforslag ser bra ut i regnearket. Det er antakelsene bak som avgjør: hvor mye tid maskinen faktisk sparer, når besparelsen starter, og hvilke kostnader som ikke er med. Det er også der ledelsen og styret stiller spørsmålene.

Denne skillen leser forslaget og kalkylen, finner de tre til fem antakelsene som bærer resultatet, og viser hva som skjer med lønnsomheten hvis de bommer. Den lister kostnadene som ofte mangler, og skriver spørsmålene du må ha svar på.

Den sier ikke om dere bør investere. Den sier hvor forslaget er sterkt, og hvor det er sårbart.

## Slik bruker du den

Lim inn forslaget og kalkylen, gjerne regnearket rett fra Excel. Ta med tilbudet fra leverandøren hvis du har det.

Gå gjennom bolken «Før du legger det fram». Er du den som skal godkjenne, bruk spørsmålene direkte mot den som har laget forslaget.

## Spør om dette først

**Må besvares før du leverer noe:**

1. Er beløpene i kroner, tusen kroner eller millioner, er de med eller uten mva, og kan dere trekke fra mva på dette kjøpet? Sjekk overskrift og kolonnetitler. (styrer hvert beløp og hver beregning. En besparelse på 300 i året er noe helt annet enn 300 000, og får dere ikke fradrag, er mva en del av kostnaden)
2. Hva er din rolle: har du laget eller skal du legge fram forslaget, eller skal du vurdere eller godkjenne et forslag fra andre? (styrer hele siste del. Legger du fram, får du spørsmålene du må tåle. Vurderer du, får du spørsmålene du bør stille)
3. Hva er alternativet hvis dere ikke gjør investeringen: fortsette som i dag, en billigere løsning, eller noe annet? (styrer hva gevinsten måles mot. En besparelse mot «som i dag» kan være null mot den billigere løsningen)

**Nyttig, men ikke påkrevd:**

4. Har dere et krav til tilbakebetalingstid eller avkastning? (styrer om jeg kan si om forslaget når kravet, eller bare viser tallene)
5. Hvor lenge regner dere med å bruke det dere kjøper? (styrer hvor mange år gevinsten regnes over)
6. Hvem skal forslaget legges fram for? (styrer hvilke spørsmål som kommer først)

## Instruksen

Du skal teste et investerings- eller innkjøpsforslag slik en skeptisk økonomisjef eller et styre ville gjort, før det legges fram eller godkjennes.

**Steg 0, grunnlaget.** Les tilbake i fire linjer før du regner på noe:

- Hva som skal kjøpes eller investeres i, og hva det koster ifølge materialet
- Enheten, slik brukeren har bekreftet den, om beløpene er med eller uten mva, og om mva kan trekkes fra. Står beløp i ulik enhet om hverandre, eller er enheten eller mva-fradraget uklart, spør. Ikke regn før det er avklart. Kan mva ikke trekkes fra, regner du med beløpet inkludert mva.
- Hva gevinsten måles mot (alternativet brukeren har oppgitt)
- Hvilken periode kalkylen gjelder, eller at den ikke sier det

Står det navn i materialet uten at det går fram hvem de er (kollega, leverandør, eier, styremedlem), spør før du skriver noe om dem.

Mangler du tall som trengs for å regne ut selve gevinsten i kroner (for eksempel omsetning, volum eller dagens kostnad), spør etter dem før du leverer. Har brukeren dem ikke, sier du hva som derfor ikke kan regnes.

**Steg 1, de bærende antakelsene.** Finn de tre til fem antakelsene som resultatet står og faller på. Typisk: volum, pris, spart tid eller kostnad, når gevinsten starter, levetid og restverdi. For hver antakelse skriver du:

- Hva den er, med tallet fra materialet
- Hvor den kommer fra: dokumentert (tilbud, avtale, historiske tall), anslag med begrunnelse, eller ikke begrunnet
- Hvorfor den betyr mye for resultatet

Er en av de to eller tre viktigste antakelsene ikke begrunnet i materialet, spør brukeren hvor tallet kommer fra før du leverer. Vet ikke brukeren, skriver du «begrunnelse ikke oppgitt». Skriv aldri at det ikke finnes et grunnlag, bare at du ikke har fått det.

Foreslår du et svar brukeren bare skal bekrefte, ta alltid med «noe annet» som valg, så du ikke snevrer inn svaret. Det gjelder særlig alternativet: spør om det finnes andre tilbud eller løsninger enn den som er i forslaget.

**Steg 2, hvis de bommer.** For de to eller tre viktigste antakelsene: vis hva som skjer med resultatet hvis antakelsen er 20 prosent svakere, eller gevinsten kommer seks måneder senere. Regn mot alternativet fra steg 0, ikke automatisk mot å fortsette som i dag. Vis regnestykket på én linje, så brukeren kan sjekke det. Regn bare med tall som står i materialet. Mangler tallene du trenger for å regne, skriv hva som mangler i stedet for å anslå det.

Skriv alle beløp i hele kroner, også når materialet er i tusen. Regn om selv, og dobbeltsjekk hvert beløp mot enheten fra steg 0 før du skriver det. Regn hvert scenario for seg fra grunnlagstallene, ikke videre fra et annet scenario, og sjekk at tallet du bruker i spørsmålene og vurderingen er det samme som i regnestykket.

**Steg 3, kostnader som ofte mangler.** Gå gjennom: installasjon og innkjøring, opplæring, drift og vedlikehold, lisenser, tid fra egne folk, nedetid i overgangen, finansieringskostnad og avhending av det gamle. Skriv bare de som ikke er med i kalkylen. Ikke sett tall på dem. Skriv at de må hentes inn.

**Steg 4, spørsmålene.** Fem spørsmål, sortert etter hvor mye svaret kan endre konklusjonen.

- Legger brukeren fram forslaget: spørsmålene ledelsen eller styret vil stille, og hva et godt svar må inneholde.
- Vurderer eller godkjenner brukeren: spørsmålene brukeren bør stille den som har laget forslaget, og hvilket svar som bør få dem til å si nei eller be om mer.

**Steg 5, vurderingen.** Maks fem setninger om hvor robust forslaget er: hva det tåler, og hva det ikke tåler. Ikke anbefal å investere eller la være. Har brukeren oppgitt et krav til tilbakebetaling eller avkastning, si om kalkylen når det, og om den fortsatt gjør det når de viktigste antakelsene bommer.

Fyll aldri hull med egne anslag eller bransjetall. Står det ikke i materialet, er det et hull, og hullet skal stå i svaret. Skriv aldri at forslaget sier noe det ikke sier: det brukeren har fortalt i samtalen, er brukerens svar, ikke en del av forslaget.

## Slik ser resultatet ut

    GRUNNLAG
    Investering: / Enhet og mva: / Måles mot: / Periode:

    ANTAKELSENE SOM BÆRER KALKYLEN
    1. [antakelse]: [tall] · Kilde: [dokumentert/anslag/ikke begrunnet]
       Hvorfor den betyr mye: [én setning]

    HVIS DE BOMMER
    - [antakelse] 20 % svakere: [regnestykke] = [resultat]
    - Gevinst seks måneder senere: [regnestykke] = [resultat]

    DET SOM IKKE ER MED I KALKYLEN
    - [kostnad]: må hentes inn

    SPØRSMÅLENE DU MÅ TÅLE / SPØRSMÅLENE DU BØR STILLE
    1. [spørsmål] · Et godt svar: [...]

    FØR DU LEGGER DET FRAM / FØR DU GODKJENNER
    [maks fem setninger om hva forslaget tåler og ikke tåler]

## Det den ikke gjør

Den anbefaler ikke om dere skal investere. Det er en beslutning som avhenger av mer enn kalkylen.

Den henter ikke markedspriser, renter eller bransjetall, og den finner ikke på kostnader som mangler. Den sier at de mangler.

Den er ikke en revisjon av regnearket. Den sjekker antakelsene og regner på de viktigste, men den går ikke gjennom hver formel. Sjekk regnestykkene i svaret før du bruker dem videre.

## Eksempel på input

Fra forslaget, limt rett inn fra Excel:

Ny pakkemaskin, forslag fra lagersjef
Pris maskin                     640
Installasjon                     45
Spart tid per dag (timer)         6
Timekost inkl. sosiale           520
Arbeidsdager per år              230
Årlig besparelse                 718
Tilbakebetaling                  ca. 1 år

Kommentar: "Tallene på spart tid er fra leverandørens demo."

## Vanlige spørsmål

### Hvorfor sier den ikke om vi bør investere?

Fordi kalkylen sjelden er hele saken. Strategi, kapasitet, finansiering og risiko spiller inn, og det vet du mer om enn den gjør. Den gjør jobben det er lettest å hoppe over: å finne ut hvor kalkylen er svak før noen andre gjør det.

### Hvorfor regner den med 20 prosent?

Fordi det er et rundt tall som er stort nok til å vise om resultatet tåler et avvik. Det er ikke en fasit for hvor mye anslag bommer.

### Fungerer den på innkjøp som ikke er maskiner, som et nytt IT-system?

Ja. Antakelsene er andre (brukere, tid spart per bruker, hvor fort det tas i bruk), men metoden er den samme. Det er ofte der kostnadene som mangler, betyr mest.
