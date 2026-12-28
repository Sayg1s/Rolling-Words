# Rolling Words — Кубик Слов

Мини-приложение для изучения иностранных слов с механикой случайного броска двадцатигранного кубика d20.

## Русский

### Название
**Rolling Words** — «Кубик Слов».

### Что это
Rolling Words — автономная браузерная игра для тренировки словарного запаса. Сложность слова определяется честным броском d20: чем выше результат, тем проще слово. Можно заниматься со встроенным английским словарём или импортировать собственную библиотеку.

### Скриншот
Положите скриншот интерфейса в `docs/screenshot.png`, затем раскомментируйте или добавьте строку:

`![Rolling Words](docs/screenshot.png)`

### Как играть
1. Откройте приложение и выберите библиотеку.
2. Выберите направление перевода.
3. Нажмите **«Бросить d20»** и дождитесь анимации.
4. Прочитайте слово и выберите правильный перевод.
5. Получайте XP за верные ответы и увеличивайте серию.
6. Просматривайте последние броски и общий прогресс.
7. В разделе «Управление библиотеками» загрузите свой JSON или CSV, чтобы учить любой язык.

### Формат библиотеки слов
JSON должен содержать `name`, необязательные `from` и `to`, а также массив `words`. У каждого слова обязательны строковые поля `word` и `translation`; `level` может быть `A1`, `A2`, `B1`, `B2` или `C1`. Если уровень отсутствует или неизвестен, приложение назначит `B1`. Повторы с одинаковыми `word + translation + level` удаляются при импорте.

```json
{
  "name": "Deutsch → Русский",
  "from": "de",
  "to": "ru",
  "words": [
    {"word": "Hallo", "translation": "Привет", "level": "A1"},
    {"word": "Haus", "translation": "Дом", "level": "A1"},
    {"word": "Verantwortung", "translation": "Ответственность", "level": "B2"}
  ]
}
```

| Бросок d20 | Уровень | Значение |
|---:|:---:|---|
| 1–4 | C1 | Сложное слово; при 1 — критический провал |
| 5–9 | B2 | Выше среднего |
| 10–14 | B1 | Средний |
| 15–19 | A2 | Базовый |
| 20 | A1 | Критический успех, +2 XP |

### Пример: немецкая библиотека
Готовый файл для импорта: [`docs/sample-de.json`](docs/sample-de.json).

```json
{
  "name": "Deutsch → Русский",
  "from": "de",
  "to": "ru",
  "words": [
    {"word":"Hallo","translation":"Привет","level":"A1"},
    {"word":"Danke","translation":"Спасибо","level":"A1"},
    {"word":"Wasser","translation":"Вода","level":"A1"},
    {"word":"Freund","translation":"Друг","level":"A1"},
    {"word":"Bahnhof","translation":"Вокзал","level":"A2"},
    {"word":"Einkaufen","translation":"Покупки; делать покупки","level":"A2"},
    {"word":"Entscheidung","translation":"Решение","level":"B1"},
    {"word":"Umgebung","translation":"Окружение; окрестности","level":"B1"},
    {"word":"Herausforderung","translation":"Вызов; сложная задача","level":"B2"},
    {"word":"zuverlässig","translation":"Надёжный","level":"B2"},
    {"word":"Verantwortung","translation":"Ответственность","level":"B2"},
    {"word":"Annehmlichkeit","translation":"Удобство; преимущество","level":"C1"},
    {"word":"Widersprüchlichkeit","translation":"Противоречивость","level":"C1"}
  ]
}
```

### Запуск локально
Скачайте репозиторий и откройте `index.html` двойным щелчком. Сборка и сервер не нужны. Приложение работает офлайн; прогресс хранится в `localStorage` этого браузера.

### Публикация на GitHub Pages
1. Создайте публичный репозиторий с именем `rolling-words`.
2. В папке проекта выполните команды:

```bash
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin https://github.com/<user>/rolling-words.git
git push -u origin main
```

3. Откройте **Settings → Pages**.
4. В **Build and deployment** выберите **Deploy from a branch**.
5. Укажите **Branch: main** и папку **/(root)**, затем нажмите **Save**.
6. Через некоторое время приложение будет доступно по адресу `https://<user>.github.io/rolling-words/`.

Файл `.nojekyll` оставлен пустым: он отключает обработку Jekyll и безопасен для статического проекта. Для обычной статики он необязателен. Если используете собственный домен, настройте его в Settings → Pages и добавьте файл `CNAME` с доменным именем в корень репозитория.

### Технологии
Чистые HTML, CSS и JavaScript; без библиотек, CDN, сборщиков и бэкенда.

### Лицензия
MIT. См. файл `LICENSE`.

## English

### Name
**Rolling Words** — a lightweight vocabulary game with a d20 roll.

### What is it?
Rolling Words is an offline-first browser app for practicing vocabulary. A fair twenty-sided die selects a CEFR difficulty: higher rolls produce easier words. Use the built-in English–Russian deck or import your own language library.

### Screenshot
Place an application screenshot at `docs/screenshot.png` and reference it as `![Rolling Words](docs/screenshot.png)`.

### How to play
1. Open `index.html` and select a vocabulary library.
2. Choose the translation direction.
3. Press **Roll d20** and wait for the die animation.
4. Choose the correct translation.
5. Earn XP and build your correct-answer streak.
6. Review your recent rolls and saved progress.
7. Import your own JSON or CSV vocabulary deck in Library Management.

### Vocabulary library format
A JSON library contains a `name`, optional `from` and `to` language codes, and a `words` array. Each entry requires `word` and `translation`; `level` accepts A1, A2, B1, B2, or C1. Missing or unknown levels default to B1. Duplicate entries are removed during import.

### Local launch
Simply open `index.html` in a modern browser. No build step, server, or internet connection is required.

### GitHub Pages
Create a public repository named `rolling-words`, push the project to the `main` branch, then select **Settings → Pages → Deploy from a branch → main / (root) → Save**. The demo URL will be `https://<user>.github.io/rolling-words/`.

### Technologies
Vanilla HTML, CSS, and JavaScript. No dependencies or CDN.

### License
MIT.
