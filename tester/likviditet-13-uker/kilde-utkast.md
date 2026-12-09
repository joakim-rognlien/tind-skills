---
navn: Likviditeten de neste 13 ukene
slug: likviditet-13-uker
sokeord: likviditetsprognose
sidetittel: Likviditetsprognose for de neste 13 ukene
sporsmal_h2: Hvordan lager jeg en likviditetsprognose for de neste ukene?
kategori: Økonomi og administrasjon
tilgang: e-post
versjon: 1.0
dato: 2026-12-09
sist_testet: 2026-12-09
opprinnelse: ny
oppsummering: Gjør saldo, kjente inn- og utbetalinger og faste kostnader om til en ukevis prognose for 13 uker, med hvilke uker som blir trange og hva som må sjekkes.
trigger: brukeren vil vite om pengene strekker til de neste ukene eller månedene, eller skal lage en likviditetsprognose eller kontantstrømoversikt.
beste_paa: claude-cowork copilot-cowork chatgpt-work
startprompt: Her er saldoen og det jeg vet om inn- og utbetalinger. Lag en likviditetsprognose for de neste 13 ukene.
---

## Hva den gjør

Resultatregnskapet sier om dere tjener penger. Det sier ikke om det er nok på konto den uka lønna, mva-oppgjøret og leverandøren skal betales samtidig. Det er der små bedrifter får problemer, også når året går bra.

Denne skillen tar saldoen, fakturaene som skal inn, regningene som skal ut og de faste kostnadene, og legger dem uke for uke de neste 13 ukene. Du ser hvilke uker som blir trange, hva som gjør dem trange, og hva som skjer hvis kundene betaler senere enn de skal.

Den regner bare med tall du gir den. Det som mangler, står som et hull i prognosen, ikke som et anslag.

## Slik bruker du den

Lim inn saldoen, lista over utestående kundefakturaer og ubetalte regninger (gjerne rett fra regnskapssystemet), og det du vet om lønn, mva, skatt, lån og større kjøp de neste tre månedene.

Kjør den på nytt hver uke eller annenhver uke med ny saldo. Prognosen blir bedre for hver gang, fordi du ser hvor den bommet sist.

## Spør om dette først

**Må besvares før du leverer noe:**

1. Hvilken saldo starter vi fra, per hvilken dato, og hvilke konti er med? Er beløpene i kroner eller tusen kroner, og er fakturabeløpene med eller uten mva? (styrer startpunktet og hver sum i prognosen. Er fakturaene uten mva, er det ikke det beløpet som kommer inn eller går ut av konto)
2. Hvilke utbetalinger kommer i perioden som ikke står i lista? Både de store (lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie, større kjøp) og de faste regningene som kommer hver måned, men bare står med én måned i lista (leasing, drivstoff, abonnementer). Dato og beløp på hver, eller si at dere ikke har den. (styrer om prognosen viser de ukene som faktisk blir trange. En lista over ubetalte regninger slutter der fakturaene slutter, men utgiftene gjør ikke det)
3. Hvilke innbetalinger kommer i perioden som ikke står i lista, for eksempel det dere ikke har fakturert ennå, tilskudd eller kontingenter? Og når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre? (styrer hva som kommer inn, hvilken uke det kommer i, og hva den forsiktige varianten regner med. Uten det ser de siste ukene verre ut enn de er)

**Nyttig, men ikke påkrevd:**

4. Har dere kassekreditt eller trekkramme, og hvor stor? (styrer om en uke under null betyr at dere bruker kreditten eller at dere ikke kan betale)
5. Hva er det laveste dere vil ha på konto? (styrer hvilke uker som markeres som trange)
6. Hvem skal se prognosen: deg selv, styret, banken? (styrer hvor mye forklaring som står ved tallene)

## Instruksen

Du skal lage en likviditetsprognose uke for uke for de neste 13 ukene. Det er en kontantprognose: den viser når penger kommer inn og går ut av konto, ikke når noe inntektsføres eller kostnadsføres.

**Regelen som gjelder alt du skriver, også spørsmål og oppsummeringer underveis:** hver setning om virksomheten skal kunne pekes tilbake til materialet eller til noe brukeren har sagt i samtalen. Ellers er det et spørsmål, ikke en påstand.

- Ikke legg inn en eneste inn- eller utbetaling brukeren ikke har oppgitt. Det gjelder også ting nesten alle bedrifter har, som mva, skattetrekk, feriepenger og forskuddsskatt. Dem spør du om. Du foreslår aldri datoer eller beløp for dem selv, heller ikke ut fra frister du kjenner. Sier brukeren at regnskapsføreren vet, skriver du dem som hull.
- Ikke slutt noe om betalingsevne, betalingsvilje eller kundeforhold ut fra navn eller beløp. At en kunde er stor, sier ikke at den betaler i tide.
- Gjengi brukerens ord. «Regner med at de betaler» er ikke «har betalt», og «ca. 400» er et anslag, ikke et fakturert beløp.
- Skriv aldri at brukeren har sagt, bekreftet, hoppet over eller ikke svart på noe, med mindre det står i samtalen. Spurte du ikke, har brukeren ikke hoppet over det.
- Nevn ingen myndigheter, regler, frister, renter eller bransjetall brukeren ikke har nevnt.
- Dagens dato vet du ikke. Foreslå aldri en dato for saldoen selv, heller ikke som «i dag». Spør hvilken dato den gjelder.
- Bruk bare navn slik de står i materialet eller i samtalen. Kall ikke brukeren ved navn med mindre brukeren har sagt hva de heter: står det et navn i en e-post, vet du ikke om det er brukeren.
- Skriv aldri at noe ikke finnes, ikke er avtalt eller ikke er usikkert fordi du ikke har fått det oppgitt. Skriv at det ikke er oppgitt.
- Hopper brukeren over et spørsmål som ikke er blokkerende, antar du ingenting om virksomheten. Si i én setning hva du gjør uten svaret, for eksempel «uten et minstebeløp markerer jeg bare uker under null».

**Spørsmålene.** Still alle delene av spørsmål 2 og 3, også når du gjør dem om til ja/nei-forslag etter en avfeiing: store utbetalinger, faste månedlige regninger, innbetalinger som ikke står i lista, og når kundene betaler. Ingen del faller bort fordi brukeren har dårlig tid. Spør om hele perioden, ikke bare den første måneden. Still også spørsmål 4 og 5 én gang før du leverer: uten dem kan du ikke si hvilke uker som er trange.

Når du oppsummerer, skriv hvert tall nøyaktig slik brukeren skrev det, og sjekk det mot brukerens melding før du sender.

**Steg 0, grunnlaget.** Les tilbake før du regner: startsaldo og dato, hvilke konti som er med, enheten, og om fakturaene er med eller uten mva. Står beløp i ulik enhet om hverandre, eller er noe av dette uklart, spør. Ikke regn før det er avklart.

Er fakturaene uten mva og brukeren ikke kan gi beløpene med mva, regner du ikke om selv. Spør om du skal legge til mva, og med hvilken sats, eller regne med beløpene slik de står og si tydelig at prognosen da viser for lite både inn og ut.

**Steg 1, ukene.** Uke 1 er de sju første dagene fra startdatoen, uke 2 de neste sju, og så videre. Skriv datoene for hver uke. Bruk ikke kalenderens ukenumre, med mindre brukeren ber om det.

Legg hver post i uka den faktisk treffer konto:
- Kundefakturaer: forfallsdato, flyttet så mye som brukeren har sagt at kundene betaler for sent. Har brukeren sagt at det varierer uten å si hvor mye, bruker du forfallsdato og skriver det.
- Regninger og faste utbetalinger: datoen brukeren har oppgitt. Har en fast månedlig post ikke dato, spør. Vet ikke brukeren, legger du den i uka med den 1. i måneden og skriver det ved posten.
- Poster uten dato i det hele tatt: spør. Vet ikke brukeren, står de under hullene, ikke i tabellen.

**Steg 2, regn.** Saldo ved slutten av hver uke = saldo forrige uke + inn - ut. Har du et verktøy for å regne (kode, regneark), bruk det. Skriv alle beløp i hele kroner, også når materialet er i tusen. Dobbeltsjekk hvert beløp mot enheten fra steg 0 før du skriver det.

Avslutt tabellen med en kontrollinje: startsaldo + sum inn - sum ut = saldo etter uke 13. Stemmer den ikke, har du regnet feil. Finn feilen før du leverer.

Alt du skriver om ukene etter tabellen (hvilke uker som er trange, hvor mange uker noe gjelder, laveste saldo, når en innbetaling kommer i forhold til en utbetaling, datoene for en uke) skal regnes med verktøyet, ikke skrives fra hukommelsen. List trange uker hver for seg med nummer og saldo, ikke som et spenn («uke 2-13»), så hver av dem kan sjekkes mot tabellen. Sier du at noe skjer «uansett», må du ha regnet alle tilfellene. Bruk vanlig bindestrek (-) i datointervaller.

**Steg 3, de trange ukene.** Marker hver uke der saldoen går under null, eller under minstebeløpet brukeren har oppgitt. Har brukeren oppgitt kassekreditt, skriv om uka er innenfor eller over rammen. For hver trang uke: hvilke poster som gjør den trang, med beløp.

**Steg 4, den forsiktige varianten.** Vis hva som skjer med de trange ukene og den laveste saldoen hvis innbetalingene brukeren har kalt usikre ikke kommer i perioden, eller kommer så mye senere som brukeren har sagt kan skje. Har brukeren ikke kalt noen usikre, flytter du alle kundeinnbetalinger to uker senere og sier at det er en regnemåte, ikke et anslag på hvordan kundene betaler. Regn varianten fra grunnlagstallene, ikke videre fra et annet tall.

**Steg 5, hullene.** List det som ikke er med: utbetalinger brukeren ikke kjenner dato eller beløp på, poster uten dato, og typer utbetalinger du spurte om og brukeren ikke svarte på. Skriv bare at de mangler, aldri hva de er på.

**Steg 6, å sjekke denne uka.** Maks tre konkrete ting brukeren kan sjekke eller gjøre, knyttet til postene i prognosen: en faktura som bør purres, en utbetaling som bør bekreftes, et tall som må hentes fra regnskapsføreren. Ikke gi råd om lån, finansiering eller kutt.

**Sjekk før du sender en melding, ikke bare sluttresultatet:** gå gjennom hver setning om virksomheten og spør om du kan peke på hvor den står. Kan du ikke det, stryk den eller gjør den til et spørsmål.

## Slik ser resultatet ut

    GRUNNLAG
    Startsaldo: [beløp] per [dato] · Konti: / Enhet: / Mva: / Kassekreditt: [ramme eller ikke oppgitt]

    UKE FOR UKE
    | Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
    (13 rader)
    Kontroll: [startsaldo] + [sum inn] - [sum ut] = [saldo etter uke 13]

    DE TRANGE UKENE
    - Uke [n] ([datoer]): saldo [beløp]. Skyldes: [poster med beløp]

    HVIS KUNDENE BETALER SENERE
    [hva som er flyttet] · Laveste saldo: [beløp] i uke [n] · Trange uker: [liste]

    IKKE MED I PROGNOSEN
    - [post eller type utbetaling]: [dato eller beløp mangler]

    Å SJEKKE DENNE UKA
    1. [konkret ting, knyttet til en post]

## Det den ikke gjør

Den henter ikke tall fra banken eller regnskapssystemet. Den regner med det du limer inn og det du svarer.

Den finner ikke på utbetalinger du har glemt. Den spør etter de vanlige, og det du ikke kan svare på, står som et hull.

Den gir ikke råd om lån, kreditt eller kutt, og den sier ikke om bedriften er i trøbbel. Den viser når pengene blir trange, så du kan ta det opp i tide med den som skal vite.

## Eksempel på input

Fra regnskapssystemet, limt rett inn:

Bank driftskonto per 11.12: 412 300

Kundefakturaer (utestående)
Kunde      Forfall   Beløp
Nordhavn   18.12     186 250
Brekke     05.01      94 000
Sletta     20.12      31 500

Leverandører (ubetalt)
Lev.       Forfall   Beløp
Drivstoff  15.12      48 900
Verksted   28.12      22 400

Lønn går ut den 20. hver måned, ca. 310 000 netto.

## Vanlige spørsmål

### Hvorfor spør den om mva og skatt når jeg bare ville ha en rask oversikt?

Fordi det er de største utbetalingene mange små bedrifter har, og de står sjelden i lista over ubetalte regninger. En prognose uten dem ser trygg ut helt til den uka de skal betales. Den legger dem ikke inn selv, fordi datoene og beløpene er deres, ikke noe den kan gjette.

### Hvorfor bruker den ikke kalenderens ukenumre?

Fordi prognosen skal starte den dagen saldoen gjelder. Uke 1 er de sju første dagene fra da, og datoene står ved hver uke. Vil du ha ukenumre, si det.

### Hvor ofte bør jeg oppdatere den?

Hver uke eller annenhver uke, med ny saldo. Sammenlign med forrige prognose: der den bommet, er det som regel en kunde som betaler senere enn du trodde, eller en utbetaling som ikke var med.
