---
title: "gopass. Поддержка Secret Service"
author: ["Dmitry S. Kulyabov"]
date: 2026-12-11T21:02:00+03:00
lastmod: 2026-12-27T17:57:00+03:00
draft: false
slug: "gopass-secret-service"
---

gopass. Поддержка Secret Service.

<!--more-->

{{< toc >}}


## <span class="section-num">1</span> Общая информация {#общая-информация}

-   В Linux есть стандартный интерфейс Secret Service (`org.freedesktop.secrets`).
-   С помощью его графические приложения сохраняют пароли.
-   Обычно эту роль выполняет GNOME Keyring: он хранит пароли в собственном хранилище.


### <span class="section-num">1.1</span> Для чего это нужно {#для-чего-это-нужно}

-   Единое хранилище секретов
    -   Одна база вместо двух
    -   Пароли приложений сохраняются в тот же `~/.password-store`, что и всё остальное.
-   Переносимость и резервная копия
    -   Вся база в git.
    -   Переезд на новую машину это `git clone` + импорт gpg-ключа.
    -   Keyring так не умеет вообще.
-   Работает без GUI и без разблокировки по клику.
    -   Разблокировка происходит через gpg-agent.
-   Командная работа.


### <span class="section-num">1.2</span> Альтернативы {#альтернативы}

| Провайдер               | Где хранит                         | Что проигрывает gopass-secret-service                                                 |
|-------------------------|------------------------------------|---------------------------------------------------------------------------------------|
| GNOME Keyring           | Своё хранилище, привязано к машине | База непрозрачна и её нельзя нормально синхронизировать или перенести на новую машину |
| KeePassXC               | Файл `.kdbx`                       | Требует запущенного и разблокированного GUI-приложения                                |
| Bitwarden / Vaultwarden | Сервер                             | Нужен постоянно работающий сервер и учётная запись                                    |


## <span class="section-num">2</span> Реализации {#реализации}


### <span class="section-num">2.1</span> gopass-secret-service {#gopass-secret-service}

-   Репозиторий: <https://github.com/nikicat/gopass-secret-service>
-   Для `gopass`.


### <span class="section-num">2.2</span> pass-secret-service {#pass-secret-service}

-   Репозиторий: <https://github.com/grimsteel/pass-secret-service>
-   Для чистого `pass`.


### <span class="section-num">2.3</span> Встроенный gopass secret-service {#встроенный-gopass-secret-service}


#### <span class="section-num">2.3.1</span> Конфигурирование {#конфигурирование}

-   Выполните команду установки:
    ```shell
    gopass secret-service install
    ```

-   Будут созданы конфигурационные файлы:
    -   `~/.local/share/dbus-1/services/org.freedesktop.secrets.service` --- D-Bus-активация;
    -   `~/.config/systemd/user/gopass-secret-service.service` --- user-юнит.

<!--listend-->

-   Пользовательские файлы перекрывают системные.
-   D-Bus ищет service-файлы сначала в `~/.local/share/dbus-1/services/`, systemd --- сначала в `~/.config/systemd/user/`.
-   Даже если gnome-keyring остаётся установленным со своим системным `org.freedesktop.secrets.service`, пользовательский файл используется первым.

<!--listend-->

1.  `gopass secret-service install` --- раскладывает файлы и (обычно) перезагружает конфигурацию systemd.
2.  `systemctl --user daemon-reload` на всякий случай.
3.  Убедиться, что gnome-keyring-секретс не запущен в текущей сессии (или перелогиниться после маскировки).
4.  Проверить, кто владеет именем: `busctl --user status org.freedesktop.secrets`.
5.  `secret-tool lookup service test app demo` --- с пустым выводом до записи, затем store/lookup.


#### <span class="section-num">2.3.2</span> Правка файлов {#правка-файлов}

-   Можно явно заблокировать другие провайдеры `org.freedesktop.secrets`.
-   А можно поручить это gopass.
-   Тогда запуск должен иметь вид:
    ```shell
    gopass secret-service serve --replace
    ```
-   Исправьте вручную файлы:
    -   `~/.local/share/dbus-1/services/org.freedesktop.secrets.service`;
    -   `~/.config/systemd/user/gopass-secret-service.service`.


#### <span class="section-num">2.3.3</span> Освободить интерфейс `org.freedesktop.secrets` {#освободить-интерфейс-org-dot-freedesktop-dot-secrets}

-   Для случая, если есть желание заблокировать другие провайдеры вручную.
-   Можно посмотреть, какой провайдер:
    ```shell
    busctl --user status org.freedesktop.secrets
    ```
-   По умолчанию этот D-Bus-интерфейс держит gnome-keyring.
-   Пока он работает, запросы приложений будут уходить в него, мимо gopass.
-   Отключаем автозапуск `gnome-keyring-daemon`:
    ```shell
    systemctl --user mask gnome-keyring-daemon.service gnome-keyring-daemon.socket
    ```

-   Подавляем desktop-файл автозапуска:
    ```shell
    mkdir -p ~/.config/autostart
    cp /etc/xdg/autostart/gnome-keyring-secrets.desktop ~/.config/autostart/
    echo 'Hidden=true' >> ~/.config/autostart/gnome-keyring-secrets.desktop
    ```


#### <span class="section-num">2.3.4</span> Запуск {#запуск}

-   Перечитайте юниты:
    ```shell
    systemctl --user daemon-reload
    ```
-   Посмотрите, какой провайдер:
    ```shell
    busctl --user status org.freedesktop.secrets
    ```
-   Остановите его (пример для `gnome-keyring-daemon`):
    ```shell
    pkill -f gnome-keyring-daemon
    ```
-   Запустите демон:
    ```shell
    systemctl --user enable --now gopass-secret-service
    ```
-   Посмотрите, какой провайдер:
    ```shell
    busctl --user status org.freedesktop.secrets
    ```

    -   Владельцем должен быть `gopass`.
-   Проверьте работу:
    ```shell
    echo ТЕСТ | secret-tool store --label=t service test app demo
    secret-tool lookup service test app demo
    ```


#### <span class="section-num">2.3.5</span> gpg-agent {#gpg-agent}

-   Использую для хранения ssh и gpg-ключей gpg-agent ([Агент для ключей gpg-agent]({{< relref "../2024/20240823135500-агент_для_ключеи_gpg_agent.md" >}})).
-   Проверить `pinentry` `~/.gnupg/gpg-agent.conf`.
-   `pinentry-gnome3` в качестве кэша использует gnome-keyring.
-   Поэтому может зависать, ожидая его.
-   Следует заменить pinentry на другую реализацию.
    -   Gentoo:
        ```shell
        sudo eselect pinentry list
        sudo eselect pinentry set pinentry-qt6
        ```
-   Или отключить кэширование в `~/.gnupg/gpg-agent.conf`, добавив `no-allow-external-cache`.
-   Перестартуйте агента:
    ```shell
    gpgconf --kill gpg-agent
    ```


#### <span class="section-num">2.3.6</span> Дополнительные настройки {#дополнительные-настройки}

<!--list-separator-->

1.  kwalletd

    -   Отключим kwallet в конфиге.
    -   Добавим в `~/.config/kwalletrc`:
        ```ini
        [Wallet]
        Enabled=false
        ```
