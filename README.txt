GLG Landing — полная сборка
Обновлено: 2025-08-12 14:56

Содержимое:
- index.html — главная страница (замените ссылку на Telegram-бота: YOUR_BOT_LINK)
- privacy.html — политика конфиденциальности (обновите email и реквизиты)
- terms.html — условия использования
- netlify.toml и _redirects — файлы для публикации на Netlify
- robots.txt — разрешить индексацию
- og-image.png — изображение для соцсетей (можете заменить)

Публикация на Netlify (5–10 минут):
1) netlify.com → Add new site → Deploy manually.
2) Перетащите весь архив или распакованную папку.
3) После деплоя получите адрес вида https://____.netlify.app
4) Site settings → Domain management → Add custom domain → введите свой домен.
5) Следуйте подсказкам: для www используйте CNAME на ваш *.netlify.app; для корня домена — Netlify DNS (смена NS) или ALIAS/ANAME, если поддерживается у регистратора.

Что настроить сразу:
- В index.html замените ссылку https://t.me/YOUR_BOT_LINK на реальную ссылку вашего Telegram-бота.
- Добавьте ссылку на privacy.html в форму (если нужно строго по GDPR).
- При необходимости вставьте код аналитики (Google Analytics/Яндекс.Метрика) в <head>.
