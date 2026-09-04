# FM Zabbix Templates Collection

## Русский

Сборник готовых шаблонов Zabbix 7.x для FM-передатчиков. Репозиторий будет пополняться новыми моделями и MIB-файлами по мере подготовки и проверки шаблонов.

### Что входит

#### `rvr_fm_template.xml`
Шаблон для FM-передатчиков RVR на прошивке TEXL-000311:

- Firmware Release: `TEXL-000311`
- Firmware Date: `03/04/2016`
- Conf.Tab: `TEX-1KSG-01`
- Web GUI Release: `TLAN-000200`
- Web GUI Date: `21/11/2017`

#### `rvr_tex1002_fm_template.xml`
Шаблон для передатчика RVR TEX1002 FM:

- TCP2-010301
- Web GUI Release: `TCP2-010301`
- Web GUI Date: `27/05/2019`
- Device Date: `3/9/2026`
- Device Time: `15:23`
- Local Date: `3/9/2026`
- Local Time: `15:25`
- Station Name: `TEX1002`

#### `alfa-okb/alfa-okb-zabbix.xml`
Шаблон для FM-передатчика ОКБ Альфа:

- Модель: `РЦ-XXX №XXXXXX`
- Тип: `Amplifier: FM - 13`

#### `vigiton/zbx_vigition-fm.xml`
Шаблон для FM-передатчика Vigiton:

- Модель: `RFM-PA-1001`
- Program version: `PA00110.1-112/14`
- Name: `RFM-PA-1001`
- Serial number: `1A14/11060`
- Тип: `Amplifier: FM - 13`

#### `mikrotec/zbx_mikrotec.xml`
Шаблон для FM-передатчика Mikrotec:

- Модель: `TF100/TF250`
- Название в шаблоне: `Radio-transmitter-Microtec`
- Описание: `Для Радио-передатчиков Microtec`

- Исходный XML-шаблон был добавлен отдельно; MIB-файл в исходной папке не найден.

### MIB-файлы

Папка `mib/` содержит MIB-файлы для FM-передатчиков RVR, которые можно использовать для справки, сопоставления OID и расширения шаблонов:

- `mib/rvr_fm_template.mib`
- `mib/rvr_tex1002_fm_template.mib`

### Примечания

- Шаблоны используют SNMPv1.
- Шаблоны подготовлены для Zabbix 7.x и проверены на импорте в Zabbix 7.2.
- MIB-файлы добавлены как сопроводительная документация для OID и дальнейшей доработки.
- Для ОКБ Альфа MIB-файл также включён в репозиторий для справки и сопоставления OID.
- Для Vigiton в репозиторий добавлен готовый XML-шаблон; MIB-файл будет добавляться отдельно при наличии проверенной версии.
- Для Mikrotec в репозиторий добавлен готовый XML-шаблон; MIB-файл в исходной папке отсутствовал.

## English

Ready-to-use Zabbix 7.x templates for FM transmitters. The repository will grow over time as new models and verified MIB files are added.

### Included templates

#### `rvr_fm_template.xml`
Template for RVR FM transmitters running firmware TEXL-000311:

- Firmware Release: `TEXL-000311`
- Firmware Date: `03/04/2016`
- Conf.Tab: `TEX-1KSG-01`
- Web GUI Release: `TLAN-000200`
- Web GUI Date: `21/11/2017`

#### `rvr_tex1002_fm_template.xml`
Template for the RVR TEX1002 FM transmitter:

- TCP2-010301
- Web GUI Release: `TCP2-010301`
- Web GUI Date: `27/05/2019`
- Device Date: `3/9/2026`
- Device Time: `15:23`
- Local Date: `3/9/2026`
- Local Time: `15:25`
- Station Name: `TEX1002`

#### `alfa-okb/alfa-okb-zabbix.xml`
Template for the OKB Alfa FM transmitter:

- Model: `RC-XXX No. XXXXXX`
- Type: `Amplifier: FM - 13`

#### `vigiton/zbx_vigition-fm.xml`
Template for the Vigiton FM transmitter:

- Model: `RFM-PA-1001`
- Program version: `PA00110.1-112/14`
- Name: `RFM-PA-1001`
- Serial number: `1A14/11060`
- Type: `Amplifier: FM - 13`

#### `mikrotec/zbx_mikrotec.xml`
Template for the Mikrotec FM transmitter:

- Model: `TF100/TF250`
- Template name: `Radio-transmitter-Microtec`
- Description: `For Microtec radio transmitters`

- The source XML template was added as-is; no MIB file was found in the source folder.

### MIB files

The `mib/` directory contains FM transmitter MIB files for reference, OID lookup, and future template extensions:

- `mib/rvr_fm_template.mib`
- `mib/rvr_tex1002_fm_template.mib`

### Notes

- Templates use SNMPv1.
- The templates were prepared for Zabbix 7.x and tested during import in Zabbix 7.2.
- The MIB files are included as supporting documentation for OID mapping and custom item development.
- The OKB Alfa MIB file is also included for OID reference and future template work.
- For Vigiton, a verified XML template is included in the repository; a MIB file can be added later when a validated version is available.
- For Mikrotec, a ready XML template is included in the repository; the source folder did not contain a MIB file.

## Repository

Prepared for publication to GitHub repository:

`git@github.com:DgekStr/zabbix-tpl.git`