текущая база данных находится в формате .sqlite3

что глобально надо сделать

- [x] необходимо проихвести миграцию на postgres
- [X] переименовать таблицы
- [X] переименовать поля при необходимости


- [X] именования таблиц в новой базе данных должно быть без префикса `core_`

_в первой итерации_ (зеленый цвет на скрине "новая схема")
- [X]  1. новые именования таблиц:
- `core_player` -> `players`
- `core_tournament` -> `tournaments`
- `core_match` -> `matches`

новые поля в таблице player
- [X] age                                           Int
- [X] job_description                               String? 
- [X] in_tennis_from                               Date? //Уточняется: лучше указывать дату с, тк нужно будет обновлять поле.
- [X] gameplay_style                                String?
- [X] forehand                                      String?
- [X] beckhand                                      String?
- [X] insta_link                                    String?
- [X] is_coach                                      Boolean

по идее эти 3 таблицы связаны только меджу собой и могуть функционировать без остальных таблиц

- [ ] 2. так же в таблице `core_cournament` есть странное поле `associated_tournament_id`, если оно не надо его можно удалить
- [x] 3. разобраться зачем нужна таблица `core_tournament_players` и можно ли от нее избавиться (избавиться нельзя)

***


- [X] далее подумать как перенести/переименовать таблицы с рейтингом_
таблицы по типу:
- `core_tournamentpointssingles` переименовать в `tournament_points_singles`
- `core_rankingssinglecurrent` переименовать в `rankings_single_current`
и тд


### начальная схема
![ligatennisaDB](https://user-images.githubusercontent.com/47758224/199549965-a03b866d-050b-48d3-9995-fb186763abab.png)


### новая схема
![ligatennisaDB-schema](https://user-images.githubusercontent.com/47758224/199557606-1257837c-867e-4a31-a877-59df05cd1bb6.png)

