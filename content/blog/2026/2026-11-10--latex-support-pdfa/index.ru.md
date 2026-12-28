---
title: "LaTeX. Поддержка  PDF/A"
author: ["Dmitry S. Kulyabov"]
date: 2026-11-10T20:50:00+03:00
lastmod: 2026-11-10T22:11:00+03:00
draft: false
slug: "latex-support-pdfa"
---

LaTeX. Поддержка  PDF/A.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   [Стандарт PDF/A]({{< relref "../notes/public/2021/20210730104700-стандарт_pdf_a.md" >}})


## <span class="section-num">2</span> Пакет pdfx {#пакет-pdfx}

-   [LaTeX. Пакет pdfx]({{< relref "../notes/public/2021/20210730112500-latex_пакет_pdfx.md" >}})
-   Самый распространённый способ.
-   Поддерживает `pdfTeX`, `LuaTeX` и `XeTeX`.
-   Пакет помогает создавать документы, соответствующие стандартам PDF/X и PDF/A.
-   Не поддерживает тегированный pdf ([Тегированный pdf]({{< relref "../notes/public/2026/20260403T214100--тегированныи_pdf.md" >}})).


## <span class="section-num">3</span> Утилита latex2pdfa {#утилита-latex2pdfa}

-   Репозиторий: <https://github.com/absadiki/latex2pdfa>
-   Автоматизирует процесс компиляции и добавления метаданных, избавляя от ручной работы.
-   Использует пакет pdfx.
-   Автоматически генерирует файл `.xmpdata` и компилирует проект.
-   По умолчанию создаётся файл, соответствующий стандарту PDF/A-1b.
-   Можно указать другой уровень соответствия с помощью флага `--conformance-level` (например, `--conformance-level a-2b`).

-   Установите утилиту:
    ```shell
    pip install latex2pdfa
    ```

-   Запустите:
    ```shell
    latex2pdfa path/to/your/main.tex
    ```


## <span class="section-num">4</span> Встроенный метод `\DocumentMetadata` {#встроенный-метод-documentmetadata}

-   Команда `\DocumentMetadata` должна быть вызвана до `\documentclass`.
-   В ней вы указывается версия стандарта PDF/A.
-   Метод поддерживает `A-1b`, `A-2a`, `A-2b`, `A-2u`, `A-3a`, `A-3b`, `A-3u`, `A-4` и `A-4F`.
-   Рекомендуется использовать `LuaLaTeX` (предпочтительно) или `pdfLaTeX`.
    ```tex
    \DocumentMetadata
      {
        pdfversion = 1.7,      % Версия PDF (для PDF/A-2 и 3 обычно 1.7)
        pdfstandard = A-2b,    % Стандарт: PDF/A-2b
        % lang = ru-RU,        % Язык документа (рекомендуется)
      }
    \documentclass{article}

    \begin{document}
    Привет, мир! Это PDF/A-2b документ.
    \end{document}
    ```


## <span class="section-num">5</span> Пакет `pdfathesis` {#пакет-pdfathesis}

-   Сайт: <https://www.mun.ca/math/graduate-students/thesis-help/>

-   Ориентирован на создание PDF/A-1b
-   Пакет генерирует дополнительные файлы.
-   Делает постобработку с помощью Ghostscript для получения финального PDF/A-файла.


## <span class="section-num">6</span> Пакет `hyperxmp` {#пакет-hyperxmp}

-   CTAN: <https://ctan.org/pkg/hyperxmp>
-   Инструмент для работы с метаданными.
-   Его основная задача --- встраивание XMP-метаданных в PDF.
-   В какой-то степени альтернатив `pdfx`.
-   Сам по себе `hyperxmp` не делает документ PDF/A-совместимым.
-   Для этого его необходимо использовать в связке с другими пакетами или настройками, например, с опцией `pdfa` пакета `hyperref`.
-   Не поддерживает тегированные pdf.


## <span class="section-num">7</span> Постобработка с помощью Ghostscript {#постобработка-с-помощью-ghostscript}

-   Пример команды:

<!--listend-->

```shell
gs -q -dNOPAUSE -dBATCH -sDEVICE=pdfwrite \
   -dPDFA=2 \
   -sColorConversionStrategy=UseDeviceIndependentColor \
   -sProcessColorModel=DeviceRGB \
   -sOutputFile=output-pdfa.pdf \
   input.pdf
```


## <span class="section-num">8</span> Проверка {#проверка}

-   После компиляции рекомендуется проверить полученный PDF-файл на соответствие стандарту с помощью специализированных инструментов, например veraPDF.
