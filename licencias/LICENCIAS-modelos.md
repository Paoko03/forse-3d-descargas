# Licencias de los modelos 3D

`hombre.glb` y `mujer.glb` se generan en Blender con **MPFB** (MakeHuman Plugin For Blender) desde la versión 1.1.

- **Malla base, «targets» de forma y esqueleto:** recursos incluidos en MPFB / MakeHuman, publicados como **CC0 1.0**
  (dominio público). No exigen atribución.
  - https://static.makehumancommunity.org/about/license.html
  - https://static.makehumancommunity.org/oldsite/faq/what_changed_regarding_the_license_in_2020.html
- **El programa MPFB** es GPL-3.0-or-later. Se usa solo para generar los modelos; su código no se distribuye aquí.
- No se usan paquetes de recursos de terceros (algunos de esos paquetes tienen otras licencias).
- Ojos, ropa interior, pesos del hombro y demás ajustes: hechos por los scripts de `tools/`.

## Cómo regenerarlos
1. `blender -b --python-exit-code 1 --python tools/forse_pasos.py -- --probar <carpeta>` → `docs/prototipo-cuerpos/cuerpos.blend`
2. `blender -b docs/prototipo-cuerpos/cuerpos.blend --python-exit-code 1 --python tools/forse_exportar.py` → `web/modelos/`

Los modelos de la versión 1 (Universal Base Characters de Quaternius, CC0) siguen en el historial de git.
