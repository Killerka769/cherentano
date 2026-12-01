# 6. Гайд по частым задачам

Инструкции заточены под **текущую** архитектуру. Не под «как правильно в 2026», а под то, как уже сделано в этом репозитории.

---

## Как добавить новую публичную страницу (с навигацией)

Сайдбара в проекте нет. «Навигация» = ссылки в шапке + те же ссылки в бургере + при желании футер.

1. Создай папку и страницу:

```
app/new-page/page.tsx
app/new-page/page.module.scss
```

Если нужны SEO-title — добавь `app/new-page/layout.tsx` по образцу `app/contacts/layout.tsx` (только `metadata`).

2. Стили: в scss `@use '../styles/variables' as *;` и `@use '../styles/mixins' as *;`. Обёртка `@include container`.

3. Впиши ссылку в **два** места шапки:

- массив `baseNavLinks` в `app/components/layout/Header/Header.tsx`
- MobileMenu ссылки берёт из Header (`navLinks={navLinks}`), отдельно дублировать не надо

4. Если страница должна быть в подвале — массив в `app/components/layout/Footer/Footer.tsx` (колонки «Меню» / «Информация»).

5. Нужен логин? Добавь путь в `PROTECTED_PAGES` в `middleware.ts`. Иначе её откроют без cookie.

6. Нужно спрятать от Google? Либо `robots: { index: false }` в layout страницы (как у профиля), либо строка в `app/robots.ts`.

7. Чтобы попала в sitemap — массив `staticPages` в `app/sitemap.ts`.

Корневой Header/Footer уже вокруг: новый `page.tsx` рендерится внутри `<main>`.

**Админская страница** — другой ритуал:

1. `app/admin/что-то/page.tsx` с `'use client'`.
2. В начале `useAuth()` + редирект, если `user.role !== 'ADMIN'` (копия с `app/admin/dishes/page.tsx`).
3. Кнопку на дашборд: блок `quickActions` в `app/admin/page.tsx`.
4. API клади в `app/api/admin/...` и не забудь, что middleware уже пускает туда только админа, но **внутри роута всё равно вызывай `getCurrentUser()` и проверяй роль** — как в существующих файлах.

---

## Как добавить поле в существующую форму

Разберём на чекауте. Для логина/админки шаги те же, меняются только имена.

### 1. UI

В `app/checkout/page.tsx` в интерфейс `FormData` добавь поле, в `useState` — начальное значение, в JSX — `<input>` / `<select>` по соседству с остальными, `onChange` через уже существующий `updateField('имя', value)`.

Стили — в `app/checkout/page.module.scss`. Скопируй класс соседнего поля (`styles.input` или как он там назван), не выдумывай новый дизайн, пока не нужно.

### 2. Валидация

Схемы нет. В `handleSubmit` перед `fetch` добавь:

```ts
if (!formData.новоеПоле) {
  toast.error('Заполните …');
  return;
}
```

Для регистрации правила пароля живут в самой странице (`validatePassword`). Сервер регистрацию этим правилам **не повторяет** — если нужна настоящая защита, дублируй проверку в `app/api/auth/register/route.ts`.

### 3. Отправка

Собери поле в JSON, который уже уходит:

```ts
const orderData = {
  // ...
  новоеПоле: formData.новоеПоле,
};
await fetch('/api/orders', { method: 'POST', body: JSON.stringify(orderData) });
```

### 4. Бэкенд

Открой `app/api/orders/route.ts`, вытащи поле из `body`, реши:

- это колонка в Prisma? Тогда `prisma/schema.prisma` + миграция (`npm run db:migrate`), потом запиши в `tx.order.create({ data: { ... } })`;
- или это просто текст в `comment` / JSON `paymentData` — тогда миграция не нужна.

Фронт может прислать что угодно. Цены блюд и скидку сервер и так пересчитывает сам — новое поле с суммой лучше не доверять клиенту.

### 5. Письмо менеджеру

Если поле должно прийти на почту — `lib/email.ts`, интерфейс `OrderData` и шаблон text/html.

---

## Как создать модальное окно

Готового `<Modal>` нет. Копируй паттерн с чекаута или админки блюд.

Состояние:

```ts
const [open, setOpen] = useState(false);
```

Разметка (внутри той же страницы):

```tsx
{open && (
  <div className={styles.modalOverlay} onClick={() => setOpen(false)}>
    <div className={styles.modal} onClick={e => e.stopPropagation()}>
      <button type="button" onClick={() => setOpen(false)}>×</button>
      {/* содержимое */}
    </div>
  </div>
)}
```

В `page.module.scss`:

```scss
.modalOverlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000; // не выше 9990 — это PWA и cookie
  @include flex-center;
}
.modal {
  background: $bg-white;
  border-radius: 16px;
  padding: 24px;
  max-width: 480px;
  width: calc(100% - 32px);
}
```

На мобильном меню при открытии ещё лочат скролл body. Для короткой модалки обычно хватает оверлея. Если страница под ней длинная и «просвечивает» скроллом — повтори трюк из `MobileMenu.tsx` и не забудь cleanup.

---

## Как показать уведомление

```ts
import toast from 'react-hot-toast';

toast.success('Сохранено');
toast.error('Не удалось сохранить');
```

Кастомный вид:

```ts
toast.error(
  (t) => (
    <div>
      <b>Заголовок</b>
      <p>Текст</p>
    </div>
  ),
  { duration: 6000 }
);
```

Не подключай вторую библиотеку тостов. `Toaster` уже в корневом layout.

---

## Как добавить блюдо «в корзину» с новой страницы

```tsx
'use client';
import { useCart } from '@/app/contexts/CartContext';

const { addToCart } = useCart();

addToCart({
  id: dish.id,          // id из таблицы Dish, число
  name: dish.name,
  price: dish.price,    // для отображения; на кассе всё равно возьмут из БД
  imageUrl: dish.imageUrl || undefined,
  menuType: dish.menuType,
}, 1);
```

Счётчик в шапке обновится сам (тот же Context). Не пиши в `localStorage` руками — затрёшь формат.

---

## Как добавить пункт в админ-дашборд

Файл `app/admin/page.tsx`, блок `styles.actionsGrid`. Скопируй `<Link href="/admin/..." className={styles.actionBtn}>`. Иконка из `lucide-react` — импорт сверху того же файла.

Отдельный layout-меню у админки нет: с глубокой страницы назад пользователь жмёт ссылки внутри страницы или руками `/admin`. Если страница «потерянная», без кнопки на дашборде до неё не доберутся.

---

## Как поменять телефон / адрес / часы, которые видит гость

Часть данных уже из БД: `Footer` и `WorkingHours` читают `GET /api/settings`. Это правится в `/admin/settings`.

Но часть **захардкожена во фронте** и админка их не сменит:

- телефоны в `Header.tsx` (`+7 (988) 291-32-93` и `+7 (988) 293-89-07`)
- первый телефон в Footer (`+79882913293`)
- телефон оплаты заказа `79034816223` в `app/checkout/page.tsx`
- телефон оплаты брони `PAYMENT_PHONE` в `app/booking/page.tsx`
- JSON-LD на главной (`app/page.tsx`)
- Instagram-хендл `@celentano_meat_restaurant_` в Footer
- email запасной `info@cherentano.ru` vs домен `chelentano05.ru`

Меняешь реквизиты — grep по номеру, не только админка.
