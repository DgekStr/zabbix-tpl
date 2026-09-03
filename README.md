# RVR FM Zabbix Templates

## Русский

Шаблоны Zabbix SNMP для FM-передатчиков RVR.

### Что входит

#### `rvr_fm_template.xml`
Шаблон для FM-передатчиков RVR на прошивке и веб-интерфейсе следующего поколения:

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

### MIB-файлы

Папка `mib/` содержит MIB-файлы для FM-передатчиков RVR, которые можно использовать для справки, сопоставления OID и расширения шаблонов:

- `mib/rvr_fm_template.mib`
- `mib/rvr_tex1002_fm_template.mib`

### Примечания

- Шаблоны используют SNMPv1.
- Шаблоны подготовлены для Zabbix 7.x и проверены на импорте в Zabbix 7.2.
- MIB-файлы добавлены как сопроводительная документация для OID и дальнейшей доработки.

## English

Zabbix SNMP templates for RVR FM transmitters.

### Included templates

#### `rvr_fm_template.xml`
Template for RVR FM transmitters running firmware and web GUI based on:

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

### MIB files

The `mib/` directory contains FM transmitter MIB files for reference, OID lookup, and future template extensions:

- `mib/rvr_fm_template.mib`
- `mib/rvr_tex1002_fm_template.mib`

### Notes

- Templates use SNMPv1.
- The templates were prepared for Zabbix 7.x and tested during import in Zabbix 7.2.
- The MIB files are included as supporting documentation for OID mapping and custom item development.

## Repository

Prepared for publication to GitHub repository:

`git@github.com:DgekStr/zabbix-tpl.git`