# Gjennomgang av rapporten: les dette først

Vil bare med dele at dette er den mest ferdige rapporten, det er kun to ting som gjenstår på rapporten og det er å skrive inn riktig kandidat nummer og riktig GithHub lenke.

## 1. Viktigst: gå selv nøye gjennom Metode, Resultater og Diskusjon

Metode, resultater og diskusjon har blitt endret mye den siste tiden. Teksten er skrevet om, flyttet og strammet inn, og noen begrunnelser er lagt til fra koden og notatene. **Dette er deres del av rapporten, og det er dere som vet hva som faktisk ble gjort.**


### Ting som er endret eller lagt til, og som dere bør se ekstra på

**Metode**
- Begrunnelsen for Hugging Face-datasettet (samme bilder og samme offisielle trainval/test-split).
- Task B: ekstraforsøket med learning rate 10⁻³ for tilfeldig initialiserte modeller.
- Task C:
  - tabellen over de seks konfigurasjonene
  - hvorfor AdamW ble brukt
  - augmenteringsparametrene og hvorfor vertikal flip og hue ble unngått
  - at Cutout legges inn før normalisering
  - hvorfor ren validering styrer checkpoint og early stopping
  - at alle konfigurasjoner lagrer beste checkpoint
  - seed for augmentert validering
  - ekstraforsøk med seed 246 og 2026
- Task D:
  - søkerommet
  - ASHA-innstillingene (grace 3, reduction factor 2)
  - **beskrivelsen av krasjet og hvordan kjøringen ble reddet**
  - at testsettet bare brukes til slutt
- Lenken til koden og anonymiteten (se egen veiledning).

**Resultater**
- Alle tall i tabeller og tekst, sammenlignet med outputen fra notebookene.
- Task D: at kjøringene ble stoppet på ASHA-trinnene 3, 6, 12 og 24, og henvisningen til ln(37) i Eq. 5.

**Diskusjon**
- A: forklaringene med transfer learning, batch normalization og cross-entropy ("confident wrong predictions").
- B:
  - forklaringen av weight decay (AdamW, lr × wd = 10⁻⁶)
  - tolkningen av augmentering og Cutout
  - at early stopping endret lite fordi beste checkpoint uansett lagres
- C: at effekten av learning rate ikke kan isoleres, at flere kombinasjoner ga like resultater, ASHA-begrensningene og overfitting sett i forhold til antall parametere.
- D: begrensninger for Task B og C, som er nye.
- E: den samlede sammenligningen.

**Konklusjon**
- Den er skrevet helt om. Sjekk at den sier det dere mener resultatene viser.

Gi beskjed hvis noe ikke stemmer, i stedet for å rette det stille. Da kan vi sjekke at endringen ikke påvirker andre deler av rapporten.

---

## 2. Hvis dere bruker KI etterpå

### Last opp disse filene

| Fil | Hvorfor |
|---|---|
| **Eksamensoppgaven (PDF)** | Den viktigste. Den sier hva deloppgavene a–e teller og hva som skal være med. |
| **Rapportmalen (PDF)** | IEEE-format, maks 10 sider inkludert referanser, bare kandidatnumre. |
| **Rapporten (PDF eller main.tex)** | Det som skal vurderes. |
| *Valgfritt:* notebookene (Task B, C, D) | Bare hvis dere vil at KI skal sjekke tall mot koden. |

Det er lagt til ett forlag for betingelser dere kan gi til KI-en for å få best mulig hjelp. Men dere velger selv om dere øsnker å bruke den.

### Forslags prompt

```
Du skal hjelpe meg å gå gjennom en gruppeeksamensrapport i AUT-2802 Machine Vision (UiT).
Vedlagt er eksamensoppgaven, rapportmalen og rapporten.

Prioriter i denne rekkefølgen:
1. Eksamensoppgaven: er deloppgave a–e besvart, og står vektingen (a 10 %, b 20 %, c 30 %, d 20 %, e 20 %) i forhold til hvor mye plass hver del får?
2. Rapportmalen: IEEE-format, maks 10 sider inkludert referanser, bare kandidatnumre etter tittelen.
3. Generell god praksis for tekniske rapporter (IMRaD). Bruk dette som veiledning, ikke som en sjekkliste. Egen problemstilling, disposisjon og forord kreves ikke i malen og skal ikke foreslås.

Rammer:
- Rapporten er nesten ferdig og ligger på 10 sider. Ikke foreslå å utvide noe uten å si hva som kan kuttes tilsvarende.
- Ikke foreslå nye kilder. Vi siterer bare kilder vi har lest. Du kan si at et utsagn mangler kilde, men ikke finne en for oss.
- Ikke endre navnene på cite-nøklene i LaTeX.
- Ikke skriv om hele seksjoner. Pek på konkrete setninger og gi korte forslag.
- Vi vil ha korte, tydelige setninger, ikke mer "akademisk" eller ordrikt språk.
- Ikke endre tall. Si fra hvis to tall i rapporten motsier hverandre.

Gi tilbakemeldingen slik:
- Maks 10 punkter, sortert etter hvor viktig de er for karakteren.
- For hvert punkt: hvor i rapporten (seksjon og setning), hva problemet er, og et konkret forslag.
- Skill mellom "må fikses" (feil, motsigelser, deloppgaver som ikke er besvart) og "kan forbedres".
- Si også kort hva som fungerer bra, så vi ikke endrer det.
```

### KI-forslag dere kan se bort fra
- **"Legg til en problemstilling."** Malen krever det ikke. Målet står i siste avsnitt av innledningen, og konklusjonen svarer på det.
- **"Utvid teorien" eller "legg til flere kilder."** Teorien dekker det diskusjonen bruker, og vi har ikke plass.
- **"Gjør språket mer formelt."** Det gir lengre og mer generisk tekst, og ofte KI-preg.
- **"Diskuter validitet og reliabilitet"** i samfunnsfaglig forstand. Det dekkes av seeds, variasjon mellom kjøringer og at testsettet bare brukes i oppgave D.
- **Endringer i tall.** Tallene kommer fra kjøringene. Hvis KI mener et tall er feil, sjekk notebooken selv.

---

## 3. Når dere sender endringer tilbake

Skriv kort hva dere endret og hvorfor, helst med seksjonsnavn. Ikke send en helt omskrevet versjon. Da er det vanskelig å se hva som er nytt, og vi risikerer å miste ting som allerede er rettet.
