<p align="center">
  <img src="./assets/readme-banner.svg" alt="Web — разработка Android-приложений и веб-инструментов" width="100%">
</p>

<p align="center">
  <a href="https://copilotfather.github.io/web-portfolio/">Открыть сайт</a> ·
  <a href="https://github.com/copilotfather">Профиль GitHub</a>
</p>

<p align="center">
  <img src="./assets/readme-stack.svg" alt="HTML, CSS, JavaScript, GSAP 3.13" width="720">
</p>

Личный сайт Web с проектами для Android и веба.

## Проекты

- [PR Proof](https://github.com/copilotfather/pr-proof) — GitHub Action, которая собирает сводку для ревью pull request: изменения, проверки CI и файлы для внимания. **TypeScript, GitHub Actions, Node.js 24.**
- [CMF Buds Pro 2 Manager](https://github.com/copilotfather/cmf-buds-pro-2-manager) — Android-приложение для настройки наушников CMF Buds Pro 2. **Kotlin, Jetpack Compose.** [Релизы](https://github.com/copilotfather/cmf-buds-pro-2-manager/releases/latest)
- [Sniproom](https://github.com/copilotfather/sniproom) — обмен фрагментами кода в локальной сети. **React, TypeScript, Cloudflare D1.**
- [RepoQuest](https://github.com/copilotfather/repoquest) — карта ключевых файлов публичного репозитория и три короткие миссии по его назначению, запуску и проверкам. **HTML, CSS, JavaScript, GitHub API.** [Демо](https://copilotfather.github.io/repoquest/)
- [FrontVPN](https://github.com/copilotfather/FrontVPN) — веб-прототип интерфейса VPN-клиента. **HTML, CSS, JavaScript.**

## О сайте

- Адаптивная вёрстка для мобильных устройств и больших экранов.
- Светлая и тёмная темы с сохранением выбора.
- SVG-логотипы технологий в карточках проектов.
- Статический сайт без шага сборки и установки пакетов.
- Анимация переключения темы использует GSAP 3.13 с jsDelivr CDN; без библиотеки остаётся базовое переключение темы.

## Локальный запуск

Требуется Python 3. В корне репозитория выполни:

```sh
python -m http.server 8000
```

Открой <http://localhost:8000>.

## Публикация

GitHub Actions публикует содержимое репозитория на GitHub Pages после каждого push в `main`. Workflow: [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Его также можно запустить вручную через `workflow_dispatch`.

Чтобы обновить сайт, измени `index.html` или `portfolio.css` и отправь коммит в `main`. Тексты, ссылки и inline-скрипты находятся в `index.html`; оформление — в `portfolio.css`.
