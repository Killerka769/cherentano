# Челентано (cherentano)

Сайт ресторана: меню, корзина, заказ, бронь стола, блог, рецепты, благотворительность, личный кабинет, панели менеджера и админа.

Стек: **Next.js 16 App Router**, **React 19**, **Prisma 7 + PostgreSQL**, **SCSS-модули**. Сервер крутится на VPS (PM2 + nginx), домен `https://chelentano05.ru`.

---

## Кто что писал

Это важно, когда чинишь баг и не понимаешь, «это я так задумал» или «так нарисовал ИИ».

**Твоя основа (бэкенд / инфраструктура):**

- Prisma-схема и миграции: `prisma/schema.prisma`, `prisma/migrations/`
- Подключение к БД: `lib/prisma.ts`, `prisma.config.ts`
- JWT, bcrypt, сессия: `lib/auth.ts`
- Почта через sendmail/Postfix: `lib/email.ts`
- Почти все `app/api/**/route.ts` (контракты запросов, проверки ролей, Prisma-запросы)
- `middleware.ts` (маршруты, JWT, роли) — rate limit туда позже дописан ИИ
- Зависимости бэкенда: `prisma`, `pg`, `@prisma/adapter-pg`, `bcrypt`, `jose`, `nodemailer`

**ИИ (фронтенд и то, что к нему прикручено):**

- Все страницы `app/**/page.tsx` и клиентские обёртки (`MenuClient`, `BlogClient`…)
- UI: `app/components/**`, стили `app/styles/**`, `app/globals.scss`, `*.module.scss`
- Состояние на клиенте: `app/contexts/AuthContext.tsx`, `app/contexts/CartContext.tsx`, `app/components/pwa/PwaContext.tsx`
- Формы (везде `useState`, без React Hook Form / Zod)
- PWA, Метрика, YML, sitemap/robots, иконки
- Защита после пентеста: `lib/rate-limit.ts`, запрет клиенту ставить `PAID`, вебхук `app/api/payments/webhook/route.ts`

Если ломается **сохранение в БД / права / JWT / почта** — смотри `lib/` и `app/api/`.  
Если ломается **кнопка, вёрстка, форма, корзина, тост** — смотри `app/components/` и `app/**/page.tsx`.

---

## Как это устроено в двух абзацах

Пользователь ходит по страницам App Router. Корень `app/layout.tsx` вешает Header, Footer, провайдеры (авторизация, корзина, PWA), тосты, cookie-баннер и кнопку установки приложения.

Данные с сервера почти никогда не приходят через Server Actions. Клиент делает `fetch('/api/...')`. Cookie `token` (httpOnly JWT) уходит автоматически. Middleware решает, пускать ли на `/profile`, `/admin`, `/api/orders` и т.д. Корзина живёт в `localStorage`, не в БД. Заказ и бронь пишутся в PostgreSQL через API, менеджеру уходит письмо.

Подробности — в `docs/`.

---

## Документация

| Файл | О чём |
|------|--------|
| [docs/01-architecture.md](docs/01-architecture.md) | Дерево папок, где какие компоненты, где типы |
| [docs/02-styles.md](docs/02-styles.md) | Цвета, шрифты, как менять бренд, костыли вёрстки |
| [docs/03-forms.md](docs/03-forms.md) | Все формы: поля, куда POST, тосты, ошибки |
| [docs/04-state-and-api.md](docs/04-state-and-api.md) | Context, авторизация, кэш, карта API |
| [docs/05-libraries.md](docs/05-libraries.md) | Библиотеки, хуки, хелперы |
| [docs/06-howto.md](docs/06-howto.md) | Как добавить страницу, поле в форму, модалку, тост |
| [docs/07-pitfalls.md](docs/07-pitfalls.md) | Костыли, мёртвый код, хардкод, на что падает build |
| [docs/08-features.md](docs/08-features.md) | Корзина, оплата, бронь, поиск, PWA, Метрика |

---

## Скрипты

```bash
npm run dev          # локальная разработка
npm run build        # сборка (то, что потом крутит PM2)
npm run start        # production-сервер Next
npm run lint         # eslint-config-next
npm run db:generate  # prisma generate
npm run db:migrate   # prisma migrate dev
npm run db:studio    # GUI к таблицам
```

`npm run db:seed` прописан в `package.json`, но **seed-файла нет** — команда упадёт.

`postinstall` сам делает `prisma generate` после `npm install`.

---

## Переменные окружения

Лежат в `.env` на сервере (в репозитории файла нет). Код читает:

| Переменная | Где | Зачем |
|------------|-----|--------|
| `DATABASE_URL` | `lib/prisma.ts`, `prisma.config.ts` | PostgreSQL |
| `JWT_SECRET` | `lib/auth.ts`, `middleware.ts` | Подпись cookie `token` |
| `NEXT_PUBLIC_APP_URL` | sitemap, robots, yml, OG, middleware (проверка бана) | Канонический URL сайта. На проде должен быть `https://chelentano05.ru` |
| `NEXTAUTH_URL` | `app/menu/page.tsx`, `app/blog/page.tsx` | **NextAuth в проекте нет.** Это просто базовый URL, с которого сервер сам ходит в `/api/dishes` и `/api/blog`. Если не задан — `http://localhost:3000`. На VPS его нужно выставить, иначе серверный fetch меню/блога бьёт в localhost |
| `MANAGER_EMAIL` | `lib/email.ts` | Куда слать письма о заказах и бронях. Запасной адрес в коде: `mr.celentano05@mail.ru` |
| `PAYMENT_WEBHOOK_SECRET` | `app/api/payments/webhook/route.ts` | Секрет, без которого вебхук оплаты отвечает 503. Клиент через API оплату подтвердить не может |
| `NODE_ENV` | cookie `secure` в логине | В production cookie только по HTTPS |

---

## Карта публичных страниц

| URL | Файл | Кто видит |
|-----|------|-----------|
| `/` | `app/page.tsx` | Все |
| `/menu`, `/menu/[slug]` | `app/menu/` | Все |
| `/cart` | `app/cart/page.tsx` | Все (оформление — после логина) |
| `/checkout` | `app/checkout/page.tsx` | Только залогиненные (middleware) |
| `/booking` | `app/booking/page.tsx` | Только залогиненные |
| `/blog`, `/blog/[slug]` | `app/blog/` | Все |
| `/reviews` | `app/reviews/page.tsx` | Все (писать отзыв — после логина) |
| `/contacts` | `app/contacts/page.tsx` | Все |
| `/about` | `app/about/page.tsx` | Все |
| `/delivery` | `app/delivery/page.tsx` | Все |
| `/weekly-menu` | `app/weekly-menu/page.tsx` | Все |
| `/recipes`, `/recipes/[slug]` | `app/recipes/` | `/recipes` в middleware в protected — без логина редирект на `/login` |
| `/charity`, `/charity/[id]`, `/charity/history` | `app/charity/` | Нужен логин |
| `/download` | `app/download/page.tsx` | Все (PWA) |
| `/login`, `/register` | `app/login`, `app/register` | Гости; если уже в аккаунте — редирект на `/` |
| `/blocked` | `app/blocked/page.tsx` | Заблокированные |
| `/privacy`, `/consent`, `/offer` | соответствующие `page.tsx` | Все |
| `/profile`, `/profile/*` | `app/profile/` | Свой кабинет |
| `/manager/*` | `app/manager/` | `MANAGER` или `ADMIN` |
| `/admin/*` | `app/admin/` | Только `ADMIN` |

Служебные URL без страницы:

- `/sitemap.xml` — `app/sitemap.ts`
- `/robots.txt` — `app/robots.ts` (не файл в `public/`)
- `/yml.xml` — `app/yml.xml/route.ts` (фид для Яндекс.Еды / Маркета)

---

## Роли

Из `prisma/schema.prisma`, enum `Role`:

- `USER` — обычный гость после регистрации
- `MANAGER` — заказы, брони, заявки «накорми»
- `ADMIN` — всё менеджера + меню, юзеры, скидки, блог, медиатека и т.д.

Роль ставится только из админки (`PUT /api/admin/users`). Регистрация всегда создаёт `USER`.

---

## Безопасность, которую нельзя откатывать

1. **`POST /api/orders/payment`** больше не ставит заказ в `PAID` / `CONFIRMED`. Отвечает `403`. Оплату подтверждает только `POST /api/payments/webhook` с заголовком `X-Webhook-Secret`.
2. С одного IP: регистрация **5**/мин, логин **10**/мин, `/api/orders*` **10**/мин. Логика в `lib/rate-limit.ts`, вызов в самом верху `middleware.ts`.

Подробнее: [docs/08-features.md](docs/08-features.md) и [docs/07-pitfalls.md](docs/07-pitfalls.md).
