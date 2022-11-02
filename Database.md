### начальная схема
![ligatennisaDB](https://user-images.githubusercontent.com/47758224/199549965-a03b866d-050b-48d3-9995-fb186763abab.png)


### новая схема

именования таблиц в новой базе данных должно быть без префикса `core_`

новые именования таблиц:
- `core_player` -> `players`
- `core_tournament` -> `tournaments`
- `core_match` -> `matches`
и тд


таблицы по типу:
- `core_tournamentpointssingles` переименовать в `tournament_points_singles`
- `core_rankingssinglecurrent` переименовать в `rankings_single_current`
и тд

![ligatennisaDB-schema](https://user-images.githubusercontent.com/47758224/199550104-b44ac0a3-8c57-4220-881b-3fabbea7b0a9.png)
