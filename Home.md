## Установка
**Для установки данного репозитория вам необходимо:**
1. Клонировать репозиторий командой `git clone https://github.com/ponfertato/PowerShell-Stuff.git` в удобное для вас место
2. Удалить оригинальную папку с файлами по пути `C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\Documents\Powershell`
2. Создать символьный ссылки на папки и файлы:
  *  _Modules_: `mklink /D C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\Documents\Powershell\Modules <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\Modules`
  *  _Microsoft.PowerShell_profile.ps1_: `mklink C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\Documents\Powershell\Microsoft.PowerShell_profile.ps1 <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\Microsoft.PowerShell_profile.ps1`
  *  _powershell.config.json_: `mklink C:\Users\<ИМЯ ПОЛЬЗОВАТЕЛЯ>\Documents\Powershell\powershell.config.json <ПУТЬ К ПАПКЕ РЕПОЗИТОРИЯ>\powershell.config.json`
3. Установить [Oh My Posh](https://ohmyposh.dev/) командой `winget install JanDeDobbeleer.OhMyPosh -s winget`

***

**Подробнее о наполнении вы можете прочитать на странице [Модули](https://github.com/ponfertato/PowerShell-Stuff/wiki/Modules)**