---
title: "DHCP. Установка сервера DHCP Kea"
author: ["Dmitry S. Kulyabov"]
date: 2024-05-07T11:39:00+03:00
lastmod: 2026-12-03T11:49:00+03:00
tags: ["network", "linux", "sysadmin"]
categories: ["computer-science"]
draft: false
slug: "dhcp-server-installation"
---

Установка сервера DHCP ISC Kea.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   Сайт: <https://www.isc.org/kea/>
-   Репозиторий:
    -   <https://gitlab.isc.org/isc-projects/kea>
    -   <https://github.com/isc-projects/kea>
-   Документация: <https://kea.readthedocs.io/en/latest/index.html>


### <span class="section-num">1.1</span> Особенности {#особенности}

-   Модульная конструкция компонентов
    -   Расширяется с помощью модулей-хуков.
    -   Дистрибутив Kea включает отдельные демоны для сервера DHCPv4, сервера DHCPv6 и модуля динамического DNS (DDNS).
-   Онлайн-реконфигурация с помощью REST API.
    -   Kea использует файл конфигурации JSON, который можно изменить удалённо без остановки и перезапуска сервера.
-   Панель управления через веб-интерфейс.
-   Поддерживает базы данных MySQL, PostgreSQL:
    -   упрощает интеграцию с другими системами;
    -   можно использовать один и тот же сервер резервирования хостов для нескольких DHCP-серверов;
    -   администрирование глобальных параметров из централизованной системы настройки.


## <span class="section-num">2</span> Опции DHCP {#опции-dhcp}

<div class="table-caption">
  <span class="table-number">&#1058;&#1072;&#1073;&#1083;&#1080;&#1094;&#1072; 1:</span>
  Список стандартных опций DHCPv4
</div>

| Название                               | Код | Type                                              | Массив | Returned if not requested? |
|----------------------------------------|-----|---------------------------------------------------|--------|----------------------------|
| time-offset                            | 2   | int32                                             | false  | false                      |
| routers                                | 3   | ipv4-address                                      | true   | true                       |
| time-servers                           | 4   | ipv4-address                                      | true   | false                      |
| name-servers                           | 5   | ipv4-address                                      | true   | false                      |
| domain-name-servers                    | 6   | ipv4-address                                      | true   | true                       |
| log-servers                            | 7   | ipv4-address                                      | true   | false                      |
| cookie-servers                         | 8   | ipv4-address                                      | true   | false                      |
| lpr-servers                            | 9   | ipv4-address                                      | true   | false                      |
| impress-servers                        | 10  | ipv4-address                                      | true   | false                      |
| resource-location-servers              | 11  | ipv4-address                                      | true   | false                      |
| boot-size                              | 13  | uint16                                            | false  | false                      |
| merit-dump                             | 14  | string                                            | false  | false                      |
| domain-name                            | 15  | fqdn                                              | false  | true                       |
| swap-server                            | 16  | ipv4-address                                      | false  | false                      |
| root-path                              | 17  | string                                            | false  | false                      |
| extensions-path                        | 18  | string                                            | false  | false                      |
| ip-forwarding                          | 19  | boolean                                           | false  | false                      |
| non-local-source-routing               | 20  | boolean                                           | false  | false                      |
| policy-filter                          | 21  | ipv4-address                                      | true   | false                      |
| max-dgram-reassembly                   | 22  | uint16                                            | false  | false                      |
| default-ip-ttl                         | 23  | uint8                                             | false  | false                      |
| path-mtu-aging-timeout                 | 24  | uint32                                            | false  | false                      |
| path-mtu-plateau-table                 | 25  | uint16                                            | true   | false                      |
| interface-mtu                          | 26  | uint16                                            | false  | false                      |
| all-subnets-local                      | 27  | boolean                                           | false  | false                      |
| broadcast-address                      | 28  | ipv4-address                                      | false  | false                      |
| perform-mask-discovery                 | 29  | boolean                                           | false  | false                      |
| mask-supplier                          | 30  | boolean                                           | false  | false                      |
| router-discovery                       | 31  | boolean                                           | false  | false                      |
| router-solicitation-address            | 32  | ipv4-address                                      | false  | false                      |
| static-routes                          | 33  | ipv4-address                                      | true   | false                      |
| trailer-encapsulation                  | 34  | boolean                                           | false  | false                      |
| arp-cache-timeout                      | 35  | uint32                                            | false  | false                      |
| ieee802-3-encapsulation                | 36  | boolean                                           | false  | false                      |
| default-tcp-ttl                        | 37  | uint8                                             | false  | false                      |
| tcp-keepalive-interval                 | 38  | uint32                                            | false  | false                      |
| tcp-keepalive-garbage                  | 39  | boolean                                           | false  | false                      |
| nis-domain                             | 40  | string                                            | false  | false                      |
| nis-servers                            | 41  | ipv4-address                                      | true   | false                      |
| ntp-servers                            | 42  | ipv4-address                                      | true   | false                      |
| vendor-encapsulated-options            | 43  | empty                                             | false  | false                      |
| netbios-name-servers                   | 44  | ipv4-address                                      | true   | false                      |
| netbios-dd-server                      | 45  | ipv4-address                                      | true   | false                      |
| netbios-node-type                      | 46  | uint8                                             | false  | false                      |
| netbios-scope                          | 47  | string                                            | false  | false                      |
| font-servers                           | 48  | ipv4-address                                      | true   | false                      |
| x-display-manager                      | 49  | ipv4-address                                      | true   | false                      |
| dhcp-option-overload                   | 52  | uint8                                             | false  | false                      |
| dhcp-server-identifier                 | 54  | ipv4-address                                      | false  | true                       |
| dhcp-message                           | 56  | string                                            | false  | false                      |
| dhcp-max-message-size                  | 57  | uint16                                            | false  | false                      |
| vendor-class-identifier                | 60  | hex                                               | false  | false                      |
| nwip-domain-name                       | 62  | string                                            | false  | false                      |
| nwip-suboptions                        | 63  | hex                                               | false  | false                      |
| nisplus-domain-name                    | 64  | string                                            | false  | false                      |
| nisplus-servers                        | 65  | ipv4-address                                      | true   | false                      |
| tftp-server-name                       | 66  | string                                            | false  | false                      |
| boot-file-name                         | 67  | string                                            | false  | false                      |
| mobile-ip-home-agent                   | 68  | ipv4-address                                      | true   | false                      |
| smtp-server                            | 69  | ipv4-address                                      | true   | false                      |
| pop-server                             | 70  | ipv4-address                                      | true   | false                      |
| nntp-server                            | 71  | ipv4-address                                      | true   | false                      |
| www-server                             | 72  | ipv4-address                                      | true   | false                      |
| finger-server                          | 73  | ipv4-address                                      | true   | false                      |
| irc-server                             | 74  | ipv4-address                                      | true   | false                      |
| streettalk-server                      | 75  | ipv4-address                                      | true   | false                      |
| streettalk-directory-assistance-server | 76  | ipv4-address                                      | true   | false                      |
| user-class                             | 77  | hex                                               | false  | false                      |
| slp-directory-agent                    | 78  | record (boolean, ipv4-address)                    | true   | false                      |
| slp-service-scope                      | 79  | record (boolean, string)                          | false  | false                      |
| nds-server                             | 85  | ipv4-address                                      | true   | false                      |
| nds-tree-name                          | 86  | string                                            | false  | false                      |
| nds-context                            | 87  | string                                            | false  | false                      |
| bcms-controller-names                  | 88  | fqdn                                              | true   | false                      |
| bcms-controller-address                | 89  | ipv4-address                                      | true   | false                      |
| client-system                          | 93  | uint16                                            | true   | false                      |
| client-ndi                             | 94  | record (uint8, uint8, uint8)                      | false  | false                      |
| uuid-guid                              | 97  | record (uint8, hex)                               | false  | false                      |
| uap-servers                            | 98  | string                                            | false  | false                      |
| geoconf-civic                          | 99  | hex                                               | false  | false                      |
| pcode                                  | 100 | string                                            | false  | false                      |
| tcode                                  | 101 | string                                            | false  | false                      |
| netinfo-server-address                 | 112 | ipv4-address                                      | true   | false                      |
| netinfo-server-tag                     | 113 | string                                            | false  | false                      |
| default-url                            | 114 | string                                            | false  | false                      |
| auto-config                            | 116 | uint8                                             | false  | false                      |
| name-service-search                    | 117 | uint16                                            | true   | false                      |
| subnet-selection                       | 118 | ipv4-address                                      | false  | false                      |
| domain-search                          | 119 | fqdn                                              | true   | false                      |
| vivco-suboptions                       | 124 | hex                                               | false  | false                      |
| vivso-suboptions                       | 125 | hex                                               | false  | false                      |
| pana-agent                             | 136 | ipv4-address                                      | true   | false                      |
| v4-lost                                | 137 | fqdn                                              | false  | false                      |
| capwap-ac-v4                           | 138 | ipv4-address                                      | true   | false                      |
| sip-ua-cs-domains                      | 142 | fqdn                                              | true   | false                      |
| rdnss-selection                        | 146 | record (uint8, ipv4-address, ipv4-address, fqdn)  | true   | false                      |
| v4-portparams                          | 159 | record (uint8, psid)                              | false  | false                      |
| v4-captive-portal                      | 160 | string                                            | false  | false                      |
| option-6rd                             | 212 | record (uint8, uint8, ipv6-address, ipv4-address) | true   | false                      |
| v4-access-domain                       | 213 | fqdn                                              | false  | false                      |

<div class="table-caption">
  <span class="table-number">&#1058;&#1072;&#1073;&#1083;&#1080;&#1094;&#1072; 2:</span>
  Список стандартных типов опций DHCP
</div>

| Тип          | Описание                                                                                                                                                                                             |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| hex          | An arbitrary string of bytes, specified as a set of hexadecimal digits.                                                                                                                              |
| boolean      | Boolean value with allowed values true or false                                                                                                                                                      |
| empty        | No value, data is carried in suboptions                                                                                                                                                              |
| fqdn         | Fully qualified domain name (e.g. www.example.com)                                                                                                                                                   |
| ipv4-address | IPv4 address in the usual dotted-decimal notation (e.g. 192.0.2.1)                                                                                                                                   |
| ipv6-address | IPv6 address in the usual colon notation (e.g. 2001:db8::1)                                                                                                                                          |
| ipv6-prefix  | IPv6 prefix and prefix length specified using CIDR notation, e.g. 2001:db8:1::/64. This data type is used to represent an 8-bit field conveying a prefix length and the variable length prefix value |
| psid         | PSID and PSID length separated by a slash                                                                                                                                                            |
| record       | Structured data that may be comprised of any types (except "record" and "empty"). The array flag applies to the last field only.                                                                     |
| string       | Any text                                                                                                                                                                                             |
| tuple        | A length encoded as a 8 (16 for DHCPv6) bit unsigned integer followed by a string of this length                                                                                                     |
| uint8        | 8 bit unsigned integer with allowed values 0 to 255                                                                                                                                                  |
| uint16       | 16 bit unsigned integer with allowed values 0 to 65535                                                                                                                                               |
| uint32       | 32 bit unsigned integer with allowed values 0 to 4294967295                                                                                                                                          |
| int8         | 8 bit signed integer with allowed values -128 to 127                                                                                                                                                 |
| int16        | 16 bit signed integer with allowed values -32768 to 32767                                                                                                                                            |
| int32        | 32 bit signed integer with allowed values -2147483648 to 2147483647                                                                                                                                  |


## <span class="section-num">3</span> Установка {#установка}

-   Устанавливаем сервер Linux (см. [Rocky Linux. Установка сервера]({{< relref "../notes/public/2022/20220812135700-rocky_linux_9_установка_сервера.md" >}})).


### <span class="section-num">3.1</span> Установка из репозитория дистрибутива {#установка-из-репозитория-дистрибутива}


#### <span class="section-num">3.1.1</span> Rocky Linux {#rocky-linux}

-   Rocky Linux поддерживает Kea DHCP начиная с версии 10.
    ```shell
    dnf -y install kea\*
    ```


### <span class="section-num">3.2</span> Ручная установка {#ручная-установка}


#### <span class="section-num">3.2.1</span> Репозиторий RockyLinux {#репозиторий-rockylinux}

-   Текущая версия в репозитории: 2.2.x.
-   В версии 2.3.2 изменили систему именования.
-   Если в дальнейше планируется обновление, возможно стоит использовать репозитории ISC.
-   Подключаем репозиторий _EPEL_:
    ```shell
    dnf config-manager --set-enabled crb
    dnf -y install epel-release
    ```
-   Устанавливаем сервер _Kea_:
    ```shell
    dnf -y install kea kea-hooks
    ```


#### <span class="section-num">3.2.2</span> Репозиторий ISC {#репозиторий-isc}

-   Текущая стабильная версия в репозитории: 3.0.x.

<!--list-separator-->

1.  Kea-3.0

    -   Бекэнд: только memcashed
    -   Подключаем репозиторий:
        ```shell
        curl -1sLf 'https://dl.cloudsmith.io/public/isc/kea-3-0/setup.rpm.sh' | sudo -E bash
        ```
    -   Отключите старые репозитории, если они были установлены:
        ```shell
        dnf config-manager --disable isc-kea-2-4 isc-kea-2-4-noarch isc-kea-2-4-source
        dnf config-manager --disable isc-kea-2-6 isc-kea-2-6-noarch isc-kea-2-6-source
        dnf clean all
        ```
    -   Проверьте, что репозитории отключены:
        ```shell
        dnf repolist
        ```
    -   Устанавливаем сервер _Kea_:
        ```shell
        dnf -y install isc-kea isc-kea-hooks
        ```

<!--list-separator-->

2.  Kea-2.6

    -   Подключаем репозиторий:
        ```shell
        curl -1sLf 'https://dl.cloudsmith.io/public/isc/kea-2-6/setup.rpm.sh' | sudo -E bash
        ```
    -   Отключите старые репозитории, если они были установлены:
        ```shell
        dnf config-manager --disable isc-kea-2-4 isc-kea-2-4-noarch isc-kea-2-4-source
        dnf clean all
        ```
    -   Проверьте, что репозитории отключены:
        ```shell
        dnf repolist
        ```
    -   Устанавливаем сервер _Kea_:
        ```shell
        dnf -y install isc-kea isc-kea-hooks
        ```

<!--list-separator-->

3.  Kea-2.4

    -   Подключаем репозиторий:
        ```shell
        curl -1sLf 'https://dl.cloudsmith.io/public/isc/kea-2-4/setup.rpm.sh' | sudo -E bash
        ```
    -   Устанавливаем сервер _Kea_:
        ```shell
        dnf -y install isc-kea isc-kea-hooks
        ```


#### <span class="section-num">3.2.3</span> Инструментарий миграции keama {#инструментарий-миграции-keama}

-   При необходимости миграции с реализации ISC DHCP на ISC KEA можно установить помощник миграции.
-   Документация:
    -   <https://gitlab.isc.org/isc-projects/dhcp/-/wikis/kea-migration-assistant>
    -   <https://kb.isc.org/docs/migrating-from-isc-dhcp-to-kea-dhcp-using-the-migration-assistant>
-   Репозиторий: <https://gitlab.isc.org/isc-projects/dhcp/-/tree/master/keama>
-   Бинарные сборки:
    -   <https://cloudsmith.io/~isc/repos/keama/packages/>
    -   заблокирован доступ из России
-   Подключаем репозиторий бинарных файлов:
    ```shell
    curl -1sLf 'https://dl.cloudsmith.io/public/isc/keama/setup.rpm.sh' | sudo -E bash
    ```
-   Устанавливаем сервер _Kea_:
    ```shell
    dnf -y install isc-dhcp-keama
    ```


## <span class="section-num">4</span> Хуки {#хуки}

| Имя библиотеки           | Назначение                                                 |
|--------------------------|------------------------------------------------------------|
| `libddns_gss_tsig.so`    | Подписывает DNS-обновления с помощью GSS-TSIG.             |
| `libdhcp_bootp.so`       | Обрабатывает запросы BOOTP в соответствии с RFC1497.       |
| `libdhcp_class_cmds.so`  | Управляет клиентскими классами через API.                  |
| `libdhcp_ddns_tuning.so` | Настраивает динамические DNS-обновления (DDNS).            |
| `libdhcp_flex_id.so`     | Создает гибкие идентификаторы для резервирования хостов.   |
| `libdhcp_flex_option.so` | Динамически задает значения опций DHCP.                    |
| `libdhcp_ha.so`          | Обеспечивает высокую доступность (отказоустойчивость).     |
| `libdhcp_host_cache.so`  | Кэширует данные о хостах для повышения производительности. |
| `libdhcp_host_cmds.so`   | Управляет резервированиями хостов через API.               |
| `libdhcp_lease_cmds.so`  | Управляет арендованными адресами (lease) через API.        |
| `libdhcp_lease_query.so` | Поддерживает запросы Leasequery.                           |
| `libdhcp_legal_log.so`   | Ведет журнал аудита для юридических целей.                 |
| `libdhcp_limits.so`      | Ограничивает выделение адресов и обработку пакетов.        |
| `libdhcp_mysql.so`       | Бэкенд для хранения резервирований хостов в MySQL.         |
| `libdhcp_perfmon.so`     | Мониторит производительность обработки пакетов.            |
| `libdhcp_pgsql.so`       | Бэкенд для хранения резервирований хостов в PostgreSQL.    |
| `libdhcp_ping_check.so`  | Проверяет доступность IPv4-адреса перед его выдачей.       |
| `libdhcp_radius.so`      | Взаимодействует с серверами RADIUS.                        |
| `libdhcp_run_script.so`  | Запускает внешние скрипты при событиях DHCP.               |
| `libdhcp_stat_cmds.so`   | Предоставляет команды для получения статистики аренды.     |
| `libdhcp_subnet_cmds.so` | Управляет подсетями и общими сетями через API.             |

-   `libddns_gss_tsig.so`
    -   Позволяет серверу `kea-dhcp-ddns` использовать GSS-TSIG для подписи DNS-обновлений.
    -   Необходимо для безопасного динамического обновления DNS-записей.

-   `libdhcp_bootp.so`
    -   Обеспечивает обработку запросов BOOTP в соответствии с RFC1497.
    -   Старые запросы BOOTP без расширений (RFC951) не поддерживаются.
    -   Классифицирует такие запросы и соответствующим образом формирует ответ.

-   `libdhcp_class_cmds.so`
    -   Набор команд для управления клиентскими классами в конфигурации сервера DHCP без его перезапуска.
    -   Позволяет добавлять, обновлять, удалять и просматривать классы.

-   `libdhcp_ddns_tuning.so`
    -   Настройка динамических DNS-обновлений (DDNS).
    -   Позволяет пропускать DDNS-обновления для определенных клиентов, если они входят в специальный класс `SKIP_DDNS`.

-   `libdhcp_flex_id.so`
    -   Гибкие идентификаторы для резервирования хостов.
    -   Вместо стандартных (MAC-адрес, DUID) можно использовать выражение, которое вычисляет идентификатор на основе различных параметров запроса клиента.

-   `libdhcp_flex_option.so`
    -   Возможность динамически задавать значения опций DHCP в ответах сервера.
    -   Вместо статических значений можно использовать выражения, которые вычисляются на основе параметров входящего запроса.

-   `libdhcp_ha.so`
    -   Организация высокой доступности (High Availability).
    -   Загружается на пару серверов DHCPv4 или DHCPv6 и обеспечивает их совместную работу, чтобы при отказе одного сервера другой мог продолжить обслуживание клиентов.
    -   Поддерживает режимы load-balancing, hot-standby и passive-backup.

-   `libdhcp_host_cache.so`
    -   Кэширует информацию о резервированиях хостов, полученную из медленных баз данных (например, RADIUS), для повышения производительности.
    -   Используется для работы механизма учета RADIUS.

-   `libdhcp_host_cmds.so`
    -   Команды для управления резервированиями хостов через API.
    -   Позволяет добавлять, удалять, обновлять и запрашивать информацию о резервированиях без перезапуска сервера.

-   `libdhcp_lease_cmds.so`
    -   Библиотека команд для управления арендованными адресами (lease).
    -   Необходима для работы внешних систем управления и для функционирования хука высокой доступности `libdhcp_ha.so`.

-   `libdhcp_lease_query.so`
    -   Добавляет поддержку протоколов:
        -   DHCPv4 Leasequery (RFC 4388);
        -   DHCPv4 Bulk Leasequery (RFC6926);
        -   DHCPv6 Leasequery (RFC 5007);
        -   DHCPv6 Bulk Leasequery (RFC5460).

-   `libdhcp_legal_log.so`
    -   Ведение подробного журнала аудита всех назначений и продлений аренды (для юридических целей).

-   `libdhcp_limits.so`
    -   Позволяет ограничивать выделение аренды и обработку пакетов.
    -   Например, можно запретить одному клиенту получать несколько IP-адресов из одной подсети.

-   `libdhcp_mysql.so`
    -   Бэкенд для хранения резервирований хостов в базе данных MySQL.
    -   Начиная с Kea 2.7.4, эту библиотеку необходимо явно загружать для использования MySQL в качестве хранилища резервирований.

-   `libdhcp_perfmon.so`
    -   Мониторинг производительности.
    -   Собирает и логирует данные о времени обработки пакетов на различных этапах.

-   `libdhcp_pgsql.so`
    -   Бэкенд для хранения резервирований хостов в базе данных PostgreSQL.
    -   Начиная с Kea 2.7.4, эту библиотеку необходимо явно загружать для использования PostgreSQL в качестве хранилища резервирований.

-   `libdhcp_ping_check.so`
    -   Добавляет возможность выполнять ping-проверку кандидатного IPv4-адреса перед его предложением клиенту.
    -   Помогает избежать конфликтов IP-адресов.
    -   Проверка выполняется с помощью ICMP ECHO.

-   `libdhcp_radius.so`
    -   Предоставляет поддержку клиента RADIUS.
    -   Позволяет Kea взаимодействовать с серверами RADIUS для авторизации и учета.
    -   Для корректной работы требует загрузки `libdhcp_host_cache.so`.

-   `libdhcp_run_script.so`
    -   Позволяет запускать внешние скрипты при наступлении определенных событий DHCP (например, выдача, продление или истечение аренды).

-   `libdhcp_stat_cmds.so`
    -   Дополнительные команды для получения статистики по аренде.

-   `libdhcp_subnet_cmds.so`
    -   Библиотека команд для управления подсетями и общими сетями.
    -   Позволяет динамически (без перезапуска) добавлять, удалять, изменять и просматривать конфигурацию подсетей и общих сетей.


## <span class="section-num">5</span> Подготовка {#подготовка}


### <span class="section-num">5.1</span> Брандмауэр {#брандмауэр}

-   Сконфигурируем брандмауэр:
    ```shell
    firewall-cmd --add-service=dhcp --permanent
    firewall-cmd --reload
    ```


## <span class="section-num">6</span> Подготовка базы данных {#подготовка-базы-данных}


### <span class="section-num">6.1</span> PostgreSQL {#postgresql}

-   Проверьте, есть ли поддержка PostgreSQL:
    ```shell
    kea-dhcp4 -V
    ```

    -   В строке бэкендов вы увидите слово PostgreSQL.
    -   В kea-3 поддержка базы данных находится в `hooks`.
-   Установка базы данных:
    ```shell
    sudo dnf -y install postgresql-server
    ```
-   Проверьте временную зону сервера:
    ```shell
    date +%Z
    ```
-   Рекомендуется использовать временную зону `UTC`.
-   Инициализируйте базу данных:
    ```shell
    postgresql-setup --initdb
    ```
-   Запустим базу данных:
    ```shell
    systemctl enable --now postgresql.service
    ```


#### <span class="section-num">6.1.1</span> Создание базы данных {#создание-базы-данных}

-   Подключимся к базе данных:
    ```shell
    sudo -i -u postgres psql postgres
    ```
-   Проверим временную зону базы:
    ```shell
    show timezone;
    SELECT * FROM pg_timezone_names WHERE name = current_setting('TIMEZONE');
    ```
-   Настройки временной зоны для postgresql находятся в файле `/var/lib/pgsql/data/postgresql.conf`:
    ```conf-unix
    timezone = 'Etc/UTC'
    ```
-   Можно использовать следующие названия:
    -   `database-name` : `kea`;
    -   `user-name` :  `kea`;
    -   `password` : сгенерите нужный пароль.
-   Создадим базу данных:
    ```shell
    CREATE DATABASE database-name;
    ```
-   Создадим пользователя и пароль для взаимодействия с базой:
    ```shell
    CREATE USER user-name WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE database-name TO user-name;
    ```
-   Выйдем из интерфейса базы данных:
    ```shell
    \q
    ```


#### <span class="section-num">6.1.2</span> Заполнение базы данных {#заполнение-базы-данных}

-   Настроим доступ к базе данных в файле `/var/lib/pgsql/data/pg_hba.conf`.
-   Добавьте эти записи до других записей:
    ```conf-unix
    local   database-name    user-name                                 password
    host    database-name    user-name          127.0.0.1/32           password
    host    database-name    user-name          ::1/128                password
    ```
-   Перезагрузите postgresql:
    ```shell
    systemctl restart postgresql.service
    ```

<!--list-separator-->

1.  Загрузка значений вручную

    -   Загрузим значения в базу данных:
        ```shell
        psql -d database-name -U user-name -f /usr/share/kea/scripts/pgsql/dhcpdb_create.pgsql
        ```

<!--list-separator-->

2.  Загрузка значений через `kea-admin`

    -   Загрузим значения в базу данных:
        ```shell
        kea-admin db-init pgsql -u database-user -p database-password -n database-name
        ```


#### <span class="section-num">6.1.3</span> Обновление базы данных {#обновление-базы-данных}

-   При переходе с предыдущей версии `kea` надо обновить базу данных.
-   Проверьте текущую версию базы данных:
    ```shell
    kea-admin db-version pgsql -u database-user -p database-password -n database-name
    ```
-   Обновите базу (при необходимости):
    ```shell
    kea-admin db-upgrade pgsql -u database-user -p database-password -n database-name
    ```


### <span class="section-num">6.2</span> Миграция с ISC DHCP на ISC Kea {#миграция-с-isc-dhcp-на-isc-kea}

-   Преобразуем конфигурационные файлы:
    ```shell
    keama -4 -i dhcpd.conf -o kea-dhcp4.conf
    ```


### <span class="section-num">6.3</span> Тьюнинг базы данных {#тьюнинг-базы-данных}

-   Отключите синхронные коммиты.
-   Можно отключить в базе данных:
    ```shell
    sudo -i -u postgres psql postgres
    ALTER SYSTEM SET synchronous_commit=OFF;
    \q
    ```
-   Можно задать в файле конфигурации `/var/lib/pgsql/data/postgresql.conf`:
    ```conf-unix
    synchronous_commit = off
    ```


### <span class="section-num">6.4</span> Конфигурация базы данных для Kea {#конфигурация-базы-данных-для-kea}


#### <span class="section-num">6.4.1</span> Postgres {#postgres}

<!--list-separator-->

1.  Через TCP

    -   Хорошо, если база находится на другом хосте.
    -   Добавим конфигурацию базы данных:
        ```json
        "Dhcp4": {
            "lease-database": {
                "type": "postgresql",
                "name": "database_name",
                "host" : "localhost",
                "user": "user_name",
                "password": "password"
            },

            "hosts-database": {
                "type": "postgresql",
                "name": "database_name",
                "host" : "localhost",
                "user": "user_name",
                "password": "password"
            },
        }
        ```
    -   В kea-3 нужно подключить хук для PostgreSQL:
        ```json
        {
          "Dhcp4": {
            "hooks-libraries": [
              {
                "library": "/usr/lib64/kea/hooks/libdhcp_pgsql.so"
              }
            ],
            // ... остальные настройки
          }
        }
        ```

<!--list-separator-->

2.  Через unix-сокет

    -   В конфиге Kea поле `host` должно указывать на каталог unix-сокета Postgres.
    -   Обычно это `/var/run/postgresql` (Debian/Ubuntu, RHEL-пакеты) или `/tmp` (сборка из исходников).
    -   Проверить точно:
        ```shell
        sudo -u postgres psql -c "SHOW unix_socket_directories;"
        ls -Al /var/run/postgresql/
        ```

    <!--list-separator-->

    1.  Конфигурация

        ```json
        "Dhcp4": {
            "lease-database": {
                "type": "postgresql",
                "name": "database_name",
                "host" : "/var/run/postgresql",
                "user": "user_name",
                "password": "password"
            },

            "hosts-database": {
                "type": "postgresql",
                "name": "database_name",
                "host" : "/var/run/postgresql",
                "user": "user_name",
                "password": "password"
            },
        }
        ```

    <!--list-separator-->

    2.  Проверить `pg_hba.conf`

        -   Сокетные соединения задаются строками с типом `local` (не `host`):
            ```conf-unix
            local   kea   kea   scram-sha-256
            ```

        -   Если там стоит `peer`, работать не будет.
        -   `peer` требует, чтобы системный пользователь процесса совпадал с именем базы
        -   То есть Kea придётся запускать от пользователя `kea`.

        -   Проверить соединение (для простоты базу и пользователя назвал kea):
            ```shell
            psql -h /var/run/postgresql -U kea -d kea -c "select 1"
            ```


#### <span class="section-num">6.4.2</span> Memfiles для leases {#memfiles-для-leases}

-   Лизы в memfile, резервация в postgres.
-   memfile хранит лизы в памяти и периодически сбрасывает на диск.
-   Это самый быстрый режим kea.
-   При переезде на другой сервер нужно переносить файлы `kea-leases4.csv`.

<!--list-separator-->

1.  Конфигурация

    ```json
    "lease-database": {
        "type": "memfile",
        "persist": true,
        "name": "/var/lib/kea/kea-leases4.csv",
        "lfc-interval": 3600
    }
    ```


## <span class="section-num">7</span> Виртуальные интерфейсы {#виртуальные-интерфейсы}

-   Для подключения к сети использовал интерфейсы VLAN (см. [Linux. Настройка vlan]({{< relref "../notes/public/2024/20240513103400-linux_настроика_vlan.md" >}}))


### <span class="section-num">7.1</span> Миграция интерфейсов {#миграция-интерфейсов}

-   Файлы описания интерфейсов на старой системе имеют следующий вид (`/etc/sysconfig/network-scripts/ifcfg-eth1.200`):
    ```conf-unix
    VLAN=yes
    DEVICE=eth1.200
    BOOTPROTO=none
    ONBOOT=yes
    TYPE=Ethernet
    IPADDR=10.200.0.2
    NETMASK=255.255.0.0
    NETWORK=10.200.0.0
    BROADCAST=10.200.255.255
    ```
-   Для миграции сделал набор скриптов.
-   Скрипт для извлечения параметров интерфейсов (`mk-if-list`):
    ```bash
    #!/bin/bash

    OUTFILE=iflist
    [[ -f ${OUTFILE} ]] && rm ${OUTFILE}

    for i in ifcfg-eth*.*
    do
            vlan_id=$(grep DEVICE= ${i} | cut -d "." -f 2)
            ip=$(grep IPADDR= ${i} | cut -d "=" -f 2)
            mask=$(grep NETMASK= ${i} | cut -d "=" -f 2)
            prefix=$(ipcalc -p 1.1.1.1 ${mask}  | sed -n 's:^PREFIX=\(.*\):\1:p')
            echo ${vlan_id}" "${ip}"/"${prefix} >> ${OUTFILE}
    done
    ```

    -   Для скрипта необходима утилита `ipcalc`:
        ```shell
        dnf -y install ipcalc
        ```
-   Получившийся файл `iflist` имеет следующий формат:
    ```conf-unix
    200 10.200.0.2/16
    ```
-   Скрипт `mk-if-script` для получения команд генерации интерфейсов VLAN:
    ```awk
    #!/usr/bin/awk -f

    BEGIN { print "#!/bin/sh\n" }
    { print "nmcli connection add type vlan con-name vlan"$1"-con ifname vlan"$1"-if dev eno1 id "$1"\n""nmcli connection modify vlan"$1"-con ipv4.addresses "$2"\n""sudo nmcli connection modify vlan"$1"-con ipv4.method manual" }
    ```
-   Получим файл с командами интерфейсов:
    ```shell
    ./mk-if-script iflist > iflist-run
    ```
-   Сгенерим новые интерфейсы:
    ```shell
    chmod +x iflist-run
    ./iflist-run
    ```


### <span class="section-num">7.2</span> Конфигурация интерфейсов для Kea {#конфигурация-интерфейсов-для-kea}

-   Добавим интерфейсы в файл конфигурации `/etc/kea/kea-dhcp4.conf`:
    ```js-json
    "Dhcp4": {
        "interfaces-config": {
            "interfaces": [
                "vlan200-if",
                "vlan201-if",
                "vlan202-if"
            ],
            "dhcp-socket-type": "raw"
        },
    }
    ```


## <span class="section-num">8</span> Управляющий агент kea-ctrl-agent {#управляющий-агент-kea-ctrl-agent}


### <span class="section-num">8.1</span> Общая информация {#общая-информация}

-   Начиная с версии 3.0 Control Agent считается устаревшим.
-   Все демоны Kea начиная с 3.0 умеют принимать HTTP-команды напрямую.
-   В версии 3.2 агента удалили из поставки.


### <span class="section-num">8.2</span> По умолчанию {#по-умолчанию}

-   По умолчанию агент устанавливает unix-сокеты и доступ по сети для локального хоста.
-   Если ничего другого не надо, то дополнительной настройки не требуется.


### <span class="section-num">8.3</span> Доступ по сети {#доступ-по-сети}

-   Для доступа к управляющему агенту из вне необходимо настроить сетевой доступ.
-   Например, это может понадобиться для интеграции с Netbox (см. [NetBox. Плагин netbox-kea]({{< relref "../notes/public/2024/20240722183400-netbox_плагин_netbox_kea.md" >}})).


#### <span class="section-num">8.3.1</span> Брандмауэр {#брандмауэр}

-   Сконфигурируем брандмауэр:
    ```shell
    firewall-cmd --add-port=8000/tcp --permanent
    firewall-cmd --reload
    ```


#### <span class="section-num">8.3.2</span> Сертификаты {#сертификаты}

-   В качестве сертификатов можно использовать сертификаты ACME.
-   Если сертификаты не установлены, то используется протокол `http`.


#### <span class="section-num">8.3.3</span> Конфигурационный файл {#конфигурационный-файл}

-   Конфигурация в файле будет будет иметь вид:
    ```js-json
    {
        "Control-agent": {
            "http-host": "10.20.30.40",
            "http-port": 8000,
            "trust-anchor": "/path/to/the/ca-cert.pem",
            "cert-file": "/path/to/the/agent-cert.pem",
            "key-file": "/path/to/the/agent-key.pem",
            "cert-required": true,
            "authentication": {
                "type": "basic",
                "realm": "kea-control-agent",
                "clients": [
                    {
                        "user": "admin",
                        "password": "1234"
                    }
                ]
            },
            ...
        }
    ```


#### <span class="section-num">8.3.4</span> Пример запроса {#пример-запроса}

-   Пример запроса с использованием RESTful API:
    ```shell
    curl -u admin:1234 -X POST -H "Content-Type: application/json" -d '{ "command": "config-get", "service": [ "dhcp4" ] }' http://10.20.30.40:8000/
    ```


### <span class="section-num">8.4</span> Перенос конфигурации в dhcp4 {#перенос-конфигурации-в-dhcp4}

-   С версии 3.0 секция называется `control-sockets` (множественное число).
-   Является списком.
-   Можно держать и unix-сокет для локальной работы, и HTTP для сет:

<!--listend-->

```json
"control-sockets": [
    {
        "socket-type": "unix",
        "socket-name": "/var/run/kea/kea4-ctrl-socket"
    },
    {
        "socket-type": "http",
        "socket-address": "10.10.10.2",
        "socket-port": 8000,
        "authentication": {
            "type": "basic",
            "realm": "kea-control-agent",
            "clients": [
                {
                    "user": "kea",
                    "password-file": "/etc/kea/kea-api-password"
                }
            ]
        }
    }
],
```


#### <span class="section-num">8.4.1</span> Порядок переключения {#порядок-переключения}

-   Правите `kea-dhcp4.conf`. Старую секцию `"control-socket"` (единственное число) убираете.
-   `kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`
-   `systemctl stop kea-ctrl-agent` (порт 8000 освободится, и dhcp4 сможет его занять).
-   `systemctl restart kea-dhcp4`
-   Отключить автозапуск агента: `systemctl disable kea-ctrl-agent`
-   Проверка:

<!--listend-->

```shell
curl -s -u 'kea:пароль' -X POST -H 'Content-Type: application/json' \
  -d '{"command":"status-get"}' http://10.130.64.2:8000/ | jq
```


## <span class="section-num">9</span> Запуск {#запуск}

-   Запуск управляющего агента:
    ```shell
    systemctl enable --now kea-ctrl-agent.service
    ```
-   Запуск сервера DHCPv4:
    ```shell
    systemctl enable --now kea-dhcp4.service
    ```
-   Запуск сервиса DDNS:
    ```shell
    systemctl enable --now kea-dhcp-ddns.service
    ```


## <span class="section-num">10</span> Тьюнинг скриптов запуска {#тьюнинг-скриптов-запуска}

-   У меня время от времени падал postgres.
-   Почему, не понял.
-   Поставил перезагрузку постгреса и dhcp при падении.


### <span class="section-num">10.1</span> Postgres {#postgres}

-   добавим оверлей к скрипту запуска:
    ```shell
    sudo systemctl edit postgresql
    ```
-   Откроется файл в редакторе. Вставьте в него следующий блок:
    ```conf-unix
    [Service]
    Restart=on-failure
    RestartSec=10s
    StartLimitIntervalSec=300
    StartLimitBurst=5
    ```
-   Применение изменений:
    ```shell
    # Перезагрузить конфигурацию systemd, чтобы он увидел новый файл переопределения
    sudo systemctl daemon-reload

    # Перезапустить службу, чтобы применить новую политику
    sudo systemctl restart postgresql
    ```


### <span class="section-num">10.2</span> kea-dhcp4 {#kea-dhcp4}

-   добавим оверлей к скрипту запуска:
    ```shell
    sudo systemctl edit kea-dhcp4
    ```
-   Откроется файл в редакторе. Вставьте в него следующий блок:
    ```conf-unix
    [Service]
    Restart=on-failure
    RestartSec=10s
    StartLimitIntervalSec=300
    StartLimitBurst=5
    ```
-   Применение изменений:
    ```shell
    # Перезагрузить конфигурацию systemd, чтобы он увидел новый файл переопределения
    sudo systemctl daemon-reload

    # Перезапустить службу, чтобы применить новую политику
    sudo systemctl restart kea-dhcp4
    ```


## <span class="section-num">11</span> Утилиты {#утилиты}


### <span class="section-num">11.1</span> Просмотр арендованных адресов {#просмотр-арендованных-адресов}

-   Арендованные адреса можно смотреть в базе данных.
-   Для разных баз данных существуют конкретные утилиты.


#### <span class="section-num">11.1.1</span> Postgres {#postgres}

<!--list-separator-->

1.  kea-list-leases

    -   Репозиторий: <https://git.sr.ht/~cstrotm/kea-list-leases>
    -   В репозитории скрипт и конфигурационный файл.

    <!--list-separator-->

    1.  Пререквизиты

        -   Нужно установить драйвер PostgreSQL для python : psycopg (<https://www.psycopg.org/>):
            ```shell
            dnf -y install python3-psycopg2
            ```

    <!--list-separator-->

    2.  Настройка

        -   Задайте конфигурационный файл `kea-list-leases.conf` (в том же каталоге, что и скрипт):
            ```toml
            [postgresql]
            host=127.0.0.1
            database=kea_lease_db
            user=kea
            password=password
            ```


## <span class="section-num">12</span> После установки {#после-установки}

-   Настройте DDNS (см. [Динамическое обновление DNS-сервера BIND при помощи Kea DHCP]({{< relref "../notes/public/2024/20240618112300-динамическое_обновление_dns_сервера_bind_при_помощи_kea_dhcp.md" >}}))
