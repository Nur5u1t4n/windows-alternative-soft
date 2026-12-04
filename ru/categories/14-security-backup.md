# Безопасность, шифрование и резервное копирование

| Проект | Официальные источники | Лицензия / модель | Примечания |
|---|---|---|---|
| KeePassXC | [Сайт](https://keepassxc.org/) · [GitHub](https://github.com/keepassxreboot/keepassxc) | GPL-2.0 / GPL-3.0 и сторонние лицензии | Локальная база паролей, TOTP, вложения и интеграции. |
| Bitwarden | [Сайт](https://bitwarden.com/) · [GitHub](https://github.com/bitwarden/clients) | Клиент — GPL-3.0; сервер и другие компоненты имеют отдельные условия | Менеджер паролей с облачным и самостоятельным размещением. |
| VeraCrypt | [Сайт](https://veracrypt.fr/) · [GitHub](https://github.com/veracrypt/VeraCrypt) | Apache-2.0 плюс TrueCrypt License 3.0 | Шифрование дисков и контейнеров; лицензия состоит из нескольких частей. |
| Sandboxie-Plus | [Сайт](https://sandboxie-plus.com/) · [GitHub](https://github.com/sandboxie-plus/Sandboxie) | GPL-3.0 | Изоляция приложений/песочница; не заменяет полноценную границу безопасности. |
| Cryptomator | [Сайт](https://cryptomator.org/) · [GitHub](https://github.com/cryptomator/cryptomator) | GPLv3; для некоторых сценариев также существуют коммерческие условия лицензирования | Клиентское шифрование файлов, синхронизируемых с облаком. |
| Kopia | [Сайт](https://kopia.io/) · [GitHub](https://github.com/kopia/kopia) | Apache-2.0 | Зашифрованные резервные копии с дедупликацией в локальное и удалённое хранилище. |
| restic | [Сайт](https://restic.net/) · [GitHub](https://github.com/restic/restic) | BSD-2-Clause | CLI для зашифрованного резервного копирования с дедупликацией. |
| Duplicati | [Сайт](https://duplicati.com/) · [GitHub](https://github.com/duplicati/duplicati) | LGPL-2.1+ | Клиент резервного копирования с GUI и поддержкой разных хранилищ. |
| FreeFileSync | [Сайт](https://freefilesync.org/) | GPL-3.0; могут действовать отдельные условия для Donation Edition | Синхронизация файлов и папок. |
| BleachBit | [Сайт](https://www.bleachbit.org/) · [GitHub](https://github.com/bleachbit/bleachbit) | GPL-3.0 | Очистка временных файлов и следов активности; внимательно проверяйте каждое действие очистки. |

## Практические рекомендации

- Менеджер паролей — не система резервного копирования. Храните коды восстановления и резервные копии базы в безопасном месте.
- Проверяйте восстановление данных: успешное выполнение задания резервного копирования ещё не доказывает, что файлы можно восстановить.
- До шифрования важных данных разберитесь с восстановлением ключей.
- Утилиты очистки могут удалять полезный кэш или состояние приложений. Перед удалением проверяйте выбранные пункты.
