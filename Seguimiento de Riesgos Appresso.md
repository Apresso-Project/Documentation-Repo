# SEGUIMIENTO DE RIESGOS — APPRESSO

> **Última actualización:** 8 de diciembre de 2026. Último corte de métricas: S6 (05/12), con costo real parcial.
> **Responsable del registro:** Felipe Salcedo (gerente del proyecto)
> **Fuentes:** [Plan de Riesgos Appresso](Plan%20de%20Riesgos%20Appresso.md) (enunciados, escala y costo esperado), [Métricas del Proyecto](Métricas%20de%20Proyecto%20Appresso.md) y [Registro de Horas](Registro%20de%20Horas%20Appresso.md) (evidencia del corte), y [Presupuesto](Presupuesto%20Appresso.md) (costos y aprobaciones).

Este archivo se actualiza en cada reunión de seguimiento. Los enunciados, las probabilidades y los impactos cambian aquí; el plan se queda como referencia del punto de partida.

---

## 1. Preguntas de cada reunión

Estas cinco preguntas se responden **en orden** en cada reunión de seguimiento. Lo que se decida se anota en la sección 5.

1. **¿Se disparó alguno?** Revisar los disparadores de la sección 3. Si se cumple una alerta preventiva, ejecutar la acción acordada. Si ocurrió el evento, registrar el problema como *Materializado*, su impacto y la respuesta de recuperación.
2. **¿Cambió alguna probabilidad o impacto?** A medida que el proyecto avanza, unos riesgos crecen y otros desaparecen solos. Actualizar la sección 2 y recalcular la severidad.
3. **¿Apareció alguno nuevo?** Cada cambio de alcance y cada decisión técnica trae riesgos que antes no existían. Redactarlo con la plantilla (Debido a / podría ocurrir que / lo que provocaría) y agregarlo.
4. **¿Se puede cerrar alguno?** Cerrar cuando haya evidencia de que el evento incierto dejó de ser relevante o de que el problema materializado y sus acciones quedaron resueltos. Revisar el efecto sobre la reserva. Cerrar riesgos es tan importante como abrirlos: mantiene la lista corta y creíble.
5. **¿Se cumplieron las prácticas de calidad?** Según el [Plan de Calidad](Plan%20de%20Calidad%20Appresso.md): cobertura de pruebas sobre la lógica crítica (meta ≥ 70 %), revisión entre pares en cada cambio integrado y definición de terminado en cada entregable cerrado. Anotar lo que no se cumplió.

---

## 2. Registro de riesgos

**Severidad = Probabilidad × Impacto** (escala de 1 a 5 para cada una; ver sección 4 del plan).
**Clasificación:** 🟢 1–4 · 🟡 5–9 · 🟠 10–14 · 🔴 15–25.

P, I y severidad corresponden a la última valoración registrada.

| ID | Enunciado | Categoría | P | I | Severidad | Estado |
|:--:|-----------|-----------|:-:|:-:|:---------:|:------:|
| R-01 | **Debido a** que la ruta crítica planificada tras CC-03 dura 46 días y termina el 12/12, y la entrega se adelantó al 08/12/2026, **podría ocurrir que** queden entregables pendientes al vencerse el plazo, **lo que provocaría** una entrega con alcance parcial. | Cronograma | 5 | 5 | 🔴 25 | **Materializado** (12/11/2026). Mitigación aplicada |
| R-02 | **Debido a** que el cronograma asume 4 h/día y el equipo tiene otras materias, **podría ocurrir que** la dedicación real baje en semanas de parciales y entregas, **lo que provocaría** retrasos en entregables críticos y recorte forzado de alcance. | Recursos | 5 | 4 | 🔴 20 | **Materializado** (12/11/2026) |
| R-09 | **Debido a** que el equipo de backend no tiene experiencia en Spring Boot y 8.1.1 abre la ruta crítica, **podría ocurrir que** la curva de aprendizaje alargue arquitectura, autenticación y roles, **lo que provocaría** el retraso de toda la ruta crítica. | Tecnológico | 5 | 4 | 🔴 20 | **Materializado** (12/11/2026) |
| R-12 | **Debido a** que Felipe y Diego Gómez acumulan 112 de las 166 h al 21/11 y el respaldo para los trabajos críticos sigue pendiente de confirmar (ver 3.1.2), **podría ocurrir que** alguno de los dos se enferme, se sobrecargue o deje de estar disponible, **lo que provocaría** bloqueos en trabajos críticos y menos tiempo del gerente para gestionar el proyecto. | Recursos | 4 | 5 | 🔴 20 | Abierto |
| R-10 | La integración de STOMP para sincronizar las comandas con cocina podía presentar fallos de conexión o demoras. La integración se completó y la sincronización funciona en el entorno desplegado. | Tecnológico | 4 | 4 | 🔴 16 | **Cerrado** (registrado el 08/12/2026) |
| R-11 | El plan ubicaba el despliegue en 8.5.1, al final de la ruta crítica. Un problema de configuración del servidor, la base de datos o HTTPS podía impedir el despliegue a tiempo o generar un gasto adicional. Como respuesta, se desplegó el backend en Render con la base de datos en Neon antes de lo planificado. | Tecnológico | 3 | 5 | 🔴 15 | **Cerrado** (registrado el 08/12/2026) |
| R-03 | **Debido a** que Diego Gómez tiene 14 entregables como R y 9 como A, incluyendo 5 de la ruta crítica, **podría ocurrir que** se enferme o no esté disponible unos días, **lo que provocaría** el bloqueo de arquitectura, pruebas y despliegue. | Recursos | 3 | 4 | 🟠 12 | Abierto |
| R-04 | **Debido a** que 4 entregables críticos de caja están encadenados 12 días sin margen tras CC-03 y con reglas financieras exigentes, **podría ocurrir que** un error en saldos, retiros o cierre se detecte tarde, **lo que provocaría** el retraso de las pruebas, el despliegue y el cierre. | Calidad | 3 | 4 | 🟠 12 | Abierto |
| R-05 | **Debido a** que David Ascencio dejó de trabajar en el equipo y los encargados asumieron las pruebas de sus entregables, **podría ocurrir que** queden casos críticos sin verificar o que se descubran defectos tarde, **lo que provocaría** una entrega con errores en caja y comandas o con cobertura inferior al 70 % de la lógica crítica. | Calidad | 4 | 4 | 🔴 16 | Abierto. Pruebas reasignadas |
| R-07 | El riesgo se originó por la falta de una política de tratamiento de datos para la información personal de los clientes. Felipe quedó a cargo de la política y esta ya está implementada en el entregable de seguridad 8.4.1. | Normativo | 3 | 4 | 🟠 12 | **Cerrado** (registrado el 08/12/2026) |
| R-08 | **Debido a** que la línea base de CC-03 contiene 30 entregables y la fecha de entrega se adelantó al 08/12, **podría ocurrir que** parte del alcance planificado quede pendiente al cierre, **lo que provocaría** que algunas funciones se pospongan. La entrega se limita a lo que se alcance a completar. | Alcance | 4 | 3 | 🟠 12 | Abierto. Alcance efectivo por registrar |
| R-13 | Los planes gratuitos de Render y Neon pueden suspenderse por inactividad, lo que puede demorar la primera petición o interrumpir la conexión en tiempo real. Se acepta esta limitación para la entrega del curso. | Tecnológico | 3 | 4 | 🟠 12 | **Cerrado para el alcance del curso** (registrado el 08/12/2026) |
| R-14 | **Debido a** que el acta y la EDT exigen notificaciones push (retiros al administrador en ≤ 5 s con la app cerrada, 6.3.2, y promociones, 7.4.1) y todavía no hay proyecto de Firebase ni responsable asignado, **podría ocurrir que** la integración de notificaciones se descubra tarde o no funcione con la app cerrada, **lo que provocaría** retraso en 6.3.2, que está en la ruta crítica, e incumplimiento de un criterio de aceptación del acta. | Tecnológico | 3 | 4 | 🟠 12 | Abierto |
| R-06 | **Debido a** que el sistema depende del Wi-Fi y se exige ≤ 3 s a cocina, pero no se ha medido la red de CaffeBar, **podría ocurrir que** la red sea inestable o lenta en el servicio, **lo que provocaría** que las comandas no lleguen a tiempo y el piloto no cumpla los criterios. | Externo (entorno) | 2 | 4 | 🟡 8 | En vigilancia |

---

## 3. Respuesta a cada riesgo

La última valoración de cada riesgo está en la sección 2. Las acciones marcadas con ✏️ y las asignaciones o fechas indicadas como propuestas requieren validación del equipo.

| ID | Estrategia (decisión) | Acción concreta | Responsable | Disparador |
|:--:|-----------------------|-----------------|-------------|------------|
| R-01 | **Mitigar + Escalar**. Mitigación aplicada | Aplicar el calendario de siete días (CC-02) y el recorte de las vistas (CC-03). Ante el adelanto al 08/12, entregar lo que se logre completar y registrar los entregables pendientes. Ver 3.1.4. | Felipe | El disparador original se cumplió el 12/11/2026: la fecha proyectada (06/01/2027) superaba el plazo de entonces (17/12/2026). La fecha de entrega vigente es el 08/12/2026. |
| R-02 | **Mitigar** (plan de acción aprobado el 16/11/2026, ver R-01) | El compromiso individual de entrega a tiempo y el calendario de siete días responden a la falta de dedicación (sección 3.2). La respuesta inicial del plan (calendario de parciales y reasignación) no cubría lo ocurrido. | Felipe | **Cumplido:** integrantes informaron que no cumplen las 4 h/día |
| R-09 | Materializado, recuperación pendiente | Revisar en pareja el siguiente cambio de backend en ruta crítica y verificar que ambos desarrolladores puedan explicarlo y probarlo. Registrar el esfuerzo incremental de acompañamiento. El tutorial inicial quedó sin ejecutar. | Diego Gómez (propuesta de recuperación) | Acordar la recuperación antes de iniciar el siguiente paquete crítico de backend. Evidencia: PR revisado y pruebas ejecutadas por ambos. |
| R-10 | **Mitigar**. Integración completada | Se completó la integración de STOMP y la sincronización funciona en el entorno desplegado. | Diego Gómez | El funcionamiento en el entorno desplegado permitió cerrar el riesgo. |
| R-11 | **Mitigar**. Despliegue adelantado ejecutado | Se desplegó el backend en Render con la base de datos en Neon antes de lo previsto en la ruta crítica. | Felipe y Diego Gómez | El despliegue anticipado permitió cerrar el riesgo. |
| R-12 ✏️ | Mitigar, propuesta prioritaria | Revisar la carga de Felipe y Gómez y acordar un suplente con capacidad para cada trabajo crítico. Evidencia: responsables y suplentes en el tablero, traspaso registrado y una tarea revisada o ejecutada por el suplente. | Felipe | En la próxima reunión, escalar si un paquete crítico sigue dependiendo de una sola persona o si el titular prevé más de dos días de ausencia sin respaldo. |
| R-03 ✏️ | Mitigar | Proponer a Diego Bolaños como respaldo técnico de Gómez y comprobar que puede ejecutar el despliegue con los pasos documentados. Coordinar con R-12 y registrar las horas compartidas una sola vez. | Felipe | En la próxima reunión, confirmar respaldo. Escalar si un entregable crítico de Gómez queda sin suplente. |
| R-04 ✏️ | Mitigar | Al terminar cada entregable de caja, su encargado ejecuta y registra las pruebas de saldos separados y de la ecuación de cierre que correspondan. | Encargado de cada entregable de caja | Un entregable del Bloque 6 con más de un día de retraso o una prueba de saldos que falle. |
| R-05 | **Mitigar**. Responsabilidades reasignadas | Cada encargado prepara y ejecuta las pruebas de su entregable y adjunta los casos, los resultados y los defectos abiertos. Felipe consolida la evidencia y la medición de cobertura de la lógica crítica. | Encargado de cada entregable, con Felipe en la consolidación | Escalar cuando falte evidencia de un flujo crítico, la cobertura sea menor al 70 % o quede un defecto de prioridad alta. |
| R-07 | **Mitigar**. Respuesta ejecutada | La política de tratamiento de datos quedó a cargo de Felipe y se implementó en el entregable 8.4.1. | Felipe | La implementación de la política permitió cerrar el riesgo asociado a su ausencia. |
| R-08 | **Mitigar**. Entrega del alcance completado | Documentar los entregables terminados para el 08/12 y los que queden pendientes, junto con los acuerdos sobre el alcance entregado. Se aplica el recorte de las vistas de consulta aprobado en CC-03. | Felipe | Adelanto de la fecha de entrega al 08/12/2026. |
| R-13 | **Aceptar** para la entrega del curso | Se mantienen los planes gratuitos de Render y Neon para el proyecto de curso con su limitación por inactividad. | Felipe y Diego Gómez | Si se retoma el proyecto para uso operativo, reconsiderar el impacto de la suspensión. |
| R-14 ✏️ | Mitigar | Durante la revisión de 6.3.2, confirmar el responsable y el estado de Firebase Cloud Messaging. Probar la notificación de retiro con la app cerrada y al recuperar conexión. | Felipe coordina, responsable técnico por confirmar con el equipo | Escalar si falta la prueba, si la notificación tarda más de 5 s o si falla con la app cerrada. |
| R-06 ✏️ | Mitigar | Para el piloto, comprobar en el Wi-Fi de CaffeBar y con dispositivos reales que el aviso de comanda lista de 5.2.1 llega en menos de 3 s y que la app se reconecta si pierde la conexión. | Felipe | El aviso tarda 3 s o más, hay caídas de red o falla la reconexión. |

### 3.1 R-01 materializado: evidencia (12/11/2026)

El disparador de R-01 ("fecha de fin recalculada > 17/12") se cumplió. Cálculo, con calendario de lunes a sábado y sin festivos (2/11, 16/11, 8/12, 25/12, 1/1):

| Dato | Valor |
|------|-------|
| Días hábiles transcurridos desde el inicio real (28/10) hasta el 12/11 | 13 |
| Ruta crítica completada | 6 de 49 días (8.1.1 y 2.1.1) |
| Ruta crítica pendiente | 43 días |
| Días hábiles disponibles del 13/11 al 17/12 | 28 |
| Déficit | **15 días hábiles** |
| Fin proyectado al ritmo del plan | **6 de enero de 2027** |
| Fin del plan aun con inicio perfecto el 28/10 | 28 de diciembre de 2026 |

- El cronograma tomaba el 29/09 como día 0, pero el desarrollo inició el 28/10. El plan ya superaba el 17/12 desde su origen.
- 8.1.1 tomó cerca de 7 días hábiles frente a los 3 planeados; 2.1.1 se cerró dentro de su duración una vez iniciado.
- Se da por terminado 8.1.1. Si quedaran partes pendientes, el déficit sería mayor.
- El déficit de 15 días corresponde a la proyección de plazo de ese corte. El costo de recuperación se estima por tareas adicionales y gastos aprobados.
- Los hitos del acta del 15/11 (administración, pedidos y cocina) y del 29/11 (fidelización y QR) tampoco se cumplirán con este ritmo.

**Estrategia de respuesta:** definida el 16/11/2026 (ver 3.1.1).

### 3.1.1 R-01: plan de acción aprobado y recálculo (17/11/2026)

La reunión del equipo del 16/11/2026 aprobó este plan de acción:

1. **Domingos y festivos como días de trabajo.** El calendario pasa a lunes a domingo, sin festivos descontados (CC-02, ver [Métricas de Proyecto](Métricas%20de%20Proyecto%20Appresso.md), sección 2.4).
2. **Compromiso de entrega.** Cada integrante se compromete a entregar sus tareas a tiempo.
3. **Recorte del proyecto en la siguiente reunión**, cuando se vea cómo mejoran las métricas ahora que el equipo se estabilizó. El equipo y el patrocinador aprobaron el recorte el 21/11 y quedó registrado como CC-03 (sección 3.1.3).

Además, **la fecha de entrega del curso cambia al 15/12/2026** (antes 17/12). Con el calendario de siete días, el recálculo del 3.1 queda así:

| Dato | Valor |
|------|-------|
| Días transcurridos desde el inicio real (28/10) hasta el 12/11 | 16 |
| Ruta crítica completada | 6 de 49 días (8.1.1 y 2.1.1) |
| Ruta crítica pendiente | 43 días |
| Días disponibles del 13/11 al 15/12 | 33 |
| Déficit | **10 días** (antes 15) |
| Fin proyectado al ritmo del plan | **25 de diciembre de 2026** (antes 6 de enero de 2027) |
| Fin del plan con inicio perfecto el 28/10 | 15 de diciembre de 2026 (antes 28 de diciembre) |

- El déficit baja, pero no desaparece: el plan solo cierra si el equipo rinde mejor que hasta ahora (la tasa de avance real, SPI 0,36, no lo permite).
- El déficit de 10 días corresponde a la proyección del corte del 12/11 con el calendario revisado. La sección 3.1.2 registra el recálculo al 21/11.

### 3.1.2 Seguimiento de los cortes S3 a S6

| Indicador | S3 (14/11) | S4 (21/11) | S5 (28/11) | S6 (05/12) |
|-----------|-----------:|-----------:|-----------:|-----------:|
| Valor planificado (PV) | $2.195.000 | $2.465.000 | $4.225.000 | $5.215.000 |
| Valor ganado (EV) | $785.000 | $1.625.000 | $3.155.000 | $3.635.000 |
| Costo real (AC) | $1.805.000 | $2.570.000 | $3.575.000 | $3.875.000 (parcial) |
| Variación de cronograma (SV) | −$1.410.000 | −$840.000 | −$1.070.000 | −$1.580.000 |
| Variación de costo (CV) | −$1.020.000 | −$945.000 | −$420.000 | −$240.000 (parcial) |
| SPI | 0,36 🔴 | 0,66 🔴 | 0,75 🔴 | 0,70 🔴 |
| CPI | 0,43 🔴 | 0,63 🔴 | 0,88 🟡 | 0,94 🟡 (provisional) |

- **R-01 y R-08.** En S4 se cerraron cinco paquetes y quedaron nueve terminados en total. La ruta crítica tiene 14 de sus 49 días de duración planificada cubiertos por paquetes terminados (8.1.1, 2.1.1, 2.3.1 y 3.1.1). Quedan 35 días de duración planificada para paquetes críticos sin cerrar frente a 24 días disponibles del 22/11 al 15/12. El déficit es de **11 días** con este cálculo. Si se dedica la duración completa del plan a cada paquete crítico sin cerrar, la fecha de este escenario es el **26/12/2026**. 6.1.1 está en revisión y su esfuerzo restante puede ser menor a su duración completa. Este cálculo corresponde a la línea base anterior al recorte. La sección 3.1.3 muestra el efecto de la decisión del 21/11.
- **R-02 y R-12.** En S4 se registraron 51 h. Felipe y Diego Gómez aportaron 23 h de ese corte y 112 de las 166 h acumuladas. El trabajo de S4 quedó más repartido. Sigue pendiente verificar el cumplimiento de la dedicación prevista y acordar suplentes para los trabajos críticos.
- **R-05 y R-10.** El tablero conserva el registro de cinco defectos detectados en la revisión de 8.2.1. En S4 todavía faltaban el conteo de defectos de las entregas y los resultados de latencia y reconexión en dispositivos reales.
- **Decisiones de costo registradas el 23/11.** Se aprobaron 52 h extra trabajadas al corte. El ahorro de 2 h en 1.2.1 deja una desviación neta de 50 h ($750.000) en los paquetes terminados, ya incluida en el AC. Se confirmaron las fechas de Claude Code: $80.000 pagados el 28/10 y $80.000 programados para el 28/11. La conciliación por riesgo y el uso de la reserva continúan pendientes de registro. Ver [Presupuesto](Presupuesto%20Appresso.md), sección 7.1.

**Lectura del corte del 28/11.**

- **R-01 y R-08.** El corte reconstruido reconoce **17 paquetes terminados**, incluidos 4.2.1, 4.2.2, 5.1.1 y 6.1.1. Los paquetes críticos terminados sumaban 26 de los 46 días de duración planificada de la ruta crítica.
- **R-05 y R-10.** En S5 todavía faltaban la consolidación de defectos de las entregas y los resultados de las pruebas en dispositivos reales.
- **R-11 y R-13.** El registro actualizado contiene 11 h de despliegue interno en S5. El 25/11 se registró un arranque local contra Neon.
- **Costo.** El AC reconstruido usa 233 h registradas, incluidas las 5 h de Felipe en 4.2.1, y el primer pago de Claude Code.

**Lectura del corte del 05/12 (S6).**

- **R-01 y R-08.** 6.2.1, 6.3.1 y 8.5.1 quedaron terminados. En total se reconocen **20 de 30 paquetes**. Queda por registrar el alcance efectivo de la entrega del 08/12, según la sección 3.1.4.
- **R-04, R-05 y R-14.** 5.2.1, 6.3.2, 7.2.1 y 7.2.2 estaban en revisión. Los encargados verifican las pruebas que les correspondan.
- **Costo.** El AC parcial incluye las **253 h registradas** y el primer pago de Claude Code. Las horas de 6.2.1, 6.3.1, 6.3.2, 7.2.1 y 7.2.2 siguen pendientes. Se usaron los planes gratuitos, sin compra de dominio ni renovación de Claude Code. Ver [Métricas](Métricas%20de%20Proyecto%20Appresso.md#41-corte-del-05122026-s6-día-39) y [Presupuesto](Presupuesto%20Appresso.md).

### 3.1.3 Decisiones de la reunión de control del 21/11/2026

**Recorte de alcance (CC-03).** El equipo y el patrocinador aprobaron retirar las vistas independientes de consulta de caja del cajero y de consulta financiera del administrador (RF-38/RF-39). Continúan el historial de movimientos de 6.3.2 y los informes de cierre. El cierre de caja depende directamente de 6.3.2. La línea base de CC-03 quedó en **30 paquetes, 361 h, 46 días de ruta crítica y $5.623.000 de BAC**. El fin planificado pasó al **12/12/2026** y la fecha de entrega que se manejaba entonces era el **15/12/2026**. Ver [registro de cambios](Métricas%20de%20Proyecto%20Appresso.md#24-registro-de-cambios-a-las-líneas-base).

Con el mismo criterio de la sección 3.1.2, quedaban **32 días de duración planificada** en paquetes críticos sin cerrar frente a 24 días disponibles. El déficit bajó de 11 a **8 días**. Si se consumía la duración completa de esos paquetes, el escenario terminaba el **23/12/2026**. R-01 seguía materializado en ese corte.

**Despliegue continuo interno.** El equipo y el patrocinador aprobaron iniciar desde la reunión los despliegues internos en Render (backend) y Neon (base de datos) para validar el sistema durante el desarrollo. El plan de ese corte ubicaba la producción al final, en 8.5.1. La ejecución anticipada se registra en 3.1.4.

### 3.1.4 Actualización de cierre al 08/12/2026

- **R-01 y R-08.** La entrega se adelantó del 15/12 al 08/12. Se mitigó el riesgo de plazo ajustando la entrega a lo que el equipo alcance a completar. Queda pendiente registrar los entregables incluidos y los que queden fuera de la entrega.
- **R-04 y R-05.** David Ascencio dejó de trabajar en el equipo. El encargado de cada entregable asumió sus pruebas. Queda pendiente consolidar los resultados, los defectos y la cobertura de la lógica crítica.
- **R-07.** Felipe quedó a cargo de la política de tratamiento de datos. Su implementación en 8.4.1 cerró el riesgo asociado a la falta de política.
- **R-10.** Se completó la integración de STOMP y la sincronización funciona en el entorno desplegado. Con ello se cerró el riesgo.
- **R-11 y R-13.** El backend se desplegó en Render con la base de datos en Neon antes de lo previsto en la ruta crítica. Se cerró R-11 por el despliegue anticipado y R-13 se cerró para la entrega del curso al aceptar la limitación de los planes gratuitos.

### Conciliación de exposición y respuesta

| Riesgos | Qué estimar para actualizar el presupuesto | Responsable de coordinar |
|---|---|---|
| R-01, R-02, R-09 (materializados) | Conciliar las horas de recuperación y estimar las acciones pendientes. Asignar los costos compartidos una sola vez. | Felipe con Diego Gómez |
| R-05 y R-12 (críticos abiertos) | Conciliar las horas adicionales de pruebas y traspaso. Valorar la exposición residual con los encargados de los entregables. Cruzar el traspaso con R-03. | Felipe con los encargados de los entregables y Diego Gómez |
| R-10 y R-11 (cerrados) | Conciliar los costos de respuesta ya incurridos por la integración de STOMP y el despliegue adelantado. Asignar los costos compartidos una sola vez. | Diego Gómez con Felipe |

En la próxima reunión de seguimiento, validar fechas y responsables, revisar el registro de horas y documentar la estimación por tarea o gasto. Felipe consolida la propuesta y registra la decisión de aprobación en el presupuesto y en métricas cuando corresponda.

### 3.2 Disponibilidad del equipo (R-02, R-05, R-09, R-12), al 12/11/2026

Lo que cada integrante informó al gerente, junto con el avance entregado y la asistencia a los 4 dailies realizados (3, 5, 9 y 10/11):

| Persona | Avance entregado | Motivo informado | Dailies ✅ |
|---------|------------------|------------------|:----------:|
| Felipe (gerente) | Spring Boot, base de datos, pipelines de CI, proyecto Android y 2.1.1 completo (backend y Android) | — | 4 de 4 |
| Diego Gómez | Modelo de datos inicial (8.1.1) | — | 4 de 4 |
| Diego Bolaños | Ninguna tarea | No ha podido desarrollar por los retrasos en las tareas de Sebastián y Stiven, de las que depende | 1 de 4 |
| Sebastián Aragón | Ninguna tarea | Exceso de carga en las demás materias | 1 de 4 |
| Stiven Mujanajinsoy | Ninguna tarea | Exceso de carga en las demás materias | 2 de 4 |
| David Ascencio | Ninguna tarea | Razones personales y laborales | 2 de 4 |

- Solo el gerente y Diego Gómez han hecho el trabajo, incluido el de los demás para adelantar.
- Esto es una causa distinta a la prevista en R-02 (semanas de parciales): la falta de dedicación ya es general y no pasajera.
- R-05 sube de P 3 a P 4: el único tester no ha realizado ninguna actividad y todavía no hay pruebas por módulo.
- Pendiente: acordar con cada integrante qué dedicación real puede asumir desde ahora.

---

## 4. Estados

| Estado | Significado |
|--------|-------------|
| **Abierto** | Identificado, con una respuesta por ejecutar o en ejecución. |
| **En vigilancia** | Sin acción pendiente; solo se revisa el disparador en cada reunión. |
| **Materializado** | Se cumplió el disparador o el evento ocurrió. Ya es un problema y se activa la respuesta. |
| **Cerrado** | El riesgo dejó de ser relevante, se atendió con la respuesta ejecutada o se aceptó para el alcance vigente. Se anota la fecha y el motivo. |

---

## 5. Registro de reuniones

Una fila por reunión. Los detalles de cada cambio van en la sección 6.

| Fecha | Asistentes | 1. ¿Se disparó alguno? | 2. ¿Cambió alguna P o I? | 3. ¿Apareció alguno nuevo? | 4. ¿Se puede cerrar alguno? | 5. Calidad |
|-------|------------|------------------------|--------------------------|----------------------------|-----------------------------|------------|
| 12/11/2026 | Felipe (revisión del gerente, sin reunión del equipo) | **Sí:** R-01 (ver 3.1) | R-01: P 4 → 5 (20 → 25). R-02: P 4 → 5 (16 → 20). R-09: P 4 → 5 (16 → 20). R-05: P 3 → 4 (12 → 16) | R-12 a R-14 (ver sección 2) | Ninguno | No registrado |
| 16/11/2026 | Equipo (reunión de seguimiento): todos menos David Ascencio; Diego Bolaños llegó tarde | No registrado | R-01 y R-02: estrategia definida (ver 3.1.1) | No registrado | No registrado | No registrado |
| 21/11/2026 | Reunión de control. Aprobación del equipo y del patrocinador registrada. Asistencia sin detalle en este registro | R-01 seguía materializado | CC-03 aprobado. Recorte de las vistas de consulta y puesta en marcha de despliegues internos continuos (R-11 y R-13) | Sin registro adicional | Sin registro adicional | No registrado |

---

## 6. Historial de cambios

| Fecha | ID | Cambio (estado, P, I, estrategia, etc.) | Valor anterior → nuevo | Motivo |
|-------|:--:|------------------------------------------|------------------------|--------|
| 3/11/2026 | Todos | Registro inicial | — | Primer registro a partir del Plan de Riesgos v0.3 |
| 12/11/2026 | R-01 | Estado, probabilidad y estrategia | Abierto, P 4, severidad 20, mitigar + escalar → **Materializado, P 5, severidad 25, estrategia por definir** | Disparador cumplido: fin proyectado 6/1/2027 frente al 17/12/2026 (déficit de 15 días hábiles). Detalle en la sección 3.1 |
| 12/11/2026 | R-02 | Estado, probabilidad y estrategia | Abierto, P 4, severidad 16, mitigar → **Materializado, P 5, severidad 20, estrategia por definir** | Ningún integrante salvo el gerente y Gómez ha entregado tareas; los motivos informados no son solo parciales (sección 3.2) |
| 12/11/2026 | R-09 | Estado y probabilidad | Abierto, P 4, severidad 16 → **Materializado, P 5, severidad 20** | Disparador cumplido: 8.1.1 con retraso (unos 7 días hábiles frente a 3); el backend de 2.1.1 lo hizo el gerente |
| 12/11/2026 | R-05 | Probabilidad | P 3, severidad 12 → **P 4, severidad 16** | El único tester no ha realizado ninguna tarea (sección 3.2) |
| 12/11/2026 | R-11 | Enunciado, disparador | Hosting sin elegir al 15/11 → hosting elegido (Neon + Render, 10/11); disparador cambia a despliegue de prueba | Decisión del gerente del 10/11; el presupuesto de ese corte seguía con USD 15/mes |
| 12/11/2026 | R-12 a R-14 | Riesgos nuevos | — | R-12, trabajo concentrado en Felipe y Gómez. R-13, suspensión de los planes gratuitos. R-14, notificaciones push sin proyecto de Firebase. |
| 17/11/2026 | R-01 | Estrategia, enunciado y fecha | Por definir; fecha de entrega 17/12 → **Mitigar + Escalar (plan de acción del 16/11); fecha de entrega 15/12** | Plan de acción aprobado por el equipo (domingos y festivos laborables, compromiso de entrega, recorte en la siguiente reunión) y cambio de la fecha de entrega del curso. Detalle en la sección 3.1.1 |
| 17/11/2026 | R-02 | Estrategia | Por definir → **Mitigar** | Mismo plan de acción: compromiso individual de entrega a tiempo |
| 17/11/2026 | R-11 | Enunciado | Producción con HTTPS antes del 17/12 → **antes del 15/12** | Nueva fecha de entrega del curso |
| 17/11/2026 | — | Pregunta 5 (calidad) y columna «5. Calidad» en el registro de reuniones | Cuatro preguntas → cinco preguntas | Cumple el seguimiento de las prácticas del Plan de Calidad v0.3 |
| 17/11/2026 | R-03 | Enunciado | «3 de la ruta crítica» → **5** | Gómez participa como R en 5 entregables críticos. |
| 21/11/2026 | R-01, R-04, R-08 | Recorte aprobado (CC-03) | Salen las dos vistas independientes de consulta. Se conservan el historial de movimientos y los informes de cierre. La ruta crítica baja de 49 a 46 días, el esfuerzo de 371 a 361 h y el BAC de $5.773.000 a $5.623.000 | Acuerdo de la reunión de control aprobado por el equipo y el patrocinador |
| 21/11/2026 | R-11, R-13 | Respuesta de despliegue | Despliegue de prueba temprano → inicio de despliegues internos continuos con Render y Neon. La v1.0 se publica en producción al final | Acuerdo de la reunión de control aprobado por el equipo y el patrocinador |
| 23/11/2026 | R-01, R-02, R-05, R-08, R-10, R-12 | Evidencia del corte del 21/11 y enunciado de R-12 | SPI 0,36 → **0,66** y CPI 0,43 → **0,63**. R-12 pasa a documentar la concentración acumulada y el reparto de S4 | Métricas, registro de horas y recálculo de la ruta crítica. Detalle en 3.1.2 |
| 23/11/2026 | — | Aprobación de horas extra y fechas de Claude Code | **52 h extra aprobadas**. Desviación neta de 50 h ($750.000). Primer pago confirmado el 28/10 y segundo programado para el 28/11 | Decisiones registradas en el presupuesto y en las métricas del corte del 21/11 |
| 08/12/2026 | R-01, R-08 | Fecha y alcance de entrega | Fecha del 15/12 → **08/12**. Se entregará lo que se alcance a completar. | Mitigación ante el adelanto de la entrega. Ver 3.1.4. |
| 08/12/2026 | R-04, R-05 | Responsabilidad de pruebas | Tester dedicado → cada encargado prueba su entregable. | David Ascencio dejó de trabajar en el equipo. |
| 08/12/2026 | R-07 | Estado y respuesta | Abierto → **Cerrado**. Felipe asumió la política de tratamiento y esta se implementó en 8.4.1. | Se atendió la falta de política. |
| 08/12/2026 | R-10 | Estado y respuesta | Abierto → **Cerrado**. Se completó la integración de STOMP y funciona en el entorno desplegado. | Integración completada. |
| 08/12/2026 | R-11 | Estado y respuesta | Abierto → **Cerrado**. Se adelantó el despliegue del backend en Render con la base de datos en Neon. | Mitigación ejecutada. |
| 08/12/2026 | R-13 | Estado y respuesta | Abierto → **Cerrado para el alcance del curso**. Se acepta la posibilidad de suspensión por inactividad. | El alcance actual se limita al proyecto de curso. |
