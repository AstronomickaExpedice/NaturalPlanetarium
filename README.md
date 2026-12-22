# Přírodní planetárium | Natural Planetarium

Přírodní planetárium je projekt planetária pod širou oblohou. Jeho základem je laser umístěný na pohyblivé platformě s azimutální a výškovou osou (ALT/AZ), která umožňuje směrovat laser na skutečnou noční oblohu. Cílem je názorná výuka hvězdné oblohy přímo pod hvězdami.

## Využití

Zařízení může sloužit při astronomických výukových programech nebo jako interaktivní exponát u planetária či hvězdárny. Návštěvníci by si mohli vybrat objekt nebo spustit výukový program a systém by jim pomocí laseru ukázal hvězdy, souhvězdí a další zajímavé objekty na obloze.

## Obsah repozitáře

- [`src/`](src/) – parametrické modely konstrukce v OpenSCADu, včetně montáže, úchytů motorů a laseru.
- [`stl/`](stl/) – exportované 3D modely dílů.
- [`gcode/`](gcode/) – připravený G-code pro tisk úchytu laseru; jeho vhodnost závisí na konkrétní tiskárně a materiálu.

Repozitář obsahuje především návrh mechanické konstrukce. Výběr objektů, ovládání zařízení a výukové programy jsou zde popsány jako zamýšlené využití, nikoli jako doložené hotové funkce.

## Bezpečnost

Laser používejte pouze s odpovídajícími bezpečnostními opatřeními a v souladu s místními předpisy. Nikdy jím nemiřte na osoby, letadla ani jiné dopravní prostředky.

## Licence

Projekt je poskytován pod licencí [GNU GPL v3](LICENSE).
