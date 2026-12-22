# AGENTS.md — Відповісти на 25 відгуків стоматології в Google

Завдання DevGuide: https://devguide.com.ua/practice/gbp-review-replies-dental · starter v1.0.0 · категорія: seo

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- all-25: Усі 25 відгуків мають окрему відповідь.
- negative-six: Шість негативних отримали спокійні відповіді без суперечок.
- privacy: Не розкриваються дані, лікування або факт візиту людини.
- unique: Відповіді не дублюються, без вигаданих обіцянок.
- review-flags: Підозрілі відгуки позначені для ручного перегляду, не оголошені фейковими без доказів.
- templates: Є шість шаблонів і правила передачі скарг.

Паспорт: `task.slug` = `gbp-review-replies-dental`, `task.version` = `1.0.0`.
