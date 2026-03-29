# Диаграмма последовательности: вход в систему

![sequenceAuth](https://github.com/user-attachments/assets/b61e7bf5-a016-4fd3-b318-71f06efc008b)

## Участники сценария

- `User` - инициирует вход.
- `AuthService` - координирует проверку данных.
- `DB_Service` - отдает запись пользователя по логину.
- `Session` - фиксирует успешную авторизацию.

## Детальный порядок сообщений

1. Пользователь передает в сервис аутентификации сообщение `login(login, password)`.
2. `AuthService` обращается к слою данных: `getUser(login)`.
3. `DB_Service` возвращает объект `User`, содержащий данные учетной записи.
4. На стороне `AuthService` выполняется локальная проверка пароля (`checkPassword()`).
5. Диаграмма переходит в комбинированный фрагмент `alt`:
   - **ветка "[данные корректны]"**: сервис отправляет сообщение `start()` объекту `Session`, после чего возвращает пользователю `success`;
   - **ветка "[иначе]"**: сервис сразу возвращает пользователю `error`, без создания сессии.

## Что важно по смыслу диаграммы

- Проверка учетных данных разделена на два шага: получение пользователя из БД и валидация пароля в сервисе.
- `Session.start()` выполняется только в успешной ветке `alt`.
- Ошибочная ветка завершает сценарий ответом `error`, не меняя состояние сессии.
- Диаграмма описывает именно процесс входа; `logout()` на ней не показан.

---

# Диаграмма последовательности: операции CRUD

![sequenceCRUD](https://github.com/user-attachments/assets/ffae4692-180b-4d44-8c38-2e3cd9c3fb77)

## Участники сценария

- `User` - инициирует каждую CRUD-операцию.
- `ApplyService` - прикладной слой, через который идут все вызовы.
- `DB_Service` - выполняет операции с постоянным хранилищем.
- `newAbiturient: Abiturient` - создаваемый объект в сценарии `create`.

## Разбор по веткам `alt`

### Ветка [create]

1. `User -> ApplyService`: `addAbiturient(fio, score, vuz)`.
2. `ApplyService -> newAbiturient: Abiturient`: `create(fio, score, vuz)`.
3. `newAbiturient -> ApplyService`: возвращается созданный объект `abiturient`.
4. `ApplyService -> DB_Service`: `save(abiturient)`.
5. `DB_Service -> ApplyService`: подтверждение выполнения (`void`).
6. `ApplyService -> User`: `success`.

### Ветка [read]

1. `User -> ApplyService`: `getAllAbiturients()`.
2. `ApplyService -> DB_Service`: `getAll()`.
3. `DB_Service -> ApplyService`: `List<abiturient>`.
4. `ApplyService -> User`: `list`.

### Ветка [update]

1. `User -> ApplyService`: `updateAbiturient(abiturient)`.
2. `ApplyService -> DB_Service`: `update(abiturient)`.
3. `DB_Service -> ApplyService`: подтверждение (`void`).
4. `ApplyService -> User`: `success`.

### Ветка [delete]

1. `User -> ApplyService`: `deleteAbiturient(abiturient)`.
2. `ApplyService -> DB_Service`: `delete(abiturient)`.
3. `DB_Service -> ApplyService`: подтверждение (`void`).
4. `ApplyService -> User`: `success`.

## Что важно по смыслу диаграммы

- Все операции проходят через `ApplyService`; прямых вызовов `User -> DB_Service` нет.
- Ответ БД в `create/update/delete` технически обозначен как `void`, а пользователь получает доменный результат `success`.
- В `read` возвращаемое значение - коллекция `List<abiturient>`, которая затем передается пользователю.
- Диаграмма объединяет четыре сценария в одном `alt`, поэтому последовательность шагов зависит от выбранной операции.
