⌚ WatchCharm — Luxury Men's Watches

Сучасний преміальний лендінг для бренду чоловічих годинників, реалізований за макетом WatchCharm (Premium Edition) із фокусом на витончену естетику, високу продуктивність, доступність (A11y) та бездоганну адаптивність. Проєкт демонструє професійний підхід до верстки e-commerce інтерфейсів у стилі Mobile First.

Live Demo: https://serg0372.github.io/Watch-Charm/

Repository: https://github.com/Serg0372/Watch-Charm

Figma: [WatchCharm — Luxury Men's Watches](https://www.figma.com/design/EGWkz3R5VNH5CSQDSArWMo/x-%E2%9C%85-WatchCharm--Copy-?node-id=0-1)

🎯 Ключові цілі

Mobile First: проєктування інтерфейсу, що коректно виглядає на смартфонах (320px+) з поступовим розширенням та зміною композиції для Tablet (768px) і Desktop (1280px).

Premium Typography: опрацювання шрифтових пар (Gilroy з font-display: swap) та декоративних елементів через CSS Variables.

E-commerce Logic: картки товарів каталогу, блоки зі знижками (Sale) та секція відгуків (Reviews).

Performance: оптимізація швидкості завантаження через .webp, пріоритетне завантаження LCP і мінімізацію збірки Vite.

🛠 Технологічний стек

HTML5 — семантична розмітка, модульні шаблони (src/partials/) та ARIA-мітки для навігації, мобільного меню й якірних кнопок скролу.

CSS3 — модульна архітектура (base, components, layout, sections), Flexbox і Grid, calc(), clamp(), @media та плавні анімації.

Responsive & Retina — адаптація під 320px → 768px → 1280px, srcset (1x, 2x) у форматі WebP.

Vite — миттєвий HMR та оптимізована збірка (vite build --base=./).

SVG Sprites — єдиний спрайт для іконок соцмереж та UI-елементів.

🚀 Технічні особливості

Адаптивність: підтримка брейкпоінтів Mobile (320px), Tablet (768px) та Desktop (1280px).

Інтерактивне меню: мобільна навігація з кастомним фоном, плавним виїздом (transform) і блокуванням скролу.

Sale Section: секція акційних товарів зі зміною головного зображення залежно від вибраного ракурсу.

Contact Form: форма зворотного зв'язку з полями Name, Email, Tel та Comment, підготовлена до інтеграції з бекендом.

Reviews System: адаптивна зміна кількості карток відгуків (1 → 2 → 3) залежно від ширини екрана.

Design Details: декоративні акценти через псевдоелементи ::before та ::after.

## 📁 Структура проєкту

```text
src/
├── css/
│   ├── base/          # base.css, fonts.css, reset.css, variables.css
│   ├── components/    # buttons.css, forms.css, icons.css, mobile-menu.css
│   ├── layout/        # footer.css, header.css
│   ├── sections/      # about, advertisement, catalog, contact, hero, reviews, sales
│   └── styles.css
├── img/
├── partials/          # about, advertisement, button-scroll, catalog, contact, footer, header, hero, mobile-menu, reviews, sales
└── main.js

## 📊 Результати аудиту (PageSpeed Insights)

Звіт від **29.12.2026 (21:23:16)**:

| Метрика | Мобільна версія | Десктопна версія |
| :--- | :---: | :---: |
| **Ефективність** | 100 | 100 |
| **Доступність** | 96 | 96 |
| **Оптимальні методи** | 100 | 100 |
| **Оптимізація пошукових систем** | 100 | 100 |
| **Агентний вебперегляд** | 2/2 | 2/2 |

Примітка щодо доступності (96 замість 100)

Залишкові 4 пункти пов'язані не з помилками верстки чи семантики, а з контрастністю частини текстових елементів у вихідному макеті Figma (зокрема цін, тегів і другорядних підписів у картках каталогу, секції продажів та відгуків). Кольорові рішення збережено максимально близько до дизайн-макета; за потреби підняти показник WCAG AA до 100 достатньо точково скоригувати токени кольорів або фону в CSS.

🌐 Інфраструктурні особливості

Кешування (TTL): тривалість кешування статичних ресурсів визначається інфраструктурою GitHub Pages і не змінюється на рівні вихідного коду проєкту.

