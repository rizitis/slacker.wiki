[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Installation) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.it) · **RU** · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.de)

# Установка

## Бинарный пакет

Бинарный пакет для **Slackware64-current (x86_64)** есть в репозитории **conraid**, вместе со slacker и slacker-gui:

<https://slackers.it/repository/slackware64-current>

Установите его оттуда с помощью `installpkg`. Затем включите строку `conraid` в `/etc/slacker/repos` (она там уже есть, закомментированная), и каждая новая версия slacker будет приходить с `slacker update` и `slacker upgrade-all`.

Для **aarch64** релизы на <https://forge.slackware.nl/rizitis/slacker/releases> иногда содержат бинарные пакеты.

> ПРИМЕЧАНИЕ: пакеты для aarch64 собирает и подписывает [@n4t3r](https://forge.slackware.nl/n4t3r), которому мы очень благодарны.

Для **стабильной Slackware** у slacker будет SlackBuild на [SlackBuilds.org](https://slackbuilds.org), начиная со Slackware 16.0. **Slackware 15.0 не поддерживается.**

## Или соберите свой пакет

Для другой архитектуры, или если вы предпочитаете собрать сами, скачайте нужные архивы исходного кода из **последнего релиза** на <https://forge.slackware.nl/rizitis/slacker/releases>, каждый со своим `.md5`. Каждый архив собирает пакет с тем же именем:

| Архив | Пакет | Что это |
|---|---|---|
| `slacker-cli-VERSION-source.tar.gz` | `slacker-cli` | только инструмент командной строки (серверы, терминалы) |
| `slacker-gui-VERSION-source.tar.gz` | `slacker-gui` | только интерфейс GTK4; **требует `slacker-cli`** |
| `slacker-VERSION-source.tar.gz` | `slacker` | инструмент командной строки и slacker-gui в одном пакете |
| `slacker-flatpak-VERSION-source.tar.gz` | `slacker-flatpak` | программа для Flatpak; самостоятельная, **требует `flatpak`** |

Каждый архив несёт версию своей программы, поэтому `VERSION` во всех четырёх разный (у slacker-gui и slacker-flatpak своя нумерация).

**Выберите `slacker-cli` (и `slacker-gui`, если нужно окно) или `slacker`; никогда оба.** В `slacker` те же файлы, что в `slacker-cli` и `slacker-gui` вместе, а pkgtools не проверяют конфликты, так что `installpkg` вас не остановит. `slacker-flatpak` ни с одним из них не конфликтует: ставьте его рядом с любым из них или отдельно.

Затем, от root, для каждого архива (здесь `slacker-cli`; для другого замените имя):

```sh
md5sum slacker-cli-VERSION-source.tar.gz      # сравните с файлом .md5
tar xf slacker-cli-VERSION-source.tar.gz
cd slacker-cli-VERSION-source
sh slacker-cli.SlackBuild
installpkg /tmp/slacker-cli-VERSION-*.txz
```

Каждый архив распаковывается в `ИМЯ-VERSION-source/` и содержит `ИМЯ.SlackBuild`. SlackBuild скачивает crates Rust из сети, собирает с `--locked` (те crates, что указаны в `Cargo.lock` исходников), запускает тесты и оставляет пакет в `/tmp`. Нужен Rust 1.89 или новее для slacker и 1.92 или новее для slacker-gui и slacker-flatpak; со старой версией сборка останавливается с сообщением о нужной версии. С архивом `slacker` команда `GUI=no sh slacker.SlackBuild` собирает без slacker-gui.

Также есть архив с встроенными (vendored) crates, для сборки без сети. **Мы рекомендуем сборку с сетью**: crates приходят прямо с crates.io и проверяются по `Cargo.lock` исходников.

### Проверка подписи (необязательно)

Начиная с 0.14.6, у каждого файла на странице релиза есть подпись minisign, `ФАЙЛ.minisig2`, сделанная постквантовым (SLH-DSA) ключом сопровождающего. Для проверки нужен **minisign 2.0 или новее** (есть на SlackBuilds.org); minisign 0.12 и старше не умеют проверять такие подписи. Положите файл `.minisig2` в тот же каталог, что и файл, и выполните:

```sh
minisign -Vm slacker-cli-VERSION-source.tar.gz -P U0y84xSMkNdks+1lV7wi//V0p19KFUrDO++Fky4uUQP83e3aaRRVtNwP
```

Для правильного файла выводится `Signature and comment signature verified` и trusted comment с датой подписи. Если выводится что-то другое или команда завершается с ошибкой, не используйте файл.

Открытый ключ также опубликован здесь:

- <https://f003.backblazeb2.com/file/sbo-src/minisign2.pub>
- <https://raw.githubusercontent.com/rizitis/my-SLH-DSA/refs/heads/main/README.md>
- <https://forge.slackware.nl/rizitis/Various-patches-scripts/raw/branch/main/minisign2.pub>
- <https://codeberg.org/rizitis/my_minisign2_pub_key/raw/branch/main/minisign2.pub>

### Переход с одного пакета на другой

Ваши настройки в `/etc/slacker/` остаются как есть; `upgradepkg` заменяет один пакет другим.

С `slacker` на `slacker-cli` и `slacker-gui`:

```sh
upgradepkg slacker%slacker-cli-VERSION-ARCH-BUILD_FRG.txz
installpkg slacker-gui-VERSION-ARCH-BUILD_FRG.txz      # только если нужно окно
```

С `slacker-cli` (и `slacker-gui`) обратно на `slacker`:

```sh
removepkg slacker-gui                                  # если установлен
upgradepkg slacker-cli%slacker-VERSION-ARCH-BUILD_FRG.txz
```

## Что устанавливают пакеты

- **slacker-cli**: исполняемый файл `slacker` (`/usr/bin/slacker`), страницу man (`man slacker`), текстовые файлы настроек в `/etc/slacker/` и дополнения для bash, zsh и fish.
- **slacker-gui**: `/usr/bin/slacker-gui`, его ярлык рабочего стола, значки и правило polkit, через которое он выполняет изменения от root.
- **slacker**: всё, что есть в slacker-cli и slacker-gui выше.
- **slacker-flatpak**: `/usr/bin/slacker-flatpak`, его ярлык рабочего стола, значки и его страницу man (`man slacker-flatpak`).

**Вы ничего не копируете.** После установки пакета единственная настройка: отредактировать два файла (выбрать зеркало в `mirrors` и задать приоритеты репозиториев в `repos`), а затем выполнить `slacker status` (он проверяет настройку и подсказывает дальнейшее), `slacker update gpg` и `slacker update`. См. [[Quick Start]].

> При обновлениях Slackware доставляет изменённые файлы конфигурации как `*.new`, чтобы ваши правки никогда не затирались; `slacker new-config` помогает их согласовать.

## Что нужно slacker от системы

slacker использует инструменты, которые Slackware уже поставляет:

- `installpkg` / `upgradepkg` / `removepkg` для операций с пакетами,
- `gpg2` (или `gpg`, если его нет) для проверки подписей,
- `bzip2` для MANIFEST,
- `sha256sum` для контрольных сумм SHA,
- `diff` для `new-config`.

TLS обрабатывается внутри процесса библиотекой **rustls**, а SQLite встроена в бинарник, поэтому slacker **не линкуется ни с системным OpenSSL, ни с системной SQLite**.

**slacker-gui** линкуется с **GTK4** и **libadwaita (>= 1.5)** и требует **polkit** (`pkexec`) с агентом аутентификации в сеансе для действий, изменяющих систему. Сам slacker от него не зависит.

**slacker-flatpak** линкуется с **GTK4** и **libadwaita (>= 1.5)** и требует **flatpak**, который не входит в пакет. Он запускает flatpak от имени пользователя, никогда от root; для изменений в общесистемной установке (system-wide) flatpak сам запрашивает подтверждение через polkit, поэтому агент аутентификации нужен только для них.

## Для разработчиков

Сборка, тесты, минимальная версия Rust и фиксация зависимостей для пакета дистрибутива описаны в [[Contributing]] и [[Building and Releasing]].

## Проверить, что работает

```sh
slacker --version
slacker status        # проверка состояния всей настройки
```

Далее: [[Quick Start]].
