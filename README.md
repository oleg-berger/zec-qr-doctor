# Zlink

[Открыть Zlink](https://zec-qr-doctor.vercel.app/) · [GitHub Pages](https://zhanaliber.github.io/zec-qr-doctor/)

Zcash Build Weekend · Developer Tools & Infrastructure

**Create** создаёт платёжную ссылку и QR по адресу Sapling основной сети Zcash (zs1), сумме в ZEC и необязательному текстовому memo. **Inspect** разбирает ссылку и показывает её поля. Поддерживается один получатель и текст до 512 байт. Любой, у кого есть ссылка или QR, может прочитать memo. Приложение не отправляет деньги.

### Запуск Zlink

Откройте `index.html` в браузере. Это автономная версия с Preact в режиме совместимости с React. Исходники React, TypeScript и Vite находятся в `zlink/`. Для разработки нужны Node.js 22.12+ и npm.

```sh
cd zlink
npm install
npm run dev
```

Проверки исходников — `npm test`, `npm run lint`, `npm run build`. Для браузерных тестов запустите локальный сервер, затем в другом терминале из `zlink/` выполните `npx playwright install chromium` и `npm run e2e`. Адреса из тестов предназначены только для проверки формата. Не отправляйте на них средства.

Сборка Vite попадает в `zlink/dist/`. Изменения исходников автоматически не обновляют статическую главную страницу. Уведомления о лицензиях Zlink находятся в `zlink/THIRD_PARTY.txt`.
