[EN](https://forge.slackware.nl/rizitis/slacker/wiki/Home) · [EL](https://forge.slackware.nl/rizitis/slacker/wiki/Home.el) · [FR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.fr) · [ES](https://forge.slackware.nl/rizitis/slacker/wiki/Home.es) · [IT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.it) · **RU** · [ZH](https://forge.slackware.nl/rizitis/slacker/wiki/Home.zh) · [AR](https://forge.slackware.nl/rizitis/slacker/wiki/Home.ar) · [HI](https://forge.slackware.nl/rizitis/slacker/wiki/Home.hi) · [PT](https://forge.slackware.nl/rizitis/slacker/wiki/Home.pt) · [DE](https://forge.slackware.nl/rizitis/slacker/wiki/Home.de)

![slacker](https://forge.slackware.nl/rizitis/slacker/wiki/raw/slacker-banner.svg)

[![slackpkg + slackpkg+](https://img.shields.io/badge/slackpkg%20%2B%20slackpkg%2B-in%20one-1f6feb?style=flat-square)](https://forge.slackware.nl/rizitis/slacker)
[![Rust](https://img.shields.io/badge/Rust-1.92%2B-0d1117?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slackware](https://img.shields.io/badge/Slackware-current-2ea043?style=flat-square)](https://www.slackware.com/)
[![License](https://img.shields.io/badge/license-Apache--2.0-6e7781?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

# slacker

**`slackpkg` + `slackpkg+` в одном — менеджер пакетов Slackware, написанный на
Rust.**

slacker даёт полный паритет действий с `slackpkg` и разрешение приоритетов между
несколькими репозиториями в стиле `slackpkg+` — в одном быстром бинарнике с
минимумом зависимостей. Официальное зеркало — лишь один из репозиториев, чей
приоритет выбираете *вы*, так что он может стоять где угодно в вашей иерархии, а
отдельный высокий приоритет **блокирует** пакеты репозитория: ничто с более низким
приоритетом не сможет молча заменить или понизить их.

> **Статус: бета / в разработке.** slacker **ещё не выпущен**. До Slackware 16.0
> он предназначен только для **ветки разработки** — 64-бит (x86_64) и, начиная с
> 0.9.0, 32-бит (i586/i686) — и предлагается тестировщикам; выпуск состоится вместе
> с 16.0. Он *не* предназначен для Slackware 15.0 и никогда не будет. См.
> [[Status and Roadmap]].

---

## Почему slacker

- **Один инструмент, много репозиториев.** Официальное зеркало,
  `extra`/`testing`/`patches`, alienbob, conraid, ktown, ваш собственный — все в
  единой модели, упорядоченной по приоритету.
- **Приоритет превыше всего.** Установленный пакет никогда не мигрирует молча в
  другой репозиторий и не понижается. Дайте репозиторию высокий приоритет — и его
  пакеты защищены; только явный `repo:name` это переопределяет. См.
  [[Repositories and Priority]].
- **Честная проверка.** GPG при каждом `update`, подписи для каждого пакета при
  установке, **закрепление ключа при первом использовании** (trust on first use) и
  модель **карантина** для репозиториев с подозрительным поведением. См.
  [[Security]].
- **Настоящая команда истории.** Лента (от новых к старым) каждого изменения
  пакетов на машине — установка, обновление, переустановка, удаление — включая
  изменения, сделанные другими инструментами. См. [[Package History]].
- **Лёгкий по замыслу.** Он никогда не переписывает
  `installpkg`/`upgradepkg`/`removepkg`, `gpg` или `bzip2` — он вызывает
  инструменты, которые Slackware уже поставляет.
- **Простой текст везде.** Всё, что вы редактируете, — это текстовые файлы в
  `/etc/slacker/`.

---

## Быстрый старт

После установки пакета вы редактируете **два файла** и выполняете **несколько
команд**:

```sh
# 1) найти самое быстрое свежее зеркало, затем активировать ровно одно в /etc/slacker/mirrors
slacker find-mirror
$EDITOR /etc/slacker/mirrors

# 2) задать приоритеты репозиториев
$EDITOR /etc/slacker/repos

# 3) проверить настройку — работает даже до update и подсказывает дальнейшие шаги
slacker status

# 4) импортировать ключи один раз, затем обновить
slacker update gpg
slacker update
slacker install-new
slacker upgrade-all
```

Полное руководство: [[Quick Start]].

---

## Документация

На русском: [Быстрый старт](https://forge.slackware.nl/rizitis/slacker/wiki/Quick-Start.ru)
· [Установка](https://forge.slackware.nl/rizitis/slacker/wiki/Installation.ru)
· [Репозитории и приоритет](https://forge.slackware.nl/rizitis/slacker/wiki/Repositories-and-Priority.ru)
· [Чёрный список](https://forge.slackware.nl/rizitis/slacker/wiki/Blacklist.ru)
· [FAQ](https://forge.slackware.nl/rizitis/slacker/wiki/FAQ.ru)
· [Эмблема](https://forge.slackware.nl/rizitis/slacker/wiki/The-Emblem.ru)

Полная справка (на английском): [[Commands]] · [[Configuration]] ·
[[Common Workflows]] · [[Distribution Upgrade]] · [[Package History]] ·
[[Dependencies]] · [[Docker]] · [[Security]] · [[Templates]] · [[Comparison]] ·
[[Contributing]] · [[Building and Releasing]] · [[Status and Roadmap]].

---

## Чат

У slacker есть комната в Matrix и канал в Discord: вопросы, сообщения об ошибках, идеи.

**Matrix**
- Комната: `#slacker:slackware.nl`
- Веб: https://element.slackware.nl/#/room/#slacker:slackware.nl
- Любой клиент Matrix: https://matrix.to/#/#slacker:slackware.nl

Комната в Matrix открытая, историю можно читать без вступления.

**Discord**
- Сервер: Slackware Linux Community
- Приглашение: https://discord.gg/EbzzdxK9mG

---

slacker — свободное ПО под **лицензией Apache 2.0**, автор
**Ioannis Anagnostakis (rizitis)**. Исходники:
<https://forge.slackware.nl/rizitis/slacker>.
