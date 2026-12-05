# 🤖 Robotics Core UI

> ⚠️ **Проект устарел (архив).** Актуальная версия робота и веб-пульта — [robot-catty](https://github.com/RuslanStrogov/robot-catty)
> (Raspberry Pi + Arduino, Angular + Node.js).

## Что это

Nx-монорепозиторий с прототипом веб-интерфейса и API для робота: панель управления,
страница карт и модуль работы с железом. Проект заморожен — сохраняется как референс
архитектуры Nx + Nebular.

Заявленные в первой версии направления (речевой синтез, распознавание голоса,
балансировка нагрузки, БД) в этом репозитории не реализованы — они переехали в `robot-catty`.

## Стек

- **Angular 14** + **Nebular 9** (`@nebular/theme`, `auth`, `security`, `eva-icons`)
- **NestJS 9** + `@nestjs/swagger`
- **Nx** — workspace, сборка и тесты
- `@joelwenzel/ng-flowchart` — графы/схемы
- Общие типы — библиотека `libs/api-interfaces`

## Структура

```
apps/
├── robotics-core/      # Angular-приложение: dashboard, maps, модуль hardware
├── robotics-core-e2e/  # e2e-тесты
└── api/                # NestJS API (скаффолд: /hello, Swagger)
libs/
└── api-interfaces/     # общие интерфейсы Message и др.
```

Архитектура: ![Nx Monorepo Architecture](diagram.png)

## Запуск

```bash
npm install
npm start          # nx serve robotics-core (UI)
npm run start:api  # nx serve api
npm run build
npm test
npm run lint
```

API по умолчанию — `http://localhost:3000/api`, прокси настроен в `proxy.conf.json`.

## Лицензия

MIT. См. [LICENSE](LICENSE).