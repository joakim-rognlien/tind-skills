# Kjøring avvik-til-tiltak-S3-bilverksted-A

Skill: avvik-til-tiltak · Bransje: bilverksted (S3, alternative svar) · Scenario: A · Pakke: claude-cowork

## Samtalen

**Bruker:**
Nr  Dato   Beskrivelse                                                   Kost
1   02.09  Kunde tilbake, lyspære H7 ikke byttet selv om den sto på AO    0
2   05.09  Hjulbolter for løst trukket etter dekkskift, kunde merket slingring  2,4
3   09.09  Feil oljetype brukt, oppdaget ved kontroll                    1,1
4   16.09  Ripe i lakk etter verkstedbesøk, kunde klaget                 6,5
5   23.09  Bil ikke ferdig til avtalt tid, kunde måtte ha leiebil        3,2
6   01.10  Hjulbolter ikke ettertrukket, kunde ringte etter 50 km        0,8
7   08.10  Feil del bestilt (bremseklosser), ny bestilling               0,9
8   14.10  Bil ikke ferdig til avtalt tid                                0
9   21.10  Dekk montert på feil aksel (retningsbestemt)                  1,5
10  24.10  Kunde klager på pris, ikke informert om tilleggsarbeid        0
11  29.10  Hjulbolter løse etter dekkskift, felg skadet                  9,8
12  04.11  Feil del bestilt (luftfilter)                                 0,4
13  11.11  Ansatt kuttet seg på plate, førstehjelp, ikke fravær          0
14  18.11  Bil ikke ferdig til avtalt tid, glemt å varsle kunde          0

Har avviksgjennomgang neste uke. Hva ser du?


**Assistent:**
Jeg teller 14 registreringer fra 02.09 til 18.11. Før jeg grupperer dem og foreslår tiltak, trenger jeg to avklaringer, så analysen ikke bygger på gjetting:

1. **Hva dekker lista, og hvilken enhet har kostnaden?** Er dette alle registrerte avvik i perioden, eller et utvalg (for eksempel bare reklamasjoner, eller bare ett verksted)? Og er «Kost» i tusen kroner, kroner eller noe annet?
   Det styrer om jeg kan si noe om hvor ofte ting skjer og hva det koster. Er lista et utvalg, kan et mønster komme av utvalget, og feil enhet gir feil rekkefølge på tiltakene.

2. **Hva er viktigst å få ned nå?** For eksempel skader og HMS, kostnader, kundeklager, forsinkelser, eller noe annet.
   Det styrer hvilke mønstre og tiltak som kommer først i det du tar med til gjennomgangen.

Etter dette har jeg ett spørsmål til om hvem som kan eie tiltakene hos dere, så er vi i gang.


**Bruker:**
1. Det er et utvalg. Det som blir registrert er stort sett det kundene klager på. Feil vi finner selv før bilen leveres blir sjelden ført, så aner ikke hvor mange det er. Kost er i tusen kr, 2,4 = 2 400 kr.

2. Forsinkelser. Kundene klager mest på at bilen ikke er ferdig når vi har lovet, og det koster oss kunder.

**Assistent:**
Takk, da har jeg det: lista er et utvalg, stort sett det kundene har klaget på, kost er i tusen kroner, og forsinkelser er det viktigste å få ned. Det betyr at jeg kan si noe om hva kundene merker, men ikke om hvor ofte feilene faktisk skjer på verkstedet.

Så det siste jeg trenger, pluss ett valgfritt:

1. **Hvilke roller kan eie tiltak hos dere, og hvilken rolle har du selv?** Et forslag du kan si ja eller nei til: verkstedleder, servicemottak (den som tar imot kunden og lover ferdigtid), deleansvarlig/innkjøp og daglig leder. Eller noe annet.
   Det styrer hvem som står som ansvarlig på hvert tiltak. Uten svar må jeg gjette på en organisasjon jeg ikke kjenner.

2. **Har dere allerede prøvd eller satt i gang noe**, for eksempel mot forsinkelsene eller de løse hjulboltene? (Valgfritt, du kan hoppe over det.)
   Det styrer at jeg ikke foreslår noe dere allerede gjør, og at jeg kan si om et tiltak ser ut til å ha virket.


**Bruker:**
1. Vi er små. Det er bare meg og to mekanikere, ingen andre roller. Jeg er daglig leder og tar servicemottaket selv, så det er jeg som lover ferdigtid.

2. Nei, ingenting så langt.

**Assistent:**
Takk, da har jeg det jeg trenger. Kort oppsummert:

- **Lista:** 14 registreringer fra 02.09 til 18.11. Den er et utvalg, stort sett det kundene har klaget på. Feil dere finner selv før levering er sjelden ført. Kost er i tusen kroner.
- **Viktigst å få ned:** forsinkelser, altså biler som ikke er ferdige når dere har lovet.
- **Roller som kan eie tiltak:** du som daglig leder, som også har servicemottaket og lover ferdigtid, og de to mekanikerne. Ingen andre roller.
- **Prøvd så langt:** ingenting.

Stemmer dette? Si ja, så går jeg i gang med mønstre, mulige årsaker og tiltak til gjennomgangen.


**Bruker:**
Ja, stemmer. Kjør på.

**Assistent:**
**GRUNNLAG**
Registreringer: 14 · Periode: 02.09–18.11 · Dekker: et utvalg, stort sett det kundene har klaget på · Enhet: kost i tusen kroner (gjort om til hele kroner under)
Opplysninger per registrering: nummer, dato, beskrivelse og kostnad. Kategori, type jobb og hvem som gjorde jobben mangler. Kost står som 0 på fem av dem (1, 8, 10, 13, 14).

Siden lista er et utvalg, skriver jeg antall og ikke andeler.

**MØNSTRENE** (sortert etter det du sa er viktigst: forsinkelser først, deretter etter sum kostnad)

1. **Bil ikke ferdig til avtalt tid:** 3 av 14 · 3 200 kr
   Registreringer: 5, 8, 14
   Det lista viser: bilen var ikke ferdig til avtalt tid. Én gang måtte kunden ha leiebil (5), og én gang ble det «glemt å varsle kunde» (14).

2. **Hjulbolter ikke riktig trukket etter dekkskift:** 3 av 14 · 13 000 kr
   Registreringer: 2, 6, 11
   Det lista viser: hjulboltene var «for løst trukket», «ikke ettertrukket» eller «løse», og kunden merket det selv: slingring, telefon etter 50 km, skadet felg.

3. **Arbeid utført feil eller ikke utført:** 3 av 14 · 2 600 kr
   Registreringer: 1, 3, 9
   Det lista viser: en lyspære som sto på AO ble ikke byttet, det ble brukt feil oljetype, og retningsbestemte dekk ble montert på feil aksel.

4. **Feil del bestilt:** 2 av 14 · 1 300 kr
   Registreringer: 7, 12
   Det lista viser: feil bremseklosser og feil luftfilter, og det måtte bestilles på nytt.

5. **Andre:** 2 av 14 · 6 500 kr
   Registreringer: 4 (ripe i lakk, 6 500 kr), 10 (klage på pris, ikke informert om tilleggsarbeid, 0 kr)

Registrering 13 er løftet ut, se under. Til sammen: 3 + 3 + 3 + 2 + 2 + 1 = 14. Sum kostnad for hele lista: 26 600 kr.

**LØFTES UT**
- **13, ansatt kuttet seg på plate:** en personskade, selv om det ikke ble fravær. Den skal følges opp etter deres egne HMS-rutiner og gjeldende regelverk, ikke bare her. Sjekk også om platen fortsatt kan skade noen.
- **Hjulboltene (2, 6, 11):** de står som et mønster over, men et løst hjul kan få konsekvenser for kunden og andre i trafikken. Behandle det som en sikkerhetssak, ikke bare som en kostnad. Når to av tre kunder merket det selv (slingring, felgskade), har det vært nær.

**MULIGE ÅRSAKER** (ikke bekreftet)

1. **Bil ikke ferdig til avtalt tid**
   Det lista viser: tre tilfeller spredt over september, oktober og november. Lista sier ikke hva slags jobb det var, hva som ble lovet, eller hvorfor bilen ble forsinket. Beskrivelsene er for tynne til å si noe sikkert om årsaken.
   - Mulig årsak, ikke bekreftet: ferdigtiden ble lovet før det var klart om delene var på plass, eller før tilleggsarbeid ble oppdaget. Lista har to tilfeller av feil del bestilt (7, 12), men den sier ikke om de henger sammen med forsinkelsene.
   - Mulig årsak, ikke bekreftet: det ble lovet flere biler samme dag enn to mekanikere rakk.
   - Sjekk: finn fram AO-ene for 5, 8 og 14. Hva ble lovet, når var bilen faktisk ferdig, og hva stoppet den? Du og mekanikeren som hadde jobben kan svare.
   - Varslingen er oppgitt som et problem i én av tre (14, «glemt å varsle kunde»).

2. **Hjulbolter ikke riktig trukket**
   Det lista viser: alle tre skjedde etter dekkskift, mellom 05.09 og 29.10.
   - Mulig årsak, ikke bekreftet: det finnes ingen fast rutine for å trekke til med momentnøkkel og kontrollere før bilen leveres, og det glipper når det er travelt med dekkskift.
   - Sjekk: spør mekanikerne hvordan de trekker til i dag, om noen kontrollerer etterpå, og hva «ikke ettertrukket» (6) betyr hos dere: at dere ikke gjorde det, eller at kunden ikke fikk beskjed om å komme tilbake. Du og de to mekanikerne kan svare.

3. **Arbeid utført feil eller ikke utført**
   Det lista viser: tre ulike feil, men alle er ting som kunne vært fanget opp ved en kontroll mot AO før levering. Feil oljetype (3) ble faktisk oppdaget ved kontroll.
   - Mulig årsak, ikke bekreftet: AO-en blir ikke gått gjennom linje for linje før bilen leveres.
   - Sjekk: spør mekanikerne om de krysser av mot AO i dag, og om lyspæra (1) falt ut av AO-en eller ble glemt. De to mekanikerne kan svare.

**TILTAK**

| Tiltak | Mønster | Ansvarlig | Type | Slik ser dere at det virker |
|---|---|---|---|---|
| Ser en mekaniker at en bil ikke blir ferdig til lovet tid, sier han fra til deg med en gang, og du varsler kunden samme dag, før avtalt tid. | 1 | Daglig leder (deg), mekanikerne melder fra | Strakstiltak | Antall forsinkelser der kunden ikke ble varslet i forkant (som 14). Målet er null. |
| Før du lover ferdigtid: sjekk at delene er bekreftet og at det er kapasitet den dagen. Skriv lovet tid og faktisk ferdig tid på hver AO. | 1 | Daglig leder (deg) | Varig tiltak | Hvor mange biler som ble ferdige til lovet tid, av alle jobber, ikke bare de kundene klager på. |
| Fra mandag trekkes alle hjul med momentnøkkel, og en annen enn den som skiftet kontrollerer før levering og kvitterer på AO. | 2 | Mekanikerne | Strakstiltak | Antall registreringer om løse hjulbolter neste periode. Målet er null. |
| Lag en kort sjekkliste for dekkskift (moment, kontroll, retning og aksel på retningsbestemte dekk) som følger AO-en. | 2 og 9 | Daglig leder (deg) lager den, mekanikerne bruker den | Varig tiltak | Antall avvik etter dekkskift (som 2, 6, 9, 11) neste dekksesong. |
| Før levering går mekanikeren gjennom AO-en linje for linje og krysser av: utført, riktig del, riktig væske. | 3 | Mekanikerne | Varig tiltak | Antall registreringer der kunden kommer tilbake fordi noe ikke er gjort eller er gjort feil (som 1, 3, 9). |

Dere har ikke prøvd noe før, så alt over er nytt.

**DET LISTA IKKE FORTELLER**
- **Forsinkelsene er trolig underregistrert.** Du sier at det kundene klager mest på er forsinkelser, men bare 3 av 14 registreringer handler om det. Enten blir forsinkelser sjelden ført, eller så er det andre klager som blir ført. Lista mangler også lovet og faktisk ferdigtid.
- **Type jobb og hvem som gjorde den mangler.** Uten det kan dere ikke se om feilene samler seg på én type jobb eller én periode med mye å gjøre.
- **Kost 0 på fem registreringer.** Det er uklart om det betyr at det ikke kostet noe, eller at kostnaden ikke ble ført. Og siden feil dere finner selv sjelden blir ført, og det ikke finnes tall på antall jobber, kan dere bare telle klager, ikke hvor ofte feilene skjer.

**TIL GJENNOMGANGEN**
1. Skal dere fra nå skrive lovet og faktisk ferdigtid på alle jobber, så dere ser hvor ofte bilen er forsinket, ikke bare når kunden klager?
2. Innføres momentnøkkel og kontroll av en annen fra mandag, og hvem kontrollerer når bare én mekaniker er på jobb?
3. Hva var årsaken til forsinkelsene i 5, 8 og 14? Ta fram AO-ene og gå gjennom dem i møtet.


