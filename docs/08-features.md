# 8. Специфический функционал

---

## Корзина, заказ, оплата

### Где живёт корзина

Только на клиенте: React Context + `localStorage` ключ `cart`.

Файл: `app/contexts/CartContext.tsx`.  
В шапке счётчик: `app/components/cart/CartIcon/CartIcon.tsx`.  
Страница: `app/cart/page.tsx`.  
Карточка блюда кладёт товар: `app/components/menu/DishCard/DishCard.tsx` (`addToCart`).

В БД корзина попадает, только если человек сохранил «сет» (`/profile/saved-carts` → таблица `SavedCart`).

`menuType` блюда (`DELIVERY` / `PICKUP` / `BOTH`) едет в элементе корзины. Переключатель «в ресторане / доставка» пишется в `localStorage.selectedMenuType` и должен совпасть с типом блюд, иначе чекаут не откроется.

### Как считается сумма

На клиенте:

```
subtotal = Σ (price * quantity)          // CartContext.getTotal()
total    = subtotal - discountAmount     // скидка с /api/discounts/apply
```

На чекауте плюс 500 ₽, если это charity.

Аванс `deposit` на UI: `max(total * 0.5, 1000)`. Это текст для перевода, сервер поле `paidAmount` в create заказа **не использует как факт оплаты**.

На сервере (`app/api/orders/route.ts`) внутри транзакции:

1. Блюда заново читаются из `Dish`, берутся **серверные** `price` и `isAvailable`.
2. Скидка пересчитывается по записи `Discount` (процент/фикс, потолок, мин. сумма, лимит, индивидуальная привязка).
3. `total = max(0, subtotal - discount + charityFee)`.
4. Пишутся `Order`, `OrderItem`, лог статуса `NEW`, при необходимости `Booking` и апдейт `HelpRequest`.
5. Письмо менеджеру.

Вес/помол в проекте не считаются. У блюда есть `weight` (граммы) — это просто подпись на карточке, в сумму не входит.

### Куда улетает заказ

Таблица `Order` (+ `OrderItem`, `OrderStatusLog`). Менеджер видит `/manager/orders`. Параллельно email на `MANAGER_EMAIL`.

Статусы кухни (`Order.status`): `NEW → CALLED → CONFIRMED → PREPARING → READY → DELIVERING → COMPLETED`, плюс `CANCELLED` / `REJECTED`. Это кнопки менеджера, не оплата.

### Оплата

Это **не эквайринг и не API СБП**. На экране текст «переведите на номер …».

| Сценарий | Номер в коде | Файл |
|----------|--------------|------|
| Заказ с сайта | `79034816223` | `app/checkout/page.tsx` |
| Бронь стола | `+7 (988) 291-32-93` | `app/booking/page.tsx` |

После перевода гость жмёт «Я оплатил» — это навигация, не запрос. `paymentStatus` остаётся `PENDING`.

Подтвердить оплату может только:

```
POST /api/payments/webhook
X-Webhook-Secret: <PAYMENT_WEBHOOK_SECRET>
{ "orderId": 123 }
```

Тогда: `paymentStatus = PAID`, `status = CONFIRMED`, запись в `OrderStatusLog`. Повторный вебхук идемпотентен. Отменённый заказ не оживит.

Клиентский `POST /api/orders/payment` → 403. Так закрыли бота, который сам себе ставил «Подтверждён».

Пока секрета в `.env` нет, вебхук отвечает 503. Для телефонных переводов менеджер просто ведёт заказ руками по `status`.

---

## Бронь стола и «заказать доставку»

Отдельного Telegram-бота заявка не дергает. Всё в PostgreSQL + письмо.

### Бронь `/booking`

1. Middleware требует логин.
2. `GET /api/tables` — кабинки, фото, уже занятые слоты.
3. Человек выбирает стол (галерея `TableGallery`), дату, время, гостей.
4. `POST /api/bookings` → `Booking` со статусом `PENDING`.
5. Сервер проверяет пересечение слотов с буфером 15 минут (`lib/booking-utils.ts`). Конфликт → 409, фронт тостом показывает.
6. `sendBookingNotification` — письмо менеджеру.
7. Экран «переведите 1000 ₽».

Менеджер: `/manager/bookings` (`PATCH` статус).  
Гость видит свои: `/profile/bookings`.

Бронь можно создать **вместе с заказом** самовывоза: на чекауте чекбокс «нужен столик», те же поля, сервер в одной транзакции пишет Order + Booking.

### Доставка

Отдельной формы «вызвать курьера» нет. Это тип заказа `DELIVERY` на чекауте: нужен адрес (`AddressSelector` + история `AddressHistory`). Минимальная сумма и цена доставки живут в `Settings` (`deliveryMinSum`, `deliveryPrice`) — их редактирует `/admin/settings`. Проверь, применяется ли `deliveryPrice` в `POST /api/orders`: в текущем create заказа в сумму доставка **не прибавляется**, только charity +500. Обычная доставка на сервере = сумма блюд минус скидка. Если на чекауте показывается доставка, а в письме её нет — это расхождение UI и API, править `app/api/orders/route.ts` и/или блок итога в `checkout/page.tsx`.

Страница `/delivery` — лендинг с текстом (`DeliveryClient`), не форма.

### «Накорми нуждающегося»

1. `/charity` — список из `Beneficiary`.
2. `/charity/[id]` — выбор завтрак/обед/ужин, в корзине должны быть блюда.
3. `POST /api/charity/requests` создаёт `HelpRequest`.
4. Редирект на чекаут с `?charityRequestId=`. Заказ помечается `isCharity: true`, адрес — адрес подопечного.
5. Менеджер ведёт заявки в `/manager/charity`. Админ заводит людей в `/admin/charity`.

---

## Поиск, фильтры, каталог

Файл фильтрации: `app/menu/MenuClient.tsx` + `GET /api/dishes`.

Что умеет UI:

- Переключение pickup/delivery (пишет `selectedMenuType`).
- Категории (слаги из БД, пункт «все»).
- Строка поиска (debounce в клиенте: при смене query сбрасывается страница на 1 и идёт fetch).
- Пагинация: `limit=9`, кнопки страниц, `totalPages` с сервера.

Сервер (`app/api/dishes/route.ts`): `isAvailable: true`, фильтр по `category.slug`, `contains` без учёта регистра по name/description, skip/take.

Баг: поиск затирает OR-фильтр menuType — см. `docs/07-pitfalls.md`.

Страница блюда `/menu/[slug]`: серверный page + `DishPageClient`. Добавление в корзину, избранное (`POST/DELETE /api/favorites`), запись в `localStorage.recentlyViewed`.

Недельное меню: `/weekly-menu` и блок на странице меню, данные `GET /api/weekly-menu`. Редактирует админ `/admin/weekly-menu`.

Блог: `BlogClient` — скорее список/категории, без полнотекстового поиска как в меню. Рецепты — `app/recipes/page.tsx`, список с API.

---

## PWA и медиа

### Установка приложения

Не APK (файл в `public/downloads/Celentano.apk` ещё лежит, но страница `/download` про установку PWA).

Цепочка:

1. `PwaProvider` в layout регистрирует `public/sw.js` с `scope: '/'`.
2. Слушает `beforeinstallprompt`, прячет системный диалог, кладёт событие в стейт.
3. `usePwa().install()` вызывает `deferredPrompt.prompt()`.
4. `InstallBanner` показывает плашку через 2.5 с, если можно установить, не standalone, не страница `/download`, и пользователь не закрывал плашку последние 7 дней (`localStorage.pwa-install-dismissed`).
5. iOS `beforeinstallprompt` не шлёт: `isIos === true`, баннер Chrome-установки не появится, на `/download` должна быть инструкция «Поделиться → На экран Домой».

Манифест `public/site.webmanifest`: `display: standalone`, иконки 192/512, `theme_color: #c4492c`.  
`next.config.ts` отдаёт `/sw.js` с `Service-Worker-Allowed: /` и без долгого кэша.

Сам worker **ничего не кэширует** — только `fetch` дальше. Офлайна нет. Не жди, что меню откроется без сети.

### Картинки

- Компонент: `app/components/ui/ImageWithFallback/ImageWithFallback.tsx` (`<img>`, фоллбэк SVG).
- Медиатека: `app/admin/media/page.tsx` → файлы в `public/uploads/media/`, публичный URL `/uploads/media/...`.
- Ограничения загрузки: 5 МБ, jpeg/png/gif/webp/svg (`app/api/admin/media/route.ts`).
- `next/image` нет, `remotePatterns` нет.

Hero на главной берёт картинки из `/uploads/media/hero/...` (лежат в public). Если файла нет — дырка в вёрстке, не 404-страница Next.

---

## Аналитика и «плавающие» кнопки

### Яндекс.Метрика

`app/components/YandexMetrika/YandexMetrika.tsx`, id **111106968**.

- Скрипт `mc.yandex.ru/metrika/tag.js`, `strategy="afterInteractive"`.
- Init: webvisor, clickmap, ecommerce `dataLayer`, trackLinks.
- Смена клиентского роута → `ym(id, 'hit', url)`.
- Цели с чекаута/брони: `order_success`, `booking_success` (те же вызовы `window.ym(111106968, 'reachGoal', ...)` прямо в страницах — id продублирован, при смене счётчика поправь три места).

Cookie-баннер **не блокирует** Метрику. Счётчик грузится сразу, баннер только пишет `cookie-accepted` в localStorage.

### Мессенджеры / телефон

Плавающей кнопки WhatsApp нет.

- Шапка: два `tel:` (десктоп).
- Бургер: телефон.
- Контакты: цветные «чипы» WhatsApp/Telegram — визуально, WhatsApp там `<span>`, не `wa.me`.
- Footer: `settings.whatsapp` в типе есть, **в разметку не выводится**.

Связь = позвонить по номеру.

---

## Лояльность и скидки (коротко)

- При регистрации сервер создаёт `Discount` с кодом `FIRST10_<8 символов id>` и вешает `UserDiscount`.
- Корзина показывает доступные через `GET /api/discounts`, применение — `POST /api/discounts/apply`.
- Факт использования пишется при создании заказа (`DiscountUsage`, `usedCount++`, `UserDiscount.used = true`).
- День рождения: API `/api/user/birthday-discount`, поле `birthDate` на юзере.
- Уровни («Новичок»…«Визионер») — клиентский расчёт в `lib/levels.ts` по сумме и числу заказов из профиля. Это не отдельная таблица в БД и не скидка автоматически.

---

## SEO-обвязка, которую ИИ дописывал к твоим роутам

- `app/layout.tsx` — title template, Open Graph, canonical `https://chelentano05.ru`.
- `app/sitemap.ts` — статика + блюда + посты + ` /menu?category=`
- `app/robots.ts` — закрыты `/api/`, `/admin/`, `/manager/`, `/profile/`, `/cart/`, `/checkout/`, логин.
- `app/yml.xml/route.ts` — товарный фид из блюд.
- JSON-LD ресторана на главной, Menu на `/menu`.

`public/robots.txt` быть не должно: конфликт с `app/robots.ts`.
