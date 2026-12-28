---
title: "LaTeX. Пакет pdfx"
author: ["Dmitry S. Kulyabov"]
date: 2021-07-30T11:25:00+03:00
lastmod: 2026-11-10T21:21:00+03:00
tags: ["tex"]
categories: ["computer-science"]
draft: false
slug: "latex-packages-pdfx"
---

Пакет для создание документов pdf, соответствующих стандартам PDF/A и PDF/X.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   CTAN: <https://ctan.org/pkg/pdfx>
-   Не поддерживает тегированный pdf ([Тегированный pdf]({{< relref "../notes/public/2026/20260403T214100--тегированныи_pdf.md" >}})).


## <span class="section-num">2</span> Проблемы {#проблемы}


### <span class="section-num">2.1</span> 2021-07 Совместимость с LaTeX2e, версия от 2021-06-01 {#2021-07-совместимость-с-latex2e-версия-от-2021-06-01}

-   После закрытия ошибки 605 (см. <https://github.com/latex3/latex2e/issues/605>) пакет _pdfx_ перестал работать.
-   В качестве временного решения предложено при компиляции откатиться на состояние до закрытия ошибки 605.
-   Предложенный код (см. <https://tex.stackexchange.com/questions/605854/error-using-pdfx-on-tex-live-2021>):


## <span class="section-num">3</span> Использование {#использование}

-   Необходимо создать дополнительный файл с метаданными.


### <span class="section-num">3.1</span> Файл метаданных (`.xmpdata`) {#файл-метаданных--dot-xmpdata}

-   В той же папке, где находится `.tex` файл, создайте файл с расширением `.xmpdata`.
-   Этот файл содержит обязательные метаданные, такие как заголовок, автор, язык и ключевые слова.
-   Имя файла должно совпадать с именем основного `.tex` файла.
-   Например, если ваш документ называется `thesis.tex`, файл метаданных должен называться `thesis.xmpdata`:
    ```tex
    \Title{Название вашего документа}
    \Author{Имя Фамилия}
    \Language{ru-RU}
    \Keywords{ключевое слово1\sep ключевое слово2}
    \Publisher{Название университета}
    ```


### <span class="section-num">3.2</span> Преамбула `.tex`-документа {#преамбула-dot-tex-документа}

-   Добавьте пакет `pdfx` в преамбулу вашего документа.
-   Пакет `pdfx` должен быть загружен **до** пакета `hyperref`.
-   Для создания PDF/A-2b или PDF/A-3b используйте соответствующие опции: `a-2b` или `a-3b`.
    ```tex
    \documentclass{article}

    % Загружаем пакет pdfx для поддержки PDF/A.
    % Опция 'a-1b' указывает на соответствие стандарту PDF/A-1b.
    \usepackage[a-1b]{pdfx}

    % Другие пакеты, например, для гиперссылок
    \usepackage{hyperref}

    \begin{document}
    Привет, мир!
    \end{document}
    ```


### <span class="section-num">3.3</span> Компиляция {#компиляция}

-   Для компиляции можно использовать `pdflatex`.
    ```shell
    pdflatex -interaction=nonstopmode thesis.tex
    ```
