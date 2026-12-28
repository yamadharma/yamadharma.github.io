---
title: "Org-roam. Экспорт в Hugo slides"
author: ["Dmitry S. Kulyabov"]
date: 2026-12-20T17:48:00+03:00
lastmod: 2026-12-20T18:11:00+03:00
tags: ["org-mode", "org-roam", "markdown", "hugo"]
categories: ["computer-science"]
draft: false
slug: "org-roam-hugo-slides"
---

Org-roam. Экспорт в Hugo slides.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Заголовок для слайда {#заголовок-для-слайда}

-   Слайд экспортируется в следующем виде:
    ```markdown
    ---
    title: "Слайды к докладу"
    date: 2027-05-20
    type: slides
    slides:
      theme: black
      highlight_style: dracula
    ---
    # Первый слайд

    ---

    ## Второй слайд
    ```

<!--listend-->

-   Экспортируем через ox-hugo.
-   Один org-файл с поддеревьями.
-   Каждое поддерево экспортируется как один Markdown-файл.

-   Заголовок org-файла:

<!--listend-->

```org
#+hugo_base_dir: ~/sites/my-hugoblox-site/
#+hugo_front_matter_format: yaml
#+author:

* Слайды к докладу
:PROPERTIES:
:EXPORT_FILE_NAME: my-talk
:EXPORT_HUGO_SECTION: slides
:EXPORT_HUGO_CUSTOM_FRONT_MATTER: :slides :theme "black" :highlight_style "dracula"
:END:

```

Несколько важных нюансов:

-   **`EXPORT_HUGO_CUSTOM_FRONT_MATTER`** --- единственный способ донести из org нестандартные поля (`event`, `location`, `slides`, вложенный `slides.theme` --- вложенность в ox-hugo пишется как `:slides :theme "black"`).
-   **Разделитель слайдов `---`** конфликтует с org (в org это кандидат в heading/список), поэтому тело презентации надёжнее целиком заворачивать в `#+begin_export md … #+end_export` --- оно попадёт в Markdown «как есть». Шорткоды reveal.js (`{{< slide >}}`, фрагменты, заметки) тоже кладите в этот блок.
-   **`#+author:`** в шапке файла стоит очистить, чтобы ox-hugo не писал поле author туда, где вам не нужно.
-   Экспорт: `C-c C-e H A` --- все поддеревья разом; точечный экспорт одного поддерева --- `C-c C-e H H`. Есть `org-hugo-auto-export-mode` --- пересборка Markdown при каждом сохранении. [`14`](https://ox-hugo.scripter.co/)
-   В настройках Hugo нужно разрешить HTML в Markdown (`markup.goldmark.renderer: unsafe = true`), иначе содержимое из export-блоков, особенно со шорткодами, будет экранироваться.

Альтернатива без ox-hugo: Hugo умеет нативно читать `.org` с front matter в org-ключах (`#+TITLE:`, `#+DATE:`), но для специфичных полей HugoBlox (вложенный `slides`, `date_end`, `event`) ox-hugo с кастомным front matter заметно удобнее --- он и был создан под Academic-тему.

Могу собрать полный рабочий org-шаблон под ваш сайт с обеими страницами и виджетом «Talks» на главной --- скажите только, какой формат front matter у вас используется (TOML или YAML).


## <span class="section-num">2</span> Автоматическое преобразование в слайд {#автоматическое-преобразование-в-слайд}

-   Код для экспорта:
    ```emacs-lisp
    (defun ecf/org-clean-title-for-slug (raw-title)
      "Очищает строку заголовка Org-mode от ссылок, TODO, тегов и форматирования."
      (let ((title raw-title))
        ;; 1. Убираем ключевые слова TODO/DONE в начале
        (setq title (replace-regexp-in-string
                     (concat "^" (regexp-opt org-todo-keywords-1 t) "\\b[ \t]*")
                     "" title))
        ;; 2. Убираем теги в конце строки (:tag1:tag2:)
        (setq title (replace-regexp-in-string "[ \t]+:[[:alnum:]_@#%:]+:[ \t]*$" "" title))
        ;; 3. Убираем приоритеты [#A]
        (setq title (replace-regexp-in-string "\\[#[A-Z0-9]\\][ \t]*" "" title))
        ;; 4. Преобразуем Org-ссылки [[url][Описание]] -> Описание, [[url]] -> url
        (setq title (org-link-display-format title))
        ;; 5. Убираем маркеры inline-форматирования (*bold*, /italic/, =code=, ~verbatim~, _underline_, +strike+)
        (setq title (replace-regexp-in-string
                     "\\(?:^\\|[ \t(\[{]\\)\\([*/=_~+]\\)\\([^ \t\n].*?\\)\\1\\(?:$\\|[ \t.,;:!?)\]}]\\)"
                     " \\2 " title))
        ;; 6. Схлопываем лишние пробелы по краям и внутри
        (string-trim (replace-regexp-in-string "[ \t]+" " " title))))

    (defun ecf/ox-hugo-auto-slides (backend)
      "Автоматически превращает ** в разделы, а *** в слайды с авто-ID и параметрами фона для HugoBlox."
      (when (and (eq backend 'hugo)
                 (string= (org-entry-get nil "EXPORT_HUGO_TYPE" t) "slides"))
        (save-excursion
          (goto-char (point-min))
          (let ((end (copy-marker (point-max)))
                (first-slide t))
            (while (re-search-forward "^\\(\\*\\{2,3\\}\\) \\(.*\\)$" end t)
              (let* ((level (length (match-string 1)))
                     (raw-title (match-string 2))
                     (clean-title (ecf/org-clean-title-for-slug raw-title))
                     (slug (if (fboundp 'org-hugo-slug)
                               (org-hugo-slug clean-title)
                             (replace-regexp-in-string "[^[:alnum:]]+" "-" (downcase clean-title))))
                     (bg-color (org-entry-get nil "SLIDE_BG_COLOR"))
                     (bg-image (org-entry-get nil "SLIDE_BG_IMAGE"))
                     (params (list (format "id=%S" slug))))
                (when bg-color
                  (setq params (append params (list (format "background-color=%S" bg-color)))))
                (when bg-image
                  (setq params (append params (list (format "background-image=%S" bg-image)))))
                (beginning-of-line)
                (if first-slide
                    (setq first-slide nil)
                  (insert "\n-----\n"))
                (when (or (= level 3) bg-color bg-image)
                  (insert (format "@@hugo:{{</* slide %s */>}}@@\n" (string-join params " "))))
                (forward-line 1)))
            (set-marker end nil)))))

    (add-hook 'org-export-before-parsing-functions #'ecf/ox-hugo-auto-slides)
    ```


### <span class="section-num">2.1</span> Пример экспорта {#пример-экспорта}

```org-mode
* Моя презентация
:PROPERTIES:
:EXPORT_HUGO_BUNDLE: my-talk
:EXPORT_FILE_NAME: index
:EXPORT_HUGO_TYPE: slides
:END:

** Раздел 1: Введение
:PROPERTIES:
:SLIDE_BG_COLOR: #1a202c
:END:

*** Архитектура системы
Контент слайда.
Экспортируется как: {{< slide id="arhitektura-sistemy" >}}

*** Схема работы
:PROPERTIES:
:SLIDE_BG_IMAGE: diagram-bg.png
:END:
Контент слайда с фоновым изображением.
Экспортируется как: {{< slide id="shema-raboty" background-image="diagram-bg.png" >}}
```


### <span class="section-num">2.2</span> Использование {#использование}

-   Презентация пишется без разделителей.
-   Заголовок `**` (уровень 2)
    -   Перед ним вставляется `-----` (кроме самого первого заголовка в презентации).
    -   В Markdown он становится заголовком `#`.
    -   Это слайд с названием секции.
-   Заголовок `***` (уровень 3)
    -   Перед ним вставляются `-----` и шорткод `{{< slide >}}`.
    -   В Markdown он становится заголовком `##`.
    -   Открывается как слайд.


## <span class="section-num">3</span> Уменьшение размера таблицы {#уменьшение-размера-таблицы}

-   Для конкретной таблицы можно уменьшить размер шрифта:
    ```org-mode
    #+attr_html: :style font-size: 0.6em; width: 100%;
    | Колонка 1        | Колонка 2 | Колонка 3 | Колонка 4 |
    |------------------+-----------+-----------+-----------|
    | Длинное значение | Ещё текст | Данные    | Результат |
    ```
