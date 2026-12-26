# Meow Linux

Небольшой дистрибутив поверх **Void Linux**: runit вместо systemd, systemd-boot,
графической оболочки из коробки нет, плюс свой пакетный менеджер
[meow](https://github.com/meowllluz/meowpm) на Go.

Пакеты — из официальных репозиториев Void (те же `.xbps`), ставит их meow. Личный
проект, не продукт.

English: [README.md](README.md)

Сайт: [meowllluz.github.io](https://meowllluz.github.io/)

## Что внутри

| Часть | Решение |
|---|---|
| База | Void Linux (glibc, x86_64) |
| init | runit, `/etc/sv` → `/var/service` |
| Загрузчик | systemd-boot (UEFI), `/boot/loader/entries/meow.conf` |
| Пакетный менеджер | meow вместо xbps, база в `/var/db/meow` |
| Права | doas (`permit persist :wheel`), `/usr/bin/sudo` — симлинк на doas |
| Окружение | графической оболочки из коробки нет |
| Репозитории | `repo-default.voidlinux.org/current` (+ nonfree) |
| Брендинг | `os-release`, `issue`, логотип fastfetch, `pm.conf` из оверлеев |

`/etc/meow/pm.conf` держит `IGNORE_PACKAGES=base-files`, чтобы обновление
`base-files` не затирало брендинг.

> **non AI block: от автора, не агента.**
>
> Дистрибутив создавался в первую очередь для собственных нужд. Я не Go-разработчик и
> вообще не разработчик, поэтому большую часть кода для пакетника писал ИИ по текстовому
> описанию принципа работы. Публикуется для нуждающихся или на случай, если когда-нибудь
> буду доводить его до ума. Буду благодарен за любые issue.

## Требования

- x86_64, UEFI. BIOS/Legacy не грузится;
- ISO около 2.4 GiB и распаковывается на диск целиком — планируй корневой раздел с
  запасом под пакеты;
- для сборки ISO: `xorriso`, `mtools`, `dosfstools`, `squashfs-tools`, `dracut`,
  `zstd`.

## Скачать

ISO в релизах: **[последний релиз](https://github.com/meowllluz/meow-linux/releases/latest)**

GitHub не принимает файлы больше 2 GiB, поэтому ISO разбит на части — склей и сверь:

```sh
cat meow-live.iso.part-* > meow-live.iso
sha256sum -c SHA256SUMS
```

Запись на флешку (перезапишется целиком):

```sh
sudo dd if=meow-live.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

## Установка

1. Загрузиться с флешки в UEFI. Ядро стартует с `root=live:LABEL=MEOW_LIVE`, корень —
   squashfs + overlayfs в tmpfs.
2. Логин: `root`, пароль `meow`.
3. Сеть поднимается сама (dhcpcd); Wi-Fi — `iwctl` или скрипт `wifi-connect` (iwd и
   dbus уже запущены).
4. `meow-install`:
   - `cfdisk` — разметка руками (хватит EFI + корень);
   - опционально LUKS на корень (`/dev/mapper/cryptroot`);
   - `mkfs`, монтирование, распаковка `rootfs.tar.zst`;
   - в chroot: `meow install linux dracut systemd-boot`, hostname, пароль root,
     пользователь в `wheel`, выбор doas/sudo, fstab по UUID, `dracut` (с `--add crypt`
     при LUKS), `bootctl install` + загрузочная запись.
5. Перезагрузка, дальше `doas meow sync` и `doas meow upgrade`.

## После установки

```sh
doas meow sync              # обновить индекс репозиториев
meow search neovim          # поиск
doas meow install neovim    # установка с зависимостями
doas meow upgrade -n        # что обновится
doas meow autorun           # выполнить накопленные хуки (ldconfig, dracut, кеши)
doas meow enable dbus       # включить runit-сервис
```

Про `meow` подробно — в его репозитории: команды, журнал и `repair`, `.meow-new` с
`etc-update`, `IGNORE_PACKAGES`, `autorun`.

## Сборка из исходников

Два шага: сначала установочный rootfs, потом live ISO поверх него.

```sh
git clone https://github.com/meowllluz/meowpm.git
cd meowpm

# 1. rootfs: свежий Void rootfs -> bootstrap -> meow вместо xbps -> оверлеи брендинга
sudo ./scripts/build-rootfs.sh     # -> .build-rootfs/, rootfs.tar.zst

# 2. live ISO: rootfs + live-часть (initramfs dracut, инсталлятор) -> squashfs -> ISO
sudo ./live/build-iso.sh           # -> meow-live.iso
```

Скрипты берут `rootfs.tar.zst` из своего каталога и `OVERLAYS` из соседнего;
переопределяется через `ROOT`, `X2M_DIR`, `OVERLAYS_DIR`.

Механика live-образа: squashfs в `/LiveOS/squashfs.img`, overlayfs, initramfs из
`dracut -N --add dmsquash-live` (как в void-mklive), EFI-образ через `xorriso`, метка
тома `MEOW_LIVE`.

## Перенос уже установленного Void

Переставлять не обязательно: [xbps2meow](https://github.com/meowllluz/xbps2meow)
конвертирует `/var/db/xbps` в формат meow, после чего xbps сносится, а meow обновляет
те же пакеты из тех же репозиториев.

## Статус

- [x] live ISO собирается и грузится (реальное железо, UEFI)
- [x] сеть и DNS в live-системе (dhcpcd, iwd, dbus, seatd)
- [x] `meow-install` запускается: разметка, LUKS, распаковка работают
- [ ] установка на диск проверена от начала до конца в VM
- [ ] свои дотфайлы — отдельным репозиторием, позже

Проект молодой: собирается и работает, но обкатан мало.

## Репозитории

| Репозиторий | Что там |
|---|---|
| [meowpm](https://github.com/meowllluz/meowpm) | пакетный менеджер meow, скрипты сборки rootfs и live ISO |
| [xbps2meow](https://github.com/meowllluz/xbps2meow) | перенос базы xbps → meow |
| [meow-lazer](https://github.com/meowllluz/meow-lazer) | шелл рабочего стола (meow!Lazer, Quickshell) |
| этот | описание и релизы с ISO |

## О проекте

Проект одного человека. Большую часть кода пишет ИИ-агент по текстовому описанию
того, как всё должно работать. Публикуется как есть; issue приветствуются.

*by AI agent

GNU GPL v2 — [LICENSE](LICENSE).
