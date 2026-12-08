# PLAN DE CALIDAD — APPRESSO

> **Estado:** borrador v0.6 (08/12/2026). Incorpora los responsables de pruebas y los estados de los entregables al corte S6 (05/12).
> **Responsable:** Felipe Salcedo (gerente del proyecto).
> **Fuentes:** criterios de éxito del [Acta de Constitución](Acta%20de%20Constituci%C3%B3n%20Appresso.md), requerimientos, [Diccionario de la EDT](EDT%20y%20OBS/Diccionario-EDT-Appresso.md) y [Seguimiento de Riesgos](Seguimiento%20de%20Riesgos%20Appresso.md).

## 1. Objetivo y alcance

Asegurar que los entregables incluidos en la entrega del curso del 08/12/2026 cumplan sus criterios de aceptación y que se registren los resultados de las pruebas.

El plan define cuatro atributos de calidad. La corrección funcional y la revisión entre pares son las dos prácticas que el equipo sigue en cada reunión. Cuando un entregable tiene un criterio de latencia o de acceso por rol, se verifica antes de cerrarlo. Las pruebas de integración de 8.3.1 y el piloto vuelven a comprobar los estándares que correspondan.

En 8.3.1 y en el piloto se verifican los requisitos aplicables de usabilidad, compatibilidad con Android 8.0 y copias de seguridad. El objetivo de disponibilidad del 99 % de RNF-20 requiere un mes de monitoreo.

---

## 2. Atributos de calidad

| Atributo | Estándar | Cómo se verifica | Quién y cuándo | Si falla |
|----------|----------|------------------|----------------|----------|
| **1. Corrección funcional** ✅ *práctica comprometida* | Saldo final = saldo inicial + ingresos − egresos. Efectivo y transferencia nunca se mezclan. Exactamente 1 punto por pago confirmado con cliente vinculado. Un pago no se cuenta dos veces. Cobertura ≥ 70 % de la lógica crítica. | Pruebas unitarias automatizadas, una prueba de integración del flujo comanda → cocina → pago → puntos, y la herramienta de cobertura. | El encargado de cada entregable prepara y ejecuta sus pruebas. En 8.3.1 se repiten los flujos de integración y Felipe consolida los resultados. | Un defecto que incumpla el estándar detiene el cierre del entregable. Si falta evidencia de un flujo crítico o la cobertura es inferior al 70 %, registrar el caso en R-05. |
| **2. Rendimiento en tiempo real** | Comanda en cocina en ≤ 3 s en el 95 % de los casos. Menú, pagos e inventario en ≤ 2 s. 30 dispositivos conectados a la vez. | Prueba de latencia con varios dispositivos y carga básica. Para el piloto, repetir en el Wi-Fi de CaffeBar. | Los encargados de 5.2.1 y 8.3.1 ejecutan las verificaciones que corresponden a cada entregable. STOMP está integrado y funciona en el entorno desplegado (R-10 cerrado). | Registrar los incumplimientos de latencia en el entregable. Si el problema es la red de la cafetería, escalar a Pepito Pérez (R-06). |
| **3. Seguridad y control de acceso** | Todo acceso no autorizado devuelve 403 en los 5 roles. Contraseñas con hash, HTTPS y tokens en Android Keystore. El registro exige aceptar el tratamiento de datos (Ley 1581). | Prueba con un usuario de cada rol, lista de chequeo de código y configuración, y prueba del formulario de registro. | Los encargados de 2.3.1, 8.3.1 y 8.4.1 realizan las verificaciones de sus entregables. Felipe quedó a cargo de la política de tratamiento de datos, implementada en 8.4.1 (R-07 cerrado). | Corregir los defectos de seguridad antes de aceptar el entregable afectado o usarlo en el piloto. |
| **4. Revisión entre pares** ✅ *práctica comprometida* | Ningún cambio llega a la rama principal sin que otro integrante lo revise. En backend, Gómez y Bolaños se revisan entre sí. El código compila y pasa las pruebas antes de integrarse. | Historial de solicitudes de integración del repositorio: cada una debe tener una aprobación. | El autor pide la revisión al terminar cada entregable. Felipe revisa el historial en cada reunión de seguimiento. | Un cambio sin revisión se revierte o se revisa de inmediato. Si se repite, se asigna un revisor fijo por módulo y se registra en el seguimiento de calidad. |

---

## 3. Definición de terminado

Un entregable se da por terminado solo si cumple las cinco condiciones:

1. Cumple su criterio de aceptación, el que se escribió antes de empezar.
2. Pasa las pruebas y cuenta con evidencia para sus criterios de aceptación, incluidas las verificaciones en dispositivo cuando correspondan.
3. Otra persona lo revisó y lo aprobó.
4. Está integrado en la rama principal.
5. Está desplegado donde el equipo pueda comprobar su funcionamiento.

> El backend se desplegó de forma anticipada en Render con la base de datos en Neon (R-11 cerrado). El equipo usa ese entorno para comprobar el funcionamiento de los entregables. La posible suspensión por inactividad de los planes gratuitos se acepta para la entrega del curso (R-13). Ver el [Seguimiento de Riesgos](Seguimiento%20de%20Riesgos%20Appresso.md#3-respuesta-a-cada-riesgo).

### 3.1 Verificaciones del último sprint

En S5 se terminaron **4.2.1, 4.2.2, 5.1.1 y 6.1.1**, entre otros entregables. En S6 (05/12) se terminaron **6.2.1, 6.3.1 y 8.5.1**. Al corte, **5.2.1, 6.3.2, 7.2.1 y 7.2.2 estaban en revisión**. Queda por consolidar el resultado de las pruebas, los defectos encontrados y la cobertura de la lógica crítica. [Seguimiento de S6](Seguimiento%20de%20Riesgos%20Appresso.md#312-seguimiento-de-los-cortes-s3-a-s6)

- **5.2.1 · Estados de cocina.** Verificar las dos transiciones de preparación, sus permisos, el registro de fecha, hora y usuario, y el aviso automático al mesero hasta que se atienda o la comanda deje de estar lista. La medición formal en el dispositivo del mesero queda aplazada. El criterio de referencia sigue siendo que el cambio se vea en **menos de 3 s**, sin recargar.
- **6.2.1 · Transferencias QR.** Escanear el QR con un teléfono y comprobar la cuenta de destino. Verificar los permisos de mesero, cajero y administrador. Mostrar el QR conserva ambos saldos. Confirmar después de verificar el comprobante suma el importe exacto una sola vez a transferencias, sin variar el efectivo.
- **6.3.1 · Movimientos directos.** Probar que solo el administrador puede registrar ingresos y retiros de efectivo. Verificar el efecto inmediato, el registro de valor, concepto, fecha y usuario, y los errores en campos obligatorios e importes no positivos.
- **6.3.2 · Solicitudes e historial.** Verificar que solicitar o rechazar conserva el saldo y que aprobar descuenta el efectivo una sola vez, incluso si dos decisiones compiten. Comprobar que el historial muestra pagos, ingresos y retiros con valor, concepto, fecha, usuario y autorización cuando corresponda. En un teléfono, medir que el aviso con cajero, valor y motivo llegue en **≤ 5 s** con la app cerrada. Comprobar también el aviso con la app abierta, la entrega al recuperar conexión y la visibilidad de la solicitud mientras siga pendiente.
- **7.2.1 · Acumulación y niveles.** Verificar que cada pago confirmado con cliente vinculado suma exactamente un punto, también ante reintentos y pagos simultáneos. Una comanda impaga conserva el saldo. El saldo actualizado se ve en **menos de 2 s**. Comprobar que el administrador puede guardar un nivel con umbral y costo, que se aplica al guardarlo y que se rechaza un umbral duplicado.
- **7.2.2 · Consulta de puntos.** Comprobar la búsqueda interna por documento para mesero y administrador, el saldo cero y el saldo tras el último pago confirmado. Probar el bloqueo de otros roles y medir que el resultado aparezca en **menos de 2 s**. La vista «Mis puntos» sigue en la EDT y su alcance para este sprint está pendiente de confirmación. Si se mantiene, comprobar el saldo propio, el mensaje para cero puntos, los permisos y el mismo plazo.

CC-03 conserva el historial de movimientos de 6.3.2 y los informes de cierre. Las vistas independientes retiradas se mantienen fuera de las pruebas de aceptación de la v1.0. [Decisión de control del 21/11](Seguimiento%20de%20Riesgos%20Appresso.md#313-decisiones-de-la-reunión-de-control-del-21112026)

---

## 4. Seguimiento

**Quién registra:** Felipe Salcedo, gerente del proyecto.

En cada reunión de seguimiento, Felipe revisa y registra:

| Práctica comprometida | Qué se revisa | Dónde se registra |
|-----------------------|---------------|-------------------|
| Corrección funcional | Cobertura de pruebas sobre la lógica crítica (meta ≥ 70 %); pruebas del flujo de caja y de puntos en verde | [Seguimiento de riesgos](Seguimiento%20de%20Riesgos%20Appresso.md): R-04 y R-05 |
| Revisión entre pares | Que cada cambio integrado tenga una aprobación en el historial del repositorio | Registro de reuniones del seguimiento de riesgos, columna «5. Calidad» |
| Definición de terminado | Que cada entregable cerrado cumpla las cinco condiciones | Registro de reuniones del seguimiento de riesgos, columna «5. Calidad» |

En el registro de reuniones del seguimiento de riesgos, la columna «5. Calidad» resume en cada reunión la cobertura, las revisiones entre pares y los entregables cerrados que cumplen la definición de terminado.

Para las pruebas de la sección 3.1, el equipo adjunta al PR o al registro del entregable el resultado de la suite y, cuando corresponda, el informe de cobertura. En cada medición en teléfono registra la fecha, la versión o commit, el dispositivo, la red, el tiempo medido y el resultado. Felipe registra en «5. Calidad» las mediciones pendientes o fallidas y los defectos que impiden el cierre.

Si algo no cumple, Felipe lo registra y se actúa según la columna "Si falla" de la tabla de la sección 2.

