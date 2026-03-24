[![Codacy Badge](https://app.codacy.com/project/badge/Grade/2a92c94eea5c4708873f6bfeef067542)](https://app.codacy.com/gh/youngkbba/prak1/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
# Shoe Store WebApp

Веб-приложение для управления товарами обувного магазина.

Технологии:
- Frontend: React + Vite
- Backend: FastAPI + Uvicorn
- Данные: загрузка товаров из `import/Tovar.xlsx`
- Картинки: раздаются backend по пути `/images/*`

## Что реализовано

- Авторизация по ролям: администратор, менеджер, клиент, гость
- Список товаров с ценой, скидкой, остатком и фотографией
- Подсветка товаров:
  - голубой фон, если товара нет на складе
  - зеленый фон (#2E8B57), если скидка больше 15%
  - перечёркнутая цена при наличии скидки
- Поиск по всем текстовым полям, фильтрация по поставщику
- Сортировка по остатку (↑↓) для менеджера и администратора
- Добавление / редактирование / удаление товаров (администратор)
- Блок заказов для менеджера и администратора
- Добавление / редактирование / удаление заказов (администратор)
- REST API для авторизации, товаров и заказов
- Линтер: ESLint (frontend), Flake8 (backend)

## Структура проекта

```text
webapp/
    backend/
        app/
            main.py
            schemas.py
            store.py
        requirements.txt
        .flake8
    frontend/
        src/
            components/
                LoginPanel.jsx
                ProductTable.jsx
                ProductForm.jsx
                OrdersTable.jsx
                OrderForm.jsx
            App.jsx
            api.js
            styles.css
        eslint.config.js
        package.json
    README.md

## Требования к окружению

- Python 3.11 или выше
- Node.js 18 или выше
- npm или yarn

## Установка и запуск

### 1. Клонирование репозитория
```bash
git clone <repository-url>
cd PRACTICEONEEEE/webapp

2. Установка зависимостей
Backend:
cd backend
pip install -r requirements.txt

Frontend:
cd ../frontend
npm install

3. Запуск приложения
Терминал 1 — Backend:
cd backend
python -m uvicorn app.main:app --reload --port 8000

Терминал 2 — Frontend:
cd frontend
npm run dev -- --host 127.0.0.1 --port 5173

4. Доступ к приложению
Frontend: http://127.0.0.1:5173

API документация: http://127.0.0.1:8000/docs

Alternative API docs: http://127.0.0.1:8000/redoc

Проверка качества кода
Frontend (ESLint):
cd frontend
npm run lint
Backend (Flake8):
cd backend
flake8 app/Тестовые учетные записи
Роль	Логин	Пароль
Администратор	admin@shop.local	admin2
Менеджер	manager@shop.local	manager2
Клиент	client@shop.local	client2
Гость	—	—
Примечание: гость имеет доступ только к просмотру товаров

API Endpoints
Авторизация
POST /auth/login — аутентификация пользователя

Товары
GET /products — получение списка товаров

POST /products — добавление товара (администратор)

PUT /products/{article} — обновление товара (администратор)

DELETE /products/{article} — удаление товара (администратор)

Заказы
GET /orders — получение списка заказов

POST /orders — создание заказа (администратор)

PUT /orders/{order_id} — обновление заказа (администратор)

DELETE /orders/{order_id} — удаление заказа (администратор)

Особенности реализации
Безопасность
Все эндпоинты (кроме /auth/login) требуют JWT токен

Ролевая проверка на уровне middleware

Пароли хранятся в хэшированном виде

Данные
Товары загружаются из Excel файла при старте приложения

Изображения хранятся в директории и раздаются статически

Состояние хранится в памяти (для демонстрационных целей)

UI/UX
Адаптивный дизайн

Мгновенная обратная связь при действиях

Валидация форм на клиенте и сервере

Поддержка клавиатурной навигации
