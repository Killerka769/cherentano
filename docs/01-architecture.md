# 1. Архитектура фронтенда и структура папок

Проекта **нет папки `src/`**. Корень приложения — `app/` (Next.js App Router). Алиас `@/` в `tsconfig.json` указывает на корень репозитория, поэтому импорты выглядят так: `@/app/components/...`, `@/lib/prisma`.

Папок `types/`, `utils/` в репозитории нет. Типы живут рядом с компонентами (интерфейсы в том же `.tsx`). Общие серверные хелперы — в `lib/`. Единственный файл в `hooks/` — мёртвый дубль корзины, см. ниже.

---

## Дерево (то, чем реально пользуешься)

```
cherentano/
├── app/                          # всё, что видит пользователь + API
│   ├── layout.tsx                # корневой layout: шрифт, провайдеры, Header/Footer
│   ├── globals.scss              # сброс стилей, body, утилиты
│   ├── page.tsx                  # главная
│   ├── sitemap.ts / robots.ts
│   ├── styles/                   # дизайн-токены
│   │   ├── _variables.scss
│   │   └── _mixins.scss
│   ├── contexts/                 # клиентский стейт
│   │   ├── AuthContext.tsx
│   │   └── CartContext.tsx
│   ├── components/               # UI (подробно ниже)
│   ├── api/                      # Route Handlers (бэкенд)
│   ├── admin/                    # страницы админки
│   ├── manager/                  # страницы менеджера
│   ├── profile/                  # личный кабинет
│   └── …страницы сайта (menu, cart, checkout, booking…)
├── lib/                          # серверный код, общий для API
│   ├── prisma.ts
│   ├── auth.ts
│   ├── email.ts
│   ├── booking-utils.ts
│   ├── levels.ts                 # уровни лояльности (фронт тоже импортирует)
│   └── rate-limit.ts
├── hooks/
│   └── useCart.ts                # НЕ используется, дубль CartContext
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/                       # статика: иконки, sw.js, uploads
├── middleware.ts                 # JWT, роли, rate limit
├── next.config.ts
└── docs/                         # эта документация
```

---

## `app/layout.tsx` — каркас каждой страницы

Это Server Component. Он:

1. Подключает шрифт Inter (`next/font/google`, кириллица + латиница).
2. Вешает `className` Inter на `<body>` и импортирует `app/globals.scss`.
3. Оборачивает всё в клиентские провайдеры (снаружи внутрь):
   - `PwaProvider` → `AuthProvider` → `CartProvider`
4. Рисует постоянный UI:
   - `Header`
   - `<main><PageTransition>{children}</PageTransition></main>`
   - `Toaster` (react-hot-toast, правый нижний угол)
   - `Footer`
   - `CookieBanner`
   - `InstallBanner` (PWA)
   - `YandexMetrika` внутри `Suspense`
5. **Не** рисует `OrderReminder` — импорт закомментирован.

Отдельные `layout.tsx` у разделов (`app/admin/layout.tsx`, `app/profile/layout.tsx` и т.д.) **не добавляют сайдбар**. Они только ставят `metadata` (title, `robots: noindex` для кабинета/админки). Навигация админки — сетка кнопок на `app/admin/page.tsx`, не общее меню.

Исключение: у части публичных разделов (`menu`, `blog`, `contacts`…) layout нужен ради SEO `generateMetadata`.

---

## Папка `app/components/` — кто за что отвечает

### `app/components/layout/` — шапка, подвал, мобильное меню

| Файл | Что делает |
|------|------------|
| `Header/Header.tsx` | Липкая шапка. Ссылки `baseNavLinks`: Главная, Меню, Бронь, Блог, Отзывы, Контакты. Менеджеру дописывает заказы/брони/благотворительность, админу — «Дашборд». Справа: телефоны (скрыты ≤900px), часы, корзина, вход/аватар. |
| `MobileMenu/MobileMenu.tsx` | Бургер. Берёт те же `navLinks` из Header плюс свои ссылки профиля/админки. При открытии ставит `document.body.style.overflow = 'hidden'` и `position: fixed` — иначе под меню скроллится сайт. |
| `Footer/Footer.tsx` | Четыре колонки. Контакты частично с API `/api/settings`, частично захардкожены. Ссылки на меню, рецепты, charity, доставку, бронь, блог, политику, оферту, `/download`. Пункт «О нас» ведёт на `/`, не на `/about`. |

Эти три компонента висят в корневом layout, поэтому есть на **всех** страницах, включая логин и админку.

### `app/components/ui/` — переиспользуемые куски сайта

Это не shadcn и не «атомарная дизайн-система». Это блоки главной, карточки, баннеры.

| Компонент | Где живёт | Куда вставляется |
|-----------|-----------|------------------|
| `Hero` | `ui/Hero/` | Главная |
| `Features` | `ui/Features/` | Главная |
| `PopularDishes` | `ui/PopularDishes/` | Главная, тянет популярное с API |
| `Reviews` | `ui/Reviews/` | Главная (превью отзывов) |
| `RecentlyViewed` | `ui/RecentlyViewed/` | Главная, читает `localStorage.recentlyViewed` |
| `Banner` | `ui/Banner/` | Главная и меню, `GET /api/banners` |
| `RegistrationBanner` | `ui/RegistrationBanner/` | Главная, зовёт зарегистрироваться |
| `BlogPreview` | `ui/BlogPreview/` | Главная |
| `AboutPreview` | `ui/AboutPreview/` | Главная |
| `CoffeePromo` | `ui/CoffeePromo/` | Главная |
| `DishOfDay` | `ui/DishOfDay/` | Меню |
| `LoadIndicator` | `ui/LoadIndicator/` | Меню, `GET /api/load-intervals` |
| `WeeklyMenu` | `ui/WeeklyMenu/` | Меню и страница `/weekly-menu` |
| `WorkingHours` | `ui/WorkingHours/` | Header, часы из `/api/settings/hours` |
| `Logo` | `ui/Logo/` | Header |
| `PhoneInput` | `ui/PhoneInput/` | Регистрация, чекаут, бронь, правка профиля. Маска `+7` и список кодов операторов |
| `ImageWithFallback` | `ui/ImageWithFallback/` | Картинки блюд/блога. Обычный `<img>`, не `next/image`. Фоллбэки из `public/images/*-placeholder.svg` |
| `Skeleton` | `ui/Skeleton/` | Скелетон сетки меню |
| `Particles` | `ui/Particles/` | Анимация «полетели частицы» при добавлении в корзину |
| `PageTransition` | `ui/PageTransition/` | Обёртка всех страниц, framer-motion fade |
| `RestaurantGallery` | `ui/RestaurantGallery/` | Галерея на about/контактах |
| `TableGallery` | `ui/TableGallery/` | Модалка фото кабинки на брони |
| `LevelProgress` | `ui/LevelProgress/` | Профиль, уровни из `lib/levels.ts` |
| `CookieBanner` | `ui/CookieBanner/` | Корневой layout |
| `ReviewBanner` | `ui/ReviewBanner/` | Баннер «оставьте отзыв» |
| `RoleBadge` | `ui/RoleBadge/` | Бейдж роли |
| `Botton/Button.tsx` | опечатка в имени папки | **Нигде не импортируется.** Кнопки на страницах рисуются обычным `<button className={styles.xxx}>` |

Мёртвые/выключенные:

- `ui/OrderReminder/` — весь файл закомментирован, из layout убран. Раньше сам ставил заказ в PAID.
- `ui/Botton/` — заготовка кнопки, не подключена.

### `app/components/menu/`

| Файл | Роль |
|------|------|
| `DishCard/DishCard.tsx` | Карточка блюда: фото, цена, «в корзину», избранное. Это основной способ добавить товар. |
| `CategoryFilter/CategoryFilter.tsx` | Фильтр категорий с **мок-данными внутри**. **Нигде не импортируется.** Живой фильтр категорий — прямо в `app/menu/MenuClient.tsx`. |

### `app/components/cart/`

| Файл | Роль |
|------|------|
| `CartIcon/CartIcon.tsx` | Иконка в шапке, счётчик из `useCart().getCount()` |
| `CartItem/CartItem.tsx` | Строка товара на `/cart` |
| `DiscountInput/DiscountInput.tsx` | Поле промокода + список доступных скидок на `/cart` |

### `app/components/checkout/`

| Файл | Роль |
|------|------|
| `AddressSelector/AddressSelector.tsx` | История адресов пользователя + ручной ввод. Используется в чекауте. |
| `PaymentDetails/PaymentDetails.tsx` | Блок реквизитов. **Нигде не импортируется** — тот же UI скопирован внутрь `app/checkout/page.tsx` и `app/booking/page.tsx`. |

### `app/components/profile/`

| Файл | Роль |
|------|------|
| `UserDiscounts/UserDiscounts.tsx` | Список персональных скидок в профиле |
| `UserHelpRequests/UserHelpRequests.tsx` | Заявки «накорми» в профиле |

### `app/components/blog/`

| Файл | Роль |
|------|------|
| `CommentSection/CommentSection.tsx` | Форма комментария. **Нигде не импортируется.** Рабочая форма — в `app/blog/[slug]/BlogPostClient.tsx`. |

### `app/components/pwa/`

| Файл | Роль |
|------|------|
| `PwaContext.tsx` | Регистрирует `/sw.js`, ловит `beforeinstallprompt` |
| `InstallBanner.tsx` | Плашка «Установить» справа снизу |

### Прочее

| Файл | Роль |
|------|------|
| `YandexMetrika/YandexMetrika.tsx` | Счётчик 111106968 |
| `PhoneVerification/PhoneVerification.tsx` | UI подтверждения телефона. **Нигде не импортируется.** API `/api/user/verify-phone` при этом существует. |

---

## Страницы: где логика, а где сервер

Часть публичных страниц специально разбита: серверный `page.tsx` тянет данные и SEO, клиентский `*Client.tsx` рисует интерактив.

| Маршрут | Сервер | Клиент |
|---------|--------|--------|
| `/menu` | `app/menu/page.tsx` — fetch `/api/dishes`, JSON-LD | `app/menu/MenuClient.tsx` |
| `/menu/[slug]` | `app/menu/[slug]/page.tsx` | `app/menu/[slug]/DishPageClient.tsx` |
| `/blog` | `app/blog/page.tsx` | `app/blog/BlogClient.tsx` |
| `/blog/[slug]` | `app/blog/[slug]/page.tsx` | `app/blog/[slug]/BlogPostClient.tsx` |
| `/weekly-menu` | `app/weekly-menu/page.tsx` | `app/weekly-menu/WeeklyMenuClient.tsx` |
| `/delivery` | `app/delivery/page.tsx` | `app/delivery/DeliveryClient.tsx` |
| `/` | `app/page.tsx` (сервер + JSON-LD) | секции внутри — `'use client'` |

Остальные страницы целиком `'use client'`: логин, регистрация, корзина, чекаут, бронь, профиль, вся админка и менеджер. Они сами в `useEffect` ходят в API.

---

## Где типы и «схемы валидации»

**Zod / Yup / React Hook Form в проекте нет.** Валидация — `if` в обработчике сабмита плюс HTML `required`.

Типы не вынесены в общее место. Паттерн:

```tsx
interface FormData {
  name: string;
  phone: string;
  // ...
}
```

прямо в `app/checkout/page.tsx`, `app/booking/page.tsx`, `app/admin/dishes/page.tsx` и т.д.

Исключения, которые реально общие:

- `CartItem` экспортируется из `app/contexts/CartContext.tsx`
- `Level` — из `lib/levels.ts`
- Prisma-типы генерируются в `node_modules/@prisma/client` (их на фронте почти не импортируют, страницы описывают свои урезанные интерфейсы)

Серверные типы заказа/брони для писем — в `lib/email.ts`.

---

## `lib/` — мост между твоим бэкендом и фронтом

| Файл | Сторона | Зачем |
|------|---------|--------|
| `lib/prisma.ts` | сервер | Один PrismaClient на процесс, адаптер `pg` |
| `lib/auth.ts` | сервер | `hashPassword`, `createToken`, `getCurrentUser` — это то, что вызывают API-роуты |
| `lib/email.ts` | сервер | `sendOrderNotification`, `sendBookingNotification` |
| `lib/booking-utils.ts` | сервер | Пересечения слотов, буфер 15 минут, `BookingConflictError` |
| `lib/levels.ts` | сервер **и** клиент | Таблица уровней лояльности, считает профиль |
| `lib/rate-limit.ts` | middleware (Edge) | Лимит запросов с IP, без Redis |

Фронт напрямую Prisma не трогает.

---

## `public/`

| Путь | Что |
|------|-----|
| `public/sw.js` | Service worker (просто проксирует GET, кэша нет) |
| `public/site.webmanifest` | Манифест PWA |
| `public/favicon.ico`, `apple-touch-icon.png`, `android-chrome-*.png` | Иконки |
| `public/images/` | Плейсхолдеры, og-image (если залит) |
| `public/uploads/media/` | Медиатека админки. Файлы пишет `app/api/admin/media/route.ts` на диск. URL вида `/uploads/media/menu/supy/....webp` |
| `public/downloads/Celentano.apk` | Старый APK, страница `/download` теперь про PWA |

`public/robots.txt` удалён специально: роботы читают `app/robots.ts`.

---

## Как страница связана с API (типичный путь)

Пример меню:

1. `app/menu/page.tsx` (сервер) делает `fetch(NEXTAUTH_URL + '/api/dishes?...')`.
2. `app/api/dishes/route.ts` (твой бэкенд) читает Prisma и отдаёт JSON.
3. JSON попадает в `MenuClient` как `initialDishes`.
4. Пользователь меняет категорию/поиск — `MenuClient` ещё раз `fetch('/api/dishes?...')` уже из браузера.
5. Клик «в корзину» не бьёт в API: `useCart().addToCart()` пишет в React state + `localStorage`.

Пример заказа:

1. `/cart` кладёт скидку в query (`?discountId=…`) и пускает на `/checkout`.
2. `app/checkout/page.tsx` собирает форму в `useState` и `POST /api/orders`.
3. Роут **игнорирует цену с клиента**, берёт цену блюда из БД, считает скидку сам, пишет `Order` + `OrderItem`, шлёт письмо.
4. Фронт показывает модалку «заказ оформлен». Статус оплаты остаётся `PENDING`, пока его не выставит вебхук.
