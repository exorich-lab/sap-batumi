# Сап Батуми — аренда сап-бордов

SvelteKit 5 + Tailwind CSS 4. Сайт аренды SUP в Батуми (Грузия) с SEO под русские запросы: *сап, сап борд, аренда сапов, сапы батуми, где сап, сколько сап, жилет на сапах*.

## Live

- **Production:** https://sap-batumi.vercel.app  
- **GitHub:** https://github.com/exorich-lab/sap-batumi

## Страницы

| URL | Назначение |
|-----|------------|
| `/` | Главная + FAQ |
| `/arenda` | Каталог сап-бордов |
| `/ceny` | Цены |
| `/gde` | Где кататься |
| `/kak-katatsya` | Гайд для новичков |
| `/bron` | Бронь → WhatsApp |

## Локально

```bash
npm install
npm run dev
```

## Деплой

```bash
npm run build   # @sveltejs/adapter-vercel
vercel --prod   # после vercel login
```

## Контакты (заглушки)

В `src/lib/data.ts` замените телефон, WhatsApp, email и адрес на реальные.
