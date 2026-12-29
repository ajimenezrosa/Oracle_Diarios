# Oracle DBA 2027 — índice de referencia

Este repositorio conserva el diario original, los PDFs y los ejercicios históricos. El manual operativo homologado de 29 capítulos se mantiene en la [biblioteca Oracle de Alejandro Jiménez](https://ajimenezrosa.github.io/oracle/index.html). El contenido histórico no se considera un procedimiento productivo vigente. Verificar versión, certificación, permisos y licencias; no reutilizar claves de ejemplo.

## Cómo utilizar la biblioteca
## Fundamentos
- 01 · Arquitectura, versiones y multitenant — Comprender instancia, base de datos y servicios antes de intervenir.
## Instalación
- 02 · Instalación soportada en Linux: Oracle 19c — De un host limpio a una CDB accesible, sin atajos de instalación no soportados.
- 03 · Laboratorio Oracle Free en Fedora o Linux con Podman — Practicar localmente sin tarjetas ni forzar RPM de otra distribución.
## Administración diaria
- 04 · Operación de CDB/PDB y postinstalación — Abrir, cerrar, administrar y comprobar contenedores sin confundir el contexto.
- 05 · Listener, servicios, TNS y conectividad — Diagnosticar desde el host hasta el servicio, sin reiniciar a ciegas.
- 06 · Usuarios, roles, auditoría y cifrado — Crear accesos mínimos y revocables, proteger secretos y verificar auditoría.
- 07 · Tablespaces, datafiles y capacidad — Distinguir espacio lógico, autoextend, espacio físico e índices/segmentos.
- 08 · Redo, ARCHIVELOG, FRA, UNDO y TEMP — Evitar ORA-00257, ORA-01555, ORA-01652 y crecimiento descontrolado.
- 09 · Checklist diario y consultas de salud — Una revisión repetible en 10–15 minutos, con seguimiento de excepciones.
## Rendimiento
- 10 · Diagnóstico de rendimiento, CPU, I/O y waits — Localizar el cuello real a partir de síntomas y deltas, antes de modificar parámetros.
- 11 · Índices, estadísticas y planes de ejecución — Optimizar por evidencia y no por reglas fijas de fragmentación.
## Backup y recuperación
- 12 · RMAN: estrategia, backups e integridad — Definir respaldo recuperable con retención y pruebas, no solo jobs exitosos.
- 13 · Restore, recover, PITR y pruebas de recuperación — Recuperar al punto adecuado sin destruir la única copia ni abrir otra primaria.
- 14 · Exportación, importación y migración lógica (Data Pump) — Transferir esquemas, tablas y metadatos con una prueba antes del cambio.
## Alta disponibilidad
- 15 · Data Guard físico: configuración, lag y roles — Crear y operar standby sin confundir replicación, backup y clúster.
- 16 · RAC, Grid Infrastructure, ASM y Oracle Restart — Instalar y diagnosticar HA local sin manipular recursos o discos a ciegas.
## Mantenimiento
- 17 · RU, OPatch, datapatch y upgrade de versión — Planificar actualización sin perder posibilidad de retorno ni omitir el diccionario.
- 18 · Linux, ADR, logs y servicios de Oracle — Encontrar fallas de SO y registro sin deshabilitar controles ni perder evidencias.
- 23 · Scheduler, automatización y reportes DBA — Programar tareas seguras, revisar fallas y mantener evidencia.
- 24 · Migración, clonación, cutover y retorno — Migrar datos y servicios con control de cambios, comparación y retorno comprobables.
## Solución de problemas
- 19 · Runbook: ORA-12514, 12541, 12154, 01017 y 28000 — Resolver conectividad y autenticación con árbol de decisiones.
- 20 · Runbook: ORA-00257, 19809, 01653, 01652 y 01555 — Tomar acción según hueco lógico, FRA, filesystem o UNDO.
- 21 · Runbook: ORA-01157, 01578, 00600, 07445 y base que no abre — Preservar datos y evidencias antes de cualquier recuperación.
- 22 · Runbook: bloqueos, deadlocks y sesiones problemáticas — Identificar el bloqueador raíz y el impacto antes de cancelar o matar una sesión.
- 25 · Respuesta a incidentes, mapa de errores y RCA — Un punto de entrada rápido para pasar del síntoma al procedimiento.
## Referencias
- 26 · Matriz de revisión de los documentos originales — Conservar las fuentes pero usar procedimientos actualizados de forma segura.
- 27 · Atlas visual Oracle DBA — Consulta gráfica de arquitecturas, operación y decisiones.
## Homologación documental y práctica
- 28 · Laboratorio histórico: SQL*Plus, DBCA, OFA y diccionario de datos — Aportes del diario histórico y fichas de Confluence, con ejemplos de laboratorio y consultas portables.
- 29 · Runbooks de diagnóstico — Oracle 2027 — Sesiones y rendimiento, espacio, alta disponibilidad y recuperación RMAN.
## Rutina rápida
- [ ] Health check y backups con evidencia.
- [ ] Espacio, FRA, jobs y alert log.
- [ ] Bloqueos/performance e HA según rol.
- [ ] Cambios aprobados, validación y seguimiento.

Los procedimientos y scripts históricos originales permanecen intactos.