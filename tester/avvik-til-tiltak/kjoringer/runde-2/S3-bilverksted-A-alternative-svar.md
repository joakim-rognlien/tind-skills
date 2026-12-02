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
Jeg ser allerede noen ting som går igjen, men før jeg setter det opp til gjennomgangen trenger jeg to svar, så det ikke blir bygget på gjetting:

1. **Hva dekker lista, og hvilken enhet er kostnaden i?** Jeg teller 14 registreringer fra 02.09 til 18.11. Er det alle avvik dere har registrert i perioden, eller et utvalg (for eksempel bare én avdeling eller bare de som ble reklamert)? Og er tallene i kostnadskolonnen tusen kroner, slik at 2,4 betyr 2 400 kr, eller noe annet?
   *Styrer om jeg kan si noe om hvor ofte ting skjer og hva det koster. Er lista et utvalg, kan et mønster komme av utvalget, og feil enhet gir feil rekkefølge på tiltakene.*

2. **Hva er viktigst å få ned nå?** For eksempel kostnader, kundeklager og reklamasjoner, forsinkelser, HMS, eller noe annet?
   *Styrer rekkefølgen: hvilke mønstre og tiltak som kommer først.*

Etter dette spør jeg kort om hvem som kan eie tiltak hos dere, og hva dere allerede har prøvd, så er vi i mål.


**Bruker:**
1. Det er et utvalg. Det som blir registrert er stort sett det kundene klager på. Interne feil vi finner før bilen leveres blir sjelden ført, og jeg vet ikke hvor mange det er. Og ja, kost er i tusen kroner, 2,4 er 2 400.

2. Forsinkelser. Kundene klager mest på at bilen ikke er ferdig når vi har lovet, og det koster oss kunder.


**Assistent:**
Takk, da har jeg det: lista er et utvalg som stort sett viser det kundene har klaget på, kostnaden er i tusen kroner, og forsinkelser er det viktigste å få ned. Jeg regner derfor ikke ut andeler av alle avvik, bare antall og kroner i det som er ført.

To spørsmål til, så er jeg klar:

1. **Hvem kan eie tiltak hos dere, og hvilken rolle har du selv?** For eksempel daglig leder, verkstedleder, servicemottak/kundemottak, delelager/innkjøp, eller noe annet.
   *Styrer hvem som står som ansvarlig på hvert tiltak. Uten svar må jeg gjette på en organisasjon jeg ikke kjenner.*

2. **Hva har dere allerede prøvd eller satt i gang?** Spesielt når det gjelder biler som ikke blir ferdige til avtalt tid, og hjulbolter etter dekkskift. Er svaret «ingenting ennå», holder det.
   *Styrer at jeg ikke foreslår noe dere allerede gjør, og at jeg kan si om et tiltak ser ut til å ha virket.*


**Bruker:**
1. Vi er små. Det er bare meg og to mekanikere. Jeg er daglig leder og tar servicemottaket selv. Ingen andre roller.

2. Ingenting ennå.

**Assistent:**
Takk. Før jeg setter det opp, her er det jeg bygger på:

- **Lista:** 14 registreringer fra 02.09 til 18.11. Et utvalg, stort sett det kundene har klaget på. Interne feil som oppdages før levering er sjelden ført, og antallet er ukjent. Jeg teller derfor antall og kroner i det som er ført, ingen andeler.
- **Kostnad:** i tusen kroner, så 2,4 er 2 400 kr.
- **Viktigst å få ned:** forsinkelser, altså biler som ikke er ferdige til lovet tid. Mønstrene sorteres etter det.
- **Ansvarlige:** daglig leder (deg, som også tar servicemottaket) og mekanikerne. Ingen andre roller.
- **Prøvd fra før:** ingenting ennå, så alle tiltak blir nye.

Stemmer dette? Har du i tillegg tall på hvor mange jobber dere hadde i perioden, kan jeg si noe om hvor ofte ting skjer. Hvis ikke, holder det med «stemmer», så går jeg videre med bare antall.


**Bruker:**
Stemmer. Vi hadde ca. 700 arbeidsordrer i perioden.

**Assistent:**
Takk. Her er gjennomgangen.

**GRUNNLAG**
Registreringer: 14 (nr. 1 til 14, ingen hull) · Periode: 02.09 til 18.11 · Dekker: et utvalg, stort sett det kundene har klaget på. Interne feil som oppdages før levering er sjelden ført · Enhet: tusen kroner, oppgitt her i hele kroner
Volum: ca. 700 arbeidsordrer. De 14 tilsvarer om lag 2 per 100 ordrer, men siden interne feil sjelden føres, er det et minimum for det som er ført, ikke hvor ofte feil faktisk skjer.
Opplysninger per registrering: nummer, dato, beskrivelse og kostnad. Kategori, årsak og hvem som utførte jobben mangler.
Sum kostnad i lista: 26 600 kr.

**MØNSTRENE** (forsinkelser først, slik du ba om, deretter etter kostnad)

1. **Bil ikke ferdig til avtalt tid:** 3 av 14 · 3 200 kr
   Registreringer: 5, 8, 14
   Det lista viser: alle tre sier at bilen ikke var ferdig til avtalt tid. Én sier at kunden måtte ha leiebil (nr. 5), og én at kunden ikke ble varslet (nr. 14). To av tre står med kostnad 0.

2. **Hjul og dekk ved dekkskift:** 4 av 14 · 14 500 kr
   Registreringer: 2, 6, 9, 11
   Det lista viser: tre av fire gjelder hjulbolter som var løse eller ikke ettertrukket (nr. 2, 6, 11), den fjerde et retningsbestemt dekk montert på feil aksel (nr. 9). To av fire sier uttrykkelig «etter dekkskift». Dette mønsteret står for over halvparten av kostnaden i lista, mest på grunn av nr. 11 (9 800 kr, skadet felg).

3. **Feil del bestilt:** 2 av 14 · 1 300 kr
   Registreringer: 7, 12
   Det lista viser: begge sier «feil del bestilt» (bremseklosser og luftfilter). Én sier at det måtte bestilles på nytt.

4. **Jobben ikke utført som avtalt:** 2 av 14 · 1 100 kr
   Registreringer: 1, 3
   Det lista viser: én gjelder arbeid som sto på arbeidsordren men ikke ble gjort (lyspære), én feil oljetype. Den siste ble oppdaget ved kontroll.

5. **Andre:** 3 av 14 · 6 500 kr
   Registreringer: 4 (ripe i lakk, 6 500 kr), 10 (kunde ikke informert om tilleggsarbeid før prisen kom), 13 (ansatt kuttet seg)

**LØFTES UT**
- **Nr. 13, ansatt kuttet seg på plate:** en personskade, selv om den endte med førstehjelp og uten fravær. Følg den opp etter deres egne HMS-rutiner og gjeldende regelverk, og sjekk om platen eller kanten fortsatt er der.
- **Nr. 2, 6 og 11, løse hjulbolter hos kunden:** dette skjedde etter at bilen var levert og ute i trafikken. Kunden merket slingring i nr. 2, og felgen ble skadet i nr. 11. Saker som kan få konsekvenser utenfor verkstedet bør følges opp hver for seg etter egne rutiner og gjeldende regelverk, ikke bare som en del av et mønster.

**MULIGE ÅRSAKER** (ikke bekreftet)

1. **Bil ikke ferdig til avtalt tid:** Ingen av de tre registreringene sier hvorfor bilen ble forsinket. Nr. 14 sier at kunden ikke ble varslet, men det er hvordan forsinkelsen ble håndtert, ikke årsaken. Mulige årsaker, ikke bekreftet: at ferdigtid loves før det er klart om deler er på plass eller om det blir tilleggsarbeid, eller at tre personer får for mange jobber samme dag.
   Sjekk: for nr. 5, 8 og 14, hva ble lovet ved mottak, hva var estimert, og hva var det som tok tid (deler, tilleggsarbeid, kapasitet)? Det kan du og mekanikeren som hadde jobben svare på.

2. **Hjul og dekk:** Nr. 6 oppgir selv at boltene ikke var ettertrukket. Mulig årsak, ikke bekreftet: at det ikke er en fast rutine for tiltrekking med momentnøkkel og kontroll før bilen går ut, og at dette glipper når det er mange dekkskift samtidig. Tre av fire er fra oktober og slutten av september.
   Sjekk: hvem utførte de fire jobbene, ble momentnøkkel brukt, og fikk kunden beskjed om ettertrekking? Det kan mekanikerne svare på.

3. **Feil del bestilt:** Beskrivelsene er for tynne til å si noe om årsaken. Sjekk om delene ble slått opp på bilens registreringsnummer eller understellsnummer, og om feil del forsinket noen av jobbene. Det kan den som bestilte svare på.

**TILTAK**

| Tiltak | Mønster | Ansvarlig | Type | Slik ser dere at det virker |
|---|---|---|---|---|
| Ring kunden før avtalt tid hvis bilen ikke blir ferdig, ikke etter. Avtal ved mottak når kunden får beskjed. | 1 | Daglig leder (servicemottak) | Strakstiltak | Ingen registrerte forsinkelser der kunden ikke er varslet |
| Før alle forsinkelser fra nå, også de uten klage, med én linje om hva som forsinket jobben | 1 | Daglig leder | Varig tiltak | Etter neste periode ser dere hvilken årsak som går igjen, og kan sette tiltak på den |
| Trekk alle hjulbolter med momentnøkkel, og la den andre mekanikeren kontrollere og kvittere på arbeidsordren før bilen leveres. Sjekk retning på retningsbestemte dekk i samme runde. | 2 | Mekanikerne, daglig leder innfører rutinen | Strakstiltak | Antall registrerte avvik på hjul og dekk i neste dekkskiftsesong |
| Gi kunden skriftlig beskjed om ettertrekking ved utlevering | 2 | Daglig leder (servicemottak) | Varig tiltak | Ingen saker der bolter ikke er ettertrukket |
| Slå opp delen på registrerings- eller understellsnummer før bestilling | 3 | Ansvarlig må avklares (hvem bestiller deler hos dere?) | Varig tiltak | Antall «feil del bestilt» neste periode |
| Gå gjennom arbeidsordren punkt for punkt før bilen leveres | 4 | Mekanikeren som hadde jobben | Varig tiltak | Antall saker der noe på arbeidsordren ikke er gjort |

**DET LISTA IKKE FORTELLER**
- Hvor ofte feil faktisk skjer. Interne feil føres sjelden, så lista viser det kundene merker, ikke det dere fanger selv.
- Om kostnad 0 betyr at det ikke kostet noe, eller at det ikke er regnet ut. Fem av 14 står med 0, blant dem to av tre forsinkelser, så kostnaden av forsinkelser kan være høyere enn 3 200 kr.
- Årsak og hvem som utførte jobben. Ingen registrering har det, og det gjør det vanskelig å skille rutinefeil fra travle dager.

**TIL GJENNOMGANGEN**
1. Lista har tre forsinkelser, mens du opplever at det er det kundene klager mest på. Skal alle forsinkelser føres fra nå, også de uten klage, så dere ser hvor stort problemet er og hva som forårsaker det?
2. Skal momentnøkkel og kontroll av den andre mekanikeren gjelde fra i dag? Dette mønsteret koster mest, og det kan gå ut over kunden i trafikken.
3. Hvem bestiller deler, og skal den personen eie tiltaket mot feil deler?


