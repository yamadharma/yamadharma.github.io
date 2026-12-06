---
title: "Набор скриптов для организации домашнего каталога homedir-kit"
author: ["Dmitry S. Kulyabov"]
date: 2026-12-05T20:49:00+03:00
lastmod: 2026-12-05T21:14:00+03:00
categories: ["self-management"]
draft: false
slug: "scripts-organizing-home-directory-homedir-kit"
---

Набор скриптов для организации домашнего каталога homedir-kit.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   Репозиторий:
    -   <https://github.com/yamadharma/homedir-kit>
    -   <https://gitverse.ru/dharma/homedir-kit>
    -   <https://sourcecraft.dev/yamadharma/homedir-kit>

-   Набор самостоятельных скриптов для автоматизации рутинных операций в домашнем каталоге:
    -   синхронизация git-репозиториев,
    -   поддержание порядка в файлах.
-   Каждый скрипт работает независимо.
-   Каждый скрипт самодостаточен, общих зависимостей внутри бандла нет.
-   Установка через симлинки в ~/.local/bin — правка скрипта в репо сразу видна системе, переустановка не нужна;
-   Периодический запуск через systemd user timers с рандомной задержкой.
-   Скрипт ничего не делает без явного разрешения пользователя.


## <span class="section-num">2</span> Структура репозитория {#структура-репозитория}

```text
homedir-kit/
├── bin/                       # исполняемые скрипты
│   └── git-autosync           # синхронизация git-репозиториев
├── systemd/
│   ├── git-autosync.service   # юниты для периодического запуска
│   └── git-autosync.timer
├── install.sh                 # установка: симлинки + юниты
└── README.md
```


## <span class="section-num">3</span> Установка {#установка}

```shell
git clone https://gitverse.ru/dharma/homedir-kit.git ~/git/homedir-kit
cd ~/git/homedir-kit
./install.sh                      # установка
./install.sh uninstall            # удаление
```

-   install.sh делает следующее:
    -   создаёт симлинки ~/.local/bin/&lt;имя&gt; -&gt; ~/git/homedir-kit/bin/&lt;имя&gt;  для всех файлов в bin/ (с chmod +x);
    -   линкует юниты из systemd/ в ~/.config/systemd/user/ и делает `systemctl --user daemon-reload`;
    -   создаёт ~/.local/state/ для логов.

-   Включение таймера для нужного скрипта:
    ```shell
    systemctl --user enable --now git-autosync.timer
    ```

-   Проверка:

<!--listend-->

```shell
systemctl --user list-timers git-autosync.timer
tail ~/.local/state/git-autosync.log
```


## <span class="section-num">4</span> git-autosync {#git-autosync}


### <span class="section-num">4.1</span> Назначение {#назначение}

-   Обходит каталоги `~/git`, `~/src`, `~/work`;
    -   находит git-репозитории;
    -   синхронизирует те из них, где включён флаг `sync.auto=true`.
    -   подтягивает изменения со всех remote (fast-forward), затем пушит текущую ветку.
    -   Проблемы (недоступный remote, расхождение истории) собираются и показываются.


### <span class="section-num">4.2</span> Конфигурация (per-repo, git config) {#конфигурация--per-repo-git-config}

| Параметр                | Значение | Действие                                     |
|-------------------------|----------|----------------------------------------------|
| `sync.auto`             | true     | репозиторий включается в автосинхронизацию   |
| `sync.autoCommit`       | true     | автокоммит незакоммиченных изменений         |
| `remote.<имя>.syncAuto` | false    | исключить конкретный remote из синхронизации |


### <span class="section-num">4.3</span> Логика работы {#логика-работы}

-   Если есть незакоммиченные изменения:
    -   при `sync.autoCommit=true`: `git add -A` и коммит `autosync <дата>`;
    -   иначе: пропуск с уведомлением.
-   Фаза пулла: для каждого remote: `fetch`;
    -   если remote ушёл вперёд, `merge --ff-only`.
-   При расхождении истории:
    -   с `autoCommit`: попытка rebase, при конфликте откат и уведомление;
    -   без `autoCommit` — пропуск с уведомлением.
-   Фаза пуша: push текущей ветки во все разрешённые remote.
-   Пока история расходится, пуш не выполняется, чтобы не ухудшать ситуацию.


### <span class="section-num">4.4</span> Пример использования {#пример-использования}

-   Включить репозиторий в синхронизацию с автокоммитом:
    ```shell
    cd ~/work/my-project
    git config sync.auto true
    git config sync.autoCommit true
    ```

-   После этого каждый час:
    -   если на любой из машин есть новые коммиты или правки, они закоммитятся и запушатся;
    -   вторая машина подтянет их при своём проходе;
    -   при одновременной правке на двух машинах вторая получит rebase;
    -   при конфликте --- уведомление, разрешение вручную.

-   Посмотреть, что скрипт делал:

<!--listend-->

```shell
tail -20 ~/.local/state/git-autosync.log
```

-   Ручной запуск в любой момент:

<!--listend-->

```shell
git-autosync
```


### <span class="section-num">4.5</span> Параллельная работа нескольких машин {#параллельная-работа-нескольких-машин}

-   push атомарен: одновременный пуш с двух машин даёт отказ non-fast-forward у одной из них, данные не портятся;
-   таймеры настроены с `RandomizedDelaySec=20min`, поэтому машины стартуют не одновременно;
-   локальный повторный запуск защищён flock.


### <span class="section-num">4.6</span> Типичные ситуации {#типичные-ситуации}

-   `uncommitted changes (enable sync.autoCommit)`
    -   есть правки,  автокоммит не включён; включить или закоммитить вручную.
-   `rebase conflict`
    -   требуется вмешательство человека: `git rebase --continue` после правки, вручную.
-   `remote unreachable`
    -   нет сети или хостинг недоступен.


## <span class="section-num">5</span> Синхронизация паролей: gopass {#синхронизация-паролей-gopass}

-   Хранилище паролей (~/.password-store) синхронизируется не скриптом бандла, а gopass ([Менеджер паролей gopass]({{< relref "../notes/public/2025/20250819T144500--менеджер_паролеи_gopass.md" >}})).

-   Главное отличие от ручного `pass git push`: синхронизация происходит в момент работы.


### <span class="section-num">5.1</span> Ключевые настройки (включены по умолчанию) {#ключевые-настройки--включены-по-умолчанию}

| Настройка       | Действие                                                    |
|-----------------|-------------------------------------------------------------|
| `core.autopush` | каждое изменение секрета автоматически коммитится и пушится |
| `core.autosync` | по интервалу `autosync.interval` gopass сам подтягивает     |
|                 | изменения с remote при обращениях к хранилищу               |


### <span class="section-num">5.2</span> Установка и подключение существующего хранилища {#установка-и-подключение-существующего-хранилища}

```bash
gopass setup                     # указать путь ~/.password-store и свой GPG-ключ
gopass git remote add origin gitverse.ru:имя-пользователя/password-store.git
gopass sync                      # первый pull+push
```

-   Путь хранилища фиксируется в `~/.config/gopass/config`.
-   Переменная PASSWORD_STORE_DIR после этого на поведение не влияет (но влияет на поведение `pass`).
-   После настройки `pass` и `gopass` видят одни и те же файлы.
-   Ручные правки через `pass` нужно коммитить самому.
-   `gopass` коммитит только свои операции.
