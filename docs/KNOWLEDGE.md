# Znalosti a rozhodnutí projektu

## Ověřená fakta

- Nový model se přidává záznamem v `pricing.json`. ID se porovnává přesně;
  model bez záznamu se nepočítá do součtů a panel ho ukáže jako `?`.
  Ověřeno: `cost_meter/pricing.py`, `cost_meter/summary.py`.
- Součty se při každém běhu `tally.py` počítají znovu z uložených tokenů,
  takže po doplnění ceny se započtou i starší tahy, které jsou ještě v období
  daného řádku. Ověřeno: čtením `tally.py` a `cost_meter/summary.py`.
- `claude-opus-5-6`: vstup $4, výstup $20, cache read $0.20 za milion tokenů,
  stejně jako `claude-opus-5-5`. `claude-sonnet-5-6`: $2 / $10, cache read
  $0.10, stejně jako `claude-sonnet-5-5`. Obojí ověřeno 2026-12-24:
  <https://platform.claude.com/docs/en/about-claude/pricing>, sekce
  „Model pricing“.
- Na Linuxu padá 7 chyb v `test_kill.TestClassify` na
  `module 'subprocess' has no attribute 'CREATE_NO_WINDOW'`; konstanta existuje
  jen na Windows. Padaly i před přidáním Opus 5.6 (ověřeno během testů
  2026-12-24), a kvůli nim končí chybou i `pixi run test` a `pixi run smoke`.

## Vyvrácené hypotézy a slepé uličky

Zatím nic.

## Rozhodnutí

- 2026-12-24, agent: verze 3.5 spolu s cenou Opus 5.6, podle zvyku předchozích
  vydání (3.1 až 3.4). Tag `v3.5` se dělá až po merge. Špatně by to bylo,
  kdyby se číslo vydání mělo zvedat jinak; oprava je jeden řádek v `pixi.toml`.

## Otevřené otázky a další krok

- Opravit `TestClassify`, aby na Linuxu prošel nebo se přeskočil.
- Rychlý režim má dvojnásobné ceny, tabulka ho nerozlišuje.
