---
title: "Создание bib-файла с процитированными ссылками"
author: ["Dmitry S. Kulyabov"]
date: 2022-11-20T19:44:00+03:00
lastmod: 2026-12-26T20:43:00+03:00
tags: ["bib", "tex"]
categories: ["computer-science"]
draft: false
slug: "bib-file-cited"
---

Как создать bib-файл, в котором будут ссылки, процитированные в тексте.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Прагматика {#прагматика}

-   Использования потока работ с централизованным bib-файлом.
-   Создание очищенного bib-файл для отправки публикации.


## <span class="section-num">2</span> Утилиты {#утилиты}


### <span class="section-num">2.1</span> bibexport {#bibexport}

-   CTAN: <https://ctan.org/pkg/bibexport>
-   Поставляется в составе дистрибутива _TeX Live_.
-   Работает с полями bibtex, не поддерживает biblatex (см. [bibtex vs biblatex]({{< relref "20220911202200-bibtex_vs_biblatex.md" >}})).
-   Можно добавить свои поля.
-   Не совместим с _biber_.


#### <span class="section-num">2.1.1</span> Использование {#использование}

-   Использование:
    ```shell
    bibexport -o extracted.bib myarticle.aux
    ```

    -   `extracted.bib` : имя, которое вы хотите дать своему новому bib-файлу;
    -   необходимо указать расширение `.aux` (или вообще не указывать расширение).
-   Если используется централизованная база библиографии, то можно использовать её вместо локально bib-файла:
    ```shell
    bibexport -r ~/work/bib/bib/main.bib -o extracted.bib myarticle.aux
    ```


### <span class="section-num">2.2</span> biber {#biber}

-   Сайт: <https://biblatex-biber.sourceforge.net/>
-   Репозиторий: <https://github.com/plk/biber>
-   Программа библиографической обработки информации в формате BibLaTeX.
-   Написан на языке Perl.


#### <span class="section-num">2.2.1</span> Использование {#использование}

-   Использование:
    ```shell
    biber --output-format=bibtex myarticle.bcf -O extracted.bib
    ```

    -   `extracted.bib` : имя, которое вы хотите дать своему новому bib-файлу.
-   Если используется централизованная база библиографии, то необходимо добавить в компилируемый файл эту библиографическую базу:

-   После этого можно использовать предыдущую команду.


### <span class="section-num">2.3</span> bibtool {#bibtool}

-   Сайт: <http://www.gerd-neugebauer.de/software/TeX/BibTool/en/>
-   CTAN: <https://www.ctan.org/pkg/bibtool>
-   Использование:
    ```shell
    bibtool -x article.aux -o NewBib.bib
    ```


### <span class="section-num">2.4</span> Jabref 5 {#jabref-5}

-   [Менеджеры библиографии. Jabref]({{< relref "../2026/20261226T184800--менеджеры_библиографии_jabref.md" >}})
-   Работает также с _biblatex_ и _biber_.
-   Можно работать как в режиме командной строки, так и в режиме графического интерфейса.
-   В версиях 5.10, 5.11 возникают проблемы при работе с командной строкой (<https://github.com/JabRef/jabref/issues/10380>).
-   Нужно устанавливать отдельно.
-   В режиме командной строки:
    ```shell
    jabref -n -a infile[.aux],outfile[.bib] base-BibTeX-file.bib
    ```

    -   `-n` : отключение графического интерфейса;
    -   `-a` : обработка файла `.aux`.
-   Удобно использовать централизованную базу bib-данных:
    ```shell
    jabref -n -a infile[.aux],outfile[.bib] ~/work/bib/bib/main.bib
    ```
-   Пояснение.
    -   Когда вы компилируете документ LaTeX (например, `infile.tex`), создаётся файл `.aux` (`infile.aux`).
    -   Среди прочего, он содержит список записей, используемых в вашем документе.
    -   JabRef извлекает используемые ссылки из `.bib`-файла `base-BibTeX-file.bib` в новый `.bib`-файл (`outfile.bib`).
    -   В результате получается подбаза данных, содержащая только записи, используемые в файле `.tex`.


### <span class="section-num">2.5</span> Jabref 6 {#jabref-6}

-   [Менеджеры библиографии. Jabref]({{< relref "../2026/20261226T184800--менеджеры_библиографии_jabref.md" >}})
-   Работает также с _biblatex_ и _biber_.
-   Утилита командной строки: `jabkit`:
    ```shell
    jabkit generate-bib-from-aux --aux=infile.aux --input=base-BibTeX-file.bib --output=outfile.bib
    ```

-   Удобно использовать централизованную базу bib-данных:
    ```shell
    jabkit generate-bib-from-aux --aux=infile.aux --input=`readlink -f ~/work/bib/bib/main.bib` --output=outfile.bib
    ```
-   Пояснение.
    -   Когда вы компилируете документ LaTeX (например, `infile.tex`), создаётся файл `.aux` (`infile.aux`).
    -   Среди прочего, он содержит список записей, используемых в вашем документе.
    -   JabRef извлекает используемые ссылки из `.bib`-файла `base-BibTeX-file.bib` в новый `.bib`-файл (`outfile.bib`).
    -   В результате получается подбаза данных, содержащая только записи, используемые в файле `.tex`.
