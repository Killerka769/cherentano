# 3. Карта форм и работа с данными

Это самый важный раздел, если нужно починить «не отправляется» или добавить поле.

## Общие правила для всех форм

- Библиотек форм **нет**. Нет React Hook Form, нет Formik, нет Zod.
- Состояние полей — `useState` (иногда один объект `formData`, иногда куча отдельных стейтов).
- Ошибки: либо красная плашка `setError(...)` над формой (логин/регистрация), либо `toast.error(...)` из `react-hot-toast`.
- Запросы — `fetch('/api/...', { method, headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(...) })`. Cookie `token` браузер шлёт сам.
- Server Actions и tRPC не используются.
- Индикатор загрузки — локальный `loading` / `isSubmitting` / `isLoading`, обычно дизейблит кнопку.
- Успех: `toast.success`, иногда редирект `router.push(...)`, иногда модалка на той же странице. Форму после успеха часто не сбрасывают — уходят на другую страницу.

Телефон почти везде идёт через `app/components/ui/PhoneInput/PhoneInput.tsx`. Он отдаёт родителю уже маску/цифры через `onChange`. Список кодов операторов зашит в этом файле (`VALID_CODES`). Невалидный код показывает подпись под полем, но **родительский submit это не всегда читает** — на чекауте можно умудриться отправить странный номер, если не проверить длину самому.

---

## Пользовательские формы

### 1. Вход — `app/login/page.tsx`

- Поля: `loginInput` (email или телефон), `password`.
- Валидация: HTML `required`. Тип поля сам переключается: есть `@` → email.
- Отправка: не напрямую в API, а `useAuth().login(loginInput, password)` из `app/contexts/AuthContext.tsx`.
- Контекст бьёт в `POST /api/auth/login` телом `{ login, password }`.
- Успех: тост «Добро пожаловать!», `router.push('/profile')`, в cookie садится `token`.
- Ошибка: `setError(err.message)` красной плашкой. `loading` крутит кнопку.
- Rate limit: 10 запросов/мин с IP (middleware).

### 2. Регистрация — `app/register/page.tsx`

- Поля: `name`, `email`, `phone` (PhoneInput), `birthDate` (необязательно), `password`, `confirmPassword`, чекбокс `agreed`.
- Валидация пароля **только на клиенте** (`validatePassword`): ≥8 символов, заглавная, строчная, цифра, спецсимвол из набора `!@#$%^&*(),.?":{}|<>`. Сервер (`app/api/auth/register/route.ts`) проверяет лишь что email/phone/password не пустые.
- Отправка: `useAuth().register({ email, phone, password, name, birthDate })` → `POST /api/auth/register`.
- Успех: тост «Регистрация успешна! Теперь войдите», редирект `/login`. Сессии сразу нет.
- После создания юзера сервер сам выдаёт индивидуальную скидку FIRST10 (это бэкенд, не форма).
- Rate limit: 5/мин с IP.

### 3. Корзина, промокод — `app/components/cart/DiscountInput/DiscountInput.tsx`  
Используется на `app/cart/page.tsx`.

- Поля: `code`.
- При монтировании: `GET /api/discounts`, `GET /api/discounts/used`.
- Применить: `POST /api/discounts/apply` `{ code, orderTotal, items }` или по `discountId`.
- Успех: тост, колбэк `onDiscountApplied` родителю. Скидка **не пишется в БД** на этом шаге — только в стейт корзины. На чекаут уезжает query `?discountId=`.
- Ошибка: `toast.error(data.error)`.
- `isLoading` на кнопке.

Сумма на `/cart`: `getTotal() - discountAmount`. Тип меню pickup/delivery — `localStorage.selectedMenuType`. Если в корзине блюдо с `menuType: 'DELIVERY'`, а выбран ресторан — на чекаут не пустит (`toast.error` со списком блюд).

### 4. Оформление заказа — `app/checkout/page.tsx`

Самая жирная форма.

- Поля объекта `formData`: `name`, `phone`, `orderType`/`menuType`, `address`, `comment`, `paymentType` (`full` | `deposit`), флаги брони (`needBooking`, `tableId`, `bookingGuests`, `bookingTime`, `bookingEndTime`, `bookingDate`), блок благотворительности.
- Плюс чекбокс оферты `agreed`.
- Адрес: `app/components/checkout/AddressSelector/AddressSelector.tsx` — `GET/POST/DELETE /api/user/addresses`.
- Столики при брони: `GET /api/tables`.
- Если URL `?charityRequestId=` — `GET /api/charity/requests/:id`, адрес подставляется, доставка благотворительности **+500 ₽** (константа в этом файле).
- Валидация: цепочка `toast.error` (пустое имя, телефон, адрес для доставки, столик, дата, пустая корзина, нет согласия). Для самовывоза перед сабмитом ещё модалка «мы позвоним».
- Отправка: `POST /api/orders`. Тело большое (имя, телефон, тип, адрес, comment, items с id/qty, needBooking…, discountId, isCharity…).
- **Цену сервер пересчитывает из БД.** Подделать `total` в JSON бесполезно.
- `isSubmitting` блокирует кнопку.
- Успех: модалка, конфетти (`canvas-confetti`), цели Метрики `order_success` / `booking_success`. Экран реквизитов (`showPaymentDetails`) в коде есть, но основной поток сейчас — success-модалка. Кнопка «Я оплатил» **не вызывает API оплаты**, только `clearCart()` и переход в профиль.
- Ошибки 400 (блюдо недоступно) и 409 (слот кабинки занят) разбираются отдельно, с кастомным тостом.
- Rate limit на `/api/orders`: 10/мин.

Реквизиты перевода захардкожены: телефон `79034816223` в этом же файле.

### 5. Бронь стола — `app/booking/page.tsx`

- Нужен логин (middleware + `useAuth`).
- Поля: `customerName`, `customerPhone`, `customerEmail`, `date`, `time`, `endTime`, `guests`, `comment`, выбранный `tableId`, чекбокс оферты.
- Столики: `GET /api/tables`, галерея — `TableGallery`.
- Константы в файле: `BOOKING_PRICE = 1000`, `PAYMENT_PHONE = '+7 (988) 291-32-93'` (это **другой** номер, чем у заказов).
- Отправка: `POST /api/bookings`.
- Успех: экран «переведите 1000 ₽», цель `booking_success`. Письмо менеджеру шлёт сервер (`sendBookingNotification`).
- Бронь в БД создаётся со статусом `PENDING`. Оплата по телефону, без вебхука.

### 6. Отзывы — `app/reviews/page.tsx`

- Список: `GET /api/reviews`.
- Можно ли писать: `GET /api/user/can-review`, `GET /api/user/has-reviewed`.
- Создать: `POST /api/reviews` `{ text, rating }`.
- Править: `PUT /api/reviews` `{ reviewId, text, rating }`.
- Удалить: `DELETE /api/reviews?id=`.
- Тосты + перезагрузка списка. Без логина форма не показывается.

### 7. Комментарий к посту — `app/blog/[slug]/BlogPostClient.tsx`

- Поля: `commentName`, `commentEmail`, `commentText` (и `parentId` при ответе).
- `POST /api/blog/comments` `{ postId, parentId, authorName, authorEmail, content }`.
- Потом повторный `GET /api/blog/posts/:slug`.
- Модерация: `isApproved` по умолчанию false — комментарий не сразу виден публично.

Дубль `app/components/blog/CommentSection/CommentSection.tsx` не подключён. Править нужно `BlogPostClient.tsx`.

### 8. Комментарий к рецепту — `app/recipes/[slug]/page.tsx`

- `POST /api/recipes/comments`, `PUT` (свой текст), `DELETE ?id=`.
- Поля те же по смыслу: имя, email, текст.

### 9. Благотворительность, выбор приёма пищи — `app/charity/[id]/page.tsx`

- Не `<form>`, а кнопки. Стейт `selectedMeal`: `BREAKFAST | LUNCH | DINNER`.
- Корзина должна быть не пуста (читается из `localStorage`/`useCart`).
- `POST /api/charity/requests` `{ beneficiaryId, mealTime }`.
- Успех: редирект `/checkout?charityRequestId=...`.

### 10. Профиль: данные — `app/profile/edit/page.tsx`

- Поля: `name`, `email`, `phone`. Телефон залочен, если `phoneVerified`.
- Клиентская проверка email/телефона регулярками. Кулдаун 7 дней: `GET /api/user/last-update`.
- `PUT /api/user/update` `{ name, email, phone }`.
- Тост об успехе/ошибке.

### 11. Смена пароля — `app/profile/change-password/page.tsx`

- Поля: `currentPassword`, `newPassword`, `confirmPassword`.
- Те же правила пароля, что на регистрации.
- `PATCH /api/user/update` `{ currentPassword, newPassword }`.

### 12. Сохранённые корзины — `app/profile/saved-carts/page.tsx`

- Модалка с именем `cartName` (не `<form>`).
- `POST /api/saved-carts` `{ name, items, total }`.
- `DELETE /api/saved-carts?id=`.
- Загрузить сет — записывает items в `CartContext`.

### 13. Отмена своей брони — `app/profile/bookings/page.tsx`

- Кнопка, не форма. `PATCH /api/manager/bookings` `{ bookingId, status: 'CANCELLED' }`.  
  Да, клиент бьёт в **manager**-роут. На сервере должна быть проверка, что это своя бронь или роль менеджера — если будешь ужесточать API, не забудь этот экран.

### 14. Адрес на чекауте — `app/components/checkout/AddressSelector/AddressSelector.tsx`

- `GET /api/user/addresses`, `POST { address }`, `DELETE ?id=`.
- Выбранный адрес отдаёт родителю в `formData.address`.

---

## Формы менеджера

Все три страницы — `'use client'`, данные в `useEffect`, мутации кнопками.

### Заказы — `app/manager/orders/page.tsx`

- `GET /api/manager/orders`
- Смена статуса: `PATCH /api/manager/orders` `{ orderId, status, reason? }`
- Для отмены — модалка с полем `cancelReason` (сервер требует причину).
- Это **статус заказа** (NEW → CALLED → CONFIRMED → …), не `paymentStatus`.

### Брони — `app/manager/bookings/page.tsx`

- `GET /api/manager/bookings`
- `PATCH` `{ bookingId, status }` (`CONFIRMED`, `CANCELLED`, `COMPLETED`, `NO_SHOW`)

### Заявки «накорми» — `app/manager/charity/page.tsx`

- `GET /api/manager/charity/requests`
- `PATCH` `{ requestId, status, comment }`
- Поле `statusComment`.

Админские заказы `app/admin/orders/page.tsx` — тот же PATCH, плюс комментарий к статусу и кнопка экспорта `GET /api/admin/export` (скачивание xlsx, не fetch-форма).

---

## Формы админки

Паттерн почти везде одинаковый: страница грузит список, кнопка «создать» открывает модалку с `<form onSubmit>`, внутри `useState` объекта, `toast` + `confirm()` на удаление.

| Страница | API | Поля (главные) |
|----------|-----|----------------|
| `app/admin/categories/page.tsx` | `POST /api/categories`, `PUT/DELETE /api/admin/categories` | `name`, `slug` |
| `app/admin/dishes/page.tsx` | `POST/PUT/DELETE /api/admin/dishes`, dish-of-day | `name`, `description`, `price`, `categoryId`, `weight`, `imageUrl`, `menuType`, доступность |
| `app/admin/tables/page.tsx` | `/api/admin/tables` | `number`, `seats`, `name`, `purpose`, `description`, `imageUrl`, `isActive` |
| `app/admin/load-intervals/page.tsx` | `/api/admin/load-intervals` | `startTime`, `endTime`, `loadLevel`, `comment` |
| `app/admin/charity/page.tsx` | `/api/admin/charity/beneficiaries` | `name`, `description`, `address`, `phone`, `needs`, `urgency`, `imageUrl` |
| `app/admin/banners/page.tsx` | `/api/banners` | `title`, `subtitle`, `description`, `imageUrl`, `type`, ссылка, даты, `isActive` |
| `app/admin/discounts/page.tsx` | `/api/admin/discounts` | код, тип PERCENT/FIXED, лимиты, флаги first/birthday/individual; отдельная выдача юзеру |
| `app/admin/users/[id]/discounts/page.tsx` | `/api/admin/discounts` + `/api/admin/users/:id/discounts` | то же + срок |
| `app/admin/recipes/page.tsx` и `app/admin/recipes/new/page.tsx` | `/api/admin/recipes` | title, slug, excerpt, **content как HTML-строка**, image, category, время/порции/сложность, publish |
| `app/admin/recipes/categories/page.tsx` | `/api/admin/recipe-categories` | `name`, `slug`, `description` |
| `app/admin/blog/new/page.tsx` | `POST /api/admin/blog/posts` | title, slug, excerpt, content HTML, image, category, author, publish |
| `app/admin/blog/edit/[id]/page.tsx` | `PUT/DELETE /api/admin/blog/posts` | то же |

Без классического `<form>`, но с полями:

| Страница | Что сохраняет |
|----------|----------------|
| `app/admin/settings/page.tsx` | `PUT /api/settings` целиком: часы по дням, мин. сумма доставки, цена доставки, спецдни, телефон/email/адрес/соцсети |
| `app/admin/media/page.tsx` | `POST` `FormData` (файл ≤5 МБ, jpeg/png/gif/webp/svg) в `public/uploads/media/`. Создание папки JSON-ом. Удаление DELETE |
| `app/admin/weekly-menu/page.tsx` | `POST /api/weekly-menu` `{ date, dishIds }`, DELETE записи |
| `app/admin/users/page.tsx` | `PUT /api/admin/users` роль/бан, `DELETE` пользователя. Модалка бана: тип, срок, причина |
| `app/admin/reviews/page.tsx` | апрув/удаление, ответ ` /api/admin/reviews/reply` |
| `app/admin/blog/comments/page.tsx` | апрув/удаление комментариев блога |
| `app/admin/recipes/comments/page.tsx` | то же для рецептов + ответы |
| `app/admin/blog/page.tsx` | список постов, публикация, удаление |
| `app/admin/discounts/users/page.tsx` | удаление факта использования скидки |

Картинки в админских формах — это **строка URL** (`imageUrl`). Файл сначала грузят в Медиатеку, потом копируют путь вида `/uploads/media/...` в поле.

---

## Как обрабатываются три состояния (шпаргалка)

| Состояние | Как сделано |
|-----------|-------------|
| Loading | Локальный boolean, кнопка `disabled={loading}`. На списках — «Загрузка…» или Skeleton (`MenuGridSkeleton`). Глобального лоадера нет. |
| Success | `toast.success(...)`. Редирект через `useRouter`. Чекаут — модалка + confetti, без ухода сразу. |
| Server error | `const data = await res.json(); if (!res.ok) toast.error(data.error)`. На логине — `throw new Error` из контекста, ловится в `catch`. Сеть: `catch` → тост «Попробуйте позже». |

`Toaster` один на всё приложение, в `app/layout.tsx`: `<Toaster position="bottom-right" />`.
