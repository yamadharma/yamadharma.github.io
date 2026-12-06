---
title: "Обновление деривативов RedHat"
author: ["Dmitry S. Kulyabov"]
date: 2024-09-12T12:48:00+03:00
lastmod: 2026-12-04T22:03:00+03:00
tags: ["redhat", "linux", "sysadmin"]
categories: ["computer-science"]
draft: false
slug: "redhat-derivatives-update"
---

Обновление деривативов RedHat.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}


### <span class="section-num">1.1</span> Проект ELevate {#проект-elevate}

-   Сайт: <https://almalinux.org/elevate/>
-   Документация: <https://wiki.almalinux.org/elevate/>
-   Поддерживает следующие пути обновления и миграции:
    -   обновление с CentOS 6 до CentOS 7;
    -   обновление с CentOS 7 до AlmaLinux 8, CentOS Stream 8, Euro Linux 8, Oracle Linux 8 или Rocky Linux 8;
    -   обновление Scientific Linux 7 до AlmaLinux 8;
    -   обновление с 8.x до 9.x в том же дистрибутиве;
    -   миграция на Oracle Linux 9 доступна с утилитой Oracle Leapp.


#### <span class="section-num">1.1.1</span> Scientific Linux 7 {#scientific-linux-7}

-   Scientific Linux 7 была последняя поддерживаемая версия.
-   Они рекомендуют обновляться на AlmaLinux:
    -   <https://listserv.fnal.gov/scripts/wa.exe?A2=ind2212&L=SCIENTIFIC-LINUX-USERS&P=78>
    -   <https://scientificlinux.org/category/uncategorized/fermilab-cern-recommendation-for-linux-distribution/>


### <span class="section-num">1.2</span> Предварительные действия {#предварительные-действия}

-   Определите версию операционной системы:
    ```shell
    cat /etc/os-release
    ```


## <span class="section-num">2</span> 6 → 7 {#6-7}


### <span class="section-num">2.1</span> Обновление Centos 6 до Centos 7 {#обновление-centos-6-до-centos-7}


#### <span class="section-num">2.1.1</span> Общая информация {#общая-информация}

-   Процесс состоит из двух последовательных обновлений:
    -   CentOS 6.10 → CentOS 7.2.1511.
        -   Начиная с этой версии CentOS 7 поддерживает необходимый инструментарий для миграции.
        -   Обновление производится с помощью инструментария RedHat.
    -   CentOS 7.2.1511 → CentOS 7.9.2009.
        -   Финальное обновление до последней версии в ветке CentOS 7.
-   Архитектура: Только `x86_64`
-   Версия: Установлена последняя версия CentOS 6.10.
-   <https://wiki.almalinux.org/elevate/ELevating-CentOS6-to-CentOS7.html>


#### <span class="section-num">2.1.2</span> Обновление CentOS 6.10 до CentOS 7.2.1511 {#обновление-centos-6-dot-10-до-centos-7-dot-2-dot-1511}

<!--list-separator-->

1.  Переключение репозитория

    -   Замените текущий файл репозитория на актуальный архивный:
        ```shell
        sudo curl https://repo.almalinux.org/elevate/el6/centos6-vault.repo -o /etc/yum.repos.d/CentOS-Base.repo
        ```

<!--list-separator-->

2.  Установка инструментов

    -   Обновите все пакеты до последней версии в CentOS 6 и установите пакеты ELevate:

    <!--listend-->

    ```shell
    sudo yum -y update
    ```

    -   Проверяем версию
        ```shell
        sudo cat /etc/centos-release
        # Ожидаемый вывод: CentOS release 6.10 (Final)
        ```

    -   Устанавливаем пакет с конфигурацией репозиториев ELevate:
        ```shell
        sudo yum -y install https://repo.almalinux.org/elevate/elevate-release-latest-el6.noarch.rpm
        ```

    -   Устанавливаем инструменты для миграции:
        ```shell
        sudo yum -y install redhat-upgrade-tool preupgrade-assistant-contents
        ```

<!--list-separator-->

3.  Предварительная проверка (pre-upgrade check)

    -   Анализ системы и создание отчёта о потенциальных проблемах при обновлении:
        ```shell
        sudo preupg
        ```

    -   После выполнения будет создан файл `/root/preupgrade/result.html`.
    -   Можно вывести список рисков на консоль:
        ```shell
        sudo preupg --riskcheck --verbose
        ```

    -   Или в web-броузере:
        ```shell
        sudo lynx /root/preupgrade/result.html
        ```

    рисках и следовать инструкциям по их устранению.

<!--list-separator-->

4.  Как интерпретировать отчет `preupg`

    <!--list-separator-->

    1.  Структура отчёта

        -   В отчете каждый результат проверки помечается одним из кодов, которые указывают на уровень риска и необходимые действия:

        -   `PASS`: проблем не обнаружено.
        -   `FAIL`: обнаружена несовместимость, которую необходимо проверить и, скорее всего, исправить вручную.
            -   Игнорирование `FAIL` может привести к неработающей системе после обновления.
        -   `FIXED`: найдена проблема, и `preupg` смог автоматически найти для нее решение.
            -   Это решение не применяется автоматически.
            -   Нужно будет выполнить скрипты из каталога `/root/preupgrade/cleanconf` или другие рекомендуемые действия, возможно, уже после обновления.
        -   `INFORMATIONAL`: полезная информация.
            -   Действий обычно не требует.
        -   `NOT_APPLICABLE`: проверка не применима к системе (например, тестируемый пакет не установлен).
        -   `ERROR`: ошибка в самом инструменте `preupg`.
            -   В этом случае отчет может быть неполным, и его стоит перепроверить.

    <!--list-separator-->

    2.  Анализ рисков (`riskcheck`)

        -   Вместо того чтобы просматривать весь HTML-файл, выполните в консоли команду, которая выведет только самые критичные риски:
            ```shell
            sudo preupg --riskcheck --verbose
            ```

        -   Эта команда покажет только риски уровней `HIGH` и `EXTREME`:
            -   `EXTREME`: обнаружена несовместимость, которая делает обновление невозможным.
                -   Рекомендуется чистая установка новой системы вместо попытки обновления.
            -   `HIGH`: высокий риск.
                -   Проблему необходимо устранить перед запуском `redhat-upgrade-tool`, иначе обновление может привести к сломанной системе.

    <!--list-separator-->

    3.  Что делать после анализа

        -   Устраните проблемы
            -   Для каждой найденной проблемы (`FAIL` или `HIGH` риск) в отчете `result.html` будет раздел «Remediation» с конкретными инструкциями по исправлению.
            -   Также обратите внимание на раздел «Post-upgrade tasks» --- это задачи, которые нужно будет выполнить уже после обновления.
        -   Перезапустите `preupg`
            -   После того как вы исправите все проблемы, обязательно запустите `preupg` снова.
            -   Если при повторном запуске не будет новых проблем, значит, систему можно обновлять.

<!--list-separator-->

5.  Запуск процесса обновления

    -   Используем репозиторий CentOS (любой из):
        -   <https://mirror.yandex.ru/centos/7.2.1511/os/x86_64/>
        -   <https://vault.centos.org/7.2.1511/os/x86_64/>

    <!--listend-->

    -   Импортируйте GPG-ключ и запустите обновление:

    <!--listend-->

    ```shell
    sudo rpm --import https://mirror.yandex.ru/centos/7.2.1511/os/x86_64/RPM-GPG-KEY-CentOS-7
    ```

    -   Запуск обновления:
        ```shell
        sudo redhat-upgrade-tool --network=7 --cleanup-post --instrepo=https://mirror.yandex.ru/centos/7.2.1511/os/x86_64/
        ```

        -   Опция `--cleanup-post` автоматически попытается удалить оставшиеся пакеты от CentOS 6 после завершения миграции.

<!--list-separator-->

6.  Перезагрузка и завершение

    -   После завершения работы инструмента перезагрузите систему:
        ```shell
        sudo reboot
        ```

    -   Система перезагрузится дважды.
    -   При первой перезагрузке в меню GRUB появится пункт `System Upgrade (redhat-upgrade-tool)`, в который нужно загрузиться.
    -   Процесс обновления продолжится, и после второй перезагрузки вы должны увидеть приглашение ко входу.
    -   Войдите в систему и проверьте версию:
        ```shell
        cat /etc/centos-release
        # Ожидаемый вывод: CentOS Linux release 7.2.1511 (Core)
        ```

<!--list-separator-->

7.  Ошибки при перезагрузке

    <!--list-separator-->

    1.  LVM

        -   После перезагрузки для обновления система падает в аварийную оболочку.
        -   Не подхватились тома LVM.
        -   Можно вручную активировать логические тома LVM:
            ```shell
            lvm vgscan
            lvm vgchange -ay
            ```

        -   После этого продолжить загрузку, введя `exit`.

<!--list-separator-->

8.  Очистка после первого этапа

    -   Проверьте, не осталось ли пакетов от CentOS 6:
        ```shell
        sudo rpm -qa | grep el6
        ```
    -   Можно удалить (но лучше вначале понять, нужно ли удалять или обновлять):
        ```shell
        sudo rpm -qa | grep el6 | xargs -l1 yum -y remove
        ```

    -   Удалите пакет `elevate-release`, который больше не нужен:
        ```shell
        sudo yum -y remove elevate-release redhat-upgrade-tool
        ```

    -   Удаление старого файла репозитория (если он есть):
        ```shell
        sudo rm -f /etc/yum.repos.d/CentOS-Base.repo.rpmnew
        ```


#### <span class="section-num">2.1.3</span> Обновление CentOS 7.2.1511 до CentOS 7.9.2009 {#обновление-centos-7-dot-2-dot-1511-до-centos-7-dot-9-dot-2009}

<!--list-separator-->

1.  Переключение на Vault-репозиторий CentOS 7

    -   Поскольку CentOS 7 достиг конца своего жизненного цикла (EOL), его основные репозитории отключены.
    -   Нужно переключиться на Vault-репозиторий для CentOS 7.
    -   Используйте зеркало, предоставленное AlmaLinux для ELevate:
        ```shell
        curl http://el7.repo.almalinux.org/centos/CentOS-Base.repo -o /etc/yum.repos.d/CentOS-Base.repo
        ```

<!--list-separator-->

2.  Обновление

    -   Запустите обновление всех пакетов до версии 7.9.2009:
        ```shell
        sudo yum -y update
        ```

    -   Перезагрузитесь:
        ```shell
        reboot
        ```

    -   После перезагрузки проверьте итоговую версию:
        ```shell
        cat /etc/centos-release
        # Ожидаемый вывод: CentOS Linux release 7.9.2009 (Core)
        ```


## <span class="section-num">3</span> 7 → 8 {#7-8}


### <span class="section-num">3.1</span> Обновление Centos 7 до Rocky 8 {#обновление-centos-7-до-rocky-8}


#### <span class="section-num">3.1.1</span> Общая информация {#общая-информация}

-   Будем использовать проект Elevate.


#### <span class="section-num">3.1.2</span> Подготовка к обновлению {#подготовка-к-обновлению}

-   Возможно, придётся заменить репозитории: [CentOS 8. Изменение адресов репозиториев]({{< relref "../notes/public/2022/20220210143900-centos_8_изменение_адресов_репозиториев.md" >}})
-   Удалите внешние репозитории:
    ```shell
    sudo yum -y remove epel-release
    sudo yum -y remove rpmforge-release
    sudo yum -y remove elrepo-release
    ```
-   Обновите систему:
    ```shell
    sudo yum -y upgrade
    ```
-   Перегрузите машину:
    ```shell
    sudo reboot
    ```
-   Установите пакет _elevate-release_:
    ```shell
    sudo yum install -y http://repo.almalinux.org/elevate/elevate-release-latest-el$(rpm --eval %rhel).noarch.rpm
    ```
-   Установите утилиты для миграции:
    ```shell
    sudo yum install -y leapp-upgrade leapp-data-rocky
    ```

    -   Другие варианты установки: `centos`, `almalinux`, `eurolinux`, `oraclelinux`:
        ```shell
        sudo yum install -y leapp-upgrade leapp-data-almalinux
        ```
-   Лучше установить SELinux в `permissive` в файле `/etc/selinux/config`.
-   Перегрузите компьютер.
-   Восстановите метки SELinux:
    ```shell
    sudo restorecon -vR /
    ```
-   Удалите неподдерживаемые модули ядра:
    ```shell
    sudo rmmod pata_acpi
    sudo rmmod floppy
    ```
-   Проверьте возможность обновления:
    ```shell
    sudo leapp preupgrade
    ```
-   Отчёт находится в файле `/var/log/leapp/leapp-report.txt`.
-   Там же находятся и рекомендации по устранению проблем.
-   Тут же будет список неподписанных пакетов, которые, скорее всего, вам придётся установить заново после обновления.
-   Также создаётся файл `/var/log/leapp/answerfile`, где нужно подтвердить действия.
-   Подтвердите удаление модуля PAM PKCS#11:
    ```shell
    sudo leapp answer --section remove_pam_pkcs11_module_check.confirm=True
    ```
-   После исправления запустите утилиту опять. И так до устранения основных недостатков.


#### <span class="section-num">3.1.3</span> Обновление {#обновление}

-   После подготовки сделайте обновление:
    ```shell
    sudo leapp upgrade
    ```
-   После скачивания необходимых пакетов будет предложено перегрузить машину.
-   После перезагрузки начнётся процесс обновления.


#### <span class="section-num">3.1.4</span> После обновления {#после-обновления}

-   Удалите старые пакеты от Centos7:
    ```shell
    rpm -qa | grep -E 'el7[.-]' | xargs rpm -e
    rpm -qa | grep -E 'sl7[.-]' | xargs rpm -e
    ```
-   Выполните последующие действия либо обновляйте до следующей версии.
-   Установите внешние репозитории:
    ```shell
    dnf install epel-release
    ```
-   Обновите необновлённые пакеты:
    ```shell
    dnf -y update
    ```
-   Установите удалённые пакеты, например:
    ```shell
    dnf install fail2ban
    systemctl enable --now fail2ban.service
    ```
-   Если используете LVM, обновите метаданные:
    ```shell
    sudo vgck --updatemetadata <volume_group_name>
    ```

    -   Можно в виде скрипта:
        ```shell
        for i in $(vgdisplay -A -c 2>/dev/null | cut -f1 -d: | xargs ); do sudo vgck --updatemetadata ${i}; done
        ```
-   Установите SELinux в `enforcing` в файле `/etc/selinux/config`.

<!--list-separator-->

1.  Миграция network-scripts

    -   Опционально.
    -   Проверка готовности системы
        -   Убедитесь, что старые конфигурации `ifcfg-*` управляются NetworkManager.
        -   Для этого во всех файлах в `/etc/sysconfig/network-scripts/` параметр `NM_CONTROLLED` должен быть установлен в `yes` (или отсутствовать, так как это значение по умолчанию).
        -   Если стоит `NM_CONTROLLED=no`, автоматическая миграция проигнорирует этот интерфейс.
        -   Тогда следует удалить эту запись из файла.

    -   Создание резервной копии:
        ```shell
        sudo cp -a /etc/sysconfig/network-scripts /root/network-scripts-backup
        ```

    Это позволит вам откатиться в случае непредвиденных проблем.

    -   Преобразование профилей из формата `ifcfg` в нативный формат NetworkManager (`.nmconnection`):
        ```shell
        sudo nmcli connection migrate
        ```

        -   Можно перенести отдельное подключение, указав его имя:
            ```shell
            sudo nmcli connection migrate <имя-подключения>
            ```

    -   Проверка результата
    -   После миграции проверьте, что новые профили созданы корректно и находятся в нужной директории (`/etc/NetworkManager/system-connections/`):

    <!--listend-->

    ```shell
    nmcli -f NAME,UUID,TYPE,DEVICE,FILENAME connection show
    ```


## <span class="section-num">4</span> 8 → 9 {#8-9}


### <span class="section-num">4.1</span> Обновление Oracle 8 до Oracle 9 {#обновление-oracle-8-до-oracle-9}


#### <span class="section-num">4.1.1</span> Общая информация {#общая-информация}

-   Материалы:
    -   <https://blogs.oracle.com/linux/post/upgrade-oracle-linux-8-to-oracle-linux-9-using-leapp>
    -   <https://docs.oracle.com/en/operating-systems/oracle-linux/9/leapp/leapp-PreparingfortheUpgrade.html#chap-leapp-prep>


#### <span class="section-num">4.1.2</span> Подготовка к обновлению {#подготовка-к-обновлению}

-   Обновите систему:
    ```shell
    sudo dnf update
    ```
-   Установите утилиту _Leapp_:
    ```shell
    sudo dnf install leapp-upgrade --enablerepo=ol8_appstream,ol8_baseos_latest
    ```
-   Лучше установить SELinux в `permissive` в файле `/etc/selinux/config`.
-   Перегрузите компьютер.
-   Восстановите метки SELinux:
    ```shell
    sudo restorecon -vR /
    ```
-   Удалите внешние репозитории:
    ```shell
    dnf remove epel-release
    ```
-   Проверьте возможность обновления:
    ```shell
    sudo leapp preupgrade --oraclelinux
    ```
-   Отчёт находится в файле `/var/log/leapp/leapp-report.txt`.
-   Там же находятся и рекомендации по устранению проблем.
-   Тут же будет список неподписанных пакетов, которые, скорее всего, вам придётся установить заново после обновления.
-   Также создаётся файл `/var/log/leapp/answerfile`, где нужно подтвердить действия.
-   После исправления запустите утилиту опять. И так до устранения основных недостатков.


#### <span class="section-num">4.1.3</span> Обновление {#обновление}

-   После подготовки сделайте обновление:
    ```shell
    sudo leapp upgrade --oraclelinux
    ```
-   После скачивания необходимых пакетов будет предложено перегрузить машину.
-   После перезагрузки начнётся процесс обновления.


#### <span class="section-num">4.1.4</span> После обновления {#после-обновления}

-   Установите внешние репозитории:
    ```shell
    dnf install epel-release
    ```
-   Обновите необновлённые пакеты:
    ```shell
    dnf -y update
    ```
-   Установите удалённые пакеты, например:
    ```shell
    dnf install fail2ban
    systemctl enable --now fail2ban.service
    ```

    -   Установите SELinux в `enforcing` в файле `/etc/selinux/config`.
    -   Установите ядро Unbreakable Enterprise Kernel:
        ```shell
        dnf -y install kernel-uek kernel-uek-modules kernel-uek-modules-extra
        ```


### <span class="section-num">4.2</span> Обновление Rocky 8 до Rocky 9 {#обновление-rocky-8-до-rocky-9}


#### <span class="section-num">4.2.1</span> Общая информация {#общая-информация}

-   Будем использовать проект Elevate.


#### <span class="section-num">4.2.2</span> Подготовка к обновлению {#подготовка-к-обновлению}

-   Возможно, придётся заменить репозитории: [CentOS 8. Изменение адресов репозиториев]({{< relref "../notes/public/2022/20220210143900-centos_8_изменение_адресов_репозиториев.md" >}})
-   Обновите систему:
    ```shell
    sudo dnf -y upgrade
    ```
-   Перегрузите машину:
    ```shell
    sudo reboot
    ```
-   Установите пакет _elevate-release_:
    ```shell
    sudo dnf install -y http://repo.almalinux.org/elevate/elevate-release-latest-el$(rpm --eval %rhel).noarch.rpm
    ```
-   Отменить исключение пакетов, выполненное при предыдущем обновлении:
    ```shell
    sudo dnf config-manager --save --setopt exclude=''
    ```
-   Установите утилиты для миграции:
    ```shell
    sudo dnf install -y leapp-upgrade leapp-data-rocky
    ```

    -   Другие варианты установки: `centos`, `almalinux`:
        ```shell
        sudo yum install -y leapp-upgrade leapp-data-almalinux
        ```
-   Лучше установить SELinux в `permissive` в файле `/etc/selinux/config`.
-   Перегрузите компьютер.
-   Восстановите метки SELinux:
    ```shell
    sudo restorecon -vR /
    ```
-   Удалите внешние репозитории:
    ```shell
    dnf remove epel-release
    ```
-   Проверьте возможность обновления:
    ```shell
    sudo leapp preupgrade
    ```
-   Отчёт находится в файле `/var/log/leapp/leapp-report.txt`.
-   Там же находятся и рекомендации по устранению проблем.
-   Тут же будет список неподписанных пакетов, которые, скорее всего, вам придётся установить заново после обновления.
-   Также создаётся файл `/var/log/leapp/answerfile`, где нужно подтвердить действия.
-   Общие исправления для Rocky Linux 8.
    -   Изменение конфигурации firewalld:
        ```shell
        sudo sed -i "s/^AllowZoneDrifting=.*/AllowZoneDrifting=no/" /etc/firewalld/firewalld.conf
        ```
    -   Удаление файла конфигурации сети для неподдерживаемого типа сетевого устройства:
        ```shell
        rm /etc/sysconfig/network-scripts/ifcfg-[device_name]
        ```
    -   Обход требования проверки устройства VDO в файле ответов:
        ```shell
        sudo leapp answer --section check_vdo.no_vdo_devices=True
        ```
    -   Удалите неподдерживаемые модули ядра:
        ```shell
        sudo rmmod ip_set
        ```
-   После исправления запустите утилиту опять. И так до устранения основных недостатков.


#### <span class="section-num">4.2.3</span> Обновление {#обновление}

-   Обычно пакеты `make-devel` и `rocky-logos` приводят к сбою обновления. Удалите их:
    ```shell
    dnf -y remove make-devel
    dnf -y remove rocky-logos
    ```
-   После подготовки сделайте обновление:
    ```shell
    sudo leapp upgrade
    ```
-   После скачивания необходимых пакетов будет предложено перегрузить машину.
-   После перезагрузки начнётся процесс обновления.


#### <span class="section-num">4.2.4</span> После обновления {#после-обновления}

-   Удалите старые пакеты от Rocky Linux 8:
    ```shell
    sudo rpm -qa | grep -E 'el8[.-]' | xargs rpm -e
    ```
-   Выполните последующие действия либо обновляйте до следующей версии.
-   Установите внешние репозитории:
    ```shell
    sudo dnf config-manager --set-enabled crb
    sudo dnf -y install epel-release
    sudo /usr/bin/crb enable
    ```
-   Обновите необновлённые пакеты:
    ```shell
    sudo dnf -y update
    ```
-   Установите удалённые пакеты, например:
    ```shell
    sudo dnf -y install fail2ban
    sudo systemctl enable --now fail2ban.service
    ```
-   Если используете LVM, обновите метаданные:
    ```shell
    sudo vgck --updatemetadata <volume_group_name>
    ```

    -   Можно в виде скрипта:
        ```shell
        for i in $(vgdisplay -A -c 2>/dev/null | cut -f1 -d: | xargs ); do sudo vgck --updatemetadata ${i}; done
        ```
-   Установите SELinux в `enforcing` в файле `/etc/selinux/config`.


## <span class="section-num">5</span> 9 → 10 {#9-10}


### <span class="section-num">5.1</span> Обновление Alma 9 до Alma 10 {#обновление-alma-9-до-alma-10}


#### <span class="section-num">5.1.1</span> Общая информация {#общая-информация}

-   Будем использовать проект Elevate.
-   Возможно, придётся мигрировать на Alma Linux ([Миграция на AlmaLinux]({{< relref "../notes/public/2026/20260319T145000--миграция_на_almalinux.md" >}})).


#### <span class="section-num">5.1.2</span> Подготовка к обновлению {#подготовка-к-обновлению}

<!--list-separator-->

1.  Проверка готовности

    -   Обновите систему:
        ```shell
        sudo dnf -y upgrade
        ```
    -   Перегрузите машину:
        ```shell
        sudo reboot
        ```

<!--list-separator-->

2.  Выбор архитектуры

    -   Проверка архитектуры процессора (CPU).
    -   AlmaLinux 10 требует (по умолчанию) поддержки архитектуры `x86_64-v3`.
    -   Выполните команду, чтобы убедиться, что ваш процессор совместим.
        ```shell
        /usr/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v3
        ```

        -   Если в выводе есть `x86-64-v3 (supported, searched)`, то выбираем архитектуру `x86_64-v3`.
    -   Выполните команду, чтобы убедиться, что ваш процессор совместим.
        ```shell
        /usr/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v2
        ```

        -   Если в выводе есть `x86-64-v2 (supported, searched)`, то выбираем архитектуру `x86_64-v2`.
    -   Убедитесь, что на корневом разделе (`/`) есть не менее 5 ГБ свободного места для загрузки и распаковки новых пакетов.

<!--list-separator-->

3.  Установка репозиториев

    -   Удалите старый `elevate-release`:
        ```shell
        sudo dnf remove elevate-release
        sudo dnf remove leapp-deps-el9
        ```
    -   Установите Elevate NG:
        ```shell
        sudo curl -o /etc/yum.repos.d/elevate-ng.repo https://repo.almalinux.org/elevate/testing/elevate-ng-el$(rpm -E %rhel).repo
        ```
    -   Импортируйте ключ:
        ```shell
        sudo rpm --import https://repo.almalinux.org/elevate/RPM-GPG-KEY-ELevate
        ```
    -   Отменить исключение пакетов, выполненное при предыдущем обновлении:
        ```shell
        sudo dnf config-manager --save --setopt exclude=''
        ```

<!--list-separator-->

4.  Установка инструментов (x86_64-v3)

    -   Установите утилиты для миграции:
        ```shell
        sudo dnf install -y leapp-upgrade leapp-data-almalinux
        ```

<!--list-separator-->

5.  Установка инструментов (x86_64-v2)

    -   Установите утилиты для миграции:
        ```shell
        sudo yum install -y leapp-upgrade leapp-data-almalinux-x86_64_v2
        ```
    -   Скачать rootfs:
        ```shell
        sudo mkdir -p /etc/leapp/files/rootfs && cd /etc/leapp/files/rootfs
        sudo curl -LJO https://github.com/AlmaLinux/container-images/raw/refs/heads/10/default/amd64_v2/almalinux-10-default-amd64_v2.tar.xz
        ```

<!--list-separator-->

6.  Проверка SELinux

    -   Лучше установить SELinux в `permissive` в файле `/etc/selinux/config`.
    -   Перегрузите компьютер.
    -   Восстановите метки SELinux:
        ```shell
        sudo restorecon -vR /
        ```
    -   Удалите внешние репозитории:
        ```shell
        sudo dnf -y remove epel-release
        ```

<!--list-separator-->

7.  Проверка готовности (Preupgrade)

    -   Проверьте возможность обновления:
        ```shell
        sudo leapp preupgrade
        ```
    -   Отчёт находится в файле `/var/log/leapp/leapp-report.txt`.
    -   Там же находятся и рекомендации по устранению проблем.
    -   Тут же будет список неподписанных пакетов, которые, скорее всего, вам придётся установить заново после обновления.
    -   Также создаётся файл `/var/log/leapp/answerfile`, где нужно подтвердить действия.
        -   Ответить на них можно командой
            ```shell
            sudo leapp answer --section <имя_секции>.confirm=True
            ```
    -   Нужно вносить исправления до тех пор, пока повторный запуск `sudo leapp preupgrade` не покажет `0 Inhibitors`.

<!--list-separator-->

8.  Наиболее частые проблемы (ингибиторы)

    <!--list-separator-->

    1.  Устаревшая сетевая конфигурация (Legacy network configuration).

        -   Leapp сообщит, что обнаружены файлы в `/etc/sysconfig/network-scripts/`.
        -   Нужно мигрировать конфигурацию в формат, поддерживаемый NetworkManager.
            ```shell
            sudo nmcli con migrate
            ```
        -   Сами скрипты нужно удалить.

    <!--list-separator-->

    2.  Deprecated DHCP plugin configured

        -   Выполните команды:
            ```shell
            sudo nmcli conn migrate
            sudo nmcli connection modify <connection_name> ipv4.dhcp-timeout 30 ipv6.dhcp-timeout 30
            sudo sed -i'.bak' 's/^dhcp=dhclient//g' /usr/lib/NetworkManager/conf.d/10-dhcp-dhclient.conf
            sudo systemctl restart NetworkManager
            ```

        -   Проверьте конфигурацию сети:
            ```shell
            sudo NetworkManager --print-config
            ```

    <!--list-separator-->

    3.  dracut module 'network-legacy' cannot be found or installed

        -   В initramfs зашит устаревший dracut-модуль `network-legacy`, а на целевой системе его нет, поэтому после апгрейда система может просто не загрузиться.
        -   Нужно убрать конфиг, который принудительно добавляет модуль, и пересобрать initramfs.

        -   Найдите источник модуля
            ```shell
            grep -r "network-legacy" /etc/dracut.conf.d/ /usr/lib/dracut/dracut.conf.d/
            dracut --list-modules | grep network-legacy
            ```

        -   Это может быть конфиг `/etc/dracut.conf.d/50-network-legacy.conf` со строкой `add_dracutmodules+="network-legacy"`.
        -   Удалите файл:
            ```shell
            sudo rm -f /etc/dracut.conf.d/50-network-legacy.conf
            ```

        -   Пересоберите initramfs:
            ```shell
            dracut -f --regenerate-all
            # либо точечно:
            dracut -f /boot/initramfs-5.14.0-741.24.1.el9_9.x86_64.img 5.14.0-741.24.1.el9_9.x86_64
            ```

        -   Проверьте
            ```shell
            lsinitrd -m /boot/initramfs-5.14.0-741.24.1.el9_9.x86_64.img | grep -i network
            ```

        -   Модуля в списке быть не должно.

    <!--list-separator-->

    4.  Модуль ядра `qla4xxx`.

        -   Модуль ядра `qla4xxx`.
        -   Может вызывать конфликт.
        -   Нужно выгрузить модуль.
            ```shell
            sudo rmmod qla4xxx
            ```

    <!--list-separator-->

    5.  Репозиторий Ceph

        -   Файл конфигурации этого репозитория может мешать обновлению.
        -   Нужно удалить его.
            ```sh
            sudo rm /etc/yum.repos.d/ceph.repo
            ```


#### <span class="section-num">5.1.3</span> Обновление {#обновление}

-   Обычно пакеты `make-devel` и `rocky-logos` приводят к сбою обновления. Удалите их:
    ```shell
    dnf -y remove make-devel
    dnf -y remove rocky-logos
    ```
-   После подготовки сделайте обновление:
    ```shell
    sudo leapp upgrade
    ```
-   После скачивания необходимых пакетов будет предложено перегрузить машину.
-   Выполните перезагрузку:
    ```shell
    sudo reboot
    ```
-   После перезагрузки в меню GRUB автоматически будет выбран пункт `ELevate-Upgrade-Initramfs` (или аналогичный).
-   Не вмешивайтесь в процесс.
    Начнется финальная фаза обновления, в ходе которой будут заменены все пакеты.
-   Этот этап может занять от 10 до 30 минут и более, в зависимости от производительности сервера.
-   На экране будет отображаться прогресс.
-   По окончании этого процесса сервер снова перезагрузится автоматически и загрузится уже с ядром AlmaLinux 10.


#### <span class="section-num">5.1.4</span> После обновления {#после-обновления}

-   Проверьте версию ОС после входа в систему:
    ```shell
    cat /etc/almalinux-release
    # Ожидаемый вывод: AlmaLinux 10.X

    uname -r
    # Должно отображаться ядро версии 5.14.0 или новее
    ```

-   Удалите оставшиеся пакеты от AlmaLinux 9.
-   Посмотреть список пакетов с меткой el9:
    ```shell
    rpm -qa | grep el9
    ```

-   Удалить их:
    ```shell
    sudo dnf remove $(rpm -qa | grep el9)
    ```
-   Верните SELinux в `enforcing mode`.
-   Отредактируйте файл конфигурации:
    ```shell
    sudo vi /etc/sysconfig/selinux
    ```
-   Установите параметр `SELINUX=enforcing`, затем перезагрузите сервер для применения настроек.
    ```shell
    sudo reboot
    ```

-   Установите внешние репозитории:
    ```shell
    sudo dnf config-manager --set-enabled crb
    sudo dnf -y install epel-release
    sudo /usr/bin/crb enable
    sudo dnf -y install almalinux-release-devel
    ```
-   Обновите необновлённые пакеты:
    ```shell
    sudo dnf -y update
    ```
-   Установите удалённые пакеты, например:
    ```shell
    sudo dnf -y install fail2ban
    sudo systemctl enable --now fail2ban.service
    ```
-   Если используете LVM, обновите метаданные:
    ```shell
    sudo vgck --updatemetadata <volume_group_name>
    ```

    -   Можно в виде скрипта:
        ```shell
        for i in $(vgdisplay -A -c 2>/dev/null | cut -f1 -d: | xargs ); do sudo vgck --updatemetadata ${i}; done
        ```
