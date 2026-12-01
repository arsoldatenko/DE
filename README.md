# ДЗ 1. Загрузка товаров в PostgreSQL

## Источник

Данные беру из REST API DummyJSON. Выбрал его, потому что не нужен ключ и товаров немного.

Адрес https://dummyjson.com/products. Сейчас там 194 товара. Загружаю по 50 , пока не получу все записи. Для этого использую limit, skip и total из ответа.

Из API выбираются следующие поля 

| Поле | Тип в JSON | Содержание |
| --- | --- | --- |
| id | int| Идентификатор товара |
| title | string | Название |
| category | string | Категория |
| price | int  | Цена |
| stock | int | Остаток |

Пример [ответа API](https://dummyjson.com/products?limit=1&skip=0&select=id,title,category,price,stock):

```json
{
  "products": [
    {
      "id": 1,
      "title": "Essence Mascara Lash Princess",
      "category": "beauty",
      "price": 9.99,
      "stock": 99
    }
  ],
  "total": 194,
  "skip": 0,
  "limit": 1
}
```

## Пайплайн

DummyJSON - обработка в notebooks/etl.ipynb - PostgreSQL, etl.products

PostgreSQL работает в докере, ноутбук запускается на компьютере. В нём меняю title на product_name, привожу числовые поля к нужным типам, убираю пробелы и дубли по id. Пропуски пустые названия, отрицательную цену удаляю.

Таблица etl.products:

| Поле | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| id | INTEGER | PRIMARY KEY |
| product_name | TEXT | NOT NULL |
| category | TEXT | NOT NULL |
| price | NUMERIC(10, 2) | NOT NULL, >= 0 |
| stock | INTEGER | NOT NULL, >= 0 |

Таблица создается при помощи init/init.sql при первом запуске. Данные сохраняются в pgdata. Очистка таблицы и вставка идут в одной транзакции при ошибке всё откатится, поэтому повторный запуск не добавляет дубли (как в задании и сказано).

## Запуск

Нужны Docker с Compose, Python 3.13. PowerShell:

1. Скопировать ссылку на репозиторий из кнопки Code и подставить вместо URL:

   ```powershell
   git clone URL hw-1
   cd hw-1
   ```

2. Создать настройки:

   ```powershell
   Copy-Item .env.example .env
   notepad .env
   ```

   В .env заменить change_me своим паролем. Если порт 5435 занят, поменять POSTGRES_PORT. Файл .env исключён из Git.

3. Запустить Docker Desktop, затем БД:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

   Дождаться статуса healthy. База доступна на 127.0.0.1. Настройки .env и init.sql применяются при первом запуске с пустой базой.

4. Установить зависимости и открыть ноутбук:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m notebook notebooks/etl.ipynb
   ```

   Выполнить Run -> Run All Cells. Настройки берутся из .env. В конце появятся число строк и первые пять товаров. Для сообщений и ошибок используется logging.

5. Проверить данные в последней ячейке или из терминала:

   ```powershell
   docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT COUNT(*) FROM etl.products;"'
   ```

   Повторить запуск ноутбука: если данные API не менялись, число строк останется прежним.

Остановить БД с сохранением данных:

```powershell
docker compose down
```

## Результат
```text
строк в таблице 194
 id                  product_name category price  stock
  1 Essence Mascara Lash Princess   beauty  9.99     99
  2 Eyeshadow Palette with Mirror   beauty 19.99     34
  3               Powder Canister   beauty 14.99     89
  4                  Red Lipstick   beauty 12.99     91
  5               Red Nail Polish   beauty  8.99     79
```

![Результат в Jupyter](images/result.jpg)

## Что можно улучшить

Повторять запрос при сбое API и обновлять только изменившиеся товары.
