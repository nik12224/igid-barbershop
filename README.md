# İgid Barbershop · Qusar

Сайт барбершопа İgid (Гусар). Сделано студией Tamam.

- `index.html`: основной сайт (запись в 3 шага + помощник, без WhatsApp-кнопок)
- `prostoy/index.html`: простой вариант (с кнопками WhatsApp и звонка)

Сайт статический: один HTML-файл, без сборки. Хостинг: Cloudflare Pages, подключён к этому репозиторию.
Любой push в ветку `main` = сайт обновляется сам через ~1 минуту.

## Как обновить вручную
1. Отредактировать `index.html` (прямо на github.com: открыть файл → значок карандаша → Commit changes).
2. Или локально: `git pull` → правка → `git add . && git commit -m "что поменял" && git push`.
3. Через минуту изменения на сайте.

## Откатить неудачную правку
GitHub → Commits → выбрать коммит → Revert. Или в Cloudflare Pages → Deployments → старый деплой → Rollback.
