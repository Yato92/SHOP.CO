# SHOP.CO — E-Commerce Frontend Template

Техническая документация главной страницы интернет-магазина одежды **SHOP.CO**, реализованной на нативном стеке (**HTML5 / CSS3 / Vanilla JS**) с акцентом на **модульную архитектуру** и **доступность (Accessibility)**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## 📊 Lighthouse Audit (Desktop)

| Category           | Score  | Метрики / Примечания                                 |
| :----------------- | :----: | :--------------------------------------------------- |
| **Performance**    | **96** | FCP `0.9 s` · LCP `1.1 s` · TBT `0 ms` · CLS `0.002` |
| **Accessibility**  | **96** | Семантика, контраст, клавиатурная навигация, ARIA    |
| **Best Practices** | **92** | HTTPS, отсутствие устаревших API, чистый JS          |
| **SEO**            | **91** | Meta-теги, иерархия заголовков, адаптивность         |

---

## 🧩 Модульность и архитектура

Проект разделён на изолированные модули: **CSS** организован по принципу _Base + Blocks_, а **JavaScript** — по функциональным фичам.

### 📁 Структура проекта

```text
E-commerce Website Template/
├── css/
│   ├── base/                    # Базовый слой (фундамент)
│   │   ├── fonts.css            # Подключение шрифтов
│   │   ├── globals.css          # Глобальные стили и сбросы
│   │   ├── normalize.css        # Кроссбраузерная нормализация
│   │   └── vars.css             # CSS-переменные (цвета, отступы, шрифты)
│   ├── blocks/                  # Компонентный слой (BEM-блоки)
│   │   ├── aside-logos.css      # Лента брендов
│   │   ├── aside-promo.css      # Верхний промо-бар
│   │   ├── basket.css           # Корзина / выдвижная панель
│   │   ├── best-sellers.css     # Секция «Лидеры продаж»
│   │   ├── burger.css           # Бургер-кнопка
│   │   ├── button-white.css     # Белая кнопка-модификатор
│   │   ├── button.css           # Базовые стили кнопок
│   │   ├── card.css             # Карточка товара
│   │   ├── footer.css           # Футер
│   │   ├── header.css           # Шапка сайта
│   │   ├── hero.css             # Hero-секция
│   │   ├── menu-hidden.css      # Скрытое мобильное меню
│   │   ├── menu.css             # Основное меню
│   │   ├── new-collections.css  # «Новые поступления»
│   │   ├── own-style.css        # «Выбери свой стиль»
│   │   ├── registration-form.css# Модальное окно регистрации
│   │   ├── reviews.css          # Отзывы
│   │   └── subscription.css     # Подписка на рассылку
│   └── index.css                # Точка входа: импорт base + blocks
├── fonts/                       # Локальные шрифты
├── icons/                       # SVG-иконки
├── image/                       # Изображения товаров и баннеров
├── js/
│   ├── addContent/              # Модуль динамического рендера контента
│   │   ├── addBestsellersContent.js
│   │   └── addContent.js
│   ├── registration-form/       # Модуль формы регистрации
│   │   ├── registration-form-*.js
│   │   └── registration-form.js
│   ├── basket.js                # Логика корзины
│   ├── burger.js                # Бургер-меню
│   ├── close-aside.js           # Закрытие боковых панелей
│   ├── hidden-menu.js           # Скрытое меню
│   ├── reviews-slider.js        # Слайдер отзывов
│   └── index.js                 # Точка входа JS (инициализация модулей)
└── index.html                   # Семантическая разметка страницы
```
