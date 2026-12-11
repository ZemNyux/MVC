# 🏗️ MVC — Model-View-Controller

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=.net&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-512BD4?logo=csharp&logoColor=white)
![Status](https://img.shields.io/badge/статус-✅%20шпаргалка%20коксурса-success)

## 🎓 Зачем это репо

Репо создано в августе 2026 под урок по MVC — тогда он так и осталось
заглушкой «NewRepo». Теперь здесь живёт **шпаргалка по паттерну MVC**,
а живой пример стоит рядом:

> 💡 Живой пример: [FavoriteFilmsMVC](https://github.com/ZemNyux/FavoriteFilmsMVC)
> — ASP.NET Core MVC-сайт «ТОП-10 фильмов» с данными из SQL Server.

## 🧩 Что такое MVC

| Часть | Отвечает за | В ASP.NET Core |
|---|---|---|
| **Model** | данные и бизнес-логика: сущности, EF Core, валидация | `Models/`, DbContext |
| **View** | что видит пользователь: Razor-шаблоны (.cshtml) | `Views/` |
| **Controller** | принимает HTTP-запрос, зовёт модель, выбирает представление | `Controllers/` |

> Суть паттерна: **разделить ответственности**. Модель не знает про HTML,
> представление не лезет в базу, контроллер — «диспетчер» между ними.

## 🔁 Как проходит запрос

```text
HTTP GET /movies/details/5
        │
        ▼
Роутинг → MoviesController.Details(5)
        │
        ▼
Controller → Model: _context.Movies.FindAsync(5)
        │
        ▼
Controller → View: return View(movie)
        │
        ▼
Razor-шаблон Details.cshtml рендерит HTML → браузер
```

## 📁 Структура проекта (как в FavoriteFilmsMVC)

| Папка/файл | Что там |
|---|---|
| `Controllers/` | контроллеры: `MoviesController` и т.д. |
| `Models/` | сущности EF Core + DbContext |
| `Views/Movies/` | Razor-шаблоны: `Index.cshtml`, `Details.cshtml`… |
| `Views/Shared/` | общие шаблоны (`_Layout.cshtml`) |
| `Program.cs` | точка входа: сервисы + middleware |
| `appsettings.json` | строка подключения к SQL Server |

## ⚙️ Ключевые штуки ASP.NET Core MVC

- **Роутинг по умолчанию** — `{controller}/{action}/{id?}`:
  `/Movies/Details/5` → класс `MoviesController`, метод `Details`, параметр `id = 5`.
- **Razor** — HTML + C# в одном файле: `@foreach`, `@Html.DisplayNameFor(...)`.
- **Tag Helpers** — `asp-action`, `asp-for` вместо ручных `href`/`name`.
- **Валидация на модели** — `[Required]`, `[StringLength]` и `ModelState.IsValid`.
- **DI из коробки** — контекст базы инжектится через конструктор контроллера.
- **Scaffolding** — VS может сгенерить контроллер + CRUD-вьюхи по модели.

## 🔗 Другие репо курса

| Репо | Тема |
|---|---|
| [FavoriteFilmsMVC](https://github.com/ZemNyux/FavoriteFilmsMVC) | живой MVC-проект: ТОП-10 фильмов + SQL Server |
| [FavoriteFilmsWebAPI](https://github.com/ZemNyux/FavoriteFilmsWebAPI) | та же тема, но как REST API |
| [CSharp](https://github.com/ZemNyux/CSharp) | C# / .NET |
| [DB](https://github.com/ZemNyux/DB) | базы данных |
| [Shop](https://github.com/ZemNyux/Shop) | веб-проект курса |
