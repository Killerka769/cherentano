# 4. Связь фронтенд ↔ бэкенд и состояние

## Как фронт получает данные

Три режима, и они смешаны.

### 1. Server Component + fetch на свой же API

Так сделаны меню и блог:

```ts
const baseUrl = process.env.NEXTAUTH_URL || 'http://localhost:3000';
const res = await fetch(`${baseUrl}/api/dishes?${params}`, { cache: 'no-store' });
```

Файлы: `app/menu/page.tsx`, `app/blog/page.tsx` (аналогично посты).

`cache: 'no-store'` — страницу не кэширует Next. На сервере это выглядит как HTTP-запрос к самому себе. Если `NEXTAUTH_URL` на VPS не задан, fetch идёт на localhost внутри сервера и меню на SSR придёт пустым, хотя клиентский `fetch('/api/dishes')` с браузера работает.

### 2. `'use client'` + `useEffect` + `fetch`

Так сделано 90% сайта: профиль, чекаут, бронь, вся админка, футер (настройки), баннеры, избранное.

```ts
useEffect(() => {
  fetch('/api/orders').then(r => r.json()).then(d => setOrders(d.orders));
}, []);
```

Никакого SWR. `@tanstack/react-query` стоит в `package.json`, но **QueryClientProvider нет, useQuery нет**. Можно удалить зависимость, на работу сайта это не повлияет.

### 3. Клиентский стейт без сервера

Корзина, тип меню, недавно просмотренные, cookie-баннер, скрытие PWA-плашки — `localStorage`. См. таблицу ключей ниже.

`revalidatePath` / `revalidateTag` в проекте **нет**. После админского «сохранить блюдо» список на `/menu` обновится, потому что меню каждый раз `no-store` / клиентский refetch. Если когда-нибудь включишь кэш Next — админка перестанет быть «сразу видно на сайте».

---

## Глобальное состояние (Context)

Zustand / Redux нет. Три провайдера в `app/layout.tsx`.

### `AuthContext` — `app/contexts/AuthContext.tsx`

Хук: `useAuth()`.

Лежит:

- `user` — `{ id, email, phone, name, role, phoneVerified, birthDate? }` или `null`
- `loading` — пока не ответил `GET /api/auth/me`
- методы `login`, `register`, `logout`

На старте приложения:

1. `GET /api/auth/me` (cookie `token`).
2. Если юзер есть — кладёт в стейт. Если нет — `user = null`, `loading = false`.

Логин не возвращает token на клиент: сервер ставит **httpOnly cookie** `token`. Фронт его не читает и не должен.

`useAuth()` вне провайдера бросает исключение. Провайдер есть в корне, на обычных страницах это не проблема. Не вызывай хук в Server Component.

**Защита UI (не путать с middleware):**

```ts
const { user, loading } = useAuth();
useEffect(() => {
  if (!loading && (!user || user.role !== 'ADMIN')) router.push('/');
}, [user, loading]);
```

Так делают админка и менеджер. Это косметика: без cookie middleware всё равно не пустит на `/admin`. Но API всё равно проверяет роль ещё раз через `getCurrentUser()` — на это и опирайся, если пишешь новый роут.

### `CartContext` — `app/contexts/CartContext.tsx`

Хук: `useCart()`.

- `items: CartItem[]` — `{ id, name, price, quantity, imageUrl?, menuType? }`
- `addToCart`, `removeFromCart`, `updateQuantity`, `clearCart`
- `getTotal()`, `getCount()`

Первый `useEffect` читает `localStorage.cart`. Второй — пишет обратно, но только после `isInitialized`, чтобы не затереть корзину пустым массивом при гидрации.

Корзина **не привязана к аккаунту**. Сменил браузер — корзина пустая. Сохранённые сеты (`/profile/saved-carts`) — это уже БД.

Файл `hooks/useCart.ts` делает то же самое и **нигде не импортируется**. Если поправишь корзину — правь только Context.

### `PwaContext` — `app/components/pwa/PwaContext.tsx`

Хук: `usePwa()`. Поля: `canInstall`, `isInstalled`, `isIos`, `isAndroid`, `install()`. Подробности в `docs/08-features.md`.

---

## Авторизация: цепочка целиком

```
Браузер                middleware.ts                 API route
   |                         |                           |
   |  cookie token  -------->| jwtVerify(JWT_SECRET)     |
   |                         | роль vs /admin /manager   |
   |                         | бан: /api/auth/check-block|
   |                         |                           |
   |  fetch /api/orders ---->| (protected API) --------->| getCurrentUser()
   |                         |                           | prisma.user.findUnique
```

Cookie ставит `app/api/auth/login/route.ts`:

- `httpOnly: true`
- `secure` только в production
- `sameSite: 'lax'`
- `maxAge` 7 или 14 суток (в файле логина два разных maxAge на двух ветках — см. pitfalls)

JWT собирается в `lib/auth.ts`: payload `{ userId, role }`, срок **7d**. Если cookie живёт дольше токена, `jwtVerify` в middleware снесёт сессию и отправит на логин.

Публичные API (меню, категории, отзывы на чтение) middleware не требует cookie. Запись заказа/брони — требует.

Гостевые страницы `/login` и `/register` при уже валидном токене редиректят на `/`.

Заблокированного пользователя middleware гоняет на `/blocked`. Проверка идёт отдельным fetch на `/api/auth/check-block?userId=` с `cache: 'no-store'`. Если `NEXT_PUBLIC_APP_URL` на сервере неправильный, проверка бана может тихо упасть в `catch` и забаненный проскочит — смотри логи middleware.

---

## localStorage — все ключи

| Ключ | Кто пишет | Что внутри |
|------|-----------|------------|
| `cart` | `CartContext` | JSON массива `CartItem` |
| `selectedMenuType` | меню, корзина, чекаут | `'pickup'` или `'delivery'` |
| `recentlyViewed` | страница блюда `DishPageClient` | последние просмотренные, на главной показывают 4 |
| `cookie-accepted` | `CookieBanner` | `'true'` |
| `pwa-install-dismissed` | `InstallBanner` | timestamp, плашка скрыта 7 дней |

Это не шифруется. Не клади сюда пароли и токены (токена на клиенте и так нет).

---

## Карта API (для связи с UI)

Полные файлы лежат в `app/api/**/route.ts`. Ниже — что вызывает фронт.

### Авторизация

| Метод | Путь | Кто зовёт |
|-------|------|-----------|
| POST | `/api/auth/register` | AuthContext |
| POST | `/api/auth/login` | AuthContext |
| POST | `/api/auth/logout` | AuthContext |
| GET | `/api/auth/me` | AuthContext при загрузке |
| GET | `/api/auth/check-block` | middleware |
| GET | `/api/auth/block-info` | страница `/blocked` |

### Заказы и оплата

| Метод | Путь | Кто зовёт |
|-------|------|-----------|
| GET/POST | `/api/orders` | профиль (GET), чекаут (POST) |
| GET | `/api/orders/payment` | сейчас никто живой (OrderReminder выключен) |
| POST | `/api/orders/payment` | **запрещён, 403** |
| POST | `/api/payments/webhook` | только платёжка с секретом, не фронт |
| GET/PATCH | `/api/manager/orders` | менеджер и админ заказов |
| GET | `/api/admin/export` | выгрузка Excel |

### Бронь

| Метод | Путь | Кто зовёт |
|-------|------|-----------|
| GET/POST | `/api/bookings` | страница брони; профиль список |
| GET/PATCH | `/api/manager/bookings` | менеджер + отмена из профиля |
| GET | `/api/tables` | чекаут и бронь |
| CRUD | `/api/admin/tables` | админка столов |

### Меню и контент

`/api/dishes`, `/api/dishes/[slug]`, `/api/dishes/menu-types`, `/api/dishes/dish-of-day`, `/api/categories`, `/api/weekly-menu`, `/api/banners`, `/api/blog/posts`, `/api/blog/posts/[slug]`, `/api/blog/comments`, `/api/blog/categories`, `/api/recipes`, `/api/recipes/[slug]`, `/api/recipes/comments`, `/api/reviews`, `/api/load-intervals`, `/api/settings`, `/api/settings/hours`.

Админские зеркала: `/api/admin/dishes`, `/api/admin/categories`, `/api/admin/blog/posts`, `/api/admin/recipes`, `/api/admin/reviews`, `/api/admin/media`, …

### Пользователь

`/api/user/update`, `/api/user/last-update`, `/api/user/addresses`, `/api/user/[id]` (публичный профиль `/profile/[id]`), `/api/user/birthdate`, `/api/user/birthday-discount`, `/api/favorites`, `/api/saved-carts`, `/api/user/can-review`, `/api/user/has-reviewed`, `/api/user/verify-phone` (UI не подключён).

### Скидки

`GET /api/discounts`, `POST /api/discounts/apply`, `GET /api/discounts/used`, админка `/api/admin/discounts`.

Сервер при создании заказа ещё раз проверяет скидку (лимит, индивидуальная принадлежность, мин. сумма) внутри транзакции. Клиентский `discountAmount` — только для красивой цифры в корзине.

### Благотворительность

`/api/charity/beneficiaries`, `/api/charity/requests`, `/api/charity/history`, менеджер `/api/manager/charity/requests`, админ `/api/admin/charity/beneficiaries`.

---

## Что middleware считает защищённым

Списки в `middleware.ts` (это твоя основа, ИИ только добавил rate limit в начало и вебхук в публичные).

**Нужен логин:** `/profile`, `/checkout`, `/booking`, `/recipes`, `/charity`, `/favorites` как страница не отдельно (избранное под `/profile/favorites`), API `/api/orders`, `/api/bookings`, `/api/favorites`, `/api/saved-carts`, `/api/charity`, часть `/api/user/*`.

**Менеджер или админ:** `/manager`, `/api/manager/`.

**Только админ:** `/admin`, `/api/admin/`.

**Вебхук** `/api/payments/webhook` в «абсолютно публичных» (без JWT), но без секрета не работает.

---

## Письма

После успешного `POST /api/orders` и `POST /api/bookings` сервер вызывает `lib/email.ts`. Транспорт — локальный `/usr/sbin/sendmail` (Postfix на VPS), не SMTP-пароль. От кого: `orders@chelentano05.ru`. Кому: `MANAGER_EMAIL`. Фронт получает в ответе флаг `emailSent`; на чекауте он почти не показывается, ошибка письма только в логах сервера.
