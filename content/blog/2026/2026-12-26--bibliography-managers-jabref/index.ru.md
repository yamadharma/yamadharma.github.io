---
title: "Менеджеры библиографии. Jabref"
author: ["Dmitry S. Kulyabov"]
date: 2026-12-26T18:48:00+03:00
lastmod: 2026-12-26T19:06:00+03:00
draft: false
slug: "bibliography-managers-jabref"
---

Менеджеры библиографии. Jabref.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   Сайт: <https://www.jabref.org/>
-   Написан на Java.


## <span class="section-num">2</span> Общее устройство {#общее-устройство}

-   Все программы используют библиотеку jablib.
-   Содержит подпроекты: `jablib` (библиотека), `jabgui`, `jabkit`, `jabls` (с обёрткой `jabls-cli`), `jabsrv-cli` (для HTTP-сервера).


### <span class="section-num">2.1</span> Графическое приложение jabref (jabgui) {#графическое-приложение-jabref--jabgui}

-   Основная программа, с которой вы работаете как пользователь.
-   Менеджер библиографии на JavaFX.

-   Работа с базой
    -   Редактирование записей в отдельном редакторе полей, предпросмотр записей в настраиваемых стилях цитирования (APA, IEEE и т. д.), основная таблица с настраиваемыми колонками, сортировкой и отображением.
-   Организация
    -   Группы записей (в том числе динамические, с автоматическим отбором), поиск, поиск дубликатов.
-   Источники данных
    -   встроенные интерфейсы к CrossRef, PubMed, arXiv, IEEE Xplore, Springer и другим каталогам.
    -   Можно вытаскивать метаданные из PDF.
-   Поддержка базы
    -   Генератор ключей по настраиваемым шаблонам, проверка целостности записей, операции чистки полей, списки сокращений журналов.
-   Работа с файлами
    -   Раскладка PDF по записям.
    -   Импорт/экспорт во множество форматов.
-   Интеграции
    -   Расширение для броузера (импорт метаданных прямо с сайтов).
    -   Интеграция с LibreOffice.
    -   Встроенная поддержка Git.


### <span class="section-num">2.2</span> Консольный инструмент jabkit {#консольный-инструмент-jabkit}

-   В версии 6.0 командный интерфейс убран из jabref.
-   Всё перенесено в jabkit.
-   Основные команды:
    -   `generate-bib-from-aux` : --- построение .bib из .aux-файла LaTeX;
    -   `check integrity`, `check consistency` : проверка базы на целостность и согласованность;
    -   `citationkeys generate` : перегенерация ключей цитирования;
    -   `doi-to-bibtex` : конвертация DOI в запись BibTeX;
    -   `fetch` : получение записей из внешних источников;
    -   `convert` : конвертация между форматами;
    -   `pdf update`, `pdf extract-references` : запись метаданных XMP и встроенного BibTeX в PDF, извлечение записей из списка литературы PDF.


### <span class="section-num">2.3</span> jabls --- Language Server {#jabls-language-server}

Это JabRef Language Server --- реализация протокола LSP (Language Server Protocol), того самого, на котором работают языковые серверы для программирования. Его назначение --- **интеграция JabRef с редакторами кода и IDE**. [`11`](https://deepwiki.com/JabRef/jabref)

Что он делает на практике: - **Диагностика .bib-файлов на лету**: пока вы редактируете файл, jabls проверяет целостность BibTeX/BibLaTeX --- ошибки консистентности, проблемы с citation keys, форматированием --- и подчёркивает их прямо в редакторе. [`12`](https://texlyre.github.io/blog/authors/all-fares-abawi-articles) - **Интеграция с VS Code**: jabls --- движок официального расширения JabRef для VS Code. [`12`](https://texlyre.github.io/blog/authors/all-fares-abawi-articles) - **Работа только по TCP-сокету**: в отличие от большинства LSP-серверов, которые общаются через stdin/stdout, jabls слушает TCP-порт (по умолчанию 2087) --- для интеграции его иногда мостят через socat/lsp-ws-proxy. [`12`](https://texlyre.github.io/blog/authors/all-fares-abawi-articles) - Диагностики у него «read-only»: сервер не правит ваш .bib, только сообщает о проблемах. - Дополняется обёрткой `jabls-cli` --- тем же приложением в виде запускаемого файла. [`13`](https://jbundle.avelino.run/examples/jabref)

Запуск через JBang: `jbang jabls@jabref`, с `--help` можно посмотреть опции. Именно jabls позволяет писать библиографию в редакторе с мгновенной проверкой ошибок, не открывая сам JabRef. [`6`](https://github.com/JabRef/jabref/blob/main/.jbang/README.md)


### <span class="section-num">2.4</span> jablssrv (jabsrv) --- четвёртый модуль {#бонус-jablssrv-jabsrv-четвёртый-модуль}

Раз уж вы копнули глубже --- упомяну и его: **jabsrv** --- HTTP-сервер, который открывает функциональность JabRef по REST (Jersey + Grizzly), например endpoint CAYW (cite-as-you-write) --- механизм «цитируй, пока пишешь», знакомый по Better BibTeX для Zotero. Пользователю напрямую он почти не нужен, но архитектурно это такой же фасад над jablib. [`11`](https://deepwiki.com/JabRef/jabref)
