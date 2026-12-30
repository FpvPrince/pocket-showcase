<p align="center"><img src="assets/axiom-rite.svg" width="100%" alt="AXIOM RITE / Pocket"></p>

<p align="center">
  <a href="#ru">Русский</a> · <a href="#en">English</a> &nbsp; | &nbsp; <a href="#screens">Скриншоты / Screenshots</a> · <a href="https://github.com/FpvPrince">ISHARADJA</a>
</p>

[Pocket на сайте AXIOM RITE](https://datadiver-ru.github.io/pocket.html) · [Pocket in English](https://datadiver-ru.github.io/en/pocket.html)

<a id="ru"></a>

## Сколько можно потратить сегодня?

Pocket учитывает аренду, связь и другие счета до следующей зарплаты. Оставшиеся деньги он делит на дни до неё. Вы оба видите один дневной лимит, каждый на своём телефоне.

Например, на двоих осталось 18 000 ₽ на 10 дней. Если за это время нужно оплатить счета на 6 000 ₽, на сегодня у вас **1 200 ₽**.

> Это витрина проекта. Исходный код закрыт. Имена и суммы на скриншотах вымышленные.

<a id="screens"></a>

## Как выглядит

| Сегодня | Календарь | Итоги месяца |
|:---:|:---:|:---:|
| <img src="screenshots/today.webp" width="250" alt="Лимит на день и запись траты"> | <img src="screenshots/calendar.webp" width="250" alt="Траты по дням в календаре"> | <img src="screenshots/month.webp" width="250" alt="Итоги месяца и достижения"> |

| План | Покупки | Подарки |
|:---:|:---:|:---:|
| <img src="screenshots/plan.webp" width="250" alt="Зарплаты и обязательные счета"> | <img src="screenshots/shopping.webp" width="250" alt="Общий список покупок"> | <img src="screenshots/gifts.webp" width="250" alt="Список желаний для подарков"> |

**Фон меняется в течение дня**

| Утро | Вечер | Ночь |
|:---:|:---:|:---:|
| <img src="screenshots/morning.webp" width="250" alt="Экран «Сегодня» утром"> | <img src="screenshots/evening.webp" width="250" alt="Экран «Сегодня» на закате"> | <img src="screenshots/night.webp" width="250" alt="Экран «Сегодня» ночью, с луной и звёздами"> |

**Лимит можно проверить**

<img src="screenshots/why.webp" width="250" alt="Окно с расчётом лимита по шагам">

**На широком экране**

<img src="screenshots/tablet.webp" width="780" alt="Календарь и итоги месяца на широком экране">

## Что умеет

**Сегодня**
- Лимит на день с учётом будущих счетов и даты зарплаты.
- Кнопка «Как посчитано?» показывает весь расчёт на ваших суммах.
- Чтобы записать трату, впишите сумму и нажмите категорию. Ошибку можно сразу отменить.
- Личную часть общего чека можно не считать в бюджет.
- Крупная покупка не съедает лимит одного дня, а делится на все дни до зарплаты.
- Остаток дня в полночь сам уходит в копилку (80%) и на развлечения (20%).
- Расчёт на случай, если зарплата задержится.

**Календарь**
- Можно посмотреть расходы по дням и добавить забытую трату задним числом.
- Итоги месяца, сравнение с прошлым месяцем и достижения.

**План**
- Зарплаты с постоянной или каждый раз разной суммой.
- Повторяющиеся счета, разовые доходы, цели и копилка.

**Списки**
- Общий список покупок: отметили купленное, записали сумму чека - трата уже в бюджете.
- Список желаний для подарков с ценами, картинками и фильтрами.
- Скрытая копилка на подарок: видна только тому, кто дарит, и не покидает его телефон.

**Подсказки**
- Кнопка «?» объясняет, как пользоваться открытым разделом.

**Telegram-бот**
- Траты, доходы и покупки обычным сообщением: «12 кофе», «+2350», «купить молоко».
- Утром напоминает о счетах и зарплате, вечером - записать траты.
- Присылает итоги недели и месяца.

## Как устроено

- Веб-приложение, которое ставится на экран телефона и работает без интернета.
- Записи с двух телефонов объединяются, когда появляется связь.
- Сервер и база работают в облаке, поэтому бот отвечает круглосуточно.
- Пейзаж на фоне нарисован кодом: свой для утра, дня, вечера и ночи. Блики на стеклянных карточках идут от солнца или луны.
- Все суммы считаются в копейках целыми числами, без ошибок округления.

**Технологии:** JavaScript, HTML и CSS без фреймворков, PWA, Cloudflare Workers, Cloudflare D1, Telegram Bot API.

---

<a id="en"></a>

## How much can we spend today?

Pocket sets aside money for bills due before payday and divides the rest by the number of days left. Both partners see the same daily limit on their own phones.

For example, if you have ₽18,000 for 10 days and ₽6,000 in bills coming up, you can spend **₽1,200 today**.

[View screenshots](#screens) · All names and amounts shown are fictional.

| Feature | How it works |
| --- | --- |
| Today | Enter an amount and tap a category, see exactly how the limit was calculated, exclude personal expenses from a shared receipt or spread a large purchase over the days until payday. |
| Savings | At midnight, 80% of the unused daily allowance goes to savings and 20% to fun money. |
| Calendar and planning | Review monthly totals, add missed expenses and plan for recurring bills, variable pay or a late paycheck. |
| Shopping and gifts | Record a grocery receipt from your shared list. A surprise gift fund stays on the giver’s phone. |
| Telegram | Log expenses and income, add shopping items, get reminders and read weekly and monthly summaries. |

The background landscape is generated in code and changes from morning to night. Light on the glass cards follows the sun or moon.

The installable web app works offline and syncs both phones when they reconnect. Pocket uses vanilla JavaScript, HTML and CSS, Cloudflare Workers, D1 and the Telegram Bot API. It stores amounts as whole kopecks.

## Права / Rights

Исходный код не публикуется. Все права на приложение, тексты и изображения защищены.

This repository is a showcase. The source code is private. All rights to the app, text and images are reserved.

---

<p align="center"><a href="https://github.com/FpvPrince">ISHARADJA</a> &nbsp; / &nbsp; <a href="https://datadiver-ru.github.io/">AXIOM RITE</a> &nbsp; / &nbsp; <a href="mailto:isharadja69@gmail.com">isharadja69@gmail.com</a></p>
