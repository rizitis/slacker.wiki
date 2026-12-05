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

Для другой архитектуры, или если вы предпочитаете собрать его сами, скачайте один архив исходников **последнего релиза** с <https://forge.slackware.nl/rizitis/slacker/releases> вместе с его `.md5`:

| Tarball | Собирает |
|---|---|
| `slacker-cli-VERSION-source.tar.gz` | только slacker |
| `slacker-VERSION-source.tar.gz` | slacker и slacker-gui |
| `slacker-flatpak-VERSION-source.tar.gz` | slacker, slacker-gui и slacker-flatpak |

**Выберите один.** Все три собирают один и тот же пакет `slacker`, поэтому заменяют друг друга; установить их рядом нельзя. Затем, от root:

```sh
md5sum slacker-VERSION-source.tar.gz      # сравните с файлом .md5
tar xf slacker-VERSION-source.tar.gz
cd slacker-VERSION-source
sh slacker.SlackBuild
installpkg /tmp/slacker-VERSION-*.txz
```

Каждый архив распаковывается в `slacker-VERSION-source/`. SlackBuild спрашивает подтверждение перед началом, проверяет, достаточно ли нова ваша версия Rust, скачивает crates Rust из сети и собирает содержимое архива в один пакет в `/tmp`.

Также предоставляется архив с crates (vendored) для сборки без сети. **Мы рекомендуем сборку с сетью**: crates приходят прямо с crates.io и проверяются по `Cargo.lock` в исходниках.

## Что устанавливает пакет

- исполняемый файл `slacker` (`/usr/bin/slacker`),
- man-страницу (`man slacker`),
- текстовые файлы конфигурации в `/etc/slacker/`,
- автодополнение для bash, zsh и fish,
- **slacker-gui** (`/usr/bin/slacker-gui`) с ярлыком рабочего стола, значками и правилом polkit, через которое он выполняет изменения от root, если он включён,
- **slacker-flatpak** (`/usr/bin/slacker-flatpak`), если он включён.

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
