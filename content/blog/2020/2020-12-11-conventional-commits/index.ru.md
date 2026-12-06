---
title: "Общепринятые коммиты"
author: ["Dmitry S. Kulyabov"]
date: 2020-12-11T19:39:00+03:00
lastmod: 2026-12-05T22:15:00+03:00
tags: ["education", "programming"]
categories: ["computer-science"]
draft: false
slug: "conventional-commits"
---

Использование спецификации _Conventional Commits_.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Описание {#описание}

Спецификация [Conventional Commits](https://www.conventionalcommits.org/ru/):

-   Соглашение о том, как нужно писать сообщения commit'ов.
-   Совместимо с [SemVer](http://semver.org/) (см. [Семантическое версионирование]({{< relref "../notes/public/2020/20201211191700-семантическое_версионирование.md" >}})). Даже вернее сказать, сильно связано с семантическим версионированием.
-   Регламентирует структуру и основные типы коммитов.


### <span class="section-num">1.1</span> Структура коммита {#структура-коммита}

```text
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

Или, по-русски:

```text
<тип>(<область>): <описание изменения>
<пустая линия>
[необязательное тело]
<пустая линия>
[необязательный нижний колонтитул]
```

-   Заголовок является обязательным.
-   Любая строка сообщения о фиксации не может быть длиннее 100 символов.
-   Тема (subject) содержит краткое описание изменения.
    -   Используйте повелительное наклонение в настоящем времени: «изменить» ("change" not "changed" nor "changes").
    -   Не используйте заглавную первую букву.
    -   Не ставьте точку в конце.
-   Тело (body) должно включать мотивацию к изменению и противопоставлять это предыдущему поведению.
    -   Как и в теме, используйте повелительное наклонение в настоящем времени.
-   Нижний колонтитул (footer) должен содержать любую информацию о критических изменениях.
    -   Следует использовать для указания внешних ссылок, контекста коммита или другой мета информации.
    -   Также содержит ссылку на issue (например, на github), который закрывает эта фиксация.
    -   Критические изменения должны начинаться со слова `BREAKING CHANGE:` с пробела или двух символов новой строки. Затем для этого используется остальная часть сообщения фиксации.


### <span class="section-num">1.2</span> Типы коммитов {#типы-коммитов}


#### <span class="section-num">1.2.1</span> Базовые типы коммитов {#базовые-типы-коммитов}

-   `fix:` --- коммит типа fix исправляет ошибку (bug) в вашем коде (он соответствует PATCH в SemVer).
-   `feat:` --- коммит типа feat добавляет новую функцию (feature) в ваш код (он соответствует MINOR в SemVer).
-   `BREAKING CHANGE:` --- коммит, который содержит текст `BREAKING CHANGE:` в начале своего не обязательного тела сообщения (body) или в
    подвале (footer), добавляет изменения, нарушающие обратную
    совместимость вашего API (он соответствует MAJOR в SemVer). BREAKING CHANGE может быть частью коммита любого типа.
-   `revert:` --- если фиксация отменяет предыдущую фиксацию. Начинается с `revert:`, за которым следует заголовок отменённой фиксации. В теле должно быть написано: Это отменяет фиксацию `<hash>` (это SHA-хэш отменяемой фиксации).
-   Другое: коммиты с типами, которые отличаются от `fix:` и `feat:`,
    также разрешены. Например, @commitlint/config-conventional
    (основанный на The Angular convention) рекомендует: chore:, docs:,
    style:, refactor:, perf:, test:, и другие.


#### <span class="section-num">1.2.2</span> Соглашения The Angular convention {#соглашения-the-angular-convention}

-   Одно из популярных соглашений о поддержке исходных кодов --- конвенция Angular ([The Angular convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)).

<!--list-separator-->

1.  Типы коммитов The Angular convention

    Конвенция Angular ([The Angular convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)) требует следующие типы коммитов:

    -   `build:` --- изменения, влияющие на систему сборки или внешние зависимости (примеры областей (scope): gulp, broccoli, npm).
    -   `ci:` --- изменения в файлах конфигурации и скриптах CI (примеры областей: Travis, Circle, BrowserStack, SauceLabs).
    -   `docs:` --- изменения только в документации.
    -   `feat:` --- новая функция.
    -   `fix:` --- исправление ошибок.
    -   `perf:` --- изменение кода, улучшающее производительность.
    -   `refactor:` --- Изменение кода, которое не исправляет ошибку и не добавляет функции (рефакторинг кода).
    -   `style:` --- изменения, не влияющие на смысл кода (пробелы, форматирование, отсутствие точек с запятой и т. д.).
    -   `test:` --- добавление недостающих тестов или исправление существующих тестов.

<!--list-separator-->

2.  Области действия (scope)

    Областью действия должно быть имя затронутого пакета npm (как его воспринимает человек, читающий журнал изменений, созданный из сообщений фиксации).

    Есть несколько исключений из правила «использовать имя пакета»:

    -   `packaging` --- используется для изменений, которые изменяют структуру пакета, например, изменения общедоступного пути.
    -   `changelog` --- используется для обновления примечаний к выпуску в CHANGELOG.md.
    -   отсутствует область действия --- полезно для изменений стиля, тестирования и рефакторинга, которые выполняются во всех пакетах (например, style: добавить отсутствующие точки с запятой).


#### <span class="section-num">1.2.3</span> Соглашения @commitlint/config-conventional {#соглашения-commitlint-config-conventional}

Соглашение [@commitlint/config-conventional](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional) входит в пакет [Conventional Changelog](https://github.com/conventional-changelog/conventional-changelog). В целом в этом соглашении придерживаются соглашения Angular.


## <span class="section-num">2</span> Программное обеспечение {#программное-обеспечение}


### <span class="section-num">2.1</span> На основе Node.js {#на-основе-node-dot-js}


#### <span class="section-num">2.1.1</span> commitizen (cz-cli) {#commitizen--cz-cli}

-   Репозиторий: <https://github.com/commitizen/cz-cli>
-   Пакет: <https://www.npmjs.com/package/commitizen>


### <span class="section-num">2.2</span> На основе Python {#на-основе-python}


#### <span class="section-num">2.2.1</span> commitizen (commitizen-tools) {#commitizen--commitizen-tools}

-   Репозиторий: <https://github.com/commitizen-tools/commitizen>
-   Сайт: <https://commitizen-tools.github.io/commitizen/>

<!--list-separator-->

1.  Установка

    -   В домашний каталог:
        ```shell
        # Install commitizen
        uv tool install commitizen

        # Keep it updated
        uv tool upgrade commitizen
        ```

<!--list-separator-->

2.  Инициализация

    ```shell
    cz init
    ```

    <!--list-separator-->

    1.  Конфигурационный файл

        -   Чаще всего удобны такие варианты:
            -   `.cz.toml`
                -   современный, читаемый, хорошо сочетается с `pyproject.toml` и другими конфигами в экосистеме Python;
                -   если у тебя есть проекты на Python или ты любишь структурированные конфиги.
            -   `.cz.json`
                -   самый универсальный, его понимают почти все инструменты, синтаксис простой;
                -   если хочешь максимальную совместимость.
            -   `pyproject.toml`
                -   если проект на Python и ты уже используешь этот файл для зависимостей и настроек;
                -   тогда настройки commitizen попадают внутрь него.

        -   Остальные варианты (`.cz.yaml`, `cz.yaml` и т. д.) чуть менее распространены.

        -   Пример для `.cz.toml`:
            ```toml
            [tool.commitizen]
            name = "cz_conventional_commits"
            version = "0.0.1"
            tag_format = "v$version"
            ```

        -   Пример для `.cz.json`:
            ```json
            {
              "name": "cz_conventional_commits",
              "version": "0.0.1",
              "tag_format": "v$version"
            }
            ```

        -   Фрагмент для `pyproject.toml`:
            ```toml
            [tool.commitizen]
            name = "cz_conventional_commits"
            version = "0.0.1"
            tag_format = "v$version"
            ```

        -   Если проект не на Python, то рекомендую `.cz.toml`
            -   чистый, понятный, легко версионируется в git
        -   Если проект на Python, то `pyproject.toml`
            -   чтобы держать все настройки в одном месте.

    <!--list-separator-->

    2.  Типы коммитов

        -   После выбора `commitizen` создаст файл и предложит дальше настроить тип коммитов (например, conventional commits).
        -   Выберите `conventional_commits`.

    <!--list-separator-->

    3.  Источник версии

        -   Источник версии:
            -   `commitizen: Fetch and set version in commitizen config` (по умолчанию)
                -   самый простой вариант;
                -   версия хранится прямо в `.cz.toml`;
                -   удобно, если проект небольшой, без сложных систем сборки;
                -   версия всегда на виду, легко править вручную, не зависит от других файлов.
            -   `pep621` / `poetry` / `uv`
                -   только если это полноценный Python‑пакет, который будет публиковаться как библиотека.
            -   `npm` / `cargo` / `composer`
                -   если используется Node/Rust/PHP‑проект.
            -   `scm: Fetch the version from git`
                -   версия берётся из git‑тегов;
                -   придётся аккуратно работать с тегами (`git tag v1.2.3`).

        -   Проще всего оставить по умолчанию: `commitizen`.
        -   Версия будет в самом конфиге, её легко править, и она не зависит от тегов или сторонних менеджеров пакетов.
        -   После выбора получается примерно такой файл:
            ```toml
            [tool.commitizen]
            name = "cz_conventional_commits"
            version = "0.1.0"
            tag_format = "v$version"
            ```

        -   `tag_format = "v$version"` означает, что при релизе commitizen будет создавать теги вида `v0.1.0`, `v0.2.1`.
            -   это стандарт для большинства репозиториев на GitVerse, Sourcecraft и GitHub.
        -   Commitizen предложит задать начальную версию.
            -   Можно начать с `0.0.1`.

    <!--list-separator-->

    4.  Схема версионирования

        -   Лучше выбрать `semver` или `semver2`.
        -   Что означает каждый вариант:
            -   `pep440`
                -   схема версионирования из мира Python (стандарт PEP 440).
                -   версии вида `0.1.0`;
                -   пост-релизы вида `0.1.0.post1`;
                -   альфа-пререлизы `0.1.0a1`.
            -   `semver`
                -   классическое семантическое версионирование (`MAJOR.MINOR.PATCH`);
                -   реализация допускает некоторые нестрогие форматы.
            -   `semver2`
                -   то же семантическое версионирование, но по строгой спецификации SemVer 2.0.0;
                -   отличия проявятся только на пререлизах и метаданных: `0.2.0-rc.1`, `0.2.0+build.123`;
                -   `semver2` их разбирает корректно, а `semver` в отдельных случаях может принять некорректные строки.

        -   Безопаснее всего выбрать `semver2`.
        -   После выбора commitizen запишет в `.cz.toml`:
            ```toml
            [tool.commitizen]
            name = "cz_conventional_commits"
            tag_format = "v$version"
            version_scheme = "semver2"
            version = "0.0.1"
            update_changelog_on_bump = true
            ```

    <!--list-separator-->

    5.  Формат версии

        -   В ответ на вопрос _Please enter the correct version format_ введи `v$version`.
        -   Commitizen берёт значение `version` из конфига (например, `0.1.0`) и подставляет его вместо `$version`.
        -   С форматом `v$version` получится тег `v0.1.0` --- это стандарт и для git-flow, и для хостингов.

<!--list-separator-->

3.  Использование

    -   Коммиты делаем через `cz commit`.
