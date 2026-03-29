# Диаграмма компонентов

![components](https://github.com/user-attachments/assets/1503a1dd-1cd8-4853-a59a-bb388e193c90)

## Состав компонентов

- `AbiturientManagerApp` с артефактами: `main.c`, `AuthService.h/.c`, `ApplyService.h/.c`, `User.h/.c`.
- `SQLite3 Library`: `sqlite3.c`, `sqlite3.h`.
- `Database`: файл `abiturient.db`.
- `Source & Build`: `Makefile`, `README.md`.

## Зависимости

- актор взаимодействует с приложением через CLI;
- приложение использует библиотеку SQLite3;
- SQLite3 обращается к файлу базы данных;
- блок сборки формирует исполняемый компонент приложения.
