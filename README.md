# ARK: Survival Ascended — Egg

Egg para servidor dedicado de **ARK: Survival Ascended**, com suporte aos mapas ASA listados no campo `SERVER_MAP`.

## Uso

Importe `egg-a-r-k-survival-ascended.json` no painel Pelican.

Mapas incluídos: The Island, The Center, Scorched Earth, Ragnarok, Aberration, Extinction, Valguero, Genesis Part 1, Astraeos, Aquatica, Lost Colony e Club ARK.

## Seleção de mapas

O egg usa uma única variável `SERVER_MAP` com uma lista de mapas permitidos. No Pelican, os valores da regra `in:` aparecem como opções para seleção, sem necessidade de digitar o nome manualmente.

## Dificuldade dos dinos selvagens

O egg inclui as variáveis `DIFFICULTY_OFFSET` e `OVERRIDE_OFFICIAL_DIFFICULTY` para controlar a dificuldade e o nível máximo dos dinos selvagens. O padrão `5.0` resulta em nível máximo aproximado 150; use `10.0` para aproximadamente 300.
