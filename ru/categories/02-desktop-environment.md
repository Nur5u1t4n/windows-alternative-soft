# Окружение рабочего стола, панели и настройка оболочки

| Проект | Официальные источники | Лицензия / модель | Примечания |
|---|---|---|---|
| YASB Reborn | [GitHub](https://github.com/amnweb/yasb) | MIT | Настраиваемая панель на Python/QML с виджетами и конфигурацией. |
| Zebar | [Сайт](https://zebar.app/) · [GitHub](https://github.com/glzr-io/zebar) | GPL-3.0 | Панели и виджеты на веб-технологиях; гибкая настройка на JavaScript/TypeScript. |
| Seelen UI | [Сайт](https://seelen.io/) · [GitHub](https://github.com/eythaann/Seelen-UI) | Требует проверки | Настройка оболочки рабочего стола и опыт, близкий к её замене. |
| Windhawk | [Сайт](https://windhawk.net/) · [GitHub](https://github.com/ramensoftware/windhawk) | GPL-3.0 | Платформа для установки пользовательских модификаций Windows; у каждого мода может быть собственная лицензия. |
| Rainmeter | [Сайт](https://www.rainmeter.net/) · [GitHub](https://github.com/rainmeter/rainmeter) | GPL-2.0 (проверить встроенные компоненты) | Виджеты и скины рабочего стола; сам по себе не заменяет панель задач. |
| TranslucentTB | [GitHub](https://github.com/TranslucentTB/TranslucentTB) | GPL-3.0 | Настройка внешнего вида панели задач. |
| Lively Wallpaper | [Сайт](https://www.rocksdanister.com/lively/) · [GitHub](https://github.com/rocksdanister/lively) | GPL-3.0 | Анимированные и интерактивные обои рабочего стола. |
| Open-Shell | [GitHub](https://github.com/Open-Shell/Open-Shell-Menu) | MIT | Классическое меню «Пуск» и улучшения Проводника. |
| ExplorerPatcher | [GitHub](https://github.com/valinet/ExplorerPatcher) | GPL-2.0 | Настройка оболочки и панели задач Windows; обновления ОС могут влиять на стабильность. |
| TrafficMonitor | [GitHub](https://github.com/zhongyang219/TrafficMonitor) | GPL-3.0 | Отображение скорости сети и системных показателей в компактной панели. |
| [Vealo – Clean Desktop](https://store.steampowered.com/app/4940750/Vealo_Clean_Desktop/) | [Страница Steam](https://store.steampowered.com/app/4940750/Vealo_Clean_Desktop/) · [Справка](https://vealo.app/help/) | Проприетарное ПО; базовая версия бесплатна, Pro — платное DLC | Комплексная настройка рабочего стола Windows 10/11: собирает значки в отдельную панель с поиском, поддерживает темы, обычные и видеообои, виджеты, эффекты, курсоры, профили, несколько мониторов и интеграцию с RGB-подсветкой. Vealo Pro приобретается один раз (на момент проверки Steam указывал $2.99), подписки нет. На странице Steam не указан публичный репозиторий исходного кода или открытая лицензия. |

## Архитектура панелей: YASB и Zebar

- **YASB** использует ориентированный на нативные технологии подход Python/QML с экосистемой виджетов и конфигурацией.
- **Zebar** построен на веб-технологиях и удобен для создания собственных виджетов на JavaScript/TypeScript.
- Нельзя заранее объявить один вариант лучшим: сравнивайте запуск, частоту обновления, всплывающие окна, качество плагинов и потребление ресурсов на одном компьютере.

## Предостережения

Инструменты настройки оболочки могут конфликтовать с обновлениями Windows и друг с другом. Вносите по одному изменению за раз и заранее предусмотрите способ восстановления.
