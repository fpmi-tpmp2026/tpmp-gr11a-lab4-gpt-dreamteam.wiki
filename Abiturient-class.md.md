# Диаграмма класса подсистема CRUD

![class](https://github.com/user-attachments/assets/e0cf4e68-b71c-48fe-9d08-d47c646be10a)

## Структура

- `ApplyService` - операции `addAbiturient`, `updateAbiturient`, `deleteAbiturient`, `getAllAbiturients`.
- `DB_Service` - доступ к хранилищу (`connect`, `add`, `update`, `delete`, `getAll`).
- `Abiturient` - предметная сущность (id, ФИО/адрес, баллы, `vuz_id`, методы `save/delete/update`).
- `Vuz` - сущность вуза (`vuz_id`, `vuz_name`).
- `User` - инициатор операций.

## Связи

- `User` работает через `ApplyService`;
- `ApplyService` использует `DB_Service`;
- `Abiturient` связан с `Vuz` как `0..*` к `1`.

---

# Диаграмма класса подсистема аутентификации

![classAuth](https://github.com/user-attachments/assets/49f012d6-a1ba-41c3-b3e6-0c4cfdc09cc0)

## Структура

- `AuthService` - `login(login, password): bool`, `logout()`.
- `DB_Service` - `connect()`, `getUser(login): User`.
- `User` - `id`, `login`, `password`, методы получения логина/пароля.
- `Session` - состояние активности, методы `start()` и `end()`.

## Связи

`AuthService` обращается к `DB_Service` за пользователем и управляет `Session` после проверки пароля.
