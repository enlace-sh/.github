# Enlace

**Herramientas open source para aprender, probar y practicar ciberseguridad en el mundo real.**

Enlace nació con una idea simple: crear herramientas pequeñas, transparentes y reproducibles que sirvan tanto para explicar conceptos a quien está empezando como para resolver tareas reales en un laboratorio o entorno profesional.

Inspirado en el espíritu práctico de campo y la filosofía abierta de las distribuciones Linux: sin cajas negras, sin dependencias innecesarias y listo para auditar, modificar y mejorar.

## Proyectos activos

| Proyecto | Descripción | Stack / Hardware | Estado |
| :--- | :--- | :--- | :--- |
| **[rsnmt](https://github.com/enlace-sh/rsnmt)** | *Really Simple Network Mapping Tool.* App Flask minimalista que ejecuta escaneos `nmap` sin privilegios, guarda resultados en SQLite y expone una API REST y GUI web. | Python 3.10+, Flask, SQLite, `nmap` | Activo |
| **[JORSH](https://github.com/enlace-sh/jorsh)** | Firmware experimental y educativo para visualizar y experimentar con Wi-Fi y BLE en formato portátil y accesible. | ESP32-2432S028 (CYD) | En desarrollo |

## Filosofía

1. **Sencillo para aprender:** código y hardware accesibles para entender qué pasa por debajo.
2. **Útil en el campo:** diseñado para escenarios reales, no solo ejemplos de pizarrón.
3. **Abierto y reproducible:** documentación clara y especificaciones públicas para que cualquiera pueda auditarlo o construir encima.

## Cómo colaborar

Actualmente el desarrollo principal está mantenido por una persona con apoyo de agentes de IA bajo un flujo guiado por especificaciones (*Spec Driven Development*). El proyecto está abierto a cualquiera que quiera sumar código, documentación, pruebas o ideas.

* Revisa los *issues* con etiqueta `good first issue` o `help wanted`.
* Lee las especificaciones y guías en cada repositorio antes de abrir un PR.
* Más información en [enlace.sh](https://enlace.sh).
