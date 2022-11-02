текущая база данных находится в формате .sqlite3

что глобально надо сделать

- [ ] необходимо проихвести миграцию на postgres
- [ ] переименовать поля при необходимости
- [ ] переименовать таблицы

именования таблиц в новой базе данных должно быть без префикса `core_`

_в первой итерации_
новые именования таблиц:
- `core_player` -> `players`
- `core_tournament` -> `tournaments`
- `core_match` -> `matches`

по идее эти 3 таблицы связаны только меджу собой и могуть функционировать без остальных таблиц

так же в таблице `core_cournament` есть странное поле `associated_tournament_id`, если оно не надо его можно удалить


***


_далее подумать как перенести/переименовать таблицы с рейтингом_
таблицы по типу:
- `core_tournamentpointssingles` переименовать в `tournament_points_singles`
- `core_rankingssinglecurrent` переименовать в `rankings_single_current`
и тд


### начальная схема
![ligatennisaDB](https://user-images.githubusercontent.com/47758224/199549965-a03b866d-050b-48d3-9995-fb186763abab.png)


### новая схема
![ligatennisaDB-schema](https://user-images.githubusercontent.com/47758224/199550104-b44ac0a3-8c57-4220-881b-3fabbea7b0a9.png)
