---
title: "Семинар Математическое моделирование, 2026-2027"
author: ["Dmitry S. Kulyabov"]
date: 2026-09-30T19:49:00+03:00
lastmod: 2026-12-24T18:24:00+03:00
tags: ["modeling"]
categories: ["science"]
draft: false
slug: "workshop-mathematical-modeling-2026-2027"
---

Семинар Математическое моделирование, 2026-2027.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Семинар Математическое моделирование, 2026-2 {#семинар-математическое-моделирование-2026-2}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.1</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-10-01 Чт&gt;</span></span> Кулябов Д. С. - Структура научного семинара {#кулябов-д-dot-с-dot-структура-научного-семинара}


#### <span class="section-num">1.1.1</span> Докладчик {#докладчик}

-   Кулябов, Дмитрий Сергеевич
-   доктор физико-математических наук
-   профессор кафедры ТВиК


#### <span class="section-num">1.1.2</span> Информация {#информация}

-   [Выступление: Структура научного семинара 2026-10-01]({{< relref "20261218T203100--выступление_структура_научного_семинара_2026_10_01.md" >}})
-   <https://events.rudn.ru/event/335/>
-   Структура научного семинара
-   Кулябов, Д. С.
-   д.ф.м.-н., профессор кафедры ТВиК ФФМиЕН РУДН

Обсуждаются цели и задачи научных семинаров.
Предлагаются варианты модификации семинара Математическое моделирование.

---

-   Structure of the research seminar
-   Kulyabov, D. S.
-   Doctor of Physical and Mathematical Sciences, Professor, Department of Probability Theory and Cybernetics, Faculty of Physics, Mathematics and Natural Sciences, RUDN University

The goals and objectives of research seminars are discussed.
Options for modifying the Mathematical Modeling seminar are proposed.


#### <span class="section-num">1.1.3</span> Видео {#видео}

{{< tabs "Кулябов Д. С. - Структура научного семинара" >}}

{{< tab "RuTube" >}}{{< rutube 5c4236703dd626a373cd296da4571d8b >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239688 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.2</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-10-08 Чт&gt;</span></span> Блинков Ю. А. - Ленивые вычисления для полиномов: структура Lazy и PolyLazy {#блинков-ю-dot-а-dot-ленивые-вычисления-для-полиномов-структура-lazy-и-polylazy}


#### <span class="section-num">1.2.1</span> Докладчик {#докладчик}

-   Блинков Ю.А.
-   доктор физико-математических наук
-   зав. каф. СГУ
-   e-mail: blinkovua@info.sgu.ru


#### <span class="section-num">1.2.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/334/>
-   Ленивые вычисления для полиномов: структура Lazy и PolyLazy
-   Блинков Ю. А.
-   д.ф.м.-н., зав. каф. СГУ
-   <https://github.com/blinkovua/GInv>

Доклад посвящён применению ленивых вычислений в задачах компьютерной алгебры при работе с полиномами. Рассматривается структура Lazy, представляющая отложенное умножение полинома на моном и коэффициент, и структура PolyLazy, организующая множество таких отложенных вычислений в кучу (max-heap) по старшему моному. Основная идея подхода состоит в том, чтобы не вычислять полином целиком сразу, а продвигаться по нему покомпонентно лишь по мере необходимости. Это позволяет эффективно обрабатывать сокращения членов полинома, избегать лишних умножений и сложений коэффициентов, а также работать с потенциально бесконечными рядами. В докладе описываются ключевые операции: метод next(), продвигающий ленивое вычисление на один шаг; канонизация вершины кучи (canonicalize_top()), объединяющая одинаковые мономы; операция редукции PolyLazy; а также алгоритм to_poly() для преобразования ленивого представления обратно в обычный полином. Приводится полный цикл работы и обсуждаются преимущества ленивого подхода.

---

-   Lazy Computations for Polynomials: The Lazy and PolyLazy Structures
-   Blinkov, Yu. A.
-   Doctor of Physics and Mathematics
-   Head. department SSU
-   <https://github.com/blinkovua/GInv>

The talk addresses the application of lazy computations to polynomials in computer algebra. We consider the Lazy structure, which represents a deferred multiplication of a polynomial by a monomial and a coefficient, and the PolyLazy structure, which organizes a collection of such deferred computations into a max-heap ordered by the leading monomial. The key idea is to avoid computing the entire polynomial at once and instead advance through it component by component only as needed. This enables efficient handling of term cancellations, avoids redundant multiplications and additions of coefficients, and supports work with potentially infinite series. The talk describes the main operations: the next() method, which advances the lazy computation by one step; canonicalization of the heap top (canonicalize_top()), which merges equal monomials; the PolyLazy reduction operation; and the to_poly() algorithm for converting the lazy representation back into an ordinary polynomial. A complete workflow is presented and the advantages of the lazy approach are discussed.


#### <span class="section-num">1.2.3</span> Видео {#видео}

{{< tabs "Блинков Ю. А. - Ленивые вычисления для полиномов: структура Lazy и PolyLazy" >}}

{{< tab "RuTube" >}}{{< rutube b2f4e99d0916aca2917d46c7e1639fb5 >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239693 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.3</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-10-15 Чт&gt;</span></span> Бааж О. - Устойчивое решение смешанной задачи для уравнения Пуассона с неоднородными граничными условиями первого рода в приложении к обратной задаче термографии {#бааж-о-dot-устойчивое-решение-смешанной-задачи-для-уравнения-пуассона-с-неоднородными-граничными-условиями-первого-рода-в-приложении-к-обратной-задаче-термографии}


#### <span class="section-num">1.3.1</span> Докладчик {#докладчик}

-   Обаида Бааж
-   аспирант Математического института им. С. М. Никольского, РУДН


#### <span class="section-num">1.3.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/336/>
-   Устойчивое решение смешанной задачи для уравнения Пуассона с неоднородными граничными условиями первого рода в приложении к обратной задаче термографии
-   Обаида Бааж
-   аспирант Математического института им. С. М. Никольского, РУДН

Рассматривается вариант обратной задачи термографии, приводящий к некорректно поставленной смешанной краевой задаче для уравнения Пуассона с данными Коши на поверхности достаточно общего вида. Предложен метод решения, основанный на сведении задачи к интегральному уравнению первого рода и использующий метод регуляризации Тихонова. Предлагаемый метод включает вычисление интеграла по поверхности, с которой снимается термограмма. В том случае, когда поверхность задана с погрешностью, возникает задача о вычислении нормали к поверхности, заданной приближенно. Для устойчивого вычисления нормали используется метод регуляризации в формулировке Морозова. Для приближенного решения обратной задачи доказана теорема сходимости к точному решению при стремлении к нулю погрешности в данных. Приводятся численные примеры решения задачи.

---

-   Stable solution of the mixed problem for the Poisson equation with non‑homogeneous boundary conditions of the first kind, applied to the inverse thermography problem
-   Obaida Baaj
-   Post Graduate Student of Nikolsky Mathematical Institute, RUDN University

A variant of the inverse thermography problem is considered, which leads to an ill-posed mixed boundary value problem for the Poisson equation with Cauchy data on a surface of a fairly general type. A solution method is proposed, based on reducing the problem to an integral equation of the first kind and using Tikhonov regularization. The proposed method involves calculating an integral over the surface from which the thermogram is taken. In the case where the surface is given with an error, a problem arises of calculating the normal to the surface, which is given approximately. For stable calculation of the normal, the regularization method in Morozov’s formulation is used. For an approximate solution to the inverse problem, a convergence theorem to the exact solution is proven as the error in the data approaches zero. Numerical examples of solving the problem are provided.


#### <span class="section-num">1.3.3</span> Видео {#видео}

{{< tabs "Бааж О. - Устойчивое решение смешанной задачи для уравнения Пуассона с неоднородными граничными условиями первого рода в приложении к обратной задаче термографии" >}}

{{< tab "RuTube" >}}{{< rutube bbc42575722f0243281089852a95cc3a >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239699 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.4</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-10-22 Чт&gt;</span></span> Геворкян М. Н. - Система ведения полезных заметок Zettelkasten {#геворкян-м-dot-н-dot-система-ведения-полезных-заметок-zettelkasten}


#### <span class="section-num">1.4.1</span> Докладчик {#докладчик}

-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН


#### <span class="section-num">1.4.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/340/>
-   Система ведения полезных заметок Zettelkasten
-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН

В небольшом докладе рассказывается о системе организации и ведения заметок под названием Zettelkasten (от немецкого Zettel --- записка и Kasten --- коробка). Изобретение основных принципов системы приписывается немецкому социологу Никласу Луману (1927-1998), который отличался большой публикационной активностью. В докладе описываются основные принципы системы, указываются некоторые тонкие места. Основные принципы довольно просты, но допускают различную реализацию как в электронном виде,так и вы аналоговом (бумажном).  Доклад может быть полезен студентам и аспирантам для организации своей научной работы.

---

-   The Zettelkasten system for keeping useful notes
-   Gevorkyan, Migran Nelsonovich
    -   Docent, PhD, Associate Professor
    -   Department of Probability Theory and Cybersecurity, RUDN University

A short report describes a system for organizing and taking notes called Zettelkasten (from the German word Zettel--- note and Kasten --- box). The invention of the basic principles of the system is attributed to the German sociologist Niklas Luhmann (1927-1998), who was notable for his great publishing activity. The report describes the basic principles of the system and points out some subtle points. The basic principles are quite simple, but they can be implemented in various ways, both electronically and in analog (paper) form. The report can be useful for students and postgraduates to organize their scientific work.


#### <span class="section-num">1.4.3</span> Видео {#видео}

{{< tabs "Геворкян М. Н. - Система ведения полезных заметок Zettelkasten" >}}

{{< tab "RuTube" >}}{{< rutube cdb658facf140fc9c4f2f13c1230195e >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239703 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.5</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-10-29 Чт&gt;</span></span> Геворкян М. Н. - Модель проективной геометрии RP3 {#геворкян-м-dot-н-dot-модель-проективной-геометрии-rp3}


#### <span class="section-num">1.5.1</span> Докладчик {#докладчик}

-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН


#### <span class="section-num">1.5.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/341/>
-   Модель проективной геометрии RP3
-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН

Доклад посвящен моделям проективной геометрии RPn. Данная модель строится для n-мерного проективного пространства с помощью (n+1)-мерного евклидова пространства. Последовательно рассмотрены модели для n=1,2,3. Основное внимание уделено RPn, как имеющей наибольшее прикладное значение. В рамках данной модели можно с помощью введения однородных координат развить аналитическую геометрию и описывать точки, прямые и плоскости в векторном виде.  Также рассмотрено проективное линейное преобразование, с помощью которого можно обобщить аффинные преобразования и, следовательно, преобразования подобия и движения (изометрии).

---

-   The RP3 model of projective geometry
-   Gevorkyan, Migran Nelsonovich
    -   Docent, PhD, Associate Professor
    -   Department of Probability Theory and Cybersecurity, RUDN University

The report is devoted to the RPn models of projective geometry. This model is constructed for an n-dimensional projective space using an (n+1)-dimensional Euclidean space. Models for n=1, 2, 3 are considered sequentially. The main focus is on RPn, as it has the greatest practical significance.  Within this model, it is possible to develop analytical geometry by introducing homogeneous coordinates and to describe points, lines, and planes in vector form.  The projective linear transformation is also considered, which can be used to generalize affine transformations and, consequently, similarity and motion (isometry) transformations.


#### <span class="section-num">1.5.3</span> Видео {#видео}

{{< tabs "Геворкян М. Н. - Модель проективной геометрии RP3" >}}

{{< tab "RuTube" >}}{{< rutube 227e3541c9d4a0fe6a4168d5bd16a61c >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239708 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.6</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-11-05 Чт&gt;</span></span> Аррохо Э. Э. - Численное решение уравнения Моргана {#аррохо-э-dot-э-dot-численное-решение-уравнения-моргана}


#### <span class="section-num">1.6.1</span> Докладчик {#докладчик}

-   Аррохо Эрнандес Эноэль
    -   аспирант
    -   кафедра математического моделирования и искусственного интеллекта РУДН


#### <span class="section-num">1.6.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/344/>
-   Численное решение уравнения Моргана
-   Аррохо Эрнандес Эноэль
    -   аспирант
    -   кафедра математического моделирования и искусственного интеллекта РУДН

Уравнение Моргана играет важную роль в теории градиентных линз, оно связывает переменный показатель преломления и траектории лучей. В работе рассматривается задача численного решения уравнения Моргана для проектирования тонкопленочной волноводной линзы Люнеберга с гарантированной точностью.  Решение уравнения Моргана требует численного расчета несобственного интеграла, который вычисляется с помощью метода прямоугольников. Результаты, полученные методом прямоугольников на сгущающихся сетках, уточняются с помощью метода Эйткена. В рамках метода Эйткена получается как численное значение несобственного интеграла, так и погрешность. Решение уравнения Моргана проводится с помощью модифицированного метода деления отрезка пополам, адаптированного к тому, что несобственный интеграл в правой части уравнения известен с заданной точностью.  В работе построен метод приближенного решения уравнения Моргана с гарантированной точностью, проведена серия расчетов для различных фокусных расстояний, достигнутая точность приближенного решения .

---

-   Numerical solution of Morgan equation
-   Arrokho Ernandes Enoel
-   PhD student
-   Department of Computational Mathematics and Artificial Intelligence of RUDN University

The Morgan equation plays important role in the theory of gradient-index lenses, relating the variable refractive index and ray trajectories. This work examines the numerical solution of the Morgan equation for the design of a thin-film waveguide Luneberg lens with guaranteed accuracy, which is the focus of this work.  Solving Morgan equation requires a numerical calculation of the improper integral, which is calculated using the rectangle rule. The results obtained using the rectangle rule on progressively finer grids are refined using Aitken's delta-squared process. Aitken's method yields both the numerical value of the improper integral and the error. Morgan equation is solved using a modified bisection method, adapted to the fact that the improper integral on the right-hand side of the equation is known with a given accuracy.  In this work, a method for an approximate solution of the Morgan equation with guaranteed accuracy is developed, a series of calculations for various focal lengths is carried out, a guaranteed accuracy of solving Morgan equation does not exceed .


#### <span class="section-num">1.6.3</span> Видео {#видео}

{{< tabs "Аррохо Э. Э. - Численное решение уравнения Моргана" >}}

{{< tab "RuTube" >}}{{< rutube 4715b7b300577db9436716697c096dad >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239710 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.7</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-11-12 Чт&gt;</span></span> Кулябов Д. С. - Модель Кэли-Кляйна и комплексные числа {#кулябов-д-dot-с-dot-модель-кэли-кляйна-и-комплексные-числа}


#### <span class="section-num">1.7.1</span> Докладчик {#докладчик}

-   Кулябов, Дмитрий Сергеевич
-   доктор физико-математических наук
-   профессор кафедры ТВиК


#### <span class="section-num">1.7.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/347/>
-   Модель Кэли-Кляйна и гиперкомплексные числа
-   Кулябов, Д. С.
-   д.ф.м.-н., профессор кафедры ТВиК ФФМиЕН РУДН

(Предпосылки) В проективной геометрии модель Кэли–Кляйна служит единым языком для описания евклидовой и неевклидовых геометрий, а её мероопределения естественно возникают в задачах классификации однородных метрических пространств. (Цель) Предполагается представить классификацию геометрий (эллиптический, параболический и гиперболический типы) на основе мероопределения и ввести    соответствующие комплексные числа. (Методы) Используется проективная модель с фиксированной квадрикой (абсолютом), отношение четырёх точек; тип мероопределения определяется сигнатурой абсолюта, точки параметризуются обычными комплексными, дуальными и двойными числами. (Результаты) Продемонстрировано, что эллиптическому случаю отвечает мнимый абсолют, параболическому --- вырожденный абсолют, гиперболическому --- вещественный абсолют. На плоскости возникает девять геометрий Кэли–Кляйна. (Выводы) Демонстрируется единое геометрико-алгебраическое описание трёх типов мероопределений, которое задает классификацию геометрий и комплексные числа, которые можно использовать для их описания.

---

-   The Cayley-Klein model and hypercomplex numbers
-   Kulyabov, D. S.
-   Doctor of Physical and Mathematical Sciences, Professor, Department of Probability Theory and Cybernetics, Faculty of Physics, Mathematics and Natural Sciences, RUDN University

(Background) In projective geometry, the Cayley–Klein model serves as a unified language for describing both Euclidean and non-Euclidean geometries, with its associated metrics (metrical structures) arising naturally in the classification of homogeneous metric spaces. (Purpose) The aim is to present a classification of geometries---specifically, elliptic, parabolic, and hyperbolic types---based on their metrical structures, and to introduce the corresponding complex number systems. (Methods) A projective model with a fixed quadric (the "absolute") is employed, utilizing the cross-ratio of four points; the type of metric is determined by the signature of the absolute, while points are parameterized using standard complex, dual, and double numbers. (Results) It is demonstrated that the elliptic case corresponds to an imaginary absolute, the parabolic case to a degenerate absolute, and the hyperbolic case to a real absolute. In the plane, this yields nine distinct Cayley–Klein geometries. (Conclusions) A unified geometric-algebraic description of the three types of metrics is presented, which provides a classification of these geometries along with the complex number systems suitable for their description.


#### <span class="section-num">1.7.3</span> Видео {#видео}

{{< tabs "Кулябов Д. С. - Модель Кэли-Кляйна и комплексные числа" >}}

{{< tab "RuTube" >}}{{< rutube 5aeb2b4942b9c54e6684bde5618ec132 >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239714 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.8</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-11-19 Чт&gt;</span></span> Бельхеева Р. К.  - Термодинамическое уравнение состояния для описания поведения пористой смеси {#бельхеева-р-dot-к-dot-термодинамическое-уравнение-состояния-для-описания-поведения-пористой-смеси}


#### <span class="section-num">1.8.1</span> Докладчик {#докладчик}

-   Бельхеева Р.К.
    -   доцент
    -   кафедра математического моделирования и искусственного интеллекта РУДН


#### <span class="section-num">1.8.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/346/>
-   Термодинамическое уравнение состояния для описания поведения пористой смеси
-   Бельхеева Р.К.
    -   доцент
    -   кафедра математического моделирования и искусственного интеллекта РУДН

В работе представлено развитие предложенного автором метода построения уравнения состояния термодинамически равновесной пористой смеси нескольких конденсированных компонентов, основанного на гипотезе аддитивности объемов ее составляющих. Выполнены  численные расчеты ударно–волнового нагружения и изоэнтропической разгрузки сплошных и пористых смесей, содержащих два и три конденсированных компонента. Проведено сравнение расчетных и экспериментальных ударных адиабат и изоэнтроп разгрузки. Показано, что полученное уравнение смеси, параметры которого выражаются через соответствующие параметры и массовые концентрации составляющих, достаточно точно описывает поведение многокомпонентных сред при распространении в них ударных волн, волн разгрузки и волн двойного сжатия.

---

-   Thermodynamic equation of state for describing the behavior of a porous mixture
-   Belkheeva, R.K.
-   Associate Professor
-   Department of Computational Mathematics and Artificial Intelligence of RUDN University

This paper presents a development of the author's proposed method for constructing an equation of state for a thermodynamically equilibrium porous mixture of several condensed components, based on the hypothesis of additivity of the component volumes. Numerical calculations of shock-wave loading and isentropic unloading of solid and porous mixtures containing two and three condensed components are performed. A comparison of the calculated and experimental shock adiabats and unloading isentropes is conducted. It is shown that the resulting mixture equation, whose parameters are expressed in terms of the corresponding parameters and mass concentrations of the components, accurately describes the behavior of multicomponent media during the propagation of shock waves, unloading waves, and double compression waves.


#### <span class="section-num">1.8.3</span> Видео {#видео}

{{< tabs "Бельхеева Р. К. - Термодинамическое уравнение состояния для описания поведения пористой смеси" >}}

{{< tab "RuTube" >}}{{< rutube 9592b733585968931d1d0e228b8efcee >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239717 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.9</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-11-26 Чт&gt;</span></span> Кислицына М. Ю. - Математическая модель коррекции ошибки статистической классификации текстов методом n-грамм {#кислицына-м-dot-ю-dot-математическая-модель-коррекции-ошибки-статистической-классификации-текстов-методом-n-грамм}


#### <span class="section-num">1.9.1</span> Докладчик {#докладчик}

-   Кислицына Мария Юрьевна
    -   м.н.с.
    -   Институт прикладной математики им. М.В. Келдыша РАН


#### <span class="section-num">1.9.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/345/>
-   Математическая модель коррекции ошибки статистической классификации текстов методом n-грамм
-   Кислицына Мария Юрьевна
    -   м.н.с.
    -   Институт прикладной математики им. М.В. Келдыша РАН

Доклад посвящён разработке и исследованию математической модели коррекции ошибок непараметрического распознавания текстов методом ближайшего эталона. Рассматриваемая задача приобретает особую актуальность в условиях большого числа классов, когда наряду с необходимостью повышения достоверности классификации возникает проблема распознавания объектов, не принадлежащих ни одному из известных классов. В связи с этим в работе предлагается подход, позволяющий оценивать надёжность результатов распознавания и корректировать ошибочные классификационные решения. Цель исследования состоит в построении математической модели, обеспечивающей такую коррекцию и выявление объектов открытого класса. Для теоретического обоснования и экспериментальной проверки модели рассматривается задача определения авторства художественных текстов на основе частотных распределений n-грамм.

В рамках исследования разработаны два непараметрических решающих правила, не требующих обучения на конкретной выборке, и сформулированы критерии оценки эффективности их применения в условиях закрытого и открытого классов. Предложенные методы реализованы в виде алгоритмов и программного комплекса, что позволило провести экспериментальное исследование на масштабном корпусе, включающем 8 287 авторов и 108 518 текстов общим объёмом около 34 млрд знаков. Результаты экспериментов подтвердили эффективность разработанной модели: её применение позволяет значительно снизить долю ошибочных ответов среди принятых решений. Полученные результаты имеют теоретическое значение для развития методов непараметрического распознавания и коррекции ошибок, а также могут быть использованы для повышения надёжности автоматической классификации текстовых данных.

---

-   A Mathematical Model for Correcting Errors in Statistical Text Classification Using n-Grams
-   Maria Kislitsyna
-   Junior Researcher
-   Keldysh Institute of Applied Mathematics, Russian Academy of Sciences

This paper is devoted to the development and investigation of a mathematical model for correcting errors in nonparametric text recognition using the nearest profile method. The problem is particularly relevant when the number of classes is large. For increasing classification accuracy, it becomes necessary to identify objects that do not belong to any of the known classes. Hence, the paper proposes an approach for assessing the reliability of recognition results and correcting erroneous classification decisions. The aim of the study is to construct a mathematical model that enables such corrections and the detection of objects belonging to an open-set class. For the theoretical justification and experimental validation of the model, the task of authorship attribution for literary texts is considered, based on the frequency distributions of character n-grams.

As part of the study, two nonparametric decision rules that do not require training on a specific sample were developed, and criteria were formulated for evaluating their effectiveness in closed-set and open-set settings. The proposed methods were implemented as algorithms and integrated into a software package, enabling an experimental study on a large-scale corpus comprising 8,287 authors and 108,518 texts, with a total volume of approximately 34 billion characters. The experimental results confirmed the effectiveness of the proposed model: its application substantially reduces the proportion of incorrect responses among accepted classification decisions. The findings are of theoretical significance for the development of nonparametric recognition and error-correction methods and may also be used to improve the reliability of automated text data classification.


#### <span class="section-num">1.9.3</span> Видео {#видео}

{{< tabs "Кислицына М. Ю. - Математическая модель коррекции ошибки статистической классификации текстов методом n-грамм" >}}

{{< tab "RuTube" >}}{{< rutube 5d0d01a9eec864179546fd8d66aa5a28 >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239721 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.10</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-12-03 Чт&gt;</span></span> Кулябов Д. С. - Простая модель процесса подготовки документов к защите {#кулябов-д-dot-с-dot-простая-модель-процесса-подготовки-документов-к-защите}


#### <span class="section-num">1.10.1</span> Докладчик {#докладчик}

-   Кулябов, Дмитрий Сергеевич
-   доктор физико-математических наук
-   профессор кафедры ТВиК


#### <span class="section-num">1.10.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/351/>
-   Простая модель процесса подготовки документов к защите диссертации
-   Кулябов, Д. С.
-   д.ф.-м.н., профессор кафедры ТВиК ФФМиЕН РУДН

В докладе показан способ упорядочить подготовку документов к защите диссертации с помощью простой процессной модели.
Этапы привязаны к срокам и ответственным, зависимости между задачами отражены в диаграмме Ганта и схемах активности.
На примере регламента РУДН разобраны типичные узкие места и риски.
Предложен готовый набор чек-листов для контроля готовности.
Материал может быть использован как шаблон для сопровождения аспирантов.

---

-   A simple model of the process of preparing documents for a thesis defense
-   Kulyabov, D. S.
-   Doctor of Physical and Mathematical Sciences, Professor, Department of Probability Theory and Cybernetics, Faculty of Physics, Mathematics and Natural Sciences, RUDN University

The report presents a method for streamlining the preparation of documents for a dissertation defense using a simple process model.
The stages are linked to specific deadlines and assigned responsibilities, while task dependencies are illustrated through a Gantt chart and activity diagrams.
Drawing on the regulations of RUDN University, the report examines common bottlenecks and risks.
A ready-to-use set of checklists for monitoring readiness is also provided.
This material can be used as a template for supporting postgraduate students.


#### <span class="section-num">1.10.3</span> Видео {#видео}

{{< tabs "Кулябов Д. С. - Структура научного семинара" >}}

{{< tab "RuTube" >}}{{< rutube 1b16f2199bb3e788cc5ddcbfc102959a >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239726 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.11</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-12-10 Чт&gt;</span></span> Кулябов Д. С. - Структура модельного подхода {#кулябов-д-dot-с-dot-структура-модельного-подхода}


#### <span class="section-num">1.11.1</span> Докладчик {#докладчик}

-   Кулябов, Дмитрий Сергеевич
-   доктор физико-математических наук
-   профессор кафедры ТВиК


#### <span class="section-num">1.11.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/355/>
-   Структура модельного подхода
-   Кулябов, Д. С.
-   д.ф.-м.н., профессор кафедры ТВиК ФФМиЕН РУДН

Предлагается единая схема строения модельного подхода как целостной стратегии построения и использования моделей в научном исследовании.
Любой модельный подход разложим на две части: операциональную и теоретическую.
Операциональная часть включает процедуры приготовления системы и измерения и может быть описана в терминах входных и выходных данных; теоретическая часть имеет двухслойную структуру --- модельный слой, задающий собственно исследуемую модель, и слой реализации, описывающий конкретную структуру эволюции системы.
Слой реализации выступает основным классификационным основанием.
Дополнительно рассматриваются вторичные классификации внутри реализации.
Предлагаемая структура позволяет описывать различные модельные стратегии.

---

-   Structure of the model-based approach
-   Kulyabov, D. S.
-   Doctor of Physical and Mathematical Sciences, Professor, Department of Probability Theory and Cybernetics, Faculty of Physics, Mathematics and Natural Sciences, RUDN University

A unified framework for the "model-based approach"---conceived as a comprehensive strategy for constructing and employing models in scientific research---is proposed.
Any model-based approach can be decomposed into two components: the operational and the theoretical.
The operational component encompasses procedures for preparing the system and conducting measurements, and can be described in terms of input and output data. The theoretical component possesses a two-layered structure: a "model layer," which defines the model under investigation, and an "implementation layer," which describes the specific structure of the system's evolution.
The implementation layer serves as the primary basis for classification.
Additionally, secondary classifications within the implementation layer are considered.
The proposed structure provides a means to describe various model-based strategies.


#### <span class="section-num">1.11.3</span> Видео {#видео}

{{< tabs "Кулябов Д. С. - Структура модельного подхода" >}}

{{< tab "RuTube" >}}{{< rutube ade429c1c3d6390e53fe9c998e6327ee >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239735 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.12</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-12-17 Чт&gt;</span></span> Кулябов Д. С. - Методический разбор паспорта специальности 1.2.2 {#кулябов-д-dot-с-dot-методический-разбор-паспорта-специальности-1-dot-2-dot-2}


#### <span class="section-num">1.12.1</span> Докладчик {#докладчик}

-   Кулябов, Дмитрий Сергеевич
-   доктор физико-математических наук
-   профессор кафедры ТВиК


#### <span class="section-num">1.12.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/356/>
-   Методический разбор паспорта специальности 1.2.2
-   Кулябов, Д. С.
-   д.ф.-м.н., профессор кафедры ТВиК ФФМиЕН РУДН

Предпосылки. Специальность 1.2.2 унаследовала от 05.13.18 концепцию вычислительного эксперимента и триаду «модель---алгоритм---программа», однако в новом паспорте опущены существенные нормы: перечень областей, не входящих в специальность, требование соответствия не менее чем трём пунктам. Триада эксплицирует лишь часть методологического контура, и рецензенты лишены опоры для разграничения моделирования и работ о моделях конкретных предметных областей.
Цель. Разработать методический разбор паспорта 1.2.2: восстановить утраченные нормы, предложить полную структуру исследования и проверяемые критерии соответствия.
Методы. Сопоставительный анализ паспортов 1.2.2 и 05.13.18; реконструкция методологии вычислительного эксперимента по работам А. А. Самарского.
Результаты. Предложена полная структура исследования: обобщённая экспериментальная схема «приготовление--- теория---вычислитель---измерение»: теоретическая часть охватывает содержательную модель и её математическую реализацию, вычислитель внутренне воспроизводит ту же схему. Показано, что триада Самарского есть свёртка этой структуры: содержательная модель и оба измерительных слоя в ней не эксплицированы. Сформулированы критерий разграничения методов и предметных моделей (новизна --- в методах и программной реализации), чек-лист рецензента, требования к комплексу программ.
Выводы. Восстановленные нормы и структурная схема образуют целостную методическую рамку для экспертизы диссертаций и подготовки авторов.

---

-   A methodological analysis of the research field passport 1.2.2
-   Kulyabov, D. S.
-   Doctor of Physical and Mathematical Sciences, Professor, Department of Probability Theory and Cybernetics, Faculty of Physics, Mathematics and Natural Sciences, RUDN University

Background. Field 1.2.2 inherited from 05.13.18 the computational experiment concept and the triad “model---algorithm---program”, yet the new passport omits substantial norms: the list of excluded research areas and the requirement to match at least three passport items. The triad explicates only part of the methodological framework, leaving reviewers without a basis for distinguishing modeling proper from studies on models of specific subject domains.
Objective. To develop a methodological analysis of the 1.2.2 passport: to restore the lost norms, propose a complete study structure, and formulate verifiable compliance criteria.
Methods. Comparative analysis of the 1.2.2 and 05.13.18 passports; reconstruction of the computational experiment methodology from the works of A. A. Samarskii.
Results. A complete study structure is proposed as a generalized experimental scheme “preparation---theory---computer---measurement”: the theoretical part covers a conceptual model and its mathematical representation, while the computer internally reproduces the same scheme. The Samarskii triad is shown to be a contraction of this structure, with the conceptual model and both measurement layers remaining unexplicated. The paper formulates a criterion for distinguishing modeling methods from subject-domain models (novelty lies in methods and software), a reviewer's checklist, and software requirements.
Conclusion. The restored norms and structural scheme form a coherent methodological framework for dissertation review and author training.


#### <span class="section-num">1.12.3</span> Видео {#видео}

{{< tabs "Кулябов Д. С. - Структура модельного подхода" >}}

{{< tab "RuTube" >}}{{< rutube 0e9dd08bf2f81d99cc4c161d7b8cf405 >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239736 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


### <span class="org-todo done DONE">DONE</span> <span class="section-num">1.13</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2026-12-24 Чт&gt;</span></span> Геворкян М. Н. - Проективная геометрическая алгебра: предварительные сведения {#геворкян-м-dot-н-dot-проективная-геометрическая-алгебра-предварительные-сведения}


#### <span class="section-num">1.13.1</span> Докладчик {#докладчик}

-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН


#### <span class="section-num">1.13.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/358/>
-   Проективная геометрическая алгебра: предварительные сведения
-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН

В данном докладе излагаются предварительные сведения, необходимые для более полного понимания формализма проективной геометрической алгебры (PGA).
PGA строится на основе четырехмерного евклидова пространства с вырожденной диагональной метрикой (1,1,1,0), поэтому методологически более правильно прежде познакомится с вариантами геометрических алгебр, построенных на пространствах с невырожденной метрикой.
Геометрическая алгебра строится на основе конкретных реализаций алгебр Грассмана (внешнее произведение) и Клиффорда (геометрическое произведение).
В предварительном докладе рассматриваются обе эти алгебры, построенные на базе двумерного и трехмерного евклидовых пространств с невырожденными метриками (1,1) и (1,1,1).
Показывается, как в рамках алгебры Грассмана можно построить операции, эквивалентные векторному и смешанному произведениям, ориентированной площади и ориентированному объему, а в рамках алгебры Клиффорда построить объекты, изоморфные комплексным числам и кватернионам, а значит и описать вращение абсолютного твердого тела на плоскости и в пространстве.
В заключении дается мотивация использования четырехмерного евклидова пространства для построения проективной геометрической алгебры.

---

-   Projective Geometric Algebra: Preliminary Information
-   Gevorkyan, Migran Nelsonovich
    -   Docent, PhD, Associate Professor
    -   Department of Probability Theory and Cybersecurity, RUDN University

This report presents the preliminary information necessary for a more complete understanding of the formalism of Projective Geometric Algebra (PGA).
PGA is based on a four‑dimensional Euclidean space with a degenerate diagonal metric (1,1,1,0), so it is methodologically more appropriate to first familiarize oneself with the variants of geometric algebras built on spaces with a non‑degenerate metric.
Geometric algebra is built on the basis of specific realizations of Grassmann algebras (exterior product) and Clifford algebras (geometric product).
The preliminary report examines both of these algebras, constructed on the basis of two‑dimensional and three‑dimensional Euclidean spaces with non‑degenerate metrics (1,1) and (1,1,1).
It is shown how, within the framework of Grassmann algebra, one can construct operations equivalent to the vector and mixed products, oriented area, and oriented volume, and within the framework of Clifford algebra, one can construct objects isomorphic to complex numbers and quaternions, and therefore describe the rotation of an absolute rigid body in the plane and in space.
In conclusion, a motivation is provided for using four‑dimensional Euclidean space to construct projective geometric algebra.


#### <span class="section-num">1.13.3</span> Видео {#видео}

{{< tabs "Геворкян М. Н. - Проективная геометрическая алгебра: предварительные сведения" >}}

{{< tab "RuTube" >}}{{< rutube dbfdc64986699a5c9dbeb926db583967 >}}{{< /tab >}}

{{< tab "VKvideo" >}}{{< vkvideo oid=-230024722 id=456239739 hd=2 >}}{{< /tab >}}

{{< /tabs >}}


## <span class="section-num">2</span> Семинар Математическое моделирование, 2027-1 {#семинар-математическое-моделирование-2027-1}


### <span class="org-todo todo TODO">TODO</span> <span class="section-num">2.1</span> <span class="timestamp-wrapper"><span class="timestamp">&lt;2027-01-21 Чт&gt;</span></span> Геворкян М. Н. - Проективная геометрическая алгебра: алгебра Грассмана {#геворкян-м-dot-н-dot-проективная-геометрическая-алгебра-алгебра-грассмана}


#### <span class="section-num">2.1.1</span> Докладчик {#докладчик}

-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН


#### <span class="section-num">2.1.2</span> Информация {#информация}

-   <https://events.rudn.ru/event/359/>
-   Проективная геометрическая алгебра: алгебра Грассмана
-   Геворкян Мигран Нельсонович
    -   доцент, к.ф.-м.н, доцент
    -   кафедра теории вероятностей и кибербезопасности РУДН

Данный доклад посвящен проективной геометрической алгебры (PGA) и основывается на книге Projective Geometric Algebra Illuminated за авторством Эрика Ленгеля.
В книге автор изложил свой подход к построению PGA, который, на наш взгляд, имеет целый ряд достоинств по сравнению с другими формализмами.
В данном докладе подробно рассматривается материал второй главы книги, в которой излагается часть формализма, основанная на алгебре Грассмана.
Эта часть формализма самодостаточна и позволяет решать весь спектр задач, касающихся взаимного расположения точек, прямых и плоскостей, их взаимного проектирования (перспективного и параллельного), вычисления углов, длин и расстояний.
Можно сказать, что автор строит предметно-ориентированный математический формализм, что выливается во введение большого числа дополнительных операций, что усложняет восприятие материала.
Также, из-за системного использования принципа двойственности, и без того не малое количество операций удваивается.
Хотя основной акцент сделан на трехмерном проективном пространстве, автор все основные формулы записывает в инвариантном относительно размерности пространства виде, сохраняя только требование ортонормированности базиса.

---

-   Projective Geometric Algebra: Grassmann Algebra
-   Gevorkyan, Migran Nelsonovich
    -   Docent, PhD, Associate Professor
    -   Department of Probability Theory and Cybersecurity, RUDN University

This report is devoted to Projective Geometric Algebra (PGA) and is based on the book Projective Geometric Algebra Illuminated by Eric Lengyel.
In the book, the author presents his approach to constructing PGA, which, in our view, has a number of advantages compared to other formalisms.
This report provides a detailed examination of the material in the second chapter of the book, which outlines the part of the formalism based on Grassmann algebra.
This part of the formalism is self‑contained and allows solving the entire range of problems related to the relative positions of points, lines, and planes, their mutual projection (perspective and parallel), and the calculation of angles, lengths, and distances.
It can be said that the author builds a subject‑oriented mathematical formalism, which results in the introduction of a large number of additional operations, making the material more difficult to understand.
Also, due to the systematic use of the duality principle, the already considerable number of operations is doubled.
Although the main focus is on three‑dimensional projective space, the author writes all the main formulas in a form that is invariant with respect to the dimensionality of the space, retaining only the requirement of an orthonormal basis.
