# 5. Сторонние UI-библиотеки и хелперы

Разделение то же: часть пакетов поставил ты под бэкенд, часть нужна фронту.

---

## Что реально использует интерфейс

### `lucide-react`

Иконки. Импортируется точечно:

```tsx
import { Phone, User, LogOut } from 'lucide-react';
<Phone size={18} />
```

Почти на каждой странице: шапка, админка, чекаут, профиль. Это не спрайт, в бандл попадает только то, что импортнул. Новые иконки — смотри имена на https://lucide.dev и импортируй так же.

### `react-hot-toast`

Единственная система уведомлений.

- Провайдер: `<Toaster position="bottom-right" />` в `app/layout.tsx`.
- Вызов: `import toast from 'react-hot-toast'; toast.success('...'); toast.error('...');`
- Кастомный JSX-тост есть на чекауте, когда блюдо сняли с меню (красный блок со списком).

Отдельной библиотеки модалок (Radix, Headless UI) нет. Модалка = `position: fixed` + `z-index: 1000` + стейт `showModal`.

### `framer-motion`

Только 5 файлов:

- `app/components/ui/PageTransition/PageTransition.tsx` — переход между страницами
- `app/components/ui/Hero/Hero.tsx`
- `app/components/ui/Reviews/Reviews.tsx`
- `app/components/ui/BlogPreview/BlogPreview.tsx`
- `app/components/ui/RestaurantGallery/RestaurantGallery.tsx`

Если уберёшь пакет — сломаются эти пять. Остальной сайт на CSS-анимациях.

### `canvas-confetti`

- `app/checkout/page.tsx` — после оформления заказа
- `app/components/ui/LevelProgress/LevelProgress.tsx` — ап уровня

Вызов вида `confetti({ particleCount: 80, spread: 70 })`.

### `sass`

Компилит `.scss` / CSS Modules. Конфига `sass.options` нет, всё дефолт Next.

### `next/font/google` — Inter

Не npm-пакет отдельно, это API Next. Подключение в `app/layout.tsx`.

---

## Что стоит в package.json, но фронт не использует

| Пакет | Кто пользуется на самом деле |
|-------|------------------------------|
| `@tanstack/react-query` | никто, можно не ставить |
| `date-fns` | никто в `.ts/.tsx` |
| `xlsx` | только сервер `app/api/admin/export/route.ts` |
| `bcrypt`, `jose`, `nodemailer`, `pg`, `prisma` | только сервер / middleware |

Не путай: `xlsx` админ жмёт кнопку «экспорт» в браузере, но Excel собирается **на сервере** и отдаётся файлом.

---

## Кастомные хуки

Отдельной папки хуков, которыми надо пользоваться, нет.

| Функция | Файл | Статус |
|---------|------|--------|
| `useAuth()` | `app/contexts/AuthContext.tsx` | основной |
| `useCart()` | `app/contexts/CartContext.tsx` | основной |
| `usePwa()` | `app/components/pwa/PwaContext.tsx` | PWA-баннер и `/download` |
| `useCart()` | `hooks/useCart.ts` | дубль, не импортировать |

Внутри страниц полно локальных `useState`/`useEffect` — это не хуки проекта, это размазанная логика страницы.

---

## Утилиты

Папки `utils.ts` нет.

| Файл | Функции | Пример |
|------|---------|--------|
| `lib/booking-utils.ts` | `addHours`, `addMinutes`, `getBookingDateStart`, `getDayRange`, `getNoShowTime`, `isBookingDateTimeInPast`, `isTimeOverlap`, `assertCabinAvailable` | Сервер брони и заказа с кабинкой. Буфер между бронями — 15 минут (`BOOKING_BUFFER_MINUTES`). |
| `lib/levels.ts` | `LEVELS`, `getLevelBySpent`, `getNextLevel`, `getProgressToNextLevel` | Профиль считает «гурман/легенда» по сумме заказов и числу заказов. Пороги захардкожены в этом файле (1500 ₽ / 1 заказ → «Начинающий» и дальше до 500 000 ₽). |
| `lib/auth.ts` | `hashPassword`, `verifyPassword`, `createToken`, `getCurrentUser` | Только сервер. |
| `lib/email.ts` | `sendOrderNotification`, `sendBookingNotification` | Только сервер. |
| `lib/rate-limit.ts` | `checkRateLimit(request)` | Только middleware. Счётчик в памяти процесса. |

Форматирование телефона и проверка оператора — не утилита, а внутренности `PhoneInput`.

Форматирование денег на фронте обычно `` `${n} ₽` `` или `toLocaleString()`. Общей `formatPrice` нет.

---

## Картинки

`next/image` в проекте **не используется**. В `next.config.ts` нет `images.remotePatterns`. Везде `<img src={url}>` или `ImageWithFallback`.

Плюс: не нужно бегать с доменами. Минус: нет авто-ресайза и lazy от Next. Большие фото из медиатеки едут как есть.

Загрузка файлов: админ → `POST /api/admin/media` → диск `public/uploads/media/...` → в блюдо вставляется публичный путь. Nginx отдаёт это как статику.

---

## Иконки приложения / PWA-файлы

Не библиотека, но «фронтовые артефакты»:

- `public/site.webmanifest`
- `public/sw.js`
- `public/android-chrome-192x192.png`, `512x512`, maskable
- `public/apple-touch-icon.png` (120×120, прописан в metadata layout)
- `public/favicon.ico`

Меняешь цвет бренда — не забудь `theme_color` в манифесте.
