# Skill: nyansera

Bredda och nyansera ett argument, en utgångspunkt eller ett perspektiv — och hitta alternativa sätt att se en fråga, en motpart eller en grupp. Du får tillbaka en välvillig återgivning av kärnan, dolda antaganden, 4–5 genuint olika perspektiv, det starkaste motargumentet formulerat så rättvisande som möjligt och en nyanserad omformulering som avslutas med frågan "Vad skulle få dig att ändra dig?".

Målet är att **se mer, inte tycka mindre**.

## Filer

| Fil | Användning |
|---|---|
| `SKILL.md` | För agentiska miljöer (Claude Code, pi, Codex, opencode, m.fl.) |
| `PROMPT.md` | Fristående prompt att kopiera till valfri AI-chatt (svenska) |
| `PROMPT_en.md` | Samma, på engelska |

## Installation och användning

**Agentiska miljöer.** `SKILL.md` är vanlig Markdown med ett kort YAML-huvud (`name`, `description`) och fungerar i miljöer som läser skill- eller kommandofiler i Markdown-format:

- *Claude Code*: kopiera katalogen till `~/.claude/skills/nyansera/` (eller projektets `.claude/skills/`), anropa med `/nyansera`.
- *pi*: samma `SKILL.md`-format; lägg filen i din skillkatalog.
- *Codex CLI*: spara innehållet som `~/.codex/prompts/nyansera.md`, anropa med `/nyansera`.
- *opencode*: lägg till den som ett eget kommando (se dokumentationen för din version, till exempel `~/.config/opencode/command/nyansera.md`).
- *Annan miljö*: peka på filen eller klistra in dess innehåll — instruktionerna är självbärande.

**Utan agentisk miljö.** Kopiera innehållet i `PROMPT.md` (eller `PROMPT_en.md`), klistra in det i ChatGPT, Claude, Gemini eller någon annan chatt och lägg din text sist. Fungerar för en debattartikel, ett forskningsantagande, ett styrelsebeslut eller en familjediskussion.

## Nivåer och format

Svaret kan fås på tre språknivåer — ange nivån i anropet eller i prompten; **vuxen** är standard:

- **enkel** — rak vardagssvenska som en 15-åring förstår; kortare, konkreta exempel i stället för facktermer.
- **vuxen** — klarspråk för en allmänbildad vuxen; precisa begrepp och referenser får användas men förklaras kort.
- **spegla** — matchar din texts nivå och stil (välj aktivt; en tung text förtjänar sällan ett lika tungt svar).

Nivåerna skiljer sig i djup och referenser, inte i läsbarhet: klarspråkskraven (korta meningar, aktiva verb, vardagsord före facktermer) gäller alla nivåer.

I agentiska miljöer kan du dessutom be om **HTML-format**: en självbärande fil där enkel-texten är ryggraden och varje sektion har en utfällbar *Fördjupning* med vuxen-nivåns begrepp och nyanser — läsaren styr djupet själv, per sektion. Se [exemplet](../../examples/nyansera_inkrokthet/) för en färdig sådan fil.

## Katalogens tre frågor

1. **Öppnar det utåt?** Ja — resultatet består av andras perspektiv på din fråga och välgrundade invändningar mot din egen position. Skillen är utformad för att främja perspektivskillnad och omprövning, inte bekräftelse eller engagemang.
2. **Vilket designval?** En styrande promptstruktur: perspektiven måste skilja sig längs verkliga axlar (värderingar, tidshorisont, levd erfarenhet och makt), minst en sällan hörd röst och en annan tidshorisont måste ingå, varje gestaltning måste klara ett ideologiskt Turing-test (den som företräder perspektivet ska känna igen sig) och motargumentet måste formuleras så rättvisande och övertygande som möjligt. Smicker, falsk balans och påhittade källor är uttryckligen förbjudna.
3. **Vilken evidens?** Prövbar på tre sätt: (a) före/efter — nyanserar användare faktiskt sin position?; (b) gestaltningskvalitet — känner företrädare för perspektiv X igen sig?; (c) jämförelse mot en ostrukturerad baslinje ("vad tycker du om mitt argument?"). Ännu inte formellt utvärderad; bidra gärna med data.
