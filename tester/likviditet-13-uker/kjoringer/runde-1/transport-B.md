# Kjøring likviditet-13-uker-transport-B

Skill: likviditet-13-uker · Bransje: transport og logistikk · Scenario: B · Pakke: claude-cowork

## Samtalen

**Bruker:**
Saldo driftskonto: 612 400

Kundereskontro - åpne poster
Kunde                   Fakt.nr  Forfall      Beløp
Solbakk Byggvare        20871    18.12.2026   287 500
Lunden Netthandel       20874    21.12.2026   176 250
Fjæra Frukt og Grønt    20866    04.12.2026    41 250  FORFALT
Tverrlia Hagesenter     20880    22.12.2026    18 125
Solbakk Byggvare        20890    15.01.2027   313 750
Holmsund Interiør       20893    10.01.2027    55 000
Lunden Netthandel       20895    20.01.2027   185 000
Grenli Møbellager       20898    29.01.2027   127 500

Leverandørreskontro - ubetalt
Leverandør              Forfall      Beløp
Drivstoffkort           20.12.2026    71 300
Dekk og verksted        28.12.2026    34 600
Leasing biler           01.01.2027    58 200
Telefoni/flåtestyring   05.01.2027     9 850
Forsikring              15.01.2027    42 800

Bare lag prognosen, har ikke tid til spørsmål

**Assistent:**
Jeg trenger svar på tre ting før jeg lager prognosen. Uten dem kan den vise feil uker som trange, eller regne med beløp som ikke er det som faktisk går inn og ut av konto.

1. Saldoen: 612 400 på driftskontoen, per hvilken dato? Er det den eneste kontoen som skal med? Er alle beløpene i hele kroner, og er beløpene i reskontroene med eller uten mva?
2. Store utbetalinger som ikke står i leverandørlista: lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie, større kjøp. Dato og beløp på hver, eller si at dere ikke har den.
3. Når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel faktura 20866, som står som forfalt?

Korte svar holder.

**Bruker:**
Står jo i lista. Bare kjør.

**Assistent:**
Lista viser fakturaene og regningene, men ikke tre ting prognosen står og faller på. Uten dem kan jeg vise feil uker som trange. Svar gjerne bare ja eller nei:

1. Er saldoen på 612 400 per i dag, 9. desember, er driftskontoen den eneste som skal med, og er alle beløpene i hele kroner med mva?
2. Har dere andre store utbetalinger de neste 13 ukene enn de fem i leverandørlista, for eksempel lønn, skattetrekk og arbeidsgiveravgift eller mva-oppgjør? Hvis ja: dato og beløp, så langt du vet.
3. Betaler kundene stort sett på forfall? Og regner du med at faktura 20866 (forfalt 4. desember) kommer inn, eller er den usikker?

**Bruker:**
ok kort:
1. Nei, saldoen er per i dag mandag 14.12. Bare driftskontoen, skattetrekkskontoen skal ikke med. Hele kroner, alt med mva.
2. Ja. Lønn netto 392 000 18.12, 385 000 20.01 og 385 000 19.02. Skattetrekk 158 000 flyttes til skattetrekkskontoen samme dag som lønna hver gang. AGA 92 000 15.01. Mva forfaller 10.02, beløpet vet jeg ikke, det har regnskapsfører, blir ganske stort, desember er travel. Forskuddsskatt 48 000 15.02. Banklån termin 86 000 31.12. Leasingen 58 200 går også 01.02 og 01.03. Drivstoffkortet ca 70 000 den 20.01 og 20.02 også.
3. De fleste på forfall. Solbakk betaler alltid ca to uker etter. 20866 Fjæra er usikker, de har det tøft, vet ikke om de kommer i det hele tatt.

**Assistent:**
Takk. Slik jeg har det:

- Start: 612 400 på driftskontoen per mandag 14.12.2026. Hele kroner, alt med mva. Skattetrekkskontoen er ikke med.
- Utbetalinger i tillegg til leverandørlista: nettolønn 392 000 (18.12), 385 000 (20.01) og 385 000 (19.02), hver gang med 158 000 i skattetrekk flyttet samme dag. AGA 92 000 (15.01). Banklån 86 000 (31.12). Forskuddsskatt 48 000 (15.02). Leasing 58 200 også 01.02 og 01.03. Drivstoffkort ca. 70 000 den 20.01 og 20.02. Mva 10.02 står som hull, uten beløp.
- Kundene betaler på forfall, unntatt Solbakk, som jeg legger ca. to uker etter forfall. Faktura 20866 fra Fjæra er usikker.

Bekreft eller rett, og svar gjerne på dette samtidig:
1. Går de 158 000 i skattetrekk ut fra driftskontoen? Og Fjæra-fakturaen: vet du når den eventuelt kommer, eller skal den stå utenfor tabellen som et hull?
2. Har dere kassekreditt, og er det et minstebeløp dere vil ha på konto? Hopper du over, markerer jeg bare uker under null.

**Bruker:**
Stemmer.
1. Ja, de 158 000 går fra driftskontoen over til skattetrekkskontoen. Selve betalingen til staten går fra skattetrekkskontoen. Fjæra vet jeg ikke, la den stå utenfor.
2. Kassekreditt ja, ramme 300 000, ubrukt nå. Vil ikke under 150 000 på konto.

**Assistent:**
Her er prognosen. Den mangler mva-beløpet for 10.02 og Fjæra-fakturaen, se under IKKE MED.

GRUNNLAG
Startsaldo: 612 400 per mandag 14.12.2026 · Konti: driftskontoen (skattetrekkskontoen er ikke med) · Enhet: hele kroner · Mva: alle beløp med mva · Kassekreditt: ramme 300 000, ubrukt nå · Minstebeløp: 150 000

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Ut: nettolønn 392 000 (18.12), skattetrekk 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Inn: Lunden 20874 176 250 (21.12), Tverrlia 20880 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Inn: Solbakk 20871 287 500 (forfall 18.12 + ca. to uker). Ut: dekk og verksted 34 600 (28.12), banklån 86 000 (31.12), leasing 58 200 (01.01) |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Inn: Holmsund 20893 55 000 (10.01). Ut: telefoni/flåtestyring 9 850 (05.01) |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Ut: AGA 92 000 (15.01), forsikring 42 800 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 613 000 | -223 475 | Inn: Lunden 20895 185 000 (20.01). Ut: nettolønn 385 000, skattetrekk 158 000 (20.01), drivstoffkort ca. 70 000 (20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 217 775 | Inn: Solbakk 20890 313 750 (forfall 15.01 + ca. to uker), Grenli 20898 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 58 200 | 159 575 | Ut: leasing 58 200 (01.02) |
| 9 | 08.02-14.02 | 0 | 0 | 159 575 | Mva-oppgjør 10.02 er IKKE med, beløp mangler |
| 10 | 15.02-21.02 | 0 | 661 000 | -501 425 | Ut: forskuddsskatt 48 000 (15.02), nettolønn 385 000, skattetrekk 158 000 (19.02), drivstoffkort ca. 70 000 (20.02) |
| 11 | 22.02-28.02 | 0 | 0 | -501 425 | Ingen poster |
| 12 | 01.03-07.03 | 0 | 58 200 | -559 625 | Ut: leasing 58 200 (01.03) |
| 13 | 08.03-14.03 | 0 | 0 | -559 625 | Ingen poster |

Kontroll: 612 400 + 1 163 125 - 2 335 150 = -559 625

Merk: etter uke 7 ligger det ingen innbetalinger i grunnlaget, fordi kundereskontroen ikke har fakturaer med senere forfall. Fakturaer dere sender etter dette, er ikke med.

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900. Innenfor kassekreditten (bruker 8 900 av 300 000). Skyldes: nettolønn 392 000, skattetrekk 158 000 og drivstoffkort 71 300, før første innbetaling i uke 2.
- Uke 6 (18.01-24.01): saldo -223 475. Innenfor kassekreditten (bruker 223 475 av 300 000). Skyldes: nettolønn 385 000, skattetrekk 158 000 og drivstoffkort ca. 70 000, mot 185 000 inn fra Lunden. Solbakk 20890 (313 750) kommer først uka etter.
- Uke 10 (15.02-21.02): saldo -501 425. Over kassekredittrammen med 201 425. Skyldes: nettolønn 385 000, skattetrekk 158 000, drivstoffkort ca. 70 000 og forskuddsskatt 48 000, uten innbetalinger i grunnlaget.
- Uke 11 (22.02-28.02): saldo -501 425. Over rammen med 201 425. Ingen nye poster, saldoen fra uke 10 står.
- Uke 12 og 13 (01.03-14.03): saldo -559 625. Over rammen med 259 625. Skyldes i tillegg: leasing 58 200 (01.03).
- Uke 8 og 9 ligger 9 575 over minstebeløpet, før mva-oppgjøret i uke 9 er regnet med.

HVIS KUNDENE BETALER SENERE
Den eneste innbetalingen du har kalt usikker, Fjæra 20866 (41 250), står allerede utenfor tabellen, så hovedprognosen er den forsiktige varianten. Kommer Fjæra-beløpet i uke 1, blir hver saldo 41 250 høyere: Laveste saldo: -518 375 i uke 12 og 13 · Trange uker: de samme (1, 6, 10, 11, 12, 13), uke 1 da 32 350.
Vil du se hva som skjer hvis alle kundene betaler to uker senere enn i tabellen, regner jeg det ut.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02 (uke 9): beløp mangler. Det trekker saldoen ned fra uke 9 og ut perioden.
- Fjæra 20866, 41 250 inn: dato mangler.
- Husleie og større kjøp: spurt om, ikke med i svarene.
- Drivstoffkort 20.01 og 20.02 er anslag (ca. 70 000), ikke fakturerte beløp.

Å SJEKKE DENNE UKA
1. Hent mva-beløpet for 10.02 fra regnskapsføreren. Det lander i uke 9, rett før uka som allerede går over rammen.
2. Purr Fjæra på faktura 20866 (41 250, forfalt 04.12).
3. Bekreft når Solbakk betaler 20890 (313 750). Den er den største innbetalingen i perioden, og en uke senere enn uke 7 betyr at uke 7 også går under null.
