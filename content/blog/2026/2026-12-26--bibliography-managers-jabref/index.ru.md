---
title: "Менеджеры библиографии. Jabref"
author: ["Dmitry S. Kulyabov"]
date: 2026-12-26T18:48:00+03:00
lastmod: 2026-12-26T20:14:00+03:00
tags: ["latex", "bib"]
categories: ["computer-science"]
draft: false
slug: "bibliography-managers-jabref"
---

Менеджеры библиографии. Jabref.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   Сайт: <https://www.jabref.org/>
-   Написан на Java.


## <span class="section-num">2</span> Программы {#программы}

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


### <span class="section-num">2.3</span> Language Server jabls {#language-server-jabls}

-   JabRef Language Server.
-   Реализация протокола LSP (Language Server Protocol).

-   Диагностика .bib-файлов на лету
    -   проверяет целостность BibTeX/BibLaTeX (ошибки консистентности, проблемы с citation keys, форматирование);
-   Интеграция с VS Code
-   Работа по TCP-сокету


### <span class="section-num">2.4</span> REST-API jablssrv (jabsrv) {#rest-api-jablssrv--jabsrv}

-   jabsrv --- HTTP-сервер, реализующий REST API (Jersey + Grizzly)
    -   реализует механизм _цитируй, пока пишешь_ ([Цитируй, пока пишешь (cite-as-you-write)]({{< relref "20261226T201200--цитируи_пока_пишешь_cite_as_you_write.md" >}})).
