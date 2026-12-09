# AGENTS.md – regionhalland

Region Hallands politiska handlingar som Markdown och CSV. Vad repot
innehåller, var koden finns och hur det körs står i [README.md](README.md).

Det här är den stående vägledningen för den som arbetar här, människa som
AI-agent. Den säger bara det som är eget för repot.

## Kungsbackakommuns vägledning gäller

Läs [kungsbackakommuns AGENTS.md](https://github.com/moggleif/kungsbackakommun/blob/main/AGENTS.md).
Huvudregeln, reglerna som inte förhandlas och arbetsflödet i faser gäller
här också, med fasernas filer i
[`.claude/`](https://github.com/moggleif/kungsbackakommun/tree/main/.claude)
där. Att en ändring inte ändrar något visas med
[jämförelsen](README.md#jämförelse-med-nuvarande-läge).

## Vem skriver vad

- **`data/` och `versioner/`** skrivs av koden, i första hand nattkörningen.
  Ett dokument rättas för hand bara som en granskning enligt
  [K34](https://github.com/moggleif/kungsbackakommun/blob/main/docs/02-KRAV.md#k34--dokument-granskas-för-hand-och-granskningen-står-kvar).
- **Spårfilerna** skrivs för hand, som [Sidorna över tid](README.md#sidorna-över-tid)
  beskriver, och [TACKNING.md](TACKNING.md) följer med i samma ändring.
- **`kalender/regionhalland.csv`** skrivs för hand som Kungsbackas
  [kalender](https://github.com/moggleif/kungsbackakommun/blob/main/docs/03-ARKITEKTUR.md#kalendern):
  från 2026 ur organens sidor, med tid och plats, och 2024–2025 en rad per
  mapp i poolen, med mötets protokoll som källa, också när det ligger som
  bilaga. 1 januari och 31 december är årsmappar och platshållare, inga
  möten, och revisionsrapporterna har inga sammanträden. Filen läses om
  när ett organ får nya möten på sin sida.
- **`inspelningar/regionhalland.csv`** skrivs för hand ur regionens sida
  [Direktsändning av regionfullmäktiges möten](https://www.regionhalland.se/demokrati-och-politik/moten-och-handlingar/direktsandning-av-regionfullmaktiges-moten),
  i formatet i kungsbackakommuns
  [Inspelningarna](https://github.com/moggleif/kungsbackakommun/blob/main/docs/03-ARKITEKTUR.md#inspelningarna)
  (K123, ADR-0147), och sammanträdets sida länkar inspelningen. Efter
  varje fullmäktigemöte läggs den nya raden till och de Mediaflow-rader som
  saknar textning läses om. Varför filen skrivs för hand står i
  [ADR-0146](https://github.com/moggleif/regionhalland/pull/102).
- **`textningar/regionhalland/`** skrivs av kommandot
  `python -m kommunhandlingar.textning kommuner/regionhalland.toml`, som
  [Textningarna](https://github.com/moggleif/kungsbackakommun/blob/main/docs/03-ARKITEKTUR.md#textningarna)
  beskriver (K124, ADR-0148). Det körs när en rad i inspelningsfilen fått
  en textning eller en ny adress, och resultatet följer med i samma PR.
  Filerna rättas inte för hand.
- **`kodversion.txt`** byts som [En ny kodversion](README.md#en-ny-kodversion) beskriver.
- **Inställningarna** (`kommuner/regionhalland.toml`, `hamtning.toml`) och
  arbetsflödena och mallarna i `.github/` ändras för hand.

## Grönt före merge

- Kontrollen **Datakontrollerna** på PR:en. När den körs står i
  [README](README.md#innehåll).

## Agentfiler

`CLAUDE.md` importerar den här filen. Ändra bara här.
