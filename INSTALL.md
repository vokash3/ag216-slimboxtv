# Прошивка Aceline AG‑216 с Projectivy Launcher 4.71 и голосовым поиском

Ревизия `atv-final-projectivy-4.71-voice-r3` предназначена для Aceline AG‑216 с платой `JH-H313-AG-216-2LP4-V1.0`, заводской сборкой `AG-216_TVM1_260326` и разделом `super` на 2 ГиБ. Projectivy Launcher 4.71 и голосовой патч r3 уже входят в четыре образа этого комплекта.

Донор прошивки — **SlimBoxTV ATV для GENIARTON Tanix W2 Mini**. [Оригинальный выпуск SlimBoxTV](https://slimboxtv.ru/geniarton-tanix-w2-mini/)

**Полная прошивка проверена только с ПК на Linux Mint 22.1.** На AG‑216 с уже установленной ревизией r3 записали все четыре образа и сохранили `/data`. Сразу после загрузки подтвердились Projectivy как домашний экран и голосовой поиск с TVM Remote.

## Сведения о прошивке

| Параметр | Значение |
| --- | --- |
| Версия прошивки | slimBOXtv ATV 10.10 |
| Обновление системы безопасности | 2 февраля 2026 г. |
| Версия ядра | `4.9.170 #48 Thu Mar 26 18:45:23 CST 2026` |
| Сборка | `AG-216_TVM1_260326` |
| Версия Android | 10 |

## Что изменилось

- **Аппаратный HEVC.** Исправлен запуск декодера Allwinner. В `libawh265.so` сокращено ожидание первого выходного буфера. На AG‑216 VLC воспроизвёл HEVC 1080p/60 через аппаратный декодер.
- **Projectivy Launcher 4.71.** Лаунчер предустановлен и назначается домашним экраном по умолчанию в новом профиле и при обновлении со штатного Android TV Launcher.
- **Голосовой поиск с TVM Remote.** Встроенный патч r3 запускает Google Search и передаёт аудиопоток с Bluetooth-пульта. На AG‑216 запрос «прогноз погоды» открыл результаты поиска.
- **SystemUI.** Через ресурсное наложение включена ТВ-панель `TvStatusBar`, что исправляет сбой SystemUI при завершении загрузки.
- **SBX Customizer и SetupWizard.** Отключены проблемные объявления `IntentReceiver` в SBX Customizer и компонент `PostUpgradeTrigger` в SetupWizard.
- **Адаптация для AG‑216.** Порт использует штатное ядро и драйверы AG‑216. Перенесены штатные ИК-раскладки и добавлена раскладка Bluetooth-пульта TVM Remote. В системных свойствах указаны модель `AG-216` и бренд `Aceline`.

## Требования к ПК с Linux

- **Linux с Bash** для команд разделов 1–4.
- **`adb` и `fastboot`.** `adb` переводит приставку из Android в USB Developer, а `fastboot` записывает образы. Обе утилиты входят в Android SDK Platform-Tools. [Загрузка Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- **`sha256sum`** для проверки образов перед записью.
- **USB-порт и кабель передачи данных.** Пользователю ПК нужен доступ к приставке в режимах ADB и USB Developer. Если утилита сообщает об отсутствии прав, проверьте правила `udev` для подключённого устройства. [Настройка доступа по USB в Ubuntu](https://developer.android.com/studio/run/device#set-up-a-device-for-development)
- **Свободное место.** Комплект занимает около 1,6 ГиБ. Для комплекта и заводской резервной копии заложите около 4 ГиБ. Если храните скачанный архив, добавьте его размер.

Проверьте, что терминал находит все три утилиты.

```bash
command -v adb
command -v fastboot
command -v sha256sum
```

## 1. Подготовка

В параметрах разработчика включите **«Отладку по USB»** и **«Заводскую разблокировку»** (OEM unlocking). С этими настройками прошивка проверена на AG‑216. Подключите кабель данных к порту `USB_dowinod` рядом с microSD и подтвердите запрос отладки на экране. [Настройка ADB](https://developer.android.com/tools/adb)

Переключатель OEM разрешает отдельную операцию разблокировки. Проверенная установка прошла через штатный Allwinner USB Developer без команд разблокировки в fastboot. В коде штатного U‑Boot флаг OEM проверяется в обработчике разблокировки. В ветке записи этих четырёх разделов такой проверки не обнаружено. Установка с выключенным переключателем OEM на приставке пока не проверялась. [Разблокировка загрузчика в Android](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)

Перед первой установкой сохраните заводские `super`, `vbmeta_vendor`, `vbmeta_system` и `vbmeta` с этой приставки. [Резервная копия и откат](#резервная-копия-и-откат)

Откройте терминал в каталоге, где лежат `super.img`, `vbmeta_vendor.img`, `vbmeta_system.img`, `vbmeta.img` и `SHA256SUMS`. Выполняйте все команды в одном терминале.

## 2. Вход в загрузчик

Выполните `adb devices -l` и найдите строку своей приставки со статусом `device`.

```bash
adb devices -l
```

Подставьте серийный номер приставки. Если все четыре контрольные суммы совпадут, команда перезагрузит приставку в USB Developer.

```bash
serial='ВАШ_СЕРИЙНЫЙ_НОМЕР'
sha256sum -c SHA256SUMS && adb -s "$serial" reboot bootloader
```

После перехода в загрузчик убедитесь, что `fastboot devices -l` показывает тот же серийный номер. Ожидаемые ответы загрузчика — `version: 0.5` и `max-download-size: 0x02000000` (32 МиБ).

```bash
fastboot devices -l
fastboot -s "$serial" getvar version
fastboot -s "$serial" getvar max-download-size
```

## 3. Запись образов

```bash
(
  set -e
  fastboot -s "$serial" -S 32M flash super super.img
  fastboot -s "$serial" flash vbmeta_vendor vbmeta_vendor.img
  fastboot -s "$serial" flash vbmeta_system vbmeta_system.img
  fastboot -s "$serial" flash vbmeta vbmeta.img
  fastboot -s "$serial" reboot
)
```

Оставьте питание и USB подключёнными до перезагрузки. При полной прошивке запись `super.img` заняла около 23 минут, из них последняя порция заняла почти 17 минут. Дождитесь `OKAY`.

## 4. Проверка после загрузки

Дождитесь загрузки Android и завершения мастера настройки, если он появится.

```bash
adb -s "$serial" shell getprop sys.boot_completed
adb -s "$serial" shell cmd package resolve-activity --brief --user 0 \
  -a android.intent.action.MAIN \
  -c android.intent.category.HOME \
  -c android.intent.category.DEFAULT
```

Первая команда должна вернуть `1`. При переходе со штатного Android TV Launcher вторая должна показать `com.spocky.projengmenu/.ui.home.MainActivity`.

Чтобы проверить голосовой поиск, убедитесь, что TVM Remote подключён по Bluetooth. При необходимости разбудите пульт стрелкой. Нажмите кнопку микрофона и произнесите запрос. Google Search должен открыть результаты.

## Резервная копия и откат

Снимайте копию в загруженном заводском Android до первой прошивки. Команды используют штатный `su 0` для чтения разделов по ADB, проверяют размеры файлов и сверяют SHA‑256 с приставкой. В копию входят четыре раздела прошивки. Для приложений и настроек нужна отдельная копия.

### Сохранение в Linux

Подставьте серийный номер из `adb devices -l`. Образы и их `SHA256SUMS` будут сохранены в новый каталог `stock-<серийный номер>-<дата>`.

```bash
(
  set -euo pipefail
  umask 077
  serial='ВАШ_СЕРИЙНЫЙ_НОМЕР'
  root_uid=$(adb -s "$serial" shell su 0 id -u | tr -d '\r')
  if [ "$root_uid" != 0 ]; then
    printf 'Для чтения разделов нужен доступ через su 0.\n' >&2
    exit 1
  fi

  backup_dir="stock-$serial-$(date +%Y%m%d-%H%M%S)"
  mkdir -- "$backup_dir"
  for partition in super vbmeta_vendor vbmeta_system vbmeta; do
    device_path="/dev/block/by-name/$partition"
    image="$backup_dir/$partition.img"
    size=16777216
    if [ "$partition" = super ]; then
      size=2147483648
    fi

    printf 'Считываю %s\n' "$partition"
    adb -s "$serial" exec-out su 0 cat "$device_path" > "$image.partial"
    if [ "$(stat -c %s -- "$image.partial")" -ne "$size" ]; then
      printf 'Неверный размер копии %s.\n' "$partition" >&2
      exit 1
    fi

    device_hash=$(adb -s "$serial" shell su 0 sha256sum "$device_path")
    file_hash=$(sha256sum -- "$image.partial")
    if [ "${device_hash%% *}" != "${file_hash%% *}" ]; then
      printf 'SHA-256 копии %s не совпадает с приставкой.\n' "$partition" >&2
      exit 1
    fi
    mv -- "$image.partial" "$image"
  done

  (
    cd -- "$backup_dir"
    sha256sum super.img vbmeta_vendor.img vbmeta_system.img vbmeta.img > SHA256SUMS
  )
  printf 'Проверенная копия сохранена в %s\n' "$backup_dir"
)
```

### Сохранение в Windows

Этот блок рассчитан на **PowerShell 7.4 или новее**, где перенаправление вывода `adb.exe` сохраняет двоичные данные. Команды Windows не тестировались. [Перенаправление двоичного вывода в PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection#redirecting-output-from-native-commands)

```powershell
$serial = Read-Host 'Введите серийный номер AG-216 из списка ADB'

& {
    if ($PSVersionTable.PSVersion.Major -lt 7 -or
        ($PSVersionTable.PSVersion.Major -eq 7 -and $PSVersionTable.PSVersion.Minor -lt 4)) {
        throw 'Для сохранения образов нужен PowerShell 7.4 или новее.'
    }
    if ([string]::IsNullOrWhiteSpace($serial)) {
        throw 'Укажите серийный номер приставки.'
    }
    Get-Command -Name adb.exe -CommandType Application -ErrorAction Stop | Out-Null
    $rootUid = adb.exe -s $serial shell su 0 id -u
    if ($LASTEXITCODE -ne 0 -or ($rootUid -join '').Trim() -ne '0') {
        throw 'Для чтения разделов нужен доступ через su 0.'
    }

    $backupDir = "stock-$serial-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
    New-Item -ItemType Directory -Path $backupDir -ErrorAction Stop | Out-Null
    $partitionSizes = [ordered]@{
        super = 2147483648
        vbmeta_vendor = 16777216
        vbmeta_system = 16777216
        vbmeta = 16777216
    }
    $manifest = @()

    foreach ($partition in $partitionSizes.Keys) {
        $devicePath = "/dev/block/by-name/$partition"
        $image = Join-Path $backupDir "$partition.img"
        $partial = "$image.partial"

        Write-Output "Считываю $partition"
        adb.exe -s $serial exec-out su 0 cat $devicePath > $partial
        if ($LASTEXITCODE -ne 0) { throw "Ошибка чтения $partition." }
        if ((Get-Item -LiteralPath $partial -ErrorAction Stop).Length -ne $partitionSizes[$partition]) {
            throw "Неверный размер копии $partition."
        }

        $deviceResult = adb.exe -s $serial shell su 0 sha256sum $devicePath
        if ($LASTEXITCODE -ne 0 -or ($deviceResult -join ' ') -notmatch '^([0-9a-fA-F]{64})\s+') {
            throw "Приставка не вернула SHA-256 для $partition."
        }
        $deviceHash = $Matches[1]
        $fileHash = (Get-FileHash -LiteralPath $partial -Algorithm SHA256 -ErrorAction Stop).Hash
        if ($deviceHash -ne $fileHash) {
            throw "SHA-256 копии $partition не совпадает с приставкой."
        }
        Move-Item -LiteralPath $partial -Destination $image -ErrorAction Stop
        $manifest += '{0}  {1}.img' -f $fileHash.ToLowerInvariant(), $partition
    }

    $manifestText = ($manifest -join "`n") + "`n"
    Set-Content -LiteralPath (Join-Path $backupDir 'SHA256SUMS') `
        -Value $manifestText -Encoding ascii -NoNewline -ErrorAction Stop
    Write-Output "Проверенная копия сохранена в $backupDir"
}
```

### Восстановление заводских разделов

Используйте копию с этой же приставки. Перед записью сверьте её серийный номер и параметры USB Developer. На ПК проверены разбиение и обратная сборка заводского образа `super`. Проверка загрузки AG‑216 после полного заводского отката остаётся открытой.

Если Android загружается, перейдите в USB Developer первой командой `adb` ниже. Если приставка уже в USB Developer, задайте только обе переменные и проверьте `fastboot devices -l`.

```bash
serial='ВАШ_СЕРИЙНЫЙ_НОМЕР'
backup_dir='КАТАЛОГ_ЗАВОДСКОЙ_КОПИИ'
adb -s "$serial" reboot bootloader
```

После проверки загрузчика по [разделу 2](#2-вход-в-загрузчик) выполните запись из каталога резервной копии.

```bash
(
  set -euo pipefail
  cd -- "$backup_dir"
  sha256sum -c SHA256SUMS
  fastboot -s "$serial" -S 32M flash super super.img
  fastboot -s "$serial" flash vbmeta_vendor vbmeta_vendor.img
  fastboot -s "$serial" flash vbmeta_system vbmeta_system.img
  fastboot -s "$serial" flash vbmeta vbmeta.img
  fastboot -s "$serial" reboot
)
```

В Windows при загруженном Android откройте PowerShell в каталоге заводской копии и выполните первые три этапа [прошивки из Windows](#прошивка-из-windows-через-powershell). Блоки проверяют `SHA256SUMS` и записывают четыре одноимённых образа из текущего каталога.

После загрузки заводского Android сверяйте SHA‑256 разделов с `SHA256SUMS` резервной копии.

```bash
adb -s "$serial" shell su 0 sha256sum \
  /dev/block/by-name/super \
  /dev/block/by-name/vbmeta_vendor \
  /dev/block/by-name/vbmeta_system \
  /dev/block/by-name/vbmeta
```

В PowerShell используйте следующий блок.

```powershell
adb.exe -s $serial shell su 0 sha256sum `
    /dev/block/by-name/super `
    /dev/block/by-name/vbmeta_vendor `
    /dev/block/by-name/vbmeta_system `
    /dev/block/by-name/vbmeta
```

## Прошивка из Windows через PowerShell

**Команды PowerShell для Windows не были протестированы.**

Установите Android SDK Platform-Tools для Windows и добавьте каталог `platform-tools` в `PATH`. Windows должна распознать приставку как в режиме ADB, так и в режиме USB Developer. При необходимости установите совместимый USB-драйвер. [Загрузка Platform-Tools](https://developer.android.com/tools/releases/platform-tools#downloads) · [Установка USB-драйверов](https://developer.android.com/studio/run/oem-usb)

Подключите приставку и включите параметры разработчика по разделу [«Подготовка»](#1-подготовка). Для первой установки снимите [резервную копию](#резервная-копия-и-откат). Откройте PowerShell в каталоге с нужными образами и выполняйте блоки в одном окне.

### 1. Проверка образов и вход в загрузчик

Убедитесь, что PowerShell находит обе утилиты, а приставка отображается в списке со статусом `device`.

```powershell
Get-Command -Name adb.exe, fastboot.exe -CommandType Application -ErrorAction Stop
adb.exe devices -l
```

Введите серийный номер из списка. Приставка перейдёт в загрузчик после проверки контрольных сумм всех четырёх образов. [Документация Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1)

```powershell
$serial = Read-Host 'Введите серийный номер AG-216 из списка ADB'

& {
    if ([string]::IsNullOrWhiteSpace($serial)) {
        throw 'Укажите серийный номер приставки.'
    }
    Get-Command -Name adb.exe -CommandType Application -ErrorAction Stop | Out-Null

    $expectedHashes = @{}
    $checksumLines = Get-Content -LiteralPath 'SHA256SUMS' -ErrorAction Stop
    foreach ($line in $checksumLines) {
        if ($line -notmatch '^(?<hash>[0-9a-fA-F]{64})\s+\*?(?<file>[A-Za-z0-9_.-]+)$') {
            throw 'Строка в SHA256SUMS имеет неверный формат.'
        }
        $expectedHashes[$Matches['file']] = $Matches['hash']
    }

    foreach ($image in @('super.img', 'vbmeta_vendor.img', 'vbmeta_system.img', 'vbmeta.img')) {
        if (-not $expectedHashes.ContainsKey($image)) {
            throw "В SHA256SUMS отсутствует хеш для $image."
        }
        $actualHash = (Get-FileHash -LiteralPath $image -Algorithm SHA256 -ErrorAction Stop).Hash
        if ($actualHash -ne $expectedHashes[$image]) {
            throw "SHA-256 не совпадает для $image."
        }
        Write-Output "$image OK"
    }

    adb.exe -s $serial reboot bootloader
    if ($LASTEXITCODE -ne 0) {
        throw 'ADB сообщил об ошибке перехода в загрузчик.'
    }
}
```

### 2. Проверка загрузчика

Дождитесь появления приставки в `fastboot devices -l` с тем же серийным номером. Сверьте версию `0.5` и лимит `0x02000000` (32 МиБ) перед записью.

```powershell
fastboot.exe devices -l
fastboot.exe -s $serial getvar version
fastboot.exe -s $serial getvar max-download-size
```

### 3. Запись образов

Блок останавливается при ошибке записи. Перезагрузка выполняется после успешной записи всех четырёх разделов. Оставьте питание и USB подключёнными до перезагрузки. [Время записи полного образа](#3-запись-образов)

```powershell
& {
    if ([string]::IsNullOrWhiteSpace($serial)) {
        throw 'Укажите серийный номер приставки.'
    }
    Get-Command -Name fastboot.exe -CommandType Application -ErrorAction Stop | Out-Null

    fastboot.exe -s $serial -S '32M' flash super super.img
    if ($LASTEXITCODE -ne 0) { throw 'Ошибка записи super.' }

    fastboot.exe -s $serial flash vbmeta_vendor vbmeta_vendor.img
    if ($LASTEXITCODE -ne 0) { throw 'Ошибка записи vbmeta_vendor.' }

    fastboot.exe -s $serial flash vbmeta_system vbmeta_system.img
    if ($LASTEXITCODE -ne 0) { throw 'Ошибка записи vbmeta_system.' }

    fastboot.exe -s $serial flash vbmeta vbmeta.img
    if ($LASTEXITCODE -ne 0) { throw 'Ошибка записи vbmeta.' }

    fastboot.exe -s $serial reboot
    if ($LASTEXITCODE -ne 0) { throw 'Ошибка перезагрузки приставки.' }
}
```

### 4. Проверка после загрузки

После загрузки Android и завершения мастера настройки проверьте, что первая команда возвращает `1`. При переходе со штатного Android TV Launcher вторая должна показать `com.spocky.projengmenu/.ui.home.MainActivity`.

```powershell
adb.exe -s $serial shell getprop sys.boot_completed
adb.exe -s $serial shell cmd package resolve-activity --brief --user 0 `
  -a android.intent.action.MAIN `
  -c android.intent.category.HOME `
  -c android.intent.category.DEFAULT
```

Проверьте микрофон TVM Remote на приставке по [разделу 4](#4-проверка-после-загрузки).
