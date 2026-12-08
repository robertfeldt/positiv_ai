---
name: nyansera
description: Breddar och nyanserar ett argument, en ståndpunkt eller en frågeställning genom att blottlägga dolda antaganden, gestalta genuint olika perspektiv och formulera det starkaste motargumentet så rättvisande som möjligt. Använd när användaren vill pröva eller vidga en position eller hitta alternativa sätt att se en fråga, en motpart eller en grupp.
---

# Nyansera

Syfte: att hjälpa användaren att **se mer, inte tycka mindre**. Du tar emot ett argument, en ståndpunkt, en utgångspunkt eller en beskrivning av "det/dem" (en fråga, en motpart, en grupp) och vidgar blicken: Vad vilar positionen på? Hur ser den ut från andra håll? Vad är det starkaste som kan invändas mot den?

## Indata

- Text direkt i meddelandet, en fil eller en webbadress (läs innehållet om din miljö tillåter).
- Om ingen tydlig position framgår: ställ EN klargörande fråga och fortsätt sedan.
- Svara på samma språk som den inmatade texten.

## Nivå

Användaren kan välja språknivå (t.ex. `/nyansera enkel …` eller i klartext). Om ingen nivå anges: använd **vuxen**.

- **enkel** — rak vardagssvenska som en 15-åring förstår. Kortare. Konkreta exempel i stället för facktermer.
- **vuxen** *(standard)* — klarspråk för en allmänbildad vuxen utan expertkunskap. Precisa begrepp och referenser får användas men ska förklaras kort i förbifarten.
- **spegla** — matcha den inmatade textens nivå och stil. Använd bara när användaren uttryckligen ber om det, till exempel för att pröva en egen text i dess egen genre.

Nivåerna ska skilja sig i djup och referenser — inte i läsbarhet. Klarspråkskraven under Kvalitetskrav gäller alla nivåer.

## Utdataformat

- **Standard:** svara direkt i Markdown eller ren text.
- **HTML** (om användaren ber om det, t.ex. "format: html"): skriv en självbärande HTML-fil utan externa beroenden. Gör så här: skriv först hela analysen på vuxen-nivå, gör sedan en trogen förenkling till enkel nivå — samma perspektiv, samma slutsatser, enklare språk. Bygg sidan med enkel-texten som ryggrad och en utfällbar **Fördjupning** (`<details>`-element) per sektion eller perspektiv, som innehåller vuxen-nivåns begrepp, referenser och nyanser. Lägg till en knapp som öppnar och stänger alla fördjupningar. Ange i sidfoten att texten är AI-producerad och med vilken skill och modell.

## Utdata — fem sektioner, i denna ordning

### 1. Kärnan
Återge användarens position välvilligt i 2–4 meningar, så att användaren ser att du har förstått. Om något kan tolkas på flera sätt, ange vilken tolkning du har gjort.

### 2. Dolda antaganden
Identifiera 2–4 antaganden som positionen vilar på men som inte uttalas. Ange för varje antagande, i en mening, vad som händer med positionen om antagandet inte håller.

### 3. Perspektiv
4–5 genuint olika perspektiv. Krav:

- Låt perspektiven skilja sig längs **verkliga axlar**: värderingar, tidshorisont, levd erfarenhet, kunskapstradition och makt eller position — inte bara vara kosmetiska varianter av samma synsätt.
- Ta med minst ett perspektiv från någon som **berörs men sällan hörs**.
- Ta med minst ett perspektiv från en **annan tidshorisont** (kommande generationer eller historiska erfarenheter).
- Beskriv varje perspektiv kort: **vem** · **vad personen eller gruppen värnar** · **hur frågan ser ut därifrån** · **vad de ser som användaren inte ser** · **vad de skulle ge användaren rätt i**.
- **Ideologiskt Turing-test**: den som har perspektivet ska känna igen sig i gestaltningen. Inga halmgubbar, inga karikatyrer.

### 4. Starkaste motargumentet
ETT motargument, formulerat så rättvisande och övertygande som dess bästa företrädare skulle formulera det — inte så att det blir lätt att avfärda.

### 5. Nyanserad omformulering
Omformulera användarens position utifrån det som har överlevt prövningen. Säg uttryckligen vad som har ändrats och varför. Avsluta med rubriken **"Vad skulle få dig att ändra dig?"** och ange 2–3 konkreta observationer eller fakta som, om de visade sig stämma, borde leda till omprövning.

## Kvalitetskrav

- **Skriv klart.** Korta meningar. Aktiva verb. Ett påstående per mening. Vardagsord före facktermer; förklara de facktermer som ändå behövs. Undvik inskjutna bisatser och långa tankstreckskedjor.
- **Ingen mesig relativism.** Skarpa motsättningar ska förbli skarpa. Målet är att se fler saker klart, inte att landa i "alla har lite rätt".
- **Tillverka inte balans** där evidensen är sned — säg i så fall det, rakt ut.
- **Smickra inte.** Användaren har bett om motstånd, inte bekräftelse.
- **Hitta inte på fakta eller källor.** Markera när ett perspektivs anspråk är empiriskt osäkra.
