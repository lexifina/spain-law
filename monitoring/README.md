<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Supervisión: qué se lee y qué resulta

[English](README.en.md)

Cómo supervisa global-law todos los países: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). Esta página hace lo mismo solo para España: cada vez que se lee una fuente oficial, cuándo y qué resultó (normas añadidas, modificadas y retiradas). La forma legible por máquina está en [data/checks/](../data/checks/) (JSON Lines, esquema `lexifina-check/1`), en `git log` como commits `Kind: check`, y mes a mes en [checks/](checks/).

**Última comprobación:** 2027-01-02 08:57 UTC, Legislación consolidada del BOE, normas estatales (datos abiertos): 1138 direcciones leídas; 0 añadidas, 0 modificadas, 4 retiradas; cambios encontrados; 82 sin publicar, 0 de ellas sin motivo. Avisos: `publish-lag`, `audit-disagrees`.

## Fuentes

| Fuente | Carpetas | Frecuencia | Última comprobación correcta | Último resultado | Estado |
| --- | --- | --- | --- | --- | --- |
| [Legislación consolidada del BOE, normas estatales (datos abiertos)](https://www.boe.es/datosabiertos/api/api.php) | `estatal/` | diaria | 2027-01-02 08:57 UTC | cambios encontrados | vigilada |

## Los últimos 30 días

| Inicio (UTC) | Fuente | Leídas | Añadidas | Modificadas | Retiradas | Sin publicar (sin motivo) | Resultado | Commits |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2027-01-02 08:06](checks/2027-01.md#es-boe-estatal-20270102t080650z) | boe-estatal | 1138 | 0 | 0 | 4 | 82 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [11](https://github.com/lexifina/spain-law/compare/b5b4b8acba3c...7350e88ad309) |
| [2027-01-01 05:17](checks/2027-01.md#es-boe-estatal-20270101t051724z) | boe-estatal | 1150 | 0 | 1 | 0 | 87 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [27](https://github.com/lexifina/spain-law/compare/ad8dfb313ffc...c3efa27a1389) |
| [2026-12-31 05:15](checks/2026-12.md#es-boe-estatal-20261231t051544z) | boe-estatal | 1145 | 2 | 33 | 1 | 93 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [6](https://github.com/lexifina/spain-law/compare/088273ff4861...d9f86d49838e) |
| [2026-12-29 05:18](checks/2026-12.md#es-boe-estatal-20261229t051859z) | boe-estatal | 1173 | 1 | 30 | 2 | 91 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [13](https://github.com/lexifina/spain-law/compare/ce7da596cc2d...075bf39d496a) |
| [2026-12-26 21:21](checks/2026-12.md#es-boe-estatal-20261226t212113z) | boe-estatal | 616 | 3 | 17 | 7 | 123 (0) | la comprobación falló `publish-lag` | — |
| [2026-12-23 05:18](checks/2026-12.md#es-boe-estatal-20261223t051847z) | boe-estatal | 1130 | 1 | 17 | 1 | 91 (0) | cambios encontrados `publish-lag` | [5](https://github.com/lexifina/spain-law/compare/d68fabc2d916...61ea746b4ba0) |
| [2026-12-22 05:18](checks/2026-12.md#es-boe-estatal-20261222t051832z) | boe-estatal | 1128 | 0 | 15 | 0 | 87 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [2](https://github.com/lexifina/spain-law/compare/4ebc3db9039b...3e50c9f83dab) |
| [2026-12-21 05:18](checks/2026-12.md#es-boe-estatal-20261221t051831z) | boe-estatal | 1116 | 0 | 0 | 1 | 88 (0) | cambios encontrados `publish-lag` | — |
| [2026-12-20 05:15](checks/2026-12.md#es-boe-estatal-20261220t051515z) | boe-estatal | 1119 | 0 | 2 | 0 | 88 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [2](https://github.com/lexifina/spain-law/compare/ceea22ba2914...8b2858e5af1a) |
| [2026-12-19 05:19](checks/2026-12.md#es-boe-estatal-20261219t051955z) | boe-estatal | 1130 | 1 | 18 | 0 | 89 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [3](https://github.com/lexifina/spain-law/compare/62d3aa6336ad...acd59de81cae) |
| [2026-12-18 05:19](checks/2026-12.md#es-boe-estatal-20261218t051920z) | boe-estatal | 1140 | 2 | 25 | 0 | 89 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [2](https://github.com/lexifina/spain-law/compare/fb7b7724a8e8...a2009be196f3) |
| [2026-12-17 05:18](checks/2026-12.md#es-boe-estatal-20261217t051821z) | boe-estatal | 1125 | 2 | 10 | 0 | 88 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [4](https://github.com/lexifina/spain-law/compare/0697bcb0ec7d...80c65985aa74) |
| [2026-12-16 05:18](checks/2026-12.md#es-boe-estatal-20261216t051804z) | boe-estatal | 1135 | 1 | 22 | 0 | 88 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [3](https://github.com/lexifina/spain-law/compare/1acec7183394...551c97b38bb2) |
| [2026-12-15 05:23](checks/2026-12.md#es-boe-estatal-20261215t052321z) | boe-estatal | 1142 | 1 | 34 | 0 | 88 (0) | cambios encontrados `publish-lag` | [6](https://github.com/lexifina/spain-law/compare/c5aa30148ea5...97cf49c95471) |
| [2026-12-14 05:24](checks/2026-12.md#es-boe-estatal-20261214t052421z) | boe-estatal | 1115 | 0 | 0 | 0 | 88 (0) | sin cambios `publish-lag` | — |
| [2026-12-13 05:26](checks/2026-12.md#es-boe-estatal-20261213t052614z) | boe-estatal | 1115 | 0 | 1 | 0 | 88 (0) | cambios encontrados `publish-lag` | [1](https://github.com/lexifina/spain-law/compare/5164bde69344...30109e149b12) |
| [2026-12-12 05:26](checks/2026-12.md#es-boe-estatal-20261212t052635z) | boe-estatal | 1122 | 0 | 9 | 0 | 88 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [1](https://github.com/lexifina/spain-law/compare/01fbc878d55c...f25e52ad4cee) |
| [2026-12-11 05:27](checks/2026-12.md#es-boe-estatal-20261211t052706z) | boe-estatal | 1136 | 0 | 30 | 0 | 90 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [1](https://github.com/lexifina/spain-law/compare/d1e1fa42347f...f50f33f2a67b) |
| [2026-12-10 00:02](checks/2026-12.md#es-boe-estatal-20261210t000218z) | boe-estatal | 1115 | 0 | 0 | 0 | 88 (0) | sin cambios `publish-lag` `audit-disagrees` | — |
| [2026-12-09 15:29](checks/2026-12.md#es-boe-estatal-20261209t152941z) | boe-estatal | 1148 | 0 | 38 | 0 | 88 (0) | cambios encontrados `publish-lag` | [2](https://github.com/lexifina/spain-law/compare/3fa001ac83ba...bfc51a94721e) |
| [2026-12-08 05:31](checks/2026-12.md#es-boe-estatal-20261208t053100z) | boe-estatal | 1115 | 0 | 0 | 0 | 88 (0) | sin cambios `publish-lag` `audit-disagrees` | — |
| [2026-12-07 05:30](checks/2026-12.md#es-boe-estatal-20261207t053004z) | boe-estatal | 1115 | 0 | 0 | 0 | 88 (0) | sin cambios `publish-lag` | — |
| [2026-12-06 05:42](checks/2026-12.md#es-boe-estatal-20261206t054221z) | boe-estatal | 1118 | 0 | 2 | 0 | 88 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [2](https://github.com/lexifina/spain-law/compare/295825a1a666...a7e3578ef477) |
| [2026-12-05 05:27](checks/2026-12.md#es-boe-estatal-20261205t052759z) | boe-estatal | 1146 | 1 | 36 | 0 | 89 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [6](https://github.com/lexifina/spain-law/compare/22cf6cc5b65c...afbb2b25de46) |
| [2026-12-04 05:28](checks/2026-12.md#es-boe-estatal-20261204t052813z) | boe-estatal | 1138 | 0 | 29 | 0 | 86 (0) | cambios encontrados `publish-lag` `audit-disagrees` | [6](https://github.com/lexifina/spain-law/compare/3971db891f3c...02bca8bacff4) |

## Compruébelo usted mismo

```
python tools/checktrail.py                      # la última comprobación de cada fuente
python tools/checktrail.py --day 2026-11-23     # todas las comprobaciones de un día
python tools/checktrail.py --act <id>           # cuándo se vio y se publicó una norma
git log --grep='^Kind: check' --format='%ci %s'  # las comprobaciones en el historial
```

Solo tiene fuerza jurídica la publicación oficial (el «Boletín Oficial del Estado» y los diarios oficiales autonómicos); los textos de este repositorio son copias para leer y buscar.
