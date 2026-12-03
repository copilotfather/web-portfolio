# Web — портфолио

Статический сайт без зависимостей. Проекты и ссылки взяты из публичных репозиториев GitHub:

- [CMF Buds Pro 2 Manager](https://github.com/copilotfather/cmf-buds-pro-2-manager)
- [Sniproom](https://github.com/copilotfather/sniproom)
- [FrontVPN](https://github.com/copilotfather/FrontVPN)

## Публикация на GitHub Pages

1. Создай репозиторий `web-portfolio` на GitHub и загрузи в него содержимое этой папки.
2. В настройках репозитория открой **Pages** и выбери **GitHub Actions** как источник публикации.
3. При push в `main` workflow соберёт и опубликует сайт. Адрес будет `https://copilotfather.github.io/web-portfolio/`.

Деплой уже настроен через `.github/workflows/deploy.yml`. Сайт использует только HTML и CSS; сборка не нужна.
