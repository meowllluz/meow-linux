# Meow Linux

Небольшой дистрибутив на базе **Void Linux**: runit вместо systemd, systemd-boot как
загрузчик, графической оболочки из коробки нет — и свой пакетный менеджер
[meow](https://github.com/meowllluz/meowpm), написанный на Go.

Пакеты берутся из официальных репозиториев Void (те же самые бинарные `.xbps`),
а управляет ими meow. Это личный проект, а не продукт.

> **non AI block: от автора, не агента.**
>
> Дистрибутив создавался в первую очередь для собственных нужд. Я не Go-разработчик и
> вообще не разработчик, поэтому большую часть кода для пакетника писал ИИ по текстовому
> описанию принципа работы. Публикуется для нуждающихся или на случай, если когда-нибудь
> буду доводить его до ума. Буду благодарен за любые issue.

English: [README.md](README.md)

## Что внутри

| Компонент | Решение |
|---|---|
| База | Void Linux (glibc, x86_64) |
| init | runit, сервисы в `/etc/sv` → `/var/service` |
| Загрузчик | systemd-boot (UEFI), `/boot/loader/entries/meow.conf` |
| Пакетный менеджер | meow (заменяет xbps; база `/var/db/meow`) |
| Права | doas (`permit persist :wheel`), `/usr/bin/sudo` — симлинк на doas |
| Окружение | графической оболочки из коробки нет |
| Репозитории | официальные Void: `repo-default.voidlinux.org/current` (+ nonfree) |
| Брендинг | `os-release`, `issue`, логотип fastfetch, `pm.conf` — из оверлеев |

Конфиг пакетного менеджера `/etc/meow/pm.conf` держит `IGNORE_PACKAGES=base-files`,
чтобы обновление `base-files` не затирало брендинг дистрибутива.

## Требования

- x86_64, UEFI (загрузка через systemd-boot, BIOS/Legacy не поддерживается);
- ISO занимает около 2.4 GiB, при установке распаковывается на диск целиком —
  планируй раздел с запасом под пакеты;
- для сборки ISO на хосте: `xorriso`, `mtools`, `dosfstools`, `squashfs-tools`,
  `dracut`, `zstd`.

## Скачать

ISO лежит в релизах: **[последний релиз](https://github.com/meowllluz/meow-linux/releases/latest)**

GitHub не принимает файлы больше 2 GiB, поэтому ISO выложен двумя частями —
после скачивания склей их и проверь контрольную сумму:

```sh
cat meow-live.iso.part-* > meow-live.iso
sha256sum -c SHA256SUMS
```

Запись на флешку (флешка будет полностью перезаписана):

```sh
sudo dd if=meow-live.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

## Установка

1. Загрузиться с флешки в UEFI-режиме. Ядро стартует с
   `root=live:LABEL=MEOW_LIVE`, корень — squashfs + overlayfs в tmpfs.
2. Логин в live-систему: `root`, пароль `meow`.
3. Сеть поднимается сама (dhcpcd), Wi-Fi — через `iwctl` или скрипт
   `wifi-connect` (iwd + dbus уже запущены).
4. Запустить установщик: `meow-install`.
   - `cfdisk` — разметка вручную (нужен EFI-раздел и корневой);
   - опционально LUKS на корень (`/dev/mapper/cryptroot`);
   - `mkfs`, монтирование, распаковка `rootfs.tar.zst`;
   - в chroot: `meow install linux dracut systemd-boot`, hostname, пароль root,
     пользователь в группе `wheel`, выбор `doas` или `sudo`, `fstab` по UUID,
     `dracut` (с `--add crypt`, если был LUKS), `bootctl install` + запись
     загрузочной записи.
5. Перезагрузка — система грузится с диска; дальше `doas meow sync`,
   `doas meow upgrade`.

## После установки

```sh
doas meow sync              # обновить индекс репозиториев
meow search neovim          # поиск в индексе
doas meow install neovim    # установка с зависимостями
doas meow upgrade -n        # что обновится
doas meow enable dbus       # включить runit-сервис
```

Про `meow` подробно — в его репозитории: команды, журнал транзакций и `meow repair`,
`.meow-new`/`etc-update` для конфигов, `IGNORE_PACKAGES`.

## Сборка из исходников

Система собирается в два шага: сначала установочный rootfs, потом live ISO поверх
него.

```sh
git clone https://github.com/meowllluz/meowpm.git
cd meowpm

# 1. rootfs: свежий Void rootfs -> bootstrap -> meow вместо xbps -> оверлеи брендинга
sudo ./scripts/build-rootfs.sh            # результат: .build-rootfs/ и rootfs.tar.zst

# 2. live ISO: rootfs + live-часть (initramfs dracut, инсталлятор) -> squashfs -> ISO
sudo ./live/build-iso.sh                  # результат: meow-live.iso
```

Скрипты берут `rootfs.tar.zst` рядом с собой и `OVERLAYS` из соседнего каталога,
пути переопределяются переменными окружения (`ROOT`, `X2M_DIR`, `OVERLAYS_DIR`).

Механика live-образа: squashfs в `/LiveOS/squashfs.img`, overlayfs, initramfs
генерируется `dracut -N --add dmsquash-live` (тот же механизм, что у void-mklive),
EFI-образ собирается через `xorriso`, метка тома — `MEOW_LIVE`.

## Перенос уже установленного Void

Если Void уже стоит и переставлять его не хочется — база пакетов переносится
мигратором [xbps2meow](https://github.com/meowllluz/xbps2meow): он конвертирует
`/var/db/xbps` в формат meow, после чего xbps удаляется, а meow продолжает
обновлять те же пакеты из тех же репозиториев.

## Статус

- [x] live ISO собирается и загружается (реальное железо, UEFI)
- [x] сеть и DNS из live-системы (dhcpcd, iwd, dbus, seatd)
- [x] установщик `meow-install` запускается, разметка/LUKS/распаковка работают
- [ ] установка на диск проверена в VM от начала до конца
- [ ] свои дотфайлы — отдельным репозиторием, позже

Проект молодой: собирается и работает, но обкатан не на всём железе.

## О проекте

Личный проект одного человека: большую часть кода ИИ-агент пишет по текстовому
описанию того, как всё должно работать. Делается в первую очередь для себя и
публикуется как есть — вдруг пригодится кому-то ещё или однажды будет доведён до ума.
Issue приветствуются.

Всё, что здесь публикуется, помечается `*by AI agent`.

## Репозитории проекта

| Репозиторий | Что там |
|---|---|
| [meowpm](https://github.com/meowllluz/meowpm) | пакетный менеджер meow, скрипты сборки rootfs и live ISO |
| [xbps2meow](https://github.com/meowllluz/xbps2meow) | миграция базы xbps → meow |
| этот репозиторий | только описание дистрибутива и релизы с ISO |

## Лицензия

GNU GPL v2 — см. [LICENSE](LICENSE).

*by AI agent
