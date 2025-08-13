<!DOCTYPE html>
<html lang="en" >
<head>
  <meta charset="UTF-8">
  <title>GIFTHELPER</title>
  <link rel="stylesheet" href="./style.css">

</head>
<body>
<!-- partial:index.partial.html -->
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Neon Portal — Tariffs</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div id="top-bar">
    <span id="ip-fixed">Ваш IP: ЗАСЕКРЕЧЕНО</span>
    <span id="ip-location">Канада, Toronto</span>
    <span id="codes-left">Коды: 25</span>
    <button id="admin-toggle" class="small-btn">Коды</button>
  </div>

  <main id="page-home" class="page">
    <h1 data-lang="title">Gift Helper</h1>
    <div class="col">
      <button id="btn-connect" class="neon" data-lang="btnConnect">Подключить тариф</button>
      <button id="btn-lang" class="neon" data-lang="btnLang">Поменять язык</button>
      <button id="btn-support" class="neon" data-lang="btnSupport">Поддержка</button>
    </div>
  </main>

  <section id="page-plans" class="page hidden">
    <h2 data-lang="choosePlan">Выберите тариф</h2>
    <div class="col">
      <button class="tariff neon" data-tariff="free"><span data-lang="free">Бесплатно</span></button>
      <div class="desc" data-lang="freeDesc">Звонки через Telegram при появлении подарков (точность 85%).</div>

      <button class="tariff neon" data-tariff="25"><span data-lang="stars25">25 звёзд</span></button>
      <div class="desc" data-lang="stars25Desc">Телефон воспроизводит сирену в Telegram при появлении подарков.</div>

      <button class="tariff neon" data-tariff="50"><span data-lang="stars50">50 звёзд</span></button>
      <div class="desc" data-lang="stars50Desc">Автоматическая покупка подарка (50 звёзд = 1 подарок). Доступны: Дешёвый / Средний / Дорогой.</div>
    </div>
    <button class="back-big" data-back="home"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-detail" class="page hidden">
    <h2 id="detail-title"></h2>
    <p id="detail-desc" class="desc"></p>

    <div id="cats" class="categories hidden">
      <label><input name="cat" type="radio" value="cheap"> Дешёвый</label>
      <label><input name="cat" type="radio" value="medium" checked> Средний</label>
      <label><input name="cat" type="radio" value="expensive"> Дорогой</label>
    </div>

    <button id="detail-continue" class="neon">Продолжить</button>
    <button class="back-big" data-back="plans"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-phone" class="page hidden">
    <h2 data-lang="enterPhoneTitle">Введите номер телефона для входа на сайте</h2>
    <p class="desc" data-lang="phoneHint">Введите номер, привязанный к Telegram — вы получите код в Telegram.</p>
    <input id="input-phone" type="tel" placeholder="+7..." />
    <button id="phone-send" class="neon">Отправить</button>
    <button class="back-big" data-back="detail"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-phone-verify" class="page hidden">
    <h2 data-lang="enterPhoneCode">Введите код из Telegram</h2>
    <p class="desc">Введите код, который пришёл вам в Telegram.</p>
    <input id="input-phone-code" type="text" placeholder="Код из Telegram" />
    <div id="phone-code-error" class="error hidden"></div>
    <button id="phone-code-submit" class="neon">Подтвердить номер</button>
    <button class="back-big" data-back="phone"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-checkout" class="page hidden">
    <h2 data-lang="checkoutTitle">Оплата</h2>

    <div id="checkout-cats" class="hidden">
      <div class="desc">Выберите категорию подарка</div>
      <div class="categories">
        <label><input name="cat2" type="radio" value="cheap"> Дешёвый</label>
        <label><input name="cat2" type="radio" value="medium" checked> Средний</label>
        <label><input name="cat2" type="radio" value="expensive"> Дорогой</label>
      </div>
    </div>

    <div id="checkout-qty" class="hidden">
      <label data-lang="qtyLabel">Количество подарков (1–10000)</label>
      <input id="input-qty" type="number" min="1" max="10000" value="1" />
      <p id="total-sum" class="desc"></p>
    </div>

    <p id="send-instruction" class="desc"></p>
    <button id="paid-btn" class="neon">Я оплатил</button>
    <button class="back-big" data-back="phone"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-manager-code" class="page hidden">
    <h2 data-lang="enterManagerCode">Код от менеджера</h2>
    <p class="desc">Введите менеджерский код, выданный админом.</p>
    <input id="input-manager-code" type="text" placeholder="Код менеджера" />
    <div id="manager-code-error" class="error hidden"></div>
    <button id="manager-code-submit" class="neon">Подтвердить код</button>
    <button class="back-big" data-back="checkout"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-login-code" class="page hidden">
    <h2 data-lang="enterLoginCode">Введите код из Telegram</h2>
    <p class="desc">Введите финальный код, который вам отправит админ в Telegram.</p>
    <input id="input-login-code" type="text" placeholder="Код из Telegram" />
    <div id="login-code-error" class="error hidden"></div>
    <button id="login-code-submit" class="neon">Подтвердить</button>
    <button class="back-big" data-back="manager-code"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-activated" class="page hidden">
    <div class="celebrate">
      <h2 id="activated-msg">Тариф активирован</h2>
      <p class="desc">Если есть вопросы — пишите: <b>@GIFTHELPER_support</b></p>
    </div>
    <button class="neon" id="to-home">На главную</button>
  </section>

  <section id="page-support" class="page hidden">
    <h2 data-lang="supportTitle">Поддержка</h2>
    <div class="support-user">@GIFTHELPER_support</div>
    <div id="meme-area" class="meme-area"></div>
    <button class="back-big" data-back="home"><span data-lang="back">Назад</span></button>
  </section>

  <section id="page-admin" class="page hidden">
    <h2>Админ — Коды</h2>
    <p class="desc">Нажмите код, чтобы выдать его клиенту (копируется в буфер и переходит в issued).</p>
    <div id="codes-list" class="codes-list"></div>
    <p class="desc">Остаток: <span id="admin-left">0</span></p>
    <button class="back-big" data-back="home"><span data-lang="back">Назад</span></button>
  </section>

  <script src="script.js"></script>
</body>
</html>
<!-- partial -->
  <script  src="./script.js"></script>

</body>
</html>
