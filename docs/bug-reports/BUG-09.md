# BUG-09. Не загружаются логотип и часть изображений

| Серьёзность | Приоритет | Окружение |
|---|---|---|
| Minor | Medium | https://with-bugs.practicesoftwaretesting.com/, Chromium 161, Linux |

## Шаги

1. Открыть главную страницу.
2. Посмотреть на логотип, значок у Search и карточку Slip Joint Pliers.

## Ожидаемый результат

Все изображения загружены.

## Фактический результат

Вместо логотипа и значка битые картинки, у Slip Joint Pliers пустое место.

## Дополнительно

`GET /broken.png` возвращает 404. Не отображается и `/assets/img/products/pliers05.jpeg`.

![Скриншот к BUG-09](img/home.png)

![Пустое место вместо фото Slip Joint Pliers](img/price.png)
