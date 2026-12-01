# 2. Система стилей и дизайн-система

Коротко: **это не Tailwind и не shadcn**. Стили — SCSS + CSS Modules. Общие цвета лежат в одном файле переменных. Кнопки и инпуты **не** собраны в общий компонент, поэтому «поменять все кнопки разом» одним классом не получится.

---

## Как это сложено

1. Токены: `app/styles/_variables.scss`
2. Миксины: `app/styles/_mixins.scss`
3. Глобальный слой: `app/globals.scss` (подключается один раз в `app/layout.tsx`)
4. Почти у каждой страницы/компонента свой `Имя.module.scss` рядом с `.tsx`

Типичный импорт в модуле страницы:

```scss
@use '../styles/variables' as *;
@use '../styles/mixins' as *;

.container {
  @include container;
  color: $text-dark;
}
```

Глубина `../` зависит от папки:

- `app/checkout/page.module.scss` → `../styles/variables`
- `app/components/layout/Header/Header.module.scss` → `../../../styles/variables`

В `.tsx` всегда:

```tsx
import styles from './page.module.scss';
// ...
<div className={styles.container}>
```

Класс из модуля хешируется (`container_x7k2`). Глобальные классы из `globals.scss` (`.container`, `.ripple`, `.hide-scrollbar`) пишутся обычной строкой: `className="container"`.

---

## Палитра и токены

Файл `app/styles/_variables.scss`:

| Переменная | Значение | Смысл |
|------------|----------|--------|
| `$primary` | `#c4492c` | Терракота, основной акцент |
| `$primary-dark` | `#a0381f` | Hover/pressed |
| `$secondary` | `#f4a261` | Песочный акцент |
| `$bg-light` | `#fefaf5` | Фон `body` |
| `$bg-white` | `#ffffff` | Карточки |
| `$text-dark` | `#2c1810` | Основной текст |
| `$text-gray` | `#5c4033` | Вторичный текст |
| `$border-light` | `#ffe0c4` | Рамки |
| `$success` | `#2e7d32` | Успех |
| `$error` | `#c62828` | Ошибки |

Тени: `$shadow-sm`, `$shadow-md`, `$shadow-lg`.  
Анимации: `$transition-fast` (0.2s), `$transition-base` (0.3s).

**Шкалы отступов нет.** Везде голые `padding: 16px`, `gap: 12px` и т.п.

Брейкпоинты в переменных: `$mobile: 375px`, `$tablet: 768px`, `$desktop: 1024px`, `$wide: 1280px`.

Миксины `@include mobile/tablet/desktop` в `_mixins.scss` **нигде не используются**. В модулях пишут руками:

```scss
@media (max-width: 768px) { ... }
@media (max-width: 480px) { ... }
@media (max-width: 900px) { ... } // шапка прячет телефоны
```

Реально в проекте мелькают 480, 600, 767, 768, 900, 1024, 1280.

---

## Шрифт

- `app/layout.tsx`: `Inter({ subsets: ['cyrillic', 'latin'] })` на `<body>`.
- `app/globals.scss` ещё раз задаёт `font-family: 'Inter', -apple-system, …` на `body`.

Исключения:

- Реквизиты перевода (чекаут, бронь) — `Courier New` (как «текст для копирования»).
- Блок отзывов на главной — `serif` в `Reviews.module.scss`.

Тёмной темы нет. `prefers-color-scheme` не используется. Один раз `data-theme` мелькает в админке блога — только для стрелки `<select>`.

---

## Как безопасно поменять бренд

### Основной цвет сайта

1. Поменяй `$primary` и `$primary-dark` в `app/styles/_variables.scss`. Это покрасит всё, что реально использует `$primary`.
2. Тем же hex обнови места **вне SCSS**, иначе PWA и вкладка останутся старыми:
   - `app/layout.tsx` → `viewport.themeColor`
   - `public/site.webmanifest` → `theme_color`
3. После этого **пройдись поиском по `#c4492c`**. Цвет много раз захардкожен (Footer сердечко, письма в `lib/email.ts`, JSON-LD не трогает цвет, но инлайн-стили в тостах чекаута — да). Если поменять только переменную, часть кнопок/иконок останется терракотовой.

### Шрифт

1. В `app/layout.tsx` замени `Inter` на другой шрифт из `next/font/google` (нужна кириллица).
2. В `app/globals.scss` поправь `body { font-family: ... }` на то же семейство.
3. Реквизиты (`Courier New`) не трогай, если не хочешь сломать «текст для банка».

### Кнопки

Общего класса `.btn` в живых страницах нет (он есть только в мёртвом `app/components/ui/Botton/Button.module.scss`, и даже там `@use` указывает не туда).

Живые кнопки — локальные классы вроде `styles.submitBtn`, `styles.paymentCompleteBtn`, `styles.actionBtn`. Менять «все кнопки» = искать по модулям `background: $primary` и инлайн `background: '#c4492c'`.

Практичный путь:

1. Сначала `$primary` в переменных.
2. Потом grep `background: $primary` и `background: #c4492c`.
3. Не трогай кнопки статусов заказов в админке/менеджере — там своя палитра Material (`#4caf50`, `#ff9800`…), это не бренд, а легенда статусов.

### Инпуты

Общего Input-компонента нет. Поля формы стилизуются в `page.module.scss` каждой страницы (`app/login/page.module.scss`, `app/checkout/page.module.scss`, админские модалки).

Телефон — исключение: обёртка `.phone-input-wrapper` в `app/globals.scss` действует на `PhoneInput` везде.

Чтобы скруглить/перекрасить все инпуты, придётся либо завести глобальный класс и постепенно навешивать его, либо править модуль за модулем. Быстрого тумблера нет.

---

## CSS-переменные, которых нет

В модулях блюд, рецептов, скидок встречаются `var(--card-bg)`, `var(--text-primary)`, `var(--bg-primary)` и т.д. **Нигде в проекте они не объявлены** (нет `:root { --card-bg: ... }`). Браузер просто игнорирует свойство. Куски, которые завязаны только на эти `var()`, могут выглядеть «без фона». Если правишь карточку блюда и цвет не применяется — проверь, не `var(--...)` ли там вместо `$bg-white`.

---

## Слои (z-index) — не ломай порядок

| z-index | Кто | Файл |
|--------|-----|------|
| 100 | Липкая шапка | `app/components/layout/Header/Header.module.scss` |
| 998 | Затемнение под мобильным меню | `MobileMenu.module.scss` |
| 999 | Само меню, RegistrationBanner | `MobileMenu`, `RegistrationBanner` |
| 1000 | Почти все модалки (чекаут, админка, отзывы, галерея столов) | много `page.module.scss` |
| 2000 | Оверлей повышения уровня | `LevelProgress.module.scss` |
| 9990 | Баннер «Установить приложение» | `InstallBanner.module.scss` |
| 9999 | Cookie-баннер и частицы корзины | `CookieBanner.module.scss`, `Particles.module.scss` |

Тосты `react-hot-toast` тоже снизу справа, рядом с InstallBanner. Cookie-бар на всю ширину низа. Если добавишь ещё один `position: fixed` снизу — они поедут друг на друга.

Новая модалка: копируй паттерн `z-index: 1000` + оверлей на весь экран. Не ставь 9999, закроешь cookie и PWA.

---

## Костыли вёрстки, о которых нужно знать

**`!important`** (не полный список строк, но все файлы):

- `app/checkout/page.module.scss` — несколько штук на промо-блоки и модалку
- `app/components/layout/Header/Header.module.scss` — `.desktopOnly { display: none !important }` на узком экране
- `app/contacts/page.module.scss` — соцкнопки
- `app/manager/orders/page.module.scss`, `app/admin/dishes/page.module.scss`
- `app/components/cart/DiscountInput/DiscountInput.module.scss`
- `app/profile/favorites/page.module.scss`
- `app/recipes/[slug]/page.module.scss`

Если адаптив «не слушается» — сначала ищи `!important` в этом модуле.

**Высота экрана.** Везде `100vh` и `calc(100vh - 200px)` / `calc(100vh - 70px)`. `100dvh` нет. На iPhone Safari нижняя панель обрежет Hero и мобильное меню (`height: 100vh` в `MobileMenu.module.scss`).

**Фиксированная шапка** `position: sticky; top: 0; z-index: 100`. Контент начинается сразу под ней. Отступ `calc(100vh - 70px)` на главной завязан на высоту шапки «примерно 70px» — если шапку сделаешь выше, появится дырка или наезд.

**Скролл-лок меню.** `MobileMenu.tsx` при открытии:

```ts
document.body.style.overflow = 'hidden';
document.body.style.position = 'fixed';
document.body.style.width = '100%';
```

Если меню закрылось с ошибкой, страница может «залипнуть» и не скроллиться. Cleanup в `useEffect` это снимает, не удаляй его.

**Хардкод hex.** В маркетинговых блоках (Hero `#0a0a0a`, CoffeePromo `#8B4513`, статусы заказов Material Design) цвета не из `$variables`. Смена `$primary` их не заденет — это нормально для статусов, неприятно для Hero.

**Кнопка `Botton`.** Папка с опечаткой, `@use '../../styles/variables'` указывает на несуществующий `app/components/styles/`. Компонент рендерит глобальные классы `btn btn-primary`, которых в `globals.scss` нет. Не подключай его, пока не починишь путь и не начнёшь использовать `styles.button`.

---

## Анимации

- Глобальные: `.fadeInUp`, `.pulse`, `@keyframes floatUp` в `globals.scss` (частицы корзины).
- Framer Motion только в: `PageTransition`, `Hero`, `Reviews`, `BlogPreview`, `RestaurantGallery`.
- Конфетти: `canvas-confetti` на чекауте после заказа и в `LevelProgress` при апе уровня.

Если страница «дёргается» при переходе — это `PageTransition`. Его можно выкинуть из `app/layout.tsx`, заменив на `{children}`.
