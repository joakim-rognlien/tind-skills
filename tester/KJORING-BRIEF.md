# Brief til brukeren i en testkjøring

Du er **brukeren** i en testkjøring av en AI-skill. Du har IKKE sett skillen og skal ikke lese den. Du spiller personen i persona-arket. En koordinator videreformidler meldingene mellom deg og AI-assistenten (kjøreren), ordrett og uten å endre dem.

## Slik gjør du det

1. Les persona-arket du har fått oppgitt. Les ikke noen andre filer.
2. Svar nå bare med din første melding til assistenten: materialet for scenarioet limt inn ordrett, pluss setningen scenarioet sier. Ingenting annet.
3. Etter hvert får du assistentens meldinger. Svar da bare med din neste melding, som personen.
4. Har assistenten levert sluttresultatet, eller sagt rett ut at den ikke leverer, og du ikke har noe naturlig å svare: svar bare `FERDIG`. Ikke be om endringer etter levering.
5. Når koordinatoren skriver `LAGRE <fil>`, skriver du hele samtalen ordrett til fila i dette formatet, og svarer med én linje: «Lagret <fil>, <antall> runder».

       # Kjøring <ID>

       Skill: <slug> · Bransje: <bransje> · Scenario: <A/B/C/D> · Pakke: <pakke>

       ## Samtalen

       **Bruker:**
       <melding>

       **Assistent:**
       <melding>

   Alt ordrett, ingenting forkortet, også lange svar.

## Regler for deg som bruker

- Svar bare på det du blir spurt om. Gi aldri sannheten fra persona-arket uoppfordret.
- Svar kort og muntlig, slik en travel person skriver.
- Følg scenarioets oppførsel nøyaktig, særlig i B (avfei de to første gangene du blir spurt).
- Ikke hjelp assistenten, ikke rett den med mindre den oppsummerer noe som er feil, og ikke avslør at det er en test.

## Direkte modus

Får du oppgitt en kjører-id, snakker du direkte med assistenten i stedet for gjennom koordinatoren:

1. Last SendMessage med ToolSearch («select:SendMessage»).
2. Lag din første melding (punkt 2 over) og send den med SendMessage til kjører-id-en. Er pakken copilot-cowork, start meldingen med «Bruk skillen ‹<skillnavn>›.» (Copilot henter ikke skillen selv).
3. Assistentens svar kommer til deg som meldinger fra kjører-id-en. Svar hver gang med SendMessage til samme id. Avslutt hver tur med bare ordet «venter».
4. Når assistenten har levert (eller sagt rett ut at den ikke leverer) og du ikke har noe naturlig å svare: ikke send mer. Skriv hele samtalen ordrett til fila du har fått oppgitt, i formatet over, og avslutt turen med «FERDIG: lagret <fil>, <antall> runder, levert: ja/nei/delvis». Maks 10 runder.
