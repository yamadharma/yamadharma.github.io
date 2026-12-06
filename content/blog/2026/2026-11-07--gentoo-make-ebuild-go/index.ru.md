---
title: "Gentoo. Создание ebuild для Go"
author: ["Dmitry S. Kulyabov"]
date: 2026-11-07T21:29:00+03:00
lastmod: 2026-11-07T22:14:00+03:00
draft: false
slug: "gentoo-make-ebuild-go"
---

Gentoo. Создание ebuild для Go.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   Программы на Go используют мелкие модули, которые необходимо подгрузить для компиляции.
-   Одного исходника не хватает.


## <span class="section-num">2</span> Подход EGO_SUM (deprecated) {#подход-ego-sum--deprecated}

-   Подход в современном Gentoo считается устаревшим (deprecated).
    -   Для пакетов с большим количеством зависимостей `EGO_SUM` может содержать тысячи строк.
    -   Это приводит к раздуванию файлов ebuild и к созданию огромных по размеру файлов `Manifest`.
-   Переменная `EGO_SUM_SRC_URI`  автоматически генерируется eclass'ом `go-module.eclass` на основе массива `EGO_SUM`.
-   Массив `EGO_SUM` создаётся автором.
    -   Список зависимостей Go, скопированный из файла `go.sum` вашего пакета.
    -   Eclass документально требует, чтобы мейнтейнер заполнял его напрямую из `go.sum` корневого пакета.
-   Далее вызывается функция `go-module_set_globals`.
    -   Обрабатывается массив `EGO_SUM` и на его основе создаётся переменная `EGO_SUM_SRC_URI`.
-   Готовая переменная `EGO_SUM_SRC_URI` добавляется в `SRC_URI`, чтобы Portage знал, откуда скачивать исходники всех Go-зависимостей.

-   Фрагмент ebuild:
    ```shell
    SRC_URI="https://.../${P}.tar.gz"

    # Вы заполняете EGO_SUM
    EGO_SUM=( ... )

    # Eclass генерирует EGO_SUM_SRC_URI
    go-module_set_globals

    # Вы используете EGO_SUM_SRC_URI в SRC_URI
    SRC_URI+="${EGO_SUM_SRC_URI}"
    ```


### <span class="section-num">2.1</span> Создание `EGO_SUM` {#создание-ego-sum}


#### <span class="section-num">2.1.1</span> Ручное извлечение {#ручное-извлечение}

-   Берётся каждая строка из `go.sum`.
-   Оставляются только первые два поля (имя модуля и его версию).
-   Нужно выполнить команду в директории, где находится файл `go.sum`:
    ```shell
    cat go.sum | cut -d" " -f1,2 | awk '{print "\t\"" $0 "\""}'
    ```


#### <span class="section-num">2.1.2</span> Инструмент `dev-go/get-ego-vendor` {#инструмент-dev-go-get-ego-vendor}

-   Утилита `get-ego-vendor` предназначена для генерации записей `EGO_SUM` и `EGO_VENDOR`.
-   В репозитории `guru` ([Gentoo. Дополнительные репозитории]({{< relref "../notes/public/2023/20231001134100-gentoo_дополнительные_репозитории.md" >}})):
    ```shell
    emerge dev-go/get-ego-vendor
    ```

-   После установки запустить в директории с исходниками пакета для автоматического создания нужного блока для ebuild.


## <span class="section-num">3</span> Подход vendor-tarball {#подход-vendor-tarball}

-   Текущий рекомендованный способ упаковки Go-пакетов в Gentoo.
-   Существует два основных типа таких архивов.


### <span class="section-num">3.1</span> Vendor tarball (простой) {#vendor-tarball--простой}


#### <span class="section-num">3.1.1</span> Общая информация {#общая-информация}

-   Метод подходит для большинства чистых Go-проектов.
-   Создаёт компактный архив, содержащий только исходный код зависимостей.
-   Этот метод может не сработать, если какие-то из зависимостей пакета используют `cgo` (компилируют код на C/C++).


#### <span class="section-num">3.1.2</span> Алгоритм {#алгоритм}

-   Распакуйте исходники пакета (например, с помощью `ebuild foo-1.ebuild unpack` или вручную).
-   Перейдите в директорию с исходниками и выполните команду `go mod vendor`.
    -   Она создаст папку `vendor/` со всеми необходимыми зависимостями.
-   Создайте архив из родительской директории (на уровень выше папки с исходниками):
    ```shell
    tar --create --owner root --group root --auto-compress --file foo-1-vendor.tar.xz foo-1/vendor
    ```


### <span class="section-num">3.2</span> Dependency tarball {#dependency-tarball}


#### <span class="section-num">3.2.1</span> Общая информация {#общая-информация}

-   Метод создаёт более полный архив, включающий все модули, которые `go` загрузил бы в свой кэш.
-   Решает проблемы с `cgo`-зависимостями.


#### <span class="section-num">3.2.2</span> Алгоритм {#алгоритм}

-   Перейдите в директорию с исходниками пакета.
-   Скачайте все зависимости во временную директорию `go-mod`, используя команду:
    ```shell
    GOMODCACHE="${PWD}"/go-mod go mod download -modcacherw
    ```

-   Флаг `-modcacherw` делает файлы в кэше доступными для записи.
-   Создайте архив из родительской директории:
    ```shell
    tar --create --auto-compress --file foo-1-deps.tar.xz go-mod
    ```


### <span class="section-num">3.3</span> Интеграция архива в ebuild {#интеграция-архива-в-ebuild}

-   Загрузите созданный архив (`*-vendor.tar.xz` или `*-deps.tar.xz`) в место, откуда Portage сможет его скачать.
-   Для тех, кто не является официальным разработчиком Gentoo, наиболее удобный способ хостинга vendor-tarball'ов --- GitHub Releases.
-   Не коммитить сам tarball в Git-репозиторий напрямую. Помещать в релиз.
-   Добавьте архив в `SRC_URI` ebuild:
    ```ebuild
    SRC_URI="
        https://github.com/example/foo/archive/v${PV}.tar.gz -> ${P}.tar.gz
        https://your-storage.example.com/distfiles/${P}-vendor.tar.xz
    "
    ```
