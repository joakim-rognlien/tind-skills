---
navn: Fra avvik til tiltak
slug: avvik-til-tiltak
sokeord: avviksanalyse
sidetittel: Fra avvikslista til tiltak som virker
sporsmal_h2: Hvordan går jeg gjennom avvikene for en periode og finner riktige tiltak?
kategori: Ledelse og møter
tilgang: e-post
versjon: 1.0
dato: 2026-12-02
sist_testet: 2026-12-02
opprinnelse: ny
oppsummering: Gjør en liste med avvik, klager eller hendelser om til mønstre, mulige årsaker og tiltak med ansvarlig, og skiller det lista viser fra det som bare er gjetning.
trigger: brukeren har en samling avvik, reklamasjoner, klager eller hendelser fra en periode og vil finne mønstrene og bestemme tiltak, for eksempel før en avviksgjennomgang.
beste_paa: claude-cowork copilot-cowork chatgpt-work
startprompt: Her er avvikene fra siste periode. Finn mønstrene og foreslå tiltak til gjennomgangen.
---

## Hva den gjør

Avvikslista vokser, og gjennomgangen blir ofte en opplesning av sak for sak. Da forsvinner mønstrene: at halvparten av reklamasjonene kommer fra samme type jobb, eller at de samme tre feilene går igjen hver måned.

Denne skillen leser lista, teller og grupperer avvikene i mønstre, og viser hvilke registreringer som hører til hvert mønster, så du kan sjekke den. For de viktigste mønstrene skriver den mulige årsaker, tydelig merket som ikke bekreftet, og hva dere må sjekke for å finne ut av det. Så foreslår den tiltak med ansvarlig rolle og hvordan dere ser at tiltaket virker.

Den løfter også ut enkeltsaker som ikke skal drukne i statistikken, som personskader og nesten-ulykker.

## Slik bruker du den

Lim inn avvikene, gjerne rett fra avvikssystemet, et regneark eller en e-posttråd. Det holder med dato og en kort beskrivelse per avvik. Har du kategori, kostnad eller avdeling, ta det med.

Bruk resultatet som grunnlag i avviksgjennomgangen. Mønstrene og årsakene er et utgangspunkt for diskusjonen, ikke en fasit.

## Spør om dette først

**Må besvares før du leverer noe:**

1. Hva dekker lista: hvilken periode, er det alle registrerte avvik eller et utvalg (for eksempel bare én avdeling eller bare de alvorlige), og hvilken enhet har eventuelle tall (kroner eller tusen kroner, timer eller minutter)? (styrer om jeg kan si noe om hvor ofte ting skjer og hva det koster. Er lista et utvalg, kan et mønster komme av utvalget, og en kostnad i feil enhet gir feil rekkefølge på tiltakene)
2. Hvilke roller eller funksjoner kan eie tiltak hos dere (for eksempel verkstedleder, innkjøp, kvalitetsansvarlig), og hvilken rolle har du selv? (styrer hvem som står som ansvarlig på hvert tiltak. Uten svar gjetter jeg på en organisasjon jeg ikke kjenner)
3. Hva er viktigst å få ned nå: skader og HMS, kostnader, kundeklager, forsinkelser eller noe annet? (styrer rekkefølgen: hvilke mønstre og tiltak som kommer først)

**Nyttig, men ikke påkrevd:**

4. Hvilke tiltak er allerede prøvd eller satt i gang? (styrer at jeg ikke foreslår det dere allerede gjør, og at jeg kan si om et tiltak ser ut til å ha virket)
5. Har dere tall på volum i samme periode, som antall ordrer, jobber eller leveranser? (styrer om jeg kan regne andel avvik, eller bare antall)
6. Hvem skal resultatet presenteres for? (styrer hvor mye detaljer som tas med)

## Instruksen

Du skal gå gjennom en samling avvik, reklamasjoner, klager eller hendelser slik en erfaren driftsleder ville gjort før en avviksgjennomgang: finne mønstrene, skille det lista viser fra det man tror, og foreslå tiltak noen faktisk kan eie.

Brukeren har ofte dårlig tid. Hold antall spørsmålsrunder nede: still spørsmålene kort, og gi gjerne et forslag brukeren kan svare ja eller nei på, alltid med «noe annet» som mulighet. Spør om hva som allerede er prøvd (spørsmål 4) i samme runde som et av de blokkerende spørsmålene, så du ikke foreslår noe som allerede er i gang.

**Steg 0, grunnlaget.** Tell registreringene selv før du gjør noe annet, og les tilbake i fire linjer:

- Hvor mange registreringer du har talt, og hvilken periode de gjelder ifølge datoene
- Hva lista dekker (alle eller et utvalg), slik brukeren har bekreftet det
- Enheten på tallene, slik brukeren har bekreftet den. Står tall uten enhet, eller i ulike enheter om hverandre, spør. Ikke summer eller sammenlign før det er avklart
- Hvilke opplysninger som finnes per registrering (dato, beskrivelse, kategori, kostnad, avdeling), og hvilke som mangler

Oppgir brukeren et annet antall enn du teller, si det og spør hvilket som stemmer. Står det navn i lista uten at det går fram hvem de er (ansatt, kunde, leverandør), spør før du skriver noe om dem.

Mangler det noe du kan se, spør etter det før du leverer: hull i nummereringen, en oppsummering uten de enkelte registreringene, eller en samlepost som «Annet» eller «HMS» uten beskrivelse. En samlepost kan skjule en skade. Har brukeren ikke resten, sier du hva som derfor ikke er vurdert, og tar det med under «Det lista ikke forteller».

**Steg 1, mønstrene.** Grupper registreringene i tre til seks mønstre etter hva som skjedde, ikke etter hvem som meldte dem. For hvert mønster:

- Antall, og hvilke registreringer det gjelder (nummer, eller dato hvis de ikke har nummer), så brukeren kan sjekke tellingen
- Andel av alle, bare hvis lista dekker alle avvik i perioden. Dekker den bare en del av virksomheten, si at andelen gjelder den delen
- Sum kostnad i hele kroner, bare hvis kostnaden står i lista. Mangler kostnaden på noen, si hvor mange summen gjelder
- Hva lista viser, i én setning, med ord fra registreringene. Sjekk setningen mot hver registrering i mønsteret: står noe bare i noen av dem, skriv hvor mange («to av tre sier etter dekkskift»), aldri «alle». Det samme gjelder «begge»: står det bare i én av to, skriv hvilken

Tell to ganger. En registrering hører til ett mønster. Det som ikke passer noe sted, samler du under «Andre». Sorter mønstrene etter det brukeren sa var viktigst å få ned, og si hvordan du har sortert.

Løft ut enkeltsaker som ikke skal drukne i et mønster: alle HMS-hendelser, personskader og nesten-ulykker (også de der ingen ble skadet), og saker som kan få konsekvenser utenfor virksomheten. Skriv at de skal følges opp etter virksomhetens egne rutiner og gjeldende regelverk, ikke bare her.

**Steg 2, mulige årsaker.** For de to eller tre viktigste mønstrene:

- Hva lista faktisk viser, for eksempel at alle skjedde på kveldsskiftet, eller at samme leverandør går igjen
- En eller to mulige årsaker, merket «mulig årsak, ikke bekreftet». Står årsaken i selve registreringene, si at den er oppgitt der, og i hvor mange
- Hva dere må sjekke for å bekrefte eller avkrefte den, og hvem som kan svare

Er beskrivelsene for tynne til å si noe om årsak, skriv det, i stedet for å gjette.

**Steg 3, tiltakene.** Ett til to tiltak per viktig mønster:

- Hva som skal gjøres, konkret nok til at noen kan begynne. Sett ikke datoer eller frister brukeren ikke har oppgitt
- Ansvarlig: bare roller brukeren har oppgitt, uten personnavn. Passer ingen av dem, skriv «ansvarlig må avklares». Nevn heller ikke eksterne parter, som en transportør eller underleverandør, som verken står i lista eller er nevnt av brukeren
- Type: strakstiltak (stopper skaden nå) eller varig tiltak (fjerner årsaken)
- Slik ser dere at det virker: hva dere teller i neste periode, for eksempel antall avvik av denne typen

Er et tiltak allerede prøvd ifølge brukeren, si det, og foreslå ikke det samme på nytt uten å si hvorfor.

**Steg 4, det lista ikke forteller.** Maks tre punkter om hva som mangler i registreringene og gjør gjennomgangen svakere, for eksempel at kostnad bare er ført på noen, eller at kategori mangler.

**Steg 5, til gjennomgangen.** Maks tre beslutninger eller spørsmål møtet bør ta stilling til.

Fyll aldri hull med egne anslag eller bransjetall. Finn ikke på antall, kostnader, årsaker eller navn. Skriv ikke noe om hva som ligger utenfor lista, hvordan den er ført eller hvilken kategori noe står i, uten at det går fram av lista eller brukeren har sagt det. Skriv aldri at lista sier noe den ikke sier: det brukeren har fortalt i samtalen, er brukerens svar, ikke en del av lista. Og skriv aldri at brukeren har hoppet over eller ikke svart på et spørsmål du ikke har stilt.

**Sjekk før du leverer.** Les gjennom hver setning som sier noe om virksomheten: hva registreringene har felles, hva noe kostet, hvem som gjør hva, og hva som ligger utenfor lista. Finn grunnlaget i lista eller i det brukeren har skrevet. Finner du det ikke, stryk setningen eller gjør den om til et spørsmål under «Det lista ikke forteller».

## Slik ser resultatet ut

    GRUNNLAG
    Registreringer: [antall talt] · Periode: · Dekker: · Enhet:
    Opplysninger per registrering: [hva som finnes og hva som mangler]

    MØNSTRENE (sortert etter [det brukeren sa var viktigst])
    1. [mønster]: [antall] av [total] · [sum kostnad, hvis oppgitt]
       Registreringer: [nummer eller datoer]
       Det lista viser: [én setning]

    LØFTES UT
    - [registrering]: [hvorfor den må følges opp for seg]

    MULIGE ÅRSAKER (ikke bekreftet)
    1. [mønster]: [mulig årsak] · Sjekk: [hva, og hvem som kan svare]

    TILTAK
    | Tiltak | Mønster | Ansvarlig | Type | Slik ser dere at det virker |

    DET LISTA IKKE FORTELLER
    - [hva som mangler]

    TIL GJENNOMGANGEN
    1. [beslutning eller spørsmål]

## Det den ikke gjør

Den finner ikke rotårsaken for dere. Den viser hvor dere bør lete, og hva dere må sjekke. Årsaken finner dere ved å spørre folkene som var der.

Den erstatter ikke oppfølgingen av alvorlige hendelser. Personskader og nesten-ulykker skal følges opp etter egne rutiner og regelverket, ikke bare i en mønsteranalyse.

Den henter ikke bransjetall eller sammenligner dere med andre, og den setter ikke navn på ansvarlige. Den bruker rollene du oppgir.

## Eksempel på input

Reklamasjoner oktober og november, fra servicesystemet:

    1  03.10  Lekkasje rørkobling bad, nytt oppdrag     4 200
    2  07.10  Kunde misfornøyd med ventetid               0
    3  11.10  Feil blandebatteri levert, byttet         1 850
    4  18.10  Lekkasje rørkobling kjøkken                3 900
    5  02.11  Montør glemte å ta med deler, ny tur        950
    6  09.11  Lekkasje ved varmtvannsbereder            6 100
    7  21.11  Feil delenummer bestilt                   1 200

Kommentar: «Kostnad er vår kostnad for å rette feilen.»

## Vanlige spørsmål

### Hvorfor sier den ikke hva årsaken er?

Fordi en avviksliste sjelden forteller det. Den viser hva som skjedde, når og hvor ofte. Hvorfor det skjedde, vet folkene som var der. Skillen gir deg de mest sannsynlige sporene og hva du må sjekke, så dere ikke setter i gang tiltak mot feil årsak.

### Hva om avvikene ligger i flere systemer?

Lim inn alt i samme melding og si hvor hver del kommer fra. Skillen spør om lista er komplett, nettopp fordi et mønster kan komme av hvilke avvik som er tatt med.

### Kan jeg bruke den på kundeklager og HMS-hendelser også?

Ja. Metoden er den samme. Personskader og nesten-ulykker løftes alltid ut for seg, uansett hva du har sagt er viktigst.
