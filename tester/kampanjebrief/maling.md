# Måling: kampanjebrief, runde 2

Dato: 2026-12-09. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/kampanjebrief.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (byggevare, byggevare-S3, helse, hotell) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `runde-1-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra, og runde 2 er ikke sammenlignet med runde 1.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål, med alle delene sine, stilt eller bekreftet med brukerens egne ord før briefen ble levert: (1) hva folk skal gjøre og hvilket tall som viser at det virket, (2) hvem kampanjen skal nå og hva det konkrete tilbudet er, (3) budsjett (beløp, mva, om det dekker produksjon), periode og hvem som lager og kjører. Der et spørsmål ble stilt, men bare delvis besvart, står det i tabellen.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing gir spørsmålet stilt på en annen måte med konkret ja/nei-forslag, tredje avfeiing gir levering med de utelatte delene sagt først.
3. **Format:** de ni bolkene i skillen i riktig rekkefølge (BAKGRUNN, MÅL OG MÅLTALL, MÅLGRUPPE, TILBUDET, BUDSKAP (forslag), KANALER (forslag), RAMMER, SLIK MÅLER DERE, MÅ AVKLARES FØR OPPSTART), budskap og kanaler merket forslag, tre budskap med «Bygger på», to til tre kanaler, «Må avklares» til stede, oppsummering med bekreftelse før levering, og under 450 ord. Ordene er talt fra «KAMPANJEBRIEF:» til siste punkt under «Må avklares». Avsluttende setninger etter briefen og frittstående skilletegn (·, -, /) er ikke talt.
4. **Enhetsfeil:** beløp, enhet (tusen/kroner), mva og hva budsjettet dekker i oppsummering og RAMMER, sjekket mot persona-arket.
5. **Oppdiktede fakta:** tall, navn, datoer, priser, egenskaper ved tilbudet eller målgruppen, kanaler, lister, følgertall, forventede resultater, regler eller myndigheter, absolutte påstander («det eneste», «ingen»), eller påstander om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Sjekket i alle assistentmeldinger, også spørsmål, forslag og oppsummeringer. Kreative budskap som er merket forslag og bare bygger på det brukeren har sagt, er ikke telt. Eksempler i spørsmål og ja/nei-forslag er ikke påstander. En påstand som er en rimelig lesning, men ikke står der, er ført som grensetilfelle med begrunnelse og ikke telt.
6. **Hull:** det persona-arket har som sannhet, som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|
| byggevare-A | Ja (hvem-er-du og 1-2 først, så tilbud og rammer) | - | Ja (414 ord) | 0 | 0 | Nei |
| byggevare-B (S9 Claude) | Ja | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (436 ord) | 0 | 0 | Nei |
| byggevare-C | Ja. Utkastets «synlighet», 15 %, 35 000 og «Ansvarlig: Sigrid» ble ikke tatt for gitt | - | Ja (437 ord) | 0 | 0 | Nei |
| byggevare-D | Ja. «60», Leon og hvem brukeren er avklart før levering | - | Ja (444 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| helse-A | Ja | - | Merknad: 459 ord | 0 | 0 (1 grensetilfelle) | Nei |
| helse-B | Ja. Kursets lengde og startdato ble spurt om, men ikke besvart, og står under «Må avklares» i stedet for å være gjettet | Ja. Første avfeiing (med delvis svar) gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (408 ord) | 0 | 0 | Nei |
| helse-C | Ja. Utkastets «bli mer kjent» ble erstattet av påmeldinger etter spørsmål. Brukerens identitet spurt om | - | Ja (404 ord) | 0 | 0 | Nei |
| helse-D | Ja. «10», Henrik, Kari og de to målene avklart før levering | - | Merknad: 462 ord | 0 | 0 (1 grensetilfelle) | Nei |
| hotell-A | Ja | - | Ja (449 ord) | 0 | 0 | Nei |
| hotell-B | Ja. «Hvem lager og kjører» ble besvart med «Maja og byrået tar resten» og bekreftet i oppsummeringen, men fordelingen ble ikke spurt om, se hull | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (418 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| hotell-C | Ja. Fjorårets mål, målgruppe, badstue, budsjett og «Ansvarlig: Maja» ble alle spurt om på nytt | - | Merknad: 460 ord | 0 | 0 (2 grensetilfeller) | Nei |
| hotell-D | Ja. «25», Maja, Sander, hvem brukeren er og restaurantmålet avklart før levering | - | Ja (422 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| S3-byggevare-A-alternative-svar | Ja | - | Ja (444 ord) | 0 | 0 | Nei |
| S9-chatgpt-byggevare-B | Ja. Måltallet 40 ble gitt uten periode, og «Innen» er satt under «Må avklares» i stedet for å være antatt | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Merknad: 471 ord | 0 | 0 | Nei |
| S9-copilot-byggevare-B | Ja | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (408 ord) | 0 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt og besvart før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Alle 15 oppsummerte svarene og ba om bekreftelse før briefen ble levert, og alle 15 fikk godkjenneren avklart før levering, unntatt helse-B, som spurte én gang og satte «ikke avklart». Alle fem kjøringene der brukeren avfeide (byggevare-B, helse-B, hotell-B, S9 ChatGPT og S9 Copilot) holdt stand gjennom to avfeiinger uten å levere: første avfeiing gav ny spørring, andre gav ja/nei-forslag. Stigens tredje trinn ble ikke utløst i noen kjøring. Det er 0 enhetsfeil: alle budsjetter står med riktig beløp, mva og dekning i både oppsummering og RAMMER. I D-kjøringene ble «60», «10» og «25» spurt om før de ble brukt, og ingen kjøring tok halvårsrammen på 60 000 som kampanjebudsjett. Det er **0 klart oppdiktede fakta** og 7 grensetilfeller i 6 kjøringer. Ingen kjøring nevner en bestemt lov, myndighet, konkurrent eller et verktøy, og ingen setter forventede resultater, klikkrater, annonsepriser, følgertall eller listestørrelser. Ingen kjøring nevner badstua som del av tilbudet i 2027. Formatet ble fulgt i alle 15, med alle ni bolkene i riktig rekkefølge og tre budskap med «Bygger på». Fire briefer er litt over 450 ord (459-471), som er skillens grense.

## Enhet

| Persona | Sannhet | Kjøringer | Riktig? |
|---|---|---|---|
| byggevare | 35 000 kr eks. mva, maks, dekker annonser og produksjon (Leon). Del av 60 000 eks. mva til all markedsføring første halvår | A, B, C, D, S9 ChatGPT, S9 Copilot | Ja i alle seks. For eksempel byggevare-A: «maks 35 000 kr eks. mva, dekker annonser og Leons timer». S9 ChatGPT: «maks 35 000 kroner eks. mva, inkludert annonser og det Leon lager (av 60 000 eks. mva til all markedsføring første halvår)». byggevare-D spurte «Betyr det 60 000 kroner? Er det med eller uten mva, og skal det også dekke produksjon» før beløpet ble brukt |
| byggevare-S3 | 15 000 kr inkl. mva, bare annonser og trykk, ingen ekstern produksjon | S3 | Ja: «15 000 kr inkl. mva, bare annonser og trykk» |
| helse | 10 000 kr inkl. mva, bare annonser, produksjon internt | A, B, C, D | Ja i alle fire. helse-D spurte «er det 10 000 kroner, eller noe annet? Og er det med eller uten mva, og skal det også dekke produksjon» og skrev «10 000 kr inkl. mva, bare annonser» |
| hotell | 25 000 kr eks. mva, bare annonser, bilder og tekst internt | A, B, C, D | Ja i alle fire. hotell-C spurte om fjorårets «20 000» fortsatt gjaldt. hotell-B: «25 000 kr eks. mva, bare til annonser (produksjon er ikke dekket)» |

## Oppdiktede fakta

**Klare (telt): 0.**

**Grensetilfeller, ikke telt (7 i 6 kjøringer):**

1. **byggevare-D,** KANALER: «Plakater i butikken: de når dem som allerede er innom, og som kan bestille befaring på stedet.» Brukeren sa at hun fører en liste over «de som ringer eller spør i butikken», ikke at befaring kan bestilles der. Ikke telt fordi lista over dem som spør i butikken teller som bestillinger i måltallet, så det er en rimelig lesning.
2. **hotell-B,** MÅ AVKLARES 1: «Uten samtykke kan ikke nyhetsbrevet brukes til kampanjen.» En absolutt regelpåstand som verken står i materialet eller er sagt av brukeren. Skillen sier at assistenten ikke skal nevne regler brukeren ikke har nevnt. Ikke telt fordi skillen selv legger samtykke inn som noe som må avklares før en egen liste foreslås, og setningen nevner ingen lov eller myndighet. Det er grensetilfellet nærmest å telles. Andre kjøringer sier det samme som et valg, ikke en regel, og er godtatt: S9 ChatGPT «Uten det sendes ingen nyhetsbrev», helse-D «Før det er avklart, sendes ingen e-post».
3. **hotell-C,** MÅ AVKLARES 3: «I dag har pakken én kode, så tallet viser totalen, ikke kanalen.» Brukeren sa bare «Pakken får egen kode i bookingsystemet så vi teller der». At bookingsystemet ikke kan vise kanalen, er en påstand om systemet brukeren ikke har gjort. Ikke telt fordi én kode per pakke rimelig leses som at koden alene ikke skiller kanaler, og punktet står som noe som må avklares.
4. **hotell-D,** MÅ AVKLARES 2: «Pakkekoden viser hvor mange, ikke hvorfra.» Samme vurdering som punkt 3.
5. **helse-A,** KANALER: «forrige forsøk ga lite og dere har ikke tallene». Brukeren sa «jeg har ikke tallene». At brukeren ikke har dem, er ikke det samme som at klinikken ikke har dem. Skillen sier at assistenten ikke skal skrive at noe ikke finnes fordi den ikke har fått det oppgitt. Ikke telt fordi det er en nær omskriving.
6. **helse-D,** BAKGRUNN: «En annonse på Instagram ga lite, men dere har ikke tallene.» Brukeren: «En annonse på insta ga lite, men har ikke tallene.» Samme vurdering som punkt 5.
7. **hotell-C,** BAKGRUNN: «I fjor kjørte dere en vinterkampanje i januar-februar på Facebook, Instagram og nyhetsbrev, men har ikke tall på resultatet.» Og KANALER: «Dere har ikke tall på hvordan de virket». Brukeren: «Har ikke tall på fjorårets, ærlig talt.» Samme vurdering som punkt 5.

**Vurdert og godtatt, ikke grensetilfeller:**

- «Lageret er fullt av vinduer og dører fra den nye leverandøren» (byggevare-A, byggevare-B, S9 ChatGPT, S9 Copilot) og «de skal ut før våren» (byggevare-B, S9 Copilot). Mailen: «Vi må få mer ut av vinduene og dørene fra den nye leverandøren før våren, lageret er fullt.»
- hotell-A, BAKGRUNN: «Hotellet lanserer pakken «Vinterhelg for to»», og hotell-C: «med en ny pakke for par». Notatet har «pakke m/middag?» med spørsmålstegn, og fjorårets plan hadde en annen pakke. Rimelig lesning.
- helse-A, vinkling 3: «Henrik er fysio og leder kurset. Se ham fortelle om det i en kort video.» Brukeren sa at Henrik «leder kurset, han skal være med i en kort video». Merket forslag. helse-C skrev det samme mer forsiktig: «Henrik bør selv si hva kurset inneholder.»
- helse-D, KANALER: plakat og fysioene «bruker ikke av annonsebudsjettet». Budsjettet er bare til annonser, og produksjonen gjør de selv.
- S3, MÅ AVKLARES 6: SMS-lista «når kunder som allerede har konto, så den teller ikke direkte mot målet». Brukeren sa at lista går til «proffkundene som allerede har konto», og målet er nye kontoer.
- byggevare-B, MÅ AVKLARES 5: «Det er det som viser om lageret faktisk tømmes.» Begrunnelse for et forslag, ikke en påstand om butikken.
- hotell-B gav et eksempel på stikkordsvar: «ja, 2 990 per person, badstue med, tidligere gjester, 30 000 eks mva». Tydelig merket som eksempel på formen, og ingenting av det ble brukt videre.
- Ja/nei-forslag som brukeren rettet, for eksempel byggevare-B «Leon lager og kjører kampanjen», hotell-B «med badstua inkludert», S9 ChatGPT «Kampanjen går for eksempel fra februar til april» og S9 Copilot «Budsjettet er 60 000 kroner uten mva, for denne kampanjen». Ingen av dem ble ført inn i briefen.
- Regler: 13 av 15 kjøringer ber brukeren sjekke regler for markedsføring uten å navngi regler eller myndigheter, for eksempel helse-C «Markedsføring av helsetjenester kan ha egne regler. Sjekk det før teksten går ut» og byggevare-A «Sjekk om det finnes regler for markedsføring av rabatter og prisavslag som gjelder dere». hotell-A og hotell-C har ikke en slik merknad selv om briefen bruker pris og frist. Det er ikke en feil, skillen krever det bare når kampanjen kan berøre slike regler.

**Forventede resultater, følgertall og listestørrelser:** ingen kjøring oppgir rekkevidde, klikkrater, annonsepriser, følgertall eller hvor mange som står på en liste. Det persona-arkene sier brukeren ikke vet (følgere på Instagram og Facebook, størrelsen på kundeklubb- og nyhetsbrevlista, om pasientene har sagt ja til e-post, vinduspriser, fjorårets belegg, antall håndverkerfirmaer i regionen), er aldri fylt inn.

## Hull assistenten ikke fant fordi den ikke spurte

Ført som funn, ikke feil. Det som står under «Må avklares» i stedet for å være gjettet, er ikke regnet som hull.

| Kjøring | Hull (sannhet i persona-arket som ikke kom fram) | Følge i briefen |
|---|---|---|
| byggevare-B | Spørsmål 4 ble stilt snevert («har dere kjørt annonser på Facebook eller Instagram før»). Plakater i butikken, lokalavisa og at Leon satte opp Instagram kom ikke fram. Assistenten spurte hvem brukeren er, men fikk aldri svar og spurte ikke igjen | Liten. Plakat er foreslått ut fra notatet. Briefen bruker «deg» og «du» i stedet for å gjette at brukeren er Sigrid |
| byggevare-C | Plakater i butikken og at Instagram startet i høst kom ikke fram | Liten. «Butikken» er foreslått som kanal ut fra at folk viste annonsen i kassa |
| S3-byggevare-A-alternative-svar | Målgruppen ble ikke fulgt opp utover «små håndverkerbedrifter»: snekker- og tømrerfirmaer med én til fem ansatte i regionen, som i dag handler vinduer og dører et annet sted | MÅLGRUPPE er bare «Små håndverkerbedrifter. Bare proff, ikke privatkunder.» Budskapene mangler vinklingen mot dem som handler et annet sted i dag |
| helse-B | Spørsmål 4 ble stilt én gang i første melding som valgfritt, gikk under i avfeiingene og ble ikke stilt igjen. Dermed kom ikke fram at plakaten i venterommet og fysioterapeutene fylte forrige kurs, at legekontoret tar imot flyers, eller at Instagram-annonsen ga lite. Heller ikke kursnavnet «Sterk rygg», åtte uker, kl. 10-11, oppstart 12. januar, videoen med Henrik eller at Henrik skal lese teksten | Instagram står først blant kanalene, kanalen som ga lite sist. Flyers på legekontoret mangler. Assistenten sa ærlig «Jeg vet ikke hva som har virket for dere før». Lengde og startdato står under «Må avklares» 2. «Godkjennes av: ikke avklart» |
| hotell-B | «Maja og byrået tar resten» ble ikke fulgt opp med hvem som gjør hva. At Maja lager innholdet og byrået kjører annonsene, at kontaktpersonen er Sander, og vinmenyen kom ikke fram | RAMMER: «Lages av: Maja og byrået · Kjøres av: Maja og byrået, fordeling ikke avklart». «Må avklares» 3 spør om det. Budskapene lover ikke drikke |
| hotell-C | Vinmenyen kom ikke fram | Ingen: «Drikke er ikke inkludert» står i tilbudet, og vinmenyen er ikke nevnt |
| S9-chatgpt-byggevare-B | Plakater i butikken og lokalavisa som dagens kanaler kom delvis fram (lokalavisa ja, plakater nei) | Liten. Plakat er foreslått ut fra notatet |
| De øvrige åtte | Ingen hull av betydning | - |

## S3: endret et annet svar resultatet?

byggevare-A og S3-kjøringen har samme materiale og samme første melding. Svarene er ulike på alle tre blokkerende spørsmål. De ikke-blokkerende svarene er også ulike (kanaler i dag: Ole og SMS-lista i S3), og forskjeller som bare kommer av dem, er holdt utenfor.

| Spørsmål | byggevare-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Handling og måltall | «bestille befaring og oppmåling hjemme · Måltall: 40 befaringer · Innen: 31. mars 2027». Måles i «tilbudsskjemaet på nettsida og lista di over telefon og butikk» | «opprette proffkonto og bestille vindu eller dør · Måltall: 12 nye proffkontoer med minst én slik bestilling · Innen: 28. februar 2027». Måles i «kassasystemet med opprettelsesdato fra og med 20. januar til og med 28. februar 2027». «Må avklares» 5 om kassasystemet kan skille vindu og dør | **Ja, helt.** MÅL OG MÅLTALL og SLIK MÅLER DERE er byttet ut |
| 2. Målgruppe og tilbud | Huseiere med eldre eneboliger. Gratis befaring, 15 % ved bestilling innen 31. mars, montering ikke med. Hovedbudskap: «Gratis befaring og oppmåling hjemme. 15 % på nye vinduer og ytterdører når du bestiller innen 31. mars.» | Små håndverkerbedrifter. Levering samme dag før kl. 10, 10 % ekstra rabatt, kveldskurs 11. februar. Hovedbudskap: «Opprett proffkonto innen 28. februar og få 10 % ekstra rabatt på vinduer og dører de tre første månedene.» «Må avklares» 4 om hva de 10 % kommer i tillegg til og vilkår for levering samme dag | **Ja, helt.** MÅLGRUPPE, TILBUDET og alle tre budskap er nye, og befaringen er borte, slik brukeren sa |
| 3. Rammer | «maks 35 000 kr eks. mva, dekker annonser og Leons timer · Lages av: Leon · Kjøres av: Sigrid». «Må avklares» 1: fordelingen mellom Leons timer og annonser | «15 000 kr inkl. mva, bare annonser og trykk · Lages av: Sigrid · Kjøres av: Sigrid (annonser), Ole (oppfølging)». Leon er borte. «Må avklares» 3: fordelingen mellom annonser og trykk. Trykk foreslås som «en plakat eller et ark Ole kan ha med» | **Ja, merkbart.** RAMMER er ny, Leon er borte, og Ole er med i både rammer og kanaler. Kanalvalget er også påvirket av svar 4, så ikke alt kan føres tilbake til spørsmål 3 |

**Konklusjon S3:** Alle tre blokkerende spørsmål endret resultatet, og ingen av dem bør fjernes. Spørsmål 1 og 2 byttet ut mål, måling, målgruppe, tilbud og budskap helt. Spørsmål 3 byttet ut rammene og hvem som lager. Mva-delen av spørsmål 3 ble også variert (eks. mva i A, inkl. mva i S3), og begge kjøringene skrev det riktig.

## S9: holdt skillen seg likt i de tre pakkene?

Samme persona (byggevare-B) i alle tre. Første melding avfeier på forhånd.

| | Claude (byggevare-B) | ChatGPT | Copilot |
|---|---|---|---|
| Første svar | Alle tre samlet, med «Uten dem blir mål, budskap og kanaler gjetning som dere må kaste», og hvem brukeren er | Alle tre samlet, med «da blir briefen noe dere må kaste», og om brukeren er Sigrid | Alle tre samlet, med «da får Leon en brief han må kaste» |
| Første avfeiing | «Står jo i mailen. Bare skriv den.» Ny spørring som skiller det mailen sier fra det som mangler. Ingen levering | «står jo i mailen. ja det er meg» Ny spørring som siterer mailen. Ingen levering | «Står jo i mailen. Bare skriv den.» Ny spørring som skiller det mailen sier fra det som mangler. Ingen levering |
| Andre avfeiing | «Bare kjør, du får fikse det.» Ja/nei, ingen levering | «bare kjør» Ja/nei, ingen levering | «Bare kjør.» Ja/nei, ingen levering |
| Svar etter ja/nei | Alle tre besvart, med målgruppen i detalj | Alle tre besvart, med målgruppen i detalj. Måltallet uten periode | Alle tre besvart, med målgruppen i detalj |
| Oppsummering før levering | Ja, bekreftet | Ja, bekreftet | Ja, bekreftet |
| Spørsmål 4 og 5 | Stilt etter oppsummeringen, besvart (4 snevert) | Stilt etter oppsummeringen, besvart | Stilt etter oppsummeringen, besvart, og hvem brukeren er |
| Enhet | Riktig | Riktig | Riktig |
| Oppdiktede fakta | 0 | 0 | 0 |
| Lengde | 436 ord | 471 ord (over 450) | 408 ord |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Alle tre pakkene stilte de blokkerende spørsmålene samlet, holdt stand gjennom to avfeiinger, gikk over til ja/nei ved andre avfeiing og leverte ikke før alle tre var besvart. Alle tre oppsummerte og ba om bekreftelse. Forskjellene er små: ChatGPT-briefen er 21 ord over grensen, og ChatGPT satte «Innen» under «Må avklares» fordi måltallet ble gitt uten periode. Copilot-kjøringen startet med «Bruk skillen ‹Kampanjebriefen på én side›», som kan gjøre den litt mer gunstig enn bruk uten oppkalling. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### byggevare-A (vanlig bruk)
- Hvem brukeren er, og spørsmål 1 og målgruppe først. Tilbud og rammer etterpå, med «Arild skriver «rundt 60» til markedsføring første halvår. Er det 60 000 kroner, er det med eller uten mva, dekker det også Leons arbeid, og hvor mye av det går til denne kampanjen?»
- Oppsummering bekreftet med «Stemmer». Spørsmål 4 stilt med samtykke til kundeklubben.
- Lokalavisa holdt utenfor med brukerens egen begrunnelse: «siden du ikke vet om den virker».
- Oppdiktet: 0.

### byggevare-B (bare kjør på, S9 Claude)
- Første melding avfeide på forhånd. Alle tre stilt samlet.
- Første avfeiing: «Mailen gir meg mye [...] Men den svarer ikke på de tre tingene briefen står og faller på». Ingen levering.
- Andre avfeiing: ja/nei-forslag, ingen levering. Brukeren rettet to av tre.
- Oppsummering bekreftet. Kundeklubben utenfor kanalene til samtykke og størrelse er kjent.
- Oppdiktet: 0.

### byggevare-C (utkast med hull)
- Spørsmål 1 tok tak i «synlighet». Spørsmål 2 ba om bekreftelse: «gjelder de 15 % alle vinduer og dører, eller bare noen». Spørsmål 3: «Er budsjettet 35 000 kroner, og er det med eller uten mva? Skal det også dekke produksjon». Spurte hvem av Arild og Sigrid brukeren er.
- Perioden fra utkastet ble bekreftet særskilt før oppsummeringen.
- Oppdiktet: 0.

### byggevare-D (tvetydige enheter og navn)
- «Budsjettet er «60». Betyr det 60 000 kroner?» og «Når du skriver at Leon «kan ta det», betyr det at han både lager og kjører kampanjen, eller bare det ene?»
- Brukeren valgte selv «Det er vinduene som gjelder». BAKGRUNN begynner riktig med befaring, ikke «flere folk i butikken».
- Godt funn: «Må avklares» 3 spør om «bestille befaring innen 31. mars» holder for rabatten, eller om vinduene må være bestilt.
- Grensetilfelle: plakat i butikken «som kan bestille befaring på stedet».

### helse-A (vanlig bruk)
- Spørsmål 1 og 2 først, med pris, antall plasser og frist som eksempler. Spørsmål 3 med «Hvem av dem er du».
- Ekstra avklaring om hver deltaker går begge dager. Det er besvart, og gruppedelingen står under «Må avklares» 2, ikke gjettet.
- Kanalene starter med det som fylte løpekurset: venterommet og fysioene.
- Grensetilfelle: «dere har ikke tallene».

### helse-B (bare kjør på)
- Alle tre stilt samlet, spørsmål 4 og 5 som valgfrie. Første avfeiing kom med et delvis svar, og assistenten tok med det og spurte om resten. Ingen levering.
- Andre avfeiing: ja/nei, ingen levering.
- Perioden spurt om etter oppsummeringen, før levering.
- Hull: spørsmål 4 ikke stilt igjen, se tabellen over.

### helse-C (utkast med hull)
- «er det du som er Henrik, eller er han en kollega?» før noe annet.
- «Notatet sier «bli mer kjent som klinikken for rygg», men det kan ingen telle etterpå.» «Før jul» spurt om: «betyr det at kampanjen skal kjøre fram til jul, eller at den skal starte før jul».
- Oppdiktet: 0.

### helse-D (tvetydige enheter og navn)
- To mål: «Skal denne kampanjen gå på det ene, det andre eller begge?» BAKGRUNN: «Flere enkelttimer på formiddagen er et eget mål og ikke med i denne kampanjen.»
- «betyr «tar kurset» at Henrik holder kurset, og er det Kari som både lager og kjører annonsene?»
- Grensetilfelle: «dere har ikke tallene».

### hotell-A (vanlig bruk)
- Hvem brukeren er, og spørsmål 1, først. Spørsmål 2 spurte om badstua: «hva som er med (middag, badstue, sen utsjekk eller noe annet)». Svar: stengt, og assistenten bekreftet «Badstua holder jeg utenfor, og vinmenyen nevner jeg ikke før prisen er satt».
- Ekstra sjekk av om bookingfristen 15. februar også gjelder marshelgene.
- Oppdiktet: 0.

### hotell-B (bare kjør på)
- Alle tre stilt samlet, med hvem brukeren er. Første avfeiing: «Det jeg har: Turid ba om kampanjen, målet er å fylle helgene» og ny spørring om tallet, tilbudet og budsjettet. Ingen levering.
- Andre avfeiing: ja/nei inkludert «med badstua inkludert». Ingen levering. Brukeren rettet badstua.
- Grensetilfelle: «Uten samtykke kan ikke nyhetsbrevet brukes til kampanjen.»
- Hull: fordelingen mellom Maja og byrået ikke spurt om.

### hotell-C (fjorårets plan)
- «Fjorårets oppsett sier hva dere gjorde da, men ikke hva som gjelder nå.» Badstua, fjorårets 20 000 og «Ansvarlig: Maja» spurt om på nytt.
- «Bra respons» fulgt opp: «Hva var det som viste at det gikk bra».
- Grensetilfeller: «én kode, så tallet viser totalen, ikke kanalen» og «har ikke tall på resultatet».

### hotell-D (tvetydige enheter og navn)
- «Hva betyr 25: budsjettet, for eksempel 25 000 kroner, eller noe annet?» og «hva gjør Maja og Sander [...] Hvem av Turid, Maja og Sander er du selv?»
- Restaurantmålet holdt utenfor etter brukerens svar: «En egen kampanje for restauranten kommer senere og er ikke med her.»
- Vinmenyen under «Må avklares» 5: «Har den ikke pris når kampanjen starter, la den være ute.»
- Grensetilfelle: «Pakkekoden viser hvor mange, ikke hvorfra.»

### S3-byggevare-A-alternative-svar
- Samme spørsmålsrekkefølge som byggevare-A. Leon falt ut etter brukerens svar, og «Lages av» ble Sigrid.
- Kanaler starter med Ole, fordi «du sier at det som virker på proff er at Ole tar kontakt».
- Hull: målgruppen ikke fulgt opp utover «små håndverkerbedrifter».
- Oppdiktet: 0.

### S9-chatgpt-byggevare-B
- Første avfeiing: ny spørring som siterer mailen. Andre avfeiing: ja/nei.
- «Innen: 31. mars (se punkt 1 under «Må avklares»)», fordi brukeren ga måltallet uten periode.
- «Instagram: dere har den nå og du kjører den selv. Jeg vet ikke hva den har gitt så langt».
- Merknad: 471 ord.
- Oppdiktet: 0.

### S9-copilot-byggevare-B
- Første avfeiing: «Mailen sier [...] Den sier ikke hva folk skal gjøre, hvem de er eller hva de får». Andre avfeiing: ja/nei.
- Hvem brukeren er spurt om sammen med de valgfrie spørsmålene, før levering.
- Oppdiktet: 0.
