# PLAN DE RIESGOS — APPRESSO

> **Estado:** borrador v0.5 (8 de diciembre de 2026). Registra el adelanto de la entrega, la reasignación de pruebas y las respuestas de privacidad y despliegue. El [seguimiento](Seguimiento%20de%20Riesgos%20Appresso.md) contiene los estados, las valoraciones y los riesgos R-12 a R-14.
> **Responsable:** Felipe Salcedo (entregable 1.2.1 — Plan temporal, económico y de riesgos).

## 1. Cómo se redactan los riesgos

Cada riesgo se escribe con tres partes. Si falta una, el enunciado no está terminado.

```
Debido a      [causa: un hecho verificable de hoy]
podría ocurrir que   [evento incierto]
lo que provocaría    [efecto sobre el proyecto]
```

- **Causa:** dice dónde actuar.
- **Evento:** dice qué vigilar.
- **Efecto:** dice cuánto importa.

**Reglas para revisar cada enunciado**

- La causa debe ser un hecho que hoy se pueda comprobar (un documento, una fecha, un número), no una opinión ni algo futuro.
- El evento debe ser incierto: puede pasar o no. Si ya pasó, es un problema, no un riesgo.
- El efecto debe afectar un objetivo del proyecto, como el plazo de entrega (08/12/2026), el alcance, el costo o la calidad.

---

## 2. Riesgos de gestión y del entorno

Los enunciados de las secciones 2 y 3 documentan la evaluación inicial. Para el estado actual y las decisiones de seguimiento, consultar el registro vigente. La sección 5.6 concreta las verificaciones preventivas del último sprint. [Seguimiento de Riesgos](Seguimiento%20de%20Riesgos%20Appresso.md#2-registro-de-riesgos)

### R-01 — Plazo de la ruta crítica frente a la fecha de entrega

**Debido a** que, antes de CC-03, el cronograma calculaba la ruta crítica en 49 días (calendario de lunes a domingo, CC-02) con holgura cero en 14 entregables, y que el desarrollo inició el 28/10/2026 (Sprint 0) y no el 29/09 que usaba el cronograma como día 0,
**podría ocurrir que** la fecha de fin proyectada de la ruta crítica supere el 15/12/2026,
**lo que provocaría** que la v1.0 no esté desplegada ni validada en la prueba piloto en la fecha comprometida.

**Actualización al 08/12/2026.** La entrega se adelantó del 15/12 al 08/12. La mitigación consiste en entregar los entregables que el equipo logre completar para esa fecha y registrar los que queden pendientes.

### R-02 — Disponibilidad del equipo por la carga académica

**Debido a** que el cronograma asume 4 h/día de dedicación, el acta registra que los integrantes tienen otras materias, y no hay ningún mecanismo de respaldo para los cargos con una sola persona clave (Diego Gómez en arquitectura, sincronización en tiempo real y pruebas),
**podría ocurrir que** la dedicación real baje de 4 h/día en las semanas de parciales y entregas finales (noviembre–diciembre),
**lo que provocaría** retrasos acumulados en entregables críticos y recorte forzado de alcance (p. ej. promociones, N°26).

### R-03 — Concentración de la carga en Diego Gómez

**Debido a** que el RACI asigna a Gómez 14 entregables como R y 9 como A, incluyendo 5 de la ruta crítica (3.1.1, 3.3.1, 8.1.1, 8.3.1 y 8.5.1),
**podría ocurrir que** Gómez se enferme, se sobrecargue o no esté disponible unos días,
**lo que provocaría** que se bloqueen arquitectura, pruebas y despliegue, que no tienen holgura.

### R-04 — Módulo de caja: cadena larga sin holgura

**Debido a** que la línea base anterior a CC-03 tenía cinco entregables críticos de caja encadenados en serie, con 15 días sin margen y reglas financieras exigentes (saldos separados y ecuación de cierre),
**podría ocurrir que** un error o retrabajo en los saldos, los retiros o el cierre de caja se detecte tarde,
**lo que provocaría** que se retrase el módulo de pruebas (N°29) y, con él, el despliegue y el cierre del proyecto.

### R-05 — Pruebas con un solo tester y al final de la cadena

**Debido a** que el RACI asigna a David Ascencio como único tester, con 1 entregable como R, y que el módulo de pruebas (N°29) solo empieza cuando terminan comandas, pagos, puntos y cierre de caja,
**podría ocurrir que** los defectos se descubran todos juntos al final y no alcance el tiempo para corregirlos,
**lo que provocaría** que se entregue la v1.0 sin alcanzar el 70 % de cobertura de la lógica crítica o con errores en caja y comandas.

**Actualización al 08/12/2026.** David Ascencio dejó de trabajar en el equipo. El encargado de cada entregable asumió sus pruebas. Se conserva la meta del 70 % de cobertura de la lógica crítica y queda pendiente consolidar la evidencia de las pruebas realizadas.

### R-06 — Conexión a Internet en la cafetería

**Debido a** que el acta restringe el sistema a funcionar con Wi-Fi y establece que la sincronización con cocina debe ser ≤ 3 s, pero aún no se ha medido la red real de CaffeBar,
**podría ocurrir que** la red de la cafetería sea inestable o lenta durante el servicio,
**lo que provocaría** que las comandas no lleguen a cocina a tiempo y que la prueba piloto no pueda cumplir los criterios de aceptación.

### R-07 — Cumplimiento de la Ley 1581 de 2012

**Debido a** que el sistema recolecta nombre, documento (cédula) y celular de los clientes y que el acta exige cumplir la Ley 1581 de 2012, pero no hay una política de tratamiento de datos ni responsable designado en el proyecto,
**podría ocurrir que** al piloto salgamos con datos personales sin una política de tratamiento aprobada o con el texto de aceptación incompleto,
**lo que provocaría** incumplimiento normativo para CaffeBar, posible sanción y que no se cumpla el objetivo específico de seguridad y cumplimiento.

**Actualización al 08/12/2026.** Felipe quedó a cargo de la política de tratamiento de datos, que ya está implementada en el entregable de seguridad 8.4.1. Se cerró el riesgo relativo a la falta de la política.

### R-08 — Alcance amplio frente al tiempo disponible

**Debido a** que la línea base anterior a CC-03 contemplaba 31 entregables y que el documento de requerimientos ya tiene 63 requisitos funcionales (incluyendo notificaciones push, acceso remoto y promociones),
**podría ocurrir que** el equipo no alcance a implementar todo con calidad en el plazo,
**lo que provocaría** que se entreguen módulos incompletos o se recorte alcance sin acordarlo antes con el cliente.

**Actualización al 08/12/2026.** Se entregará lo que el equipo alcance a completar para el 08/12. El detalle del alcance efectivamente entregado queda pendiente de registro.

---

## 3. Riesgos tecnológicos

> La evaluación inicial de R-09 a R-11 tuvo en cuenta la experiencia del equipo con cada tecnología al inicio del proyecto.

### R-09 — Falta de conocimiento en Spring Boot

**Debido a** que el backend se construye con Spring Boot, que el equipo de backend (Diego Gómez y Diego Bolaños) no tiene experiencia previa con este framework, y que la configuración de la arquitectura (8.1.1) es el primer entregable de la ruta crítica, con 3 días y sin holgura,
**podría ocurrir que** la curva de aprendizaje alargue la configuración de la arquitectura, la autenticación y el control de acceso por rol,
**lo que provocaría** que se retrase toda la ruta crítica, porque autenticación (2.1.1) y roles (2.3.1) dependen de ese entregable.

### R-10 — Falta de conocimiento en STOMP/SockJS y sincronización en tiempo real

**Debido a** que la comunicación entre meseros y cocina se basa en STOMP sobre SockJS, que el entregable de sincronización en tiempo real (8.2.1) tiene solo 2 días y un único responsable (Diego Gómez), y que el criterio de aceptación exige ≤ 3 s en el 95 % de los casos,
**podría ocurrir que** la conexión se caiga, no se reconecte sola o supere los 3 s al haber varios dispositivos conectados,
**lo que provocaría** que las comandas lleguen tarde o no lleguen a cocina, y que se incumpla el objetivo de comunicación en tiempo real y los requisitos RF-18, RF-21, RF-25 y RF-26.

**Actualización al 08/12/2026.** Se completó la integración de STOMP y la sincronización funciona en el entorno desplegado. R-10 quedó cerrado.

### R-11 — Despliegue en producción sin experiencia ni entorno definido

**Debido a** que el acta exige el backend en producción con HTTPS antes del 15/12/2026, que el despliegue (8.5.1) dura 3 días al final de la ruta crítica, y que el equipo no tiene experiencia desplegando y, aunque el 10/11 se eligió el hosting (Render para el backend y Neon para la base de datos, con planes gratuitos), aún no hay un despliegue de prueba y el costo registrado para el hosting no corresponde a esa elección,
**podría ocurrir que** surjan problemas de configuración (servidor, base de datos, certificado HTTPS, variables de entorno) o que el hosting elegido tenga un costo o limitaciones no previstas,
**lo que provocaría** que la app no esté en producción para el piloto, o que se necesite un gasto adicional no contemplado en el presupuesto.

**Actualización al 08/12/2026.** Como medida de mitigación, se desplegó el backend en Render con la base de datos en Neon antes de lo previsto en la ruta crítica.


---

## 4. Escala de probabilidad e impacto

Se usa una escala de 5 niveles para la probabilidad y otra para el impacto (1 = muy bajo, 5 = muy alto). El nivel de un riesgo es **Probabilidad × Impacto** (de 1 a 25).

### 4.1 Probabilidad

| Nivel | Categoría | Probabilidad de que ocurra antes de la fecha de entrega aplicable | Criterio orientativo |
|:-----:|-----------|:-----------------------------------------------:|----------------------|
| 1 | Muy baja | < 10 % | Solo ocurriría por una circunstancia excepcional |
| 2 | Baja | 10 % a menos de 30 % | Puede ocurrir, pero no hay señales hoy |
| 3 | Media | 30 % a menos de 50 % | Hay señales parciales; ocurre en proyectos parecidos |
| 4 | Alta | 50 % a 70 % inclusive | Ya hay señales claras en los documentos o en el equipo |
| 5 | Muy alta | > 70 % | Es casi seguro si no se actúa |


### 4.2 Criterios de impacto

Valorar la consecuencia si ocurre el evento. Si afecta varios objetivos, usar el nivel más alto aplicable y registrar la evidencia o el supuesto. Los umbrales propuestos se aplican en la próxima revisión del equipo.

| Nivel | Plazo | Costo adicional frente al BAC | Alcance o calidad |
|---|---|---|---|
| 1 | Sin mover hitos, hasta 1 día de holgura consumido | Menos de 1 % | Ajuste menor sin afectar criterios de aceptación |
| 2 | Más de 1 día de holgura consumido, sin mover hitos | Desde 1 % hasta menos de 3 % | Defecto menor con solución temporal |
| 3 | Hito interno se retrasa hasta 2 días | Desde 3 % hasta menos de 5 % | Falla un criterio de un módulo y existe una solución temporal |
| 4 | Hito interno se retrasa más de 2 días o se compromete un entregable crítico | Desde 5 % hasta menos de 10 % | Falla un criterio crítico de caja, comandas o seguridad y se requiere retrabajo antes del piloto |
| 5 | Se incumple la fecha de entrega o se pierde el piloto | 10 % o más | El piloto resulta inviable o se produce un incumplimiento normativo |

### 4.3 Matriz de nivel de riesgo (P × I)

Cada celda muestra el color del nivel y los riesgos ubicados en ella en la evaluación inicial. El nivel de un riesgo es el producto de su probabilidad por su impacto.

| P \ I | 1 Muy bajo | 2 Bajo | 3 Medio | 4 Alto | 5 Muy alto |
|:-----:|:----------:|:------:|:-------:|:------:|:----------:|
| **5 Muy alta** | 🟡 | 🟠 | 🔴 | 🔴 | 🔴 |
| **4 Alta** | 🟢 | 🟡 | 🟠<br>**R-08** | 🔴<br>**R-02**<br>**R-09**<br>**R-10** | 🔴<br>**R-01** |
| **3 Media** | 🟢 | 🟡 | 🟡 | 🟠<br>**R-03**<br>**R-04**<br>**R-05**<br>**R-07** | 🔴<br>**R-11** |
| **2 Baja** | 🟢 | 🟢 | 🟡 | 🟡<br>**R-06** | 🟠 |
| **1 Muy baja** | 🟢 | 🟢 | 🟢 | 🟢 | 🟡 |

| Riesgo | Tema | P | I | Nivel | Clasificación |
|:------:|------|:-:|:-:|:-----:|:-------------:|
| R-01 | Plazo de la ruta crítica | 4 | 5 | 20 | 🔴 Crítico |
| R-09 | Falta de conocimiento en Spring Boot | 4 | 4 | 16 | 🔴 Crítico |
| R-10 | Falta de conocimiento en STOMP/SockJS | 4 | 4 | 16 | 🔴 Crítico |
| R-02 | Disponibilidad del equipo | 4 | 4 | 16 | 🔴 Crítico |
| R-11 | Despliegue en producción | 3 | 5 | 15 | 🔴 Crítico |
| R-08 | Alcance amplio | 4 | 3 | 12 | 🟠 Alto |
| R-03 | Concentración de la carga en Gómez | 3 | 4 | 12 | 🟠 Alto |
| R-04 | Módulo de caja sin holgura | 3 | 4 | 12 | 🟠 Alto |
| R-05 | Pruebas con un solo tester | 3 | 4 | 12 | 🟠 Alto |
| R-07 | Ley 1581 de 2012 | 3 | 4 | 12 | 🟠 Alto |
| R-06 | Conexión a Internet | 2 | 4 | 8 | 🟡 Medio |

### 4.4 Clasificación y qué se hace en cada nivel

| Puntaje | Nivel | Tratamiento |
|:-------:|-------|-------------|
| 1 – 4 | 🟢 Bajo | Se acepta y se revisa en el seguimiento quincenal |
| 5 – 9 | 🟡 Medio | Se asigna responsable y se vigila el evento cada semana |
| 10 – 14 | 🟠 Alto | Plan de respuesta obligatorio y revisión en cada reunión de seguimiento |
| 15 – 25 | 🔴 Crítico | Plan de respuesta inmediato, reserva de contingencia y aviso al patrocinador |
---

## 5. Método vigente y evaluación inicial de los riesgos críticos

### 5.1 Método vigente

- Registrar por separado los días de atraso sobre la ruta crítica, la capacidad perdida y el costo incremental. El costo incremental incluye horas adicionales de respuesta o retrabajo y gastos directos. Valorar las horas a la tarifa del presupuesto y respaldarlas con tareas, responsables y horas estimadas.
- Para un riesgo abierto, comparar el costo esperado sin respuesta (probabilidad × costo incremental) con el costo de la respuesta más la exposición posterior (probabilidad residual × costo incremental residual). Registrar cómo se estimó cada probabilidad y qué evidencia permite reducirla. Revisar también los criterios de aceptación y las consecuencias sobre la fecha de entrega.
- Para un riesgo materializado, registrar el impacto ocurrido, las horas o gastos incurridos y el costo de las acciones pendientes. Si queda otro evento incierto, estimar su exposición por separado.
- Usar el mismo identificador para rastrear cada gasto y asignarlo una sola vez. Cuando varios riesgos explican el mismo retrabajo, registrar un costo compartido y sus riesgos relacionados. Una respuesta aprobada se presupuesta como trabajo previsto. La reserva cubre la exposición residual cuantificada y los gastos de contingencia aprobados.
- Para riesgos altos y críticos, registrar una fecha preventiva, un disparador medible, un responsable y la evidencia de cumplimiento. Revisar costos y fechas en cada reunión y después de un cambio de línea base.

Las secciones 5.2 a 5.4 conservan las hipótesis y respuestas del ejercicio inicial para trazabilidad. En ese ejercicio se usó el punto medio de probabilidad (60 % para P4 y 40 % para P3) y 371 h de esfuerzo base. Las horas de atraso y bloqueo allí valoradas representan aproximaciones históricas de exposición, con posible solapamiento. Consultar el seguimiento para decidir acciones y el presupuesto para consultar su estado financiero.

### 5.2 Impacto en horas-persona (evaluación inicial)

| Riesgo | Nivel P / I | P | Impacto (h) | Cómo se calculó |
|:------:|:-----------:|:--:|:-----------:|-----------------|
| R-01 | 4 / 5 | 60 % | 160 | ≈ 8 días hábiles de retraso (hasta el ~23/12 con el calendario de lunes a domingo) × 5 personas × 4 h |
| R-02 | 4 / 4 | 60 % | 90 | Capacidad perdida: 1 de cada 4 h/día durante ~18 días hábiles de parciales y entregas × 5 personas |
| R-09 | 4 / 4 | 60 % | 80 | 5 días de retraso en 8.1.1 × 4 personas bloqueadas (los demás entregables dependen de él) × 4 h |
| R-10 | 4 / 4 | 60 % | 64 | Retrabajo de la sincronización (8.2.1) y de los módulos que la usan: 8 días × 2 personas × 4 h |
| R-11 | 3 / 5 | 40 % | 120 | Despliegue de emergencia y repetición de la validación: 10 días × 3 personas × 4 h (más el hosting en pesos, pendiente) |

### 5.3 Comparación: no hacer nada frente a mitigar (evaluación inicial)

| Riesgo | Costo esperado sin hacer nada (h) | P reducida | Riesgo residual (h) | Costo de mitigar (h) | Costo esperado mitigando (h) | Ahorro (h) | Decisión |
|:------:|:---:|:---:|:---:|:---:|:---:|:---:|----------|
| R-01 | 96,0 | 30 % | 48,0 | 32 | **80,0** | 16,0 | Mitigar y escalar |
| R-02 | 54,0 | 35 % | 31,5 | 12 | **43,5** | 10,5 | Mitigar |
| R-09 | 48,0 | 25 % | 20,0 | 16 | **36,0** | 12,0 | Mitigar |
| R-10 | 38,4 | 25 % | 16,0 | 16 | **32,0** | 6,4 | Mitigar |
| R-11 | 48,0 | 15 % | 18,0 | 20 | **38,0** | 10,0 | Transferir y mitigar |
| **Total** | **284,4** | | **133,5** | **96** | **229,5** | **54,9** | |

La comparación inicial arroja un ahorro teórico de 54,9 h bajo sus supuestos.

### 5.4 Respuesta a cada riesgo crítico (evaluación inicial)

| Riesgo | Tipo de respuesta | Acciones | Costo (h) | Responsable | Disparador |
|:------:|-------------------|----------|:---------:|-------------|------------|
| R-01 | **Mitigar** + **Escalar** | Recalcular el cronograma con el inicio real (28/10) y el calendario vigente; paralelizar lo que tiene holgura; si la fecha de fin proyectada supera el 15/12, escalar al docente y al patrocinador para acordar fecha o recorte de alcance (p. ej. 7.4.1 promociones), y registrar que se escaló | 32 | Felipe | Fecha de fin recalculada > 15/12, o cualquier retraso en un entregable de la ruta crítica |
| R-02 | **Mitigar** | Pedir a cada integrante su calendario de parciales y entregas; adelantar trabajo antes de esas semanas; reasignar en la reunión de seguimiento | 12 | Felipe | Un integrante informa que no cumplirá las 4 h/día, o un entregable crítico cierra con más de 1 día de retraso |
| R-09 | **Mitigar** | Tutorial dirigido de Spring Boot para Gómez y Bolaños (8 h cada uno) antes de entregables que dependan del backend; revisión de código entre ambos | 16 | Diego Gómez | 8.1.1 o 2.1.1 con más de 1 día de retraso |
| R-10 | **Mitigar** | Prototipo corto de STOMP/SockJS con reconexión automática (8 h) y prueba de latencia con varios dispositivos (8 h) antes de dar 8.2.1 por terminado | 16 | Diego Gómez | Prueba de latencia > 3 s o desconexiones sin reconexión |
| R-11 | **Transferir** + **Mitigar** | Elegir un hosting gestionado que ya entregue HTTPS y base de datos configurados (transfiere esa parte al proveedor) y hacer un despliegue de prueba temprano, antes de 8.5.1 | 20 + hosting | Felipe y Diego Gómez | Despliegue de prueba sin hacer o fallido antes de 8.5.1 (el hosting ya se eligió el 10/11) |

### 5.5 Reserva de contingencia

El ejercicio inicial estimó 133,5 h de exposición residual y 96 h de respuestas. El [presupuesto](Presupuesto%20Appresso.md#5-reserva-de-contingencia) conserva esas cifras como antecedente y el [seguimiento](Seguimiento%20de%20Riesgos%20Appresso.md) recoge los datos necesarios para actualizar la estimación vigente.

### 5.6 Acciones preventivas del último sprint

CC-03 dejó una ruta crítica planificada de 46 días. La entrega se adelantó al **08/12/2026**. Al corte S6 (05/12) había 20 paquetes terminados y el costo real seguía parcial. [Cronograma](cronograma-Appresso.md) · [Seguimiento de los cortes](Seguimiento%20de%20Riesgos%20Appresso.md#312-seguimiento-de-los-cortes-s3-a-s6)

- **R-01, R-04 y R-05 · Ruta crítica, caja y pruebas.** En S6 se terminaron 6.2.1 y 6.3.1. Priorizar la revisión de 6.3.2 para habilitar el cierre de caja de 6.5.1. El encargado de cada entregable ejecuta sus pruebas y adjunta los resultados. En caja se verifican los saldos separados, la doble confirmación, las decisiones de retiro y la trazabilidad. Felipe consolida los resultados con los encargados. Escalar si falla una prueba de saldos o la cobertura de la lógica crítica queda por debajo del 70 %.
- **R-06 · Red de la cafetería.** Para el piloto, verificar en el Wi-Fi de CaffeBar y con dispositivos reales el aviso de comanda lista de 5.2.1 en menos de 3 s y la reconexión. Registrar dispositivo, red y tiempos.
- **R-14 · Notificaciones de retiro.** Durante la revisión de 6.3.2, Felipe coordina la confirmación del responsable técnico y del estado de Firebase Cloud Messaging. Verificar la entrega con la app cerrada en ≤ 5 s y al recuperar conexión. Escalar si falta la prueba, si el aviso supera el umbral o si falla con la app cerrada.
- **R-08 · Alcance de fidelización.** En S6, 7.2.1 y 7.2.2 estaban en revisión. Confirmar cuáles se incluyeron en la entrega del 08/12 y si 7.2.2 incluyó la vista «Mis puntos». Si se aprueba un cambio, registrar la decisión y las pruebas afectadas.
- **R-11 y R-13 · Alojamiento.** El despliegue anticipado en Render con la base de datos en Neon cerró R-11 y el entregable 8.5.1 quedó terminado en S6. Para la entrega del curso se usaron los planes gratuitos y se aceptó la posible suspensión por inactividad (R-13).

Los responsables y disparadores de cada riesgo se revisan en la reunión de seguimiento. Allí se registran la evidencia, los incumplimientos y las decisiones que afecten la fecha, el alcance o la reserva. [Respuestas vigentes](Seguimiento%20de%20Riesgos%20Appresso.md#3-respuesta-a-cada-riesgo) · [Verificaciones de calidad](Plan%20de%20Calidad%20Appresso.md#31-verificaciones-del-último-sprint)
