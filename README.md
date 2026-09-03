# RVR FM Zabbix Templates

Zabbix SNMP templates for RVR FM transmitters.

## Included templates

### `rvr_fm_template.xml`
Template for RVR FM transmitters running firmware based on:

- Firmware Release: `TEXL-000311`
- Firmware Date: `03/04/2016`
- Conf.Tab: `TEX-1KSG-01`
- Web GUI Release: `TLAN-000200`
- Web GUI Date: `21/11/2017`

### `rvr_tex1002_fm_template.xml`
Template for the RVR TEX1002 FM transmitter running:

- TCP2-010301
- Web GUI Release: `TCP2-010301`
- Web GUI Date: `27/05/2019`
- Device Date: `3/9/2026`
- Device Time: `15:23`
- Local Date: `3/9/2026`
- Local Time: `15:25`
- Station Name: `TEX1002`

## MIB files

The `mib/` directory contains FM transmitter MIB files published for reference and SNMP/OID lookup:

- `mib/rvr_fm_template.mib`
- `mib/rvr_tex1002_fm_template.mib`

## Notes

- Templates use SNMPv1.
- The templates were prepared for Zabbix 7.x and tested during import in Zabbix 7.2.
- The MIB files are included as supporting documentation for OID mapping and custom item development.

## Repository

This folder is prepared for publication to GitHub repository:

`git@github.com:DgekStr/zabbix-tpl.git`