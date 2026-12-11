# Установка на Windows VPS (сетевые каталоги UNC)

Каталоги input/output/archive подключены как сетевые папки
`\\dev9.best-practice.ru\{input,output,archive}` — буква диска НЕ нужна,
конвертер работает с UNC-путями напрямую (они уже прописаны в `settings.yaml`).

## Установка одной командой

В PowerShell на VPS (правой кнопкой по «Пуск» → Windows PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -c "iwr -useb https://raw.githubusercontent.com/gynsus/best-practice-converter/main/install.ps1 | iex"
```

Скрипт: проверит/поставит Python 3.12 (winget), скачает код в
`C:\Convert\best-practice-converter`, создаст venv, поставит зависимости и
запустит `main.py --check` — проверку каталогов и сопоставления файлов.
При обновлении сохраняются локальные `settings.yaml` и `email.yaml`.
Установщик переводит стандартные пути `input`, `output` и `archive` со старого
тестового сервера `dev.best-practice.ru` на `dev9.best-practice.ru`.
Боевой запуск по-прежнему использует `--server best-practice.ru`.

## Проверка перед боевым запуском

```powershell
C:\Convert\best-practice-converter\.venv\Scripts\python.exe C:\Convert\best-practice-converter\main.py --check
```

`--check` ничего не обрабатывает и не перемещает; он показывает:
- доступность трёх каталогов и права на запись (output/archive);
- какой файл из input подхватится какой записью настроек `[OK]`;
- для каких записей файла сейчас нет `[??]`;
- какие файлы в input не подходят ни под одну маску `[??]` — их имена надо
  привести к ожидаемым (см. таблицу ниже) либо поправить маску в settings.yaml.

## Ожидаемые имена файлов во входном каталоге

Сопоставление по маске (регистр букв не важен; `*` — любые символы):

| Поставщик | Имя файла в input (маска) | Файл результата |
|---|---|---|
| 3LOGIC | `3logic*.xlsx` | 3logic.csv |
| A1TIS | `A1TIS.xls*` | A1TIS.csv |
| ABSOLUT TRADE | `ABSOLUT TRADE.xlsx` | ABSOLUT TRADE.csv |
| ARTRON | `Artron.xlsx` | Artron.csv |
| Citilink | `Citilink*.xlsx` | Citilink.csv |
| Getsy | `Getsy.xlsx` | Getsy.csv |
| iDistribute | `iDistribute.xls` | iDistribute.csv |
| Komus | `komus*.xlsx` (CSV-дубль игнорируется) | Komus.csv |
| Marvel | `Marvel_Регуляр*.xlsx` (или `Marvel.xlsx`) | Marvel.csv |
| Merlion | `Merlion*.xlsm` (Merlion.xlsm или Merlion_2.xlsm) | Merlion.csv |
| MICS | `MICS.xlsx` | MICS.csv |
| Netlab | `Price.xml` (или `NetlabPrice.xml`) | NetLab_XML.csv |
| OCS | `OCS.xlsx` | OCS.csv |
| ProWay | `ProWay.xlsx` | ProWay.csv |
| Resurs Media (неконд.) | `ResursMedia_Некондиция*.xlsx` | ResursMedia_Некондиция.csv |
| Resurs Media (структ.) | `ResursMedia_Регуляр*.xlsx` | ResursMedia_Регуляр.csv |
| Treolan | `Treolan_Регуляр*.xlsx` (или `Treolan.xlsx`) | Treolan_Регуляр.csv |
| Treolan (демо) | `Treolan_Демо*.xlsx` (или `Treolan_DEMO.xlsx`) | Treolan_Демо.csv |
| Treolan (некондиция) | `Treolan_Некондиция*.xlsx` (или `Treolan_NC.xlsx`) | Treolan_Некондиция.csv |
| VTT (RUB) | `vtt.main.price.rub.xls` | VTT.csv |
| VTT (USD) | `vtt.main.price.usd.xls` | VTT_USD.csv |
| VVP Group | `VVPGroup*` / `VVP_Group*` | VVPGroup.csv |

Служебные файлы (`_start.cmd`, `start.cmd`, `done.txt`, `ready.txt`,
`converter.lock`) игнорируются и предупреждений не вызывают. `ready.txt`
создаёт разборщик почты при первом сохранённом за день прайсе; конвертер
после прогона забирает его в архив, а если файлов много, но `ready.txt`
нет — пишет в лог предупреждение (почта, возможно, не разбиралась).

Если поставщик присылает файлы с датой в имени (например
`price_treolan_2026-09-21.xlsx`) — поменяйте маску записи на
`price_treolan*` в `settings.yaml`, ничего больше менять не нужно.

## Запуск на боевом сервере (--server)

По умолчанию каталоги берутся из `settings.yaml` (`\\dev9.best-practice.ru`).
Параметр `--server HOST` перекрывает их на `\\HOST\{input,output,archive}`,
сами настройки не меняются. Работает и у `run.cmd` (он пробрасывает аргументы),
и у `--check`; в теме письма-отчёта такой прогон помечается `[HOST]`.

```powershell
C:\Convert\best-practice-converter\.venv\Scripts\python.exe C:\Convert\best-practice-converter\main.py --check --server best-practice.ru
```

```powershell
C:\Convert\best-practice-converter\run.cmd --server best-practice.ru
```

Отдельная задача планировщика для боевого сервера (например, в 22:30, чтобы
не пересекаться с dev-прогоном):

```powershell
schtasks /Create /F /TN "PriceConverterProd" /SC DAILY /ST 22:30 /TR "C:\Convert\best-practice-converter\run.cmd --server best-practice.ru"
```

Прогоны по разным серверам независимы: у каждого свои `converter.lock`,
`status.txt`, `report.html` в своём output и своя история в своём archive.

## Планировщик задач

Запускать через `run.cmd` — он перенаправляет весь вывод (включая ранние
фатальные ошибки, случившиеся ДО создания лога конвертера) в
`C:\Convert\best-practice-converter\launcher.log`.

Ежедневно в 22:00 (пример; время/периодичность — на ваше усмотрение):

```powershell
schtasks /Create /F /TN "PriceConverter" /SC DAILY /ST 22:00 /TR "C:\Convert\best-practice-converter\run.cmd"
```

Каждые 30 минут:

```powershell
schtasks /Create /F /TN "PriceConverter" /SC MINUTE /MO 30 /TR "C:\Convert\best-practice-converter\run.cmd"
```

Наложения прогонов не страшны: второй экземпляр увидит `converter.lock`
и выйдет с кодом 3.

Коды возврата для мониторинга: 0 — успех; 1 — часть прайсов с ошибкой;
2 — фатально (настройки/каталоги недоступны); 3 — уже идёт другой прогон.

## Если сетевые папки требуют логин/пароль

Если задача планировщика запускается под пользователем, у которого нет
сохранённого доступа к `\\dev9.best-practice.ru`, сохраните учётные данные:

```powershell
cmdkey /add:dev9.best-practice.ru /user:ИМЯ /pass:ПАРОЛЬ
```

(выполнить под тем же пользователем, от которого работает задача).

## Почтовые уведомления (письмо-отчёт после каждого прогона)

Учётные данные почты хранятся ТОЛЬКО на VPS в файле
`C:\Convert\best-practice-converter\email.yaml` (в репозиторий не попадает,
при обновлении сохраняется). Создание — две однострочные команды
(многострочная вставка через браузерный RDP теряет переводы строк):

```powershell
iwr -useb https://raw.githubusercontent.com/gynsus/best-practice-converter/main/email.example.yaml -OutFile C:\Convert\best-practice-converter\email.yaml
```

```powershell
(Get-Content C:\Convert\best-practice-converter\email.yaml) -replace 'PASTE_PASSWORD_HERE','настоящий_пароль' | Set-Content C:\Convert\best-practice-converter\email.yaml -Encoding UTF8
```

`mode: always` — письмо после каждого прогона; `errors` — только при ошибках
и фатальных сбоях. Если сервер с самоподписанным сертификатом —
`verify_ssl: false`. Письмо содержит сводку, таблицу по всем прайс-листам и
вложение `run_report_*.csv`; о фатальных ошибках (недоступна сеть, битые
настройки) уходит отдельное письмо.

## Где смотреть результаты работы

- Быстрая сводка: `\\dev9.best-practice.ru\output\status.txt` — одна страница
  текста о последнем прогоне; строка `RUNNING…` спустя долгое время после
  старта означает, что прогон оборвался аварийно;
- Диагностика в браузере: `\\dev9.best-practice.ru\output\report.html` —
  таблица последнего прогона со статусами + история прогонов;
- Результаты: `\\dev9.best-practice.ru\output` (CSV + `done.txt`);
- Архив: `\\dev9.best-practice.ru\archive\ГГГГ.ММ.ДД\<N>\` — папка на каждый
  запуск (N = 1, 2, … за день) с подпапками:
  `Input\` — обработанные исходники и ready.txt; `Output\` — копии CSV этого
  прогона; `Log\` — `run_*.log` (подробный лог с трейсбеками) и
  `run_report_*.csv` (пишется построчно по ходу прогона — при обрыве заполнен
  до места падения);
- История всех прогонов: `\\dev9.best-practice.ru\archive\history.csv`;
- Ранние фатальные ошибки (до создания лога):
  `C:\Convert\best-practice-converter\launcher.log`.

## Отправить текущие результаты себе на почту (ZIP)

```powershell
C:\Convert\best-practice-converter\.venv\Scripts\python.exe C:\Convert\best-practice-converter\send_output.py
```

Соберёт все CSV из output в ZIP и отправит на grigoryf@njsoft.dev (SMTP из
email.yaml). Опции: `--to адрес` — другой получатель; `--mask "*"` — всё
содержимое output (включая report.html/status.txt); `--dry-run` — показать
состав архива без отправки.
