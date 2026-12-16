# CarParking

Приложение для оплаты городской парковки: пользователь регистрируется, добавляет
свои автомобили, выбирает зону и запускает парковку, а при остановке система
считает стоимость по тарифу зоны (поминутно от цены за час). Есть список
активных парковок и история.

Проект состоит из нескольких репозиториев: один бэкенд и два клиента с одинаковой
функциональностью — на Vue и на React. Этот репозиторий — корневой: описание и
ссылки на остальные.

## Репозитории

| Репозиторий | Что это | Стек |
|---|---|---|
| [CarParking](https://github.com/vasilii-kostiuc/CarParking) | REST API: авторизация, профиль, автомобили, зоны, парковки | C#, ASP.NET Core 6, EF Core, SQL Server, JWT |
| [Vue-Parking-App](https://github.com/vasilii-kostiuc/Vue-Parking-App) | веб-клиент на Vue | Vue 3, Pinia, Vue Router, Tailwind, Vite |
| [React-car-parking](https://github.com/vasilii-kostiuc/React-car-parking) | тот же веб-клиент на React | React 19, React Router, Tailwind, Vite |

## Как это связано

```text
Vue-Parking-App   ──┐
                    ├──► CarParking API (https://localhost:7041) ──► SQL Server
React-car-parking ──┘
```

Оба клиента ходят в один и тот же API по HTTP (axios) и авторизуются
JWT-токеном в заголовке `Authorization: Bearer …`.

## Возможности

* регистрация и вход, редактирование профиля;
* автомобили: список, добавление, редактирование, удаление;
* парковки: старт в выбранной зоне, остановка, активные, история, детали.

| | | |
|---|---|---|
| ![Автомобили](docs/screenshots/vehicles.png) | ![Активные парковки](docs/screenshots/parkings-active.png) | ![Детали парковки](docs/screenshots/parking-details.png) |

Скриншоты Vue-клиента. Больше экранов есть в README
[Vue-Parking-App](https://github.com/vasilii-kostiuc/Vue-Parking-App) и
[React-car-parking](https://github.com/vasilii-kostiuc/React-car-parking).

## Запуск локально

Склонировать репозитории в папку этого корневого репозитория (они в `.gitignore`):

```bash
git clone https://github.com/vasilii-kostiuc/CarParking.git
git clone https://github.com/vasilii-kostiuc/Vue-Parking-App.git
git clone https://github.com/vasilii-kostiuc/React-car-parking.git
```

**API** (нужен .NET 6 SDK и SQL Server; строка подключения —
`ConnectionStrings:DefaultConnection` в `CarParking.Api/appsettings.json`):

```bash
cd CarParking
dotnet dev-certs https --trust
dotnet run --project CarParking.Api --launch-profile CarParking.Api
```

API поднимается на `https://localhost:7041`, Swagger — на корне этого адреса.
База создаётся при первом обращении вместе с тестовыми данными (подробнее — в
[README API](https://github.com/vasilii-kostiuc/CarParking#запуск)).

**Клиент** (любой из двух):

```bash
cd Vue-Parking-App    # или React-car-parking
npm install
npm run dev
```

Клиент открывается на `http://localhost:5173`. CORS в API разрешён только для
этого адреса, поэтому запускайте один клиент за раз.
