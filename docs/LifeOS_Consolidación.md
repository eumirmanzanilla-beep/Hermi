# Life OS — Consolidación

Versión 1.6 | Línea base de requisitos; ingeniería de requisitos consolidada.

Contexto para agentes de desarrollo. Cada RF/RNF significa «El sistema debe…». Conservar IDs y comportamiento vigente; excluir duplicidades, historial de decisiones, ejemplos y detalles técnicos. El alcance del producto no equivale al MVP.

## 1. Producto y alcance

Aplicación web personal, de usuario único, adaptable a ordenador y móvil. Centraliza finanzas, metas y actividades para planificar recursos, medir avances y consistencia, detectar déficits económicos y temporales y facilitar la recuperación tras inactividad. Minimizar captura manual, conservar evidencia histórica y mantener una interfaz minimalista. Automatizar mediciones, no decisiones personales de cumplimiento o planificación.

Acceso privado local/remoto, exclusivo del usuario mediante infraestructura externa; comunicaciones cifradas, sin exposición pública, dominio público obligatorio ni autenticación propia.

**Fuera del alcance:** multiusuario, roles, colaboración, integración bancaria, importaciones Excel/CSV, calendarios externos, IA generativa, clasificación automática de gastos hormiga, categorías de metas/actividades, diario emocional, bandeja de descarga mental, evaluación psicológica, gamificación, penalizaciones artificiales, notificaciones externas y cifrado específico de campos financieros almacenados.

## 2. Dominio y restricciones transversales

- **Finanzas:** cuenta bancaria o de efectivo; movimiento efectivo (ingreso, gasto, transferencia propia, ajuste); deuda con condiciones económicas, obligaciones y abonos; recurrencia que genera previsiones; presupuesto por periodo; ahorro presupuestario (sobrante al cierre) y ahorro monetario (dinero real reservado dentro de cuentas); compra potencial y proyección. Las transferencias propias no son ingresos ni gastos consolidados. Previsiones pendientes afectan solo proyecciones; confirmadas se representan por su movimiento efectivo, canceladas no participan en proyecciones. No duplicar un movimiento por confirmar nuevamente una previsión. Un abono y su movimiento representan una sola salida. El ahorro presupuestario no crea dinero, no modifica el saldo y no se arrastra al siguiente presupuesto. Las reservas monetarias forman parte del saldo; no contabilizar el mismo recurso dos veces.
- **Metas:** resultado deseado; cada checkpoint pertenece a una meta y tiene igual peso. Se admite una meta sin checkpoints, pero no se completa automáticamente en ese caso. Solo el usuario confirma checkpoints; todos completados (al menos uno) implican meta completada. Si deja de cumplirse esa condición, la meta deja de estar completada; conservar el historial. Indicadores monetarios, temporales o de frecuencia independientes del cumplimiento. Las actividades vinculadas no completan checkpoints automáticamente.
- **Actividades:** responsabilidad independiente o recurrente. La recurrencia genera ocurrencias individuales con historial propio. Una actividad/ocurrencia admite múltiples bloques planificados y sesiones efectivas, incluso sin programación previa. Las sesiones excluyen pausas; finalizar una sesión no completa la actividad. Una actividad puede vincularse a múltiples metas y checkpoints; contabilizar su tiempo una sola vez globalmente. Solo una sesión activa: impedir inicio/reanudación de otra hasta pausar o finalizar la anterior. El usuario determina el cumplimiento independientemente del tiempo empleado; conservar tiempo efectivo e incumplimientos sin sanciones adicionales. Una ocurrencia cuyo plazo terminó sin confirmación permanece incumplida; no se admite confirmación retrospectiva. No exigir alcanzar la estimación para confirmar el cumplimiento.
- **Capacidad:** reservas temporales definidas por el usuario, por duración flexible o intervalo fijo, con aplicación semanal y excepciones por fecha que prevalecen. No imponer conceptos ni valores particulares. Evitar descontar dos veces intervalos superpuestos. Capacidad = tiempo utilizable tras reservas; comprometido = programado; requerido = esfuerzo pendiente considerado; carga = relación requerido/capacidad; déficit = exceso de requerido sobre capacidad. Distinguir estimación original, ajustada, programada, efectiva y restante.
- **Analítica:** indicadores derivados de registros originales. Ajuste histórico incremental con mínimo de cinco registros válidos, sin categorías de actividades ni sustitución de estimaciones originales. Presentar carga original y ajustada; no alterar automáticamente la planificación. Comparar solo periodos finalizados con cobertura suficiente; conservar parciales y periodos con cero resultados. Cero avances registrados en un día cubierto cuenta como ausencia de avance para el seguimiento, incluso si hubo actividad no registrada; no demuestra ausencia de actividad real. Utilizar configuraciones vigentes en el periodo histórico.
- **Alertas y recuperación:** una alerta activa por condición; recordatorios configurables al ingresar, sin duplicar alertas. Inactividad = días naturales completos consecutivos sin avances registrados oportunamente; no acreditar retroactivamente días cerrados. Avances: completar actividad/checkpoint, registrar tiempo efectivo positivo u horas trabajadas, abonar deuda o aportar ahorro. No son avances: crear, consultar, reprogramar, configurar o registrar gastos. Derivar avances de operaciones existentes. Recuperación no borra historial ni reorganiza automáticamente responsabilidades.
- **Configuración:** parámetros con significado de negocio, preferencias y vigencias históricas; condiciones particulares pertenecen a su entidad. Inicio (Dashboard) funciona como centro de operaciones diario: agenda, responsabilidades, disponibilidad temporal y metas; no presenta indicadores financieros ni comparaciones históricas. La planificación semanal y el estado actual de carga siguen disponibles; Analítica concentra la evolución histórica. Inicio no tiene fórmulas propias. Finanzas posee datos monetarios; Metas, cumplimiento de checkpoints; Actividades, ejecución y capacidad; Analítica, ajustes y comparaciones; Alertas, condiciones y recordatorios. Integrar ahorro con metas, actividades con metas y necesidades económicas con capacidad de trabajo; no generar actividades automáticamente por déficits.

Vencimiento, inactividad, sobrecarga, falta de programación e insuficiencia de saldo son condiciones derivadas, no estados excluyentes. El dominio no impone tablas, clases, servicios ni almacenamiento de valores calculados.

## 3. Requisitos funcionales

Prefijos: FIN Finanzas; MET Metas; ACT Actividades; ANA Analítica; DAS Dashboard; ALE Alertas/recuperación; CFG Configuración. Cada identificador de las subsecciones se completa con `RF-<prefijo>-<número>`. Una línea representa un requisito. Los saltos de numeración son intencionales.

### FIN — Finanzas

- 001 Registrar cuentas bancarias o de efectivo.
- 002 Consultar cuentas financieras.
- 003 Modificar cuentas financieras.
- 004 Archivar cuentas financieras sin eliminar su historial.
- 005 Reactivar cuentas archivadas.
- 006 Presentar el saldo efectivo de cada cuenta.
- 007 Presentar el saldo efectivo consolidado de las cuentas activas.
- 008 Registrar ajustes de saldo.
- 009 Registrar gastos.
- 010 Registrar ingresos.
- 011 Registrar transferencias entre cuentas propias distintas.
- 012 Consultar movimientos financieros efectivos, incluidos los asociados a abonos.
- 013 Corregir movimientos financieros efectivos, incluidos los asociados a abonos.
- 014 Anular movimientos financieros efectivos incorrectos, conservando evidencia de la corrección.
- 015 Asignar una categoría a un gasto.
- 017 Filtrar movimientos por periodo.
- 018 Filtrar gastos por categoría.
- 019 Filtrar movimientos por cuenta.
- 020 Registrar movimientos con fecha anterior a su captura.
- 024 Registrar deudas.
- 025 Consultar deudas.
- 026 Modificar deudas.
- 027 Eliminar deudas sin historial de abonos ni dependencias; conservar las demás mediante archivo o corrección.
- 028 Registrar abonos a deudas.
- 029 Presentar el importe pendiente de liquidación de cada deuda.
- 030 Presentar el importe pendiente total de las deudas.
- 031 Identificar obligaciones financieras pendientes cuyo vencimiento haya transcurrido.
- 032 Identificar obligaciones financieras pendientes cuyo vencimiento se encuentre dentro de la anticipación configurada.
- 033 Identificar deudas liquidadas.
- 034 Consultar el historial de pagos de una deuda.
- 035 Presentar el porcentaje liquidado sobre el importe total reconocido de una deuda.
- 036 Registrar automáticamente el movimiento financiero correspondiente a cada abono, sin captura duplicada.
- 037 Registrar recurrencias financieras de ingresos o gastos.
- 039 Consultar recurrencias financieras.
- 040 Modificar recurrencias financieras.
- 041 Retirar recurrencias financieras, conservando las previsiones históricas.
- 042 Generar movimientos financieros previstos a partir de las recurrencias vigentes.
- 043 Confirmar un movimiento previsto como efectivo, sin generar más de un movimiento por previsión.
- 044 Suspender recurrencias financieras.
- 045 Reanudar recurrencias financieras suspendidas.
- 046 Registrar presupuestos.
- 047 Consultar presupuestos.
- 048 Modificar presupuestos.
- 049 Eliminar presupuestos sin historial; conservar o corregir los finalizados.
- 050 Presentar el importe de gastos efectivos aplicables a cada presupuesto durante su periodo.
- 051 Presentar la disponibilidad de cada presupuesto.
- 052 Presentar la proporción consumida de cada presupuesto.
- 053 Identificar presupuestos cuyo consumo supere su límite.
- 056 Presentar el importe de gastos hormiga de un periodo.
- 057 Presentar la proporción de gastos hormiga respecto al gasto total del periodo.
- 058 Registrar compras potenciales.
- 059 Consultar compras potenciales.
- 060 Modificar compras potenciales.
- 061 Eliminar compras potenciales.
- 062 Presentar el efecto de una compra potencial sobre la liquidez proyectada.
- 063 Presentar las horas de trabajo estimadas equivalentes al importe de una compra potencial.
- 064 Presentar el impacto de una compra potencial sobre el presupuesto aplicable.
- 065 Registrar como gasto efectivo una compra potencial confirmada, sin duplicar el movimiento.
- 066 Presentar el importe total de ingresos previstos de un periodo.
- 067 Presentar el importe total de gastos previstos de un periodo.
- 068 Presentar la liquidez proyectada para una fecha.
- 069 Identificar los déficits financieros que ocurran en cualquier fecha del horizonte de proyección.
- 070 Presentar el importe de cada déficit financiero previsto.
- 071 Presentar la capacidad de ahorro proyectada de un periodo.
- 072 Presentar las horas de trabajo estimadas necesarias para cubrir un déficit.
- 073 Presentar la fecha proyectada de alcance del importe objetivo de una meta de ahorro por los escenarios histórico, proyectado y configurado disponibles.
- 074 Simular escenarios financieros sin modificar registros efectivos.
- 075 Configurar las condiciones de interés de cada deuda: tasa, periodicidad, base y condiciones de aplicación.
- 076 Configurar las comisiones de cada deuda.
- 077 Registrar obligaciones con vencimiento asociadas a deudas.
- 078 Consultar las obligaciones de una deuda, con su importe pendiente y vencimiento.
- 079 Modificar obligaciones pendientes de una deuda.
- 080 Presentar el ahorro presupuestario de cada presupuesto al finalizar su periodo.
- 081 Consultar el historial de consumo presupuestario.
- 082 Reservar cantidades monetarias existentes dentro de una cuenta.
- 083 Consultar las reservas monetarias de cada cuenta.
- 084 Modificar las cantidades monetarias reservadas.
- 085 Liberar cantidades monetarias reservadas.
- 086 Vincular reservas monetarias con metas de ahorro.
- 087 Desvincular reservas monetarias de metas de ahorro.
- 088 Presentar el ahorro presupuestario acumulado de los presupuestos finalizados en el periodo consultado.
- 089 Presentar el ahorro presupuestario pendiente de asignación, sin representarlo como saldo monetario.
- 090 Asignar ahorro presupuestario a una meta mediante una reserva de dinero existente, identificando su origen.
- 091 Transferir entre cuentas propias recursos monetarios correspondientes a ahorro presupuestario mediante confirmación explícita.
- 092 Consultar movimientos financieros previstos.
- 093 Corregir movimientos financieros previstos pendientes de confirmación.
- 094 Cancelar movimientos financieros previstos pendientes de confirmación.
- 095 Registrar previsiones individuales sin recurrencia.
- 096 Presentar los cargos de deuda previstos según sus condiciones configuradas.
- 097 Confirmar la aplicación de un cargo previsto a una deuda.
- 098 Identificar la reserva monetaria que se libera para registrar una salida que afecta ahorro reservado.
- 099 Archivar deudas con historial, conservando sus obligaciones y abonos.
- 100 Configurar el orden de aplicación de abonos entre principal, intereses y comisiones de cada deuda.
- 101 Permitir ajustar la distribución automática de un abono entre obligaciones antes de confirmarlo.
- 102 Configurar una aportación periódica objetivo para la proyección de una meta de ahorro.

Las modificaciones de movimientos y abonos deben reflejarse en sus saldos y obligaciones correspondientes. Los intereses y comisiones modificados no alteran importes previamente aplicados. Identificar gastos hormiga mediante la categoría «Hormiga», sin clasificación automática. Cada presupuesto inicia su periodo sin importar sobrantes anteriores.

### MET — Metas

- 001 Registrar metas, incluso sin checkpoints.
- 002 Consultar metas.
- 003 Modificar metas.
- 004 Eliminar metas sin historial de avances ni dependencias que deban conservarse.
- 006 Asignar prioridad a una meta.
- 007 Establecer una fecha objetivo para una meta.
- 009 Suspender metas.
- 010 Reactivar metas suspendidas.
- 011 Cancelar metas.
- 012 Actualizar automáticamente el cumplimiento de una meta al añadir, retirar o cambiar el cumplimiento de sus checkpoints.
- 013 Identificar metas vencidas.
- 014 Filtrar metas por estado.
- 015 Registrar checkpoints asociados a una meta.
- 016 Consultar los checkpoints de una meta.
- 017 Modificar checkpoints.
- 018 Retirar checkpoints del alcance vigente, conservando su historial de cumplimiento y dependencias.
- 020 Establecer una fecha objetivo para un checkpoint.
- 021 Ordenar los checkpoints de una meta.
- 022 Confirmar manualmente el cumplimiento de un checkpoint.
- 023 Revertir manualmente el cumplimiento de un checkpoint.
- 024 Registrar la fecha de cada confirmación de cumplimiento de un checkpoint.
- 025 Identificar checkpoints pendientes cuya fecha objetivo haya transcurrido.
- 026 Identificar el siguiente checkpoint pendiente según el orden establecido.
- 027 Presentar el porcentaje de checkpoints completados de cada meta.
- 028 Presentar la cantidad de checkpoints completados de cada meta.
- 029 Presentar la cantidad de checkpoints pendientes de cada meta.
- 030 Conservar el historial de cambios de progreso de cada meta.
- 031 Consultar el historial de progreso de cada meta.
- 032 Presentar la fecha del último avance registrado de cada meta.
- 033 Presentar los días transcurridos desde el último avance de cada meta.
- 034 Identificar metas activas sin avances durante el umbral configurado.
- 035 Presentar el tiempo efectivo acumulado de las actividades vinculadas a una meta, sin contar dos veces una misma sesión.
- 036 Presentar los indicadores monetarios configurados para una meta a partir de registros financieros.
- 037 Presentar los indicadores de duración configurados para una meta a partir de sesiones registradas.
- 038 Presentar los indicadores de frecuencia configurados para una meta a partir de actividades completadas.
- 040 Asociar una medición cuantitativa a una meta.
- 041 Retirar indicadores asociados a una meta.

### ACT — Actividades

- 001 Registrar actividades.
- 002 Consultar actividades.
- 003 Modificar actividades.
- 004 Eliminar actividades sin sesiones ni historial que deba conservarse.
- 006 Asignar prioridad a una actividad.
- 007 Establecer una fecha límite para una actividad.
- 008 Establecer la duración estimada original de una actividad.
- 009 Vincular una actividad a una o más metas.
- 010 Vincular una actividad a uno o más checkpoints.
- 011 Filtrar actividades y ocurrencias por estado de cumplimiento.
- 012 Confirmar manualmente el cumplimiento de una actividad u ocurrencia individual, independientemente del tiempo registrado; no confirmar ocurrencias incumplidas retrospectivamente.
- 013 Revertir manualmente el cumplimiento de una actividad u ocurrencia individual.
- 014 Cancelar una actividad u ocurrencia individual sin borrar incumplimientos previos.
- 015 Identificar actividades pendientes cuya fecha límite haya transcurrido.
- 016 Asignar uno o más bloques temporales a una actividad u ocurrencia.
- 017 Reprogramar individualmente bloques temporales.
- 018 Retirar un bloque temporal sin eliminar la actividad u ocurrencia.
- 019 Consultar los bloques temporales programados para un día.
- 020 Consultar los bloques temporales programados para una semana.
- 021 Consultar los bloques temporales programados para un mes.
- 024 Presentar la capacidad temporal total de un periodo y, si está en curso, la restante, considerando las reservas aplicables.
- 025 Identificar superposiciones entre bloques temporales programados.
- 026 Identificar actividades y ocurrencias pendientes sin bloques temporales asignados.
- 027 Presentar el tiempo programado de un periodo sin duplicar intervalos superpuestos.
- 028 Configurar recurrencias de actividades.
- 029 Consultar recurrencias de actividades.
- 030 Modificar recurrencias de actividades.
- 031 Retirar recurrencias de actividades conservando las ocurrencias históricas.
- 032 Generar cada ocurrencia individual prevista por una recurrencia, sin duplicarla.
- 033 Suspender recurrencias de actividades.
- 034 Reanudar recurrencias suspendidas.
- 036 Consultar el historial de ocurrencias, incluidas las incumplidas y su tiempo efectivo registrado.
- 037 Presentar la tasa de cumplimiento de cada actividad recurrente durante el periodo consultado.
- 038 Identificar como incumplidas las ocurrencias cuyo periodo de cumplimiento terminó sin confirmación y que no estén canceladas.
- 039 Iniciar sesiones de ejecución de actividades u ocurrencias.
- 040 Pausar sesiones de ejecución activas.
- 041 Reanudar sesiones de ejecución pausadas.
- 042 Finalizar sesiones de ejecución.
- 043 Registrar automáticamente el tiempo efectivo de una sesión cronometrada, excluidas las pausas.
- 045 Registrar sesiones de ejecución retrospectivamente sin acreditar cumplimiento de ocurrencias incumplidas ni avances en días ya cerrados.
- 046 Corregir tiempos de ejecución registrados sin admitir superposiciones ni acreditar avances en días ya cerrados.
- 047 Consultar el historial de sesiones.
- 048 Presentar el tiempo efectivo acumulado por actividad u ocurrencia.
- 049 Presentar la diferencia entre la duración efectiva acumulada y la estimación original de una actividad completada con ambos valores disponibles.
- 050 Registrar la fecha de cada confirmación de cumplimiento de una actividad u ocurrencia.
- 051 Establecer objetivos de horas de trabajo remunerado por periodo.
- 052 Establecer objetivos de ingresos laborales por periodo.
- 053 Presentar las horas de trabajo remunerado registradas en un periodo.
- 054 Presentar las horas restantes para alcanzar un objetivo de trabajo.
- 055 Presentar los ingresos laborales registrados de un periodo.
- 056 Presentar el importe restante para alcanzar un objetivo de ingresos.
- 057 Presentar el rendimiento neto histórico ponderado por horas efectivas de trabajo remunerado cuando existan al menos cinco registros laborales válidos.
- 058 Presentar las horas de trabajo estimadas necesarias para alcanzar un objetivo de ingresos.
- 059 Consultar los bloques temporales asociados a una actividad u ocurrencia.
- 060 Presentar la duración total programada de una actividad u ocurrencia.
- 061 Presentar la duración restante estimada por escenario de una actividad u ocurrencia pendiente, indicando ND cuando no sea determinable.
- 062 Identificar actividades pendientes cuya duración programada restante sea inferior a su duración restante estimada.
- 063 Impedir iniciar una sesión cuando exista otra activa.
- 064 Impedir reanudar una sesión cuando exista otra activa.
- 065 Consultar la sesión activa.
- 066 Retirar asociaciones entre actividades y metas.
- 067 Retirar asociaciones entre actividades y checkpoints.
- 068 Identificar actividades como remuneradas por decisión del usuario.
- 069 Vincular ingresos laborales efectivos con las actividades remuneradas correspondientes.
- 071 Actualizar explícitamente la estimación de esfuerzo restante sin sustituir la original.
- 072 Vincular gastos laborales efectivos con las actividades remuneradas correspondientes.

### ANA — Analítica

Salvo indicación distinta, los indicadores se consultan para el periodo seleccionado; las comparaciones usan periodos finalizados con cobertura suficiente. Las mediciones ya definidas en otros módulos conservan su significado.

- 001 Presentar el importe total de ingresos efectivos.
- 002 Presentar el importe total de gastos efectivos.
- 003 Presentar los gastos por categoría.
- 004 Presentar la proporción de gastos por categoría.
- 005 Presentar el flujo neto efectivo.
- 006 Presentar la reducción de deuda.
- 007 Presentar la variación histórica de gastos.
- 008 Presentar la variación histórica de ingresos.
- 009 Presentar la variación histórica de gastos hormiga.
- 010 Presentar la cobertura monetaria de obligaciones vencidas y próximas por escenario de saldo total y libre de reservas.
- 011 Presentar la cantidad de metas creadas.
- 012 Presentar la cantidad de metas completadas.
- 013 Presentar la cantidad de metas canceladas.
- 014 Presentar la cantidad de metas inactivas a una fecha de consulta.
- 015 Presentar la cantidad de checkpoints completados.
- 016 Presentar la variación histórica de metas completadas.
- 017 Presentar la variación histórica de checkpoints completados.
- 018 Presentar la cantidad de días del periodo con avances de metas registrados.
- 019 Presentar la tasa de cumplimiento en plazo de metas con fecha objetivo en el periodo.
- 020 Presentar la cantidad de actividades completadas.
- 021 Presentar la cantidad de actividades programadas.
- 022 Presentar la tasa de cumplimiento en plazo de actividades comprometidas del periodo.
- 023 Presentar la cantidad de actividades completadas fuera de plazo.
- 024 Presentar el tiempo efectivo total registrado.
- 026 Presentar la relación entre duración efectiva y duración original de actividades completadas con datos válidos.
- 027 Determinar un factor de ajuste de estimaciones cuando existan al menos cinco registros históricos válidos aplicables.
- 028 Presentar la estimación ajustada cuando exista un factor aplicable.
- 029 Presentar la tasa global de cumplimiento de ocurrencias recurrentes del periodo.
- 030 Presentar la variación histórica de actividades completadas.
- 031 Presentar la variación histórica del tiempo efectivo.
- 032 Presentar la variación histórica de la tasa de cumplimiento de actividades.
- 033 Presentar la cantidad de actividades pendientes en la fecha consultada.
- 034 Presentar la cantidad de actividades vencidas en la fecha consultada.
- 035 Presentar el tiempo transcurrido desde el registro de cada actividad pendiente.
- 036 Presentar la cantidad de actividades creadas.
- 037 Presentar el cambio neto de actividades pendientes desde el inicio del periodo hasta su cierre o el momento actual.
- 038 Presentar el tiempo requerido conocido por escenario, identificando si el resultado es parcial.
- 039 Presentar la carga temporal del periodo por escenario (original y ajustado).
- 040 Presentar el déficit temporal del periodo por escenario (original y ajustado).
- 041 Identificar los periodos con sobrecarga temporal en cada escenario de estimación.
- 042 Identificar actividades pendientes que carezcan de estimación original de duración.
- 043 Presentar la cantidad de actividades próximas a vencer.
- 044 Comparar la cantidad de pendientes al cierre de dos periodos comparables.
- 045 Presentar la variación histórica del déficit temporal.
- 046 Presentar la proporción de capacidad restante necesaria para alcanzar los objetivos pendientes de trabajo remunerado.
- 047 Identificar objetivos de trabajo remunerado que excedan la capacidad restante.
- 048 Consultar indicadores por familia: financiera, metas, ejecución, consistencia y carga temporal.
- 053 Seleccionar el periodo de análisis.
- 054 Comparar los valores de un mismo indicador entre dos periodos finalizados con cobertura suficiente.
- 055 Consultar la evolución histórica de indicadores.
- 056 Identificar los indicadores que no puedan determinarse por ausencia de datos válidos suficientes.
- 057 Actualizar el factor de ajuste correspondiente cuando se incorpore un registro histórico válido aplicable.
- 058 Actualizar el factor de ajuste correspondiente cuando se corrija o retire un registro histórico utilizado.
- 059 Consultar la evolución histórica de los factores de ajuste.
- 060 Presentar la cantidad de registros utilizados en cada ajuste.
- 061 Identificar periodos en curso.
- 062 Identificar periodos con cobertura temporal insuficiente.
- 063 Consultar indicadores de periodos en curso o con cobertura parcial.
- 067 Presentar la tasa de cumplimiento eventual de las responsabilidades comprometidas, diferenciada del cumplimiento en plazo.
- 068 Calcular el esfuerzo restante global por escenario de todas las actividades y ocurrencias pendientes vigentes, independientemente de su plazo o programación, sin duplicar identidades. Sumar el esfuerzo conocido conforme a RN-ACT-012, identificar los desconocidos y marcar resultados parciales. Excluir completadas, canceladas e incumplidas definitivas.

### DAS — Dashboard

Inicio es el centro de operaciones diario. Presentar la agenda del día por defecto, responsabilidades pendientes, disponibilidad temporal y progreso de metas. No mostrar indicadores financieros ni comparaciones históricas; consultar estos últimos en Analítica. El estado global operativo concentra responsabilidades vigentes y carga actual, sin sumar capacidades pasadas ni constituir una evaluación psicológica o puntuación subjetiva. Los indicadores conservan su significado y condiciones de consulta de origen; los resultados históricos se consultan en Analítica, sin perder su cobertura. Las alertas financieras se consultan en el acceso global de alertas cuando esté disponible.

- 005 Presentar la agenda diaria por defecto, con actividades programadas, horarios, estado de cumplimiento y acceso a la planificación semanal en Actividades.
- 006 Presentar las actividades vencidas.
- 007 Presentar la capacidad temporal del día, el tiempo programado y la capacidad sin programar, distinguiendo el periodo total y restante según RN-ACT-013.
- 008 Presentar la carga temporal de la semana en curso para ambos escenarios de estimación; facilitar la consulta de otros periodos en Analítica, conservando periodo y cobertura.
- 009 Presentar el déficit temporal de la semana en curso para ambos escenarios de estimación; facilitar la consulta de otros periodos en Analítica, conservando periodo y cobertura.
- 010 Presentar el progreso de las metas activas.
- 011 Presentar las metas inactivas.
- 012 Presentar la tasa de cumplimiento de actividades de la semana en curso.
- 013 Facilitar el acceso desde Inicio a la variación de la tasa de cumplimiento de actividades entre las dos últimas semanas finalizadas comparables en Analítica (RF-ANA-032/054), sin presentar el resultado histórico en Inicio.
- 014 Presentar la cantidad de actividades pendientes.
- 015 Facilitar el acceso desde Inicio a la variación de pendientes entre las dos últimas semanas finalizadas comparables en Analítica (RF-ANA-044/054), sin presentar el resultado histórico en Inicio.
- 016 Consultar los registros de origen de la información presentada.
- 017 Seleccionar los indicadores visibles de planificación, progreso y constancia, sin incluir indicadores financieros ni comparaciones históricas.
- 018 Presentar el esfuerzo restante global por escenario calculado en RF-ANA-068, identificando resultados parciales y ND.
- 019 Presentar la cantidad global de actividades y ocurrencias pendientes sin programación y la cantidad que carece de estimación original, sin duplicar identidades en cada conteo.
- 020 Presentar el estado operativo actual de la planificación integrando esfuerzo restante global, pendientes, vencimientos, ausencia de programación o estimación, capacidad, tiempo programado, carga y déficit del periodo pertinente. Facilitar la consulta de su evolución en Analítica; distinguir estado actual y datos por periodo, conservar cobertura, escenarios disponibles y resultados parciales.

### ALE — Alertas y recuperación

- 001 Alertar sobre obligaciones financieras pendientes próximas a vencer.
- 002 Alertar sobre obligaciones financieras vencidas.
- 003 Alertar sobre déficits financieros proyectados.
- 004 Alertar sobre presupuestos excedidos.
- 005 Alertar sobre actividades pendientes próximas a vencer.
- 006 Alertar sobre actividades vencidas.
- 007 Alertar sobre periodos con sobrecarga temporal.
- 008 Alertar sobre metas inactivas.
- 009 Consultar alertas activas.
- 010 Descartar la presentación de una alerta sin resolver su condición de origen.
- 011 Deshabilitar tipos de alertas.
- 012 Resolver automáticamente alertas cuya condición de origen haya cesado.
- 013 Presentar la cantidad de días naturales completos consecutivos sin avances registrados oportunamente.
- 014 Activar el modo de recuperación al alcanzar el umbral configurado, una vez por episodio de inactividad.
- 015 Activar manualmente el modo de recuperación.
- 016 Presentar en recuperación las obligaciones financieras que vencieron durante la inactividad y siguen pendientes.
- 017 Presentar en recuperación las actividades vencidas y las ocurrencias incumplidas durante la inactividad.
- 018 Presentar en recuperación las metas inactivas.
- 019 Permitir reprogramar manualmente actividades desde el modo de recuperación.
- 020 Finalizar el modo de recuperación.
- 022 Presentar al ingresar los recordatorios de alertas activas según la periodicidad configurada.

### CFG — Configuración

- 001 Configurar la moneda de presentación de los importes financieros.
- 002 Configurar el umbral de inactividad de metas.
- 003 Configurar la anticipación de vencimientos financieros, aplicable a consultas y alertas.
- 004 Configurar la anticipación de vencimientos de actividades, aplicable a consultas y alertas.
- 005 Configurar el umbral de inactividad para activar recuperación.
- 006 Configurar una estimación de ingreso neto por hora de trabajo remunerado.
- 007 Seleccionar el tema visual.
- 008 Conservar las preferencias entre accesos.
- 009 Registrar categorías de gastos.
- 010 Consultar categorías de gastos.
- 011 Modificar categorías de gastos.
- 012 Archivar categorías de gastos sin eliminar su historial.
- 013 Reactivar categorías archivadas.
- 014 Generar copias de seguridad.
- 015 Restaurar información desde una copia de seguridad.
- 016 Validar la integridad de una copia de seguridad antes de restaurarla.
- 017 Generar copias de seguridad automáticamente.
- 018 Configurar la periodicidad de las copias automáticas.
- 019 Registrar reservas temporales definidas por el usuario mediante duración flexible o intervalo fijo.
- 020 Consultar reservas temporales.
- 021 Modificar reservas temporales.
- 022 Retirar reservas temporales de la configuración vigente, conservando su vigencia histórica.
- 023 Establecer los días de aplicación de cada reserva temporal.
- 024 Configurar excepciones temporales para fechas particulares.
- 025 Identificar configuraciones de reservas que excedan la capacidad temporal del periodo correspondiente.
- 026 Configurar la periodicidad de recordatorios de alertas.
- 027 Conservar las vigencias y valores de configuraciones utilizados en indicadores históricos.
- 028 Consultar las configuraciones aplicables en una fecha.

## 4. Reglas de negocio

Los IDs RN identifican restricciones y cálculos del dominio. Sumas y conteos usan registros válidos del ámbito consultado; contar cada identidad una sola vez. `ND` = no disponible: no sustituir datos desconocidos por cero. Una razón con denominador cero o desconocido es ND. Los porcentajes son 100 × razón. No redondear tiempos a la duración estimada ni alterar registros originales para satisfacer indicadores.

### RN-FIN — Finanzas

- 001 Saldo efectivo de cuenta = saldo de apertura + suma de efectos monetarios posteriores: ingresos y entradas de transferencias positivos, gastos y salidas negativos, ajustes con su signo. No incluir dos veces el saldo de apertura. Un movimiento previsto o simulado no altera este saldo.
- 002 Saldo consolidado = suma de saldos efectivos de cuentas activas (RF-FIN-007). Una transferencia propia conserva el total de las dos cuentas participantes; no es ingreso ni gasto externo.
- 003 Ingresos/gastos del periodo = suma de movimientos efectivos de su tipo con fecha económica en el periodo; flujo neto = ingresos − gastos. Una corrección de saldo no es por sí misma ingreso o gasto. Un abono tiene un único movimiento de salida asociado; sus cargos no generan una segunda salida por el mismo pago.
- 004 Total reconocido de deuda = principal reconocido + intereses/comisiones aplicados + ajustes con signo; pendiente = total reconocido − pagos aplicados. Liquidación porcentual = 100×pagos aplicados/total reconocido si este es positivo, ND si es cero. La deuda está liquidada si el pendiente es cero; cargos nuevos pueden reducir el porcentaje liquidado. Una obligación pendiente conserva su importe no cubierto; es vencida tras su plazo. Los cambios de condiciones no alteran cargos ya aplicados.
- 005 Previsión: pendiente → confirmada o cancelada; solo pendiente admite corrección y confirmación. Una confirmación produce un único movimiento efectivo. Las previsiones confirmadas/canceladas no se suman como pendientes.
- 006 Presupuesto: consumo C = suma de gastos efectivos aplicables en su periodo; límite B; disponibilidad = max(0,B−C); consumo porcentual = 100×C/B; excedido si C>B. Sobrante al cierre = max(0,B−C); no aumenta el presupuesto siguiente ni los saldos. Un periodo finalizado conserva su configuración vigente.
- 007 Gastos hormiga H = suma de gastos efectivos de categoría Hormiga; proporción = 100×H/gasto efectivo total. Distribución por categoría: importe de sus gastos y proporción sobre el gasto total del mismo ámbito.
- 008 Ahorro monetario = suma de cantidades de dinero efectivamente reservadas, sin duplicación. Reservar/liberar no cambia el saldo de la cuenta. Asignar a una meta o transferir ahorro presupuestario exige una operación explícita sobre dinero existente, no un ingreso ficticio.
- 009 En una simulación de compra por importe X, el efecto sobre la liquidez desde su fecha prevista es −X, manteniendo iguales las demás condiciones; consumo hipotético de un presupuesto aplicable = C+X. Ninguna simulación modifica movimientos efectivos.
- 010 Déficit proyectado en fecha d = max(0,−liquidez proyectada(d)); identificar fechas deficitarias aunque el saldo final del horizonte sea positivo.
- 011 Con rendimiento neto aplicable r>0, horas equivalentes de compra = importe/r; horas para cubrir déficit = déficit/r. Si r es desconocido o no positivo, la equivalencia es ND.

- 012 Cargos de deuda: calcular intereses previstos según tasa, periodicidad, base y condiciones particulares configuradas; comisiones según sus condiciones. Solo aplicar al saldo de deuda tras confirmación explícita; cada cargo se confirma una vez. No tratar el cargo previsto como salida efectiva. No modificar cargos ya aplicados al cambiar condiciones.
- 013 Presupuestos generales y particulares pueden compartir gastos para medir consumo individual. No sumar sobrantes superpuestos como ahorros independientes: si el general abarca los particulares, usar su sobrante para el total de ese ámbito, no añadir los de sus particulares.
- 014 Ahorro reservado de cuenta = suma de reservas vigentes; saldo libre = saldo efectivo − reservado. No constituir reservas superiores al dinero existente. Si una salida efectiva consume dinero reservado, registrar la salida real y liberar explícitamente el importe afectado en la misma operación. No asignar dos veces un mismo sobrante presupuestario; una transferencia no constituye por sí sola una nueva aportación de ahorro.
- 015 Proyección desde saldo efectivo de referencia S: L(d)=S+ingresos pendientes previstos hasta d−egresos pendientes previstos hasta d. Incluir obligaciones de deuda por su pendiente y vencimiento; las vencidas son exigibles desde la fecha de referencia. Contar una obligación y su previsión vinculada una sola vez; excluir previsiones confirmadas/canceladas. Admitir previsiones individuales. Compras potenciales solo en simulaciones seleccionadas. Mostrar liquidez total y libre de reservas; capacidad de ahorro proyectada=max(0, ingresos previstos−egresos previstos del periodo).

- 016 Redondeo monetario: mantener precisión decimal en resultados intermedios; determinar cada cargo aplicable en centavos con HALF_UP (empate alejándose de cero), igual para previsto y efectivo equivalente. Sumar importes monetarios determinados sin redondeos adicionales; no reutilizar porcentajes redondeados para presentación como entradas de cálculo.
- 017 Abonos: el usuario establece para cada deuda una permutación de principal, intereses y comisiones; distribuir en ese orden hasta agotar el abono, sin superar el pendiente de cada componente. Independientemente, proponer distribución del mismo abono entre obligaciones pendientes por vencimiento ascendente (desempate estable), modificable antes de confirmar. La suma distribuida a obligaciones no supera el abono ni el pendiente de cada obligación; el remanente reduce deuda aunque no corresponda a una obligación. Ambos repartos describen el mismo pago, no salidas adicionales. Rechazar abonos superiores al pendiente total o no positivos; confirmar repartos y salida como operación indivisible. Las obligaciones no incrementan la deuda reconocida. Conservar repartos aplicados; cambiar condiciones no los altera retroactivamente, salvo corrección explícita.
- 018 Cobertura de obligaciones: O = suma de pendientes vencidos y con vencimiento hasta fecha de corte + anticipación financiera configurada, inclusive, sin duplicar previsiones vinculadas. Recursos totales S=max(0,saldo efectivo consolidado); recursos libres L=max(0,saldo consolidado−reservas aplicables). Coberturas = 100×S/O y 100×L/O, ND si O=0, sin tope de 100%; importe sin cubrir por escenario=max(0,O−recursos). Excluir ingresos futuros y descontar pagos parciales; un saldo consolidado negativo no constituye recursos disponibles.
- 019 Proyección de meta de ahorro: pendiente M=max(0,objetivo−ahorro monetario asignado a esa meta). Si M=0, objetivo monetario alcanzado en la fecha de corte; no confirmar checkpoints. Si M>0, por cada tasa diaria positiva disponible a: días=ceil(M/a), fecha=fecha de corte+días naturales; tasa cero, negativa o desconocida → ND. Histórica: aportaciones netas efectivas a esa meta (aportaciones−retiros) de los tres últimos meses naturales completos y cubiertos / días naturales de esos meses, incluidos días/meses sin aportaciones; si falta cobertura, ND. Proyectada: capacidad de ahorro proyectada del horizonte seleccionado / días naturales del horizonte (duración positiva). Configurada: aportación periódica objetivo / duración de su periodo expresada en días. Escenarios independientes, no garantizan aportaciones ni asignan simultáneamente la misma capacidad a varias metas. No crear movimientos ni confirmar checkpoints.

### RN-MET — Metas

- 001 Sea N el total de checkpoints vigentes de una meta y C el total completado: pendientes = N−C; progreso = 100×C/N si N>0, ND si N=0. Cada checkpoint tiene peso idéntico.
- 002 Cumplimiento derivado = N>0 y C=N. Recalcular al añadir, retirar, confirmar o revertir checkpoints; conservar el historial de cambios. La condición de cumplimiento no sustituye las decisiones explícitas de suspensión/cancelación.
- 003 Checkpoint pendiente ↔ completado exclusivamente por confirmación/reversión del usuario. Registrar cada confirmación. El siguiente pendiente es el primero según el orden vigente. Indicadores asociados y actividades vinculadas no modifican su cumplimiento.
- 004 Meta o checkpoint pendiente con fecha objetivo transcurrida: vencido. Meta activa sin avances durante el umbral configurado: inactiva. Las metas suspendidas, canceladas o completadas no se identifican como metas activas inactivas.
- 005 Tiempo asociado a una meta = suma del tiempo efectivo de sesiones de actividades vinculadas, identificando cada sesión una vez, incluso si tiene varios vínculos con la misma meta. En el total global una sesión se cuenta una sola vez.

- 006 Estados operativos: pendiente (ningún checkpoint completado), en progreso (parte completada), completada (todos completados y N>0). Recalcular en cada cambio de checkpoints. Suspender metas pendientes/en progreso conserva progreso; reactivar devuelve el estado derivado. Cancelar metas pendientes/en progreso/suspendidas conserva historial; no reactivar canceladas. Admitir modificaciones descriptivas de suspendidas/canceladas, pero no avances ni cambios de cumplimiento hasta reactivar; las canceladas no admiten avances.

### RN-ACT — Actividades y capacidad

- 001 Actividad/ocurrencia: cumplimiento confirmado manualmente y reversible. El tiempo empleado, aun superior o inferior a lo estimado, no determina el cumplimiento. Una ocurrencia no cancelada sin confirmación al terminar su ventana queda incumplida y conserva su tiempo efectivo. No confirmar retrospectivamente una ocurrencia incumplida. Canceladas no cuentan como cumplidas.
- 002 Sesión: iniciar → activa; pausar: activa → pausada; reanudar: pausada → activa; finalizar: activa o pausada → finalizada. Inicio/reanudación requieren ausencia de otra sesión activa en el sistema. Finalizar no confirma la actividad.
- 003 Duración efectiva = suma de intervalos de ejecución de una sesión, excluidas pausas; tiempo acumulado = suma de sesiones válidas de la actividad/ocurrencia. Para un periodo considerar solo los tramos efectivos incluidos en él. Resolución de un segundo.
- 004 Duración programada de una actividad = duración de sus bloques sin duplicar superposiciones; tiempo programado de un periodo = duración de la unión de bloques intersectados con el periodo. Una superposición constituye conflicto, no tiempo adicional disponible.
- 005 Reservas fijas: descontar la duración de la unión de intervalos aplicables, no la suma de intervalos superpuestos. Reservas flexibles: descontar su duración aplicable sin asignarles horario fijo. Excepciones por fecha prevalecen sobre recurrencias semanales. Una configuración que exceda el tiempo del periodo debe identificarse; capacidad utilizable no negativa.
- 006 Carga por escenario = 100×tiempo requerido/capacidad; déficit = max(0,requerido−capacidad); sobrecarga si requerido>capacidad. Mostrar escenarios original y ajustado sin modificar planificación ni estimación original.
- 007 Desviación absoluta de actividad completada = tiempo efectivo − estimación original; razón efectiva/original = tiempo efectivo/estimación original si esta es positiva. El ajuste histórico exige al menos cinco registros válidos aplicables y se actualiza al cambiar dichos registros; no usa categorías.
- 008 Objetivo de horas H y horas efectivas remuneradas h: restante = max(0,H−h). Objetivo de ingresos I e ingresos laborales efectivos i: restante = max(0,I−i). Con rendimiento aplicable r>0, horas estimadas restantes = max(0,I−i)/r.

- 009 Sesiones retrospectivas y correcciones no pueden superponer tramos efectivos con los de otras sesiones. Validar antes de guardar, incluso entre dispositivos. El registro retrospectivo conserva la fecha efectiva y la de captura, sin convertir una ocurrencia incumplida en cumplida ni acreditar avance en un día cerrado.
- 010 Actividad pendiente pasa a en progreso cuando registra ejecución positiva; completada por confirmación manual. Revertir devuelve al estado pendiente/en progreso según ejecución. Una actividad independiente vencida sigue pendiente/en progreso hasta resolución. Ocurrencia sin confirmación al cierre pasa a incumplida; no se permite confirmarla posteriormente ni cancelar para borrar el incumplimiento. Canceladas conservan historial. Las sesiones no determinan cumplimiento.
- 011 Factor de ajuste: registros válidos = actividad/ocurrencia completada, no cancelada, estimación original >0, tiempo efectivo >0, sesiones válidas y finalizadas (sin activas/pausadas). Razón r=efectivo/original. Mantener factor global de registros válidos y factor específico por recurrencia; preferir el específico si tiene ≥5 registros, si no el global si tiene ≥5. Sin factor aplicable, usar original como referencia e identificar ausencia de ajuste. No usar categorías. Ordenar por fecha efectiva de cumplimiento y desempatar de forma estable. Inicializar F con mediana de las primeras cinco razones; cada registro posterior F=0.2×r+0.8×F anterior. Recalcular en orden al corregir/retirar datos. Estimación ajustada=original×F; conservar la original y la cantidad de observaciones.
- 012 Esfuerzo restante por escenario: cero si completada; para pendiente/en progreso, estimación aplicable−tiempo efectivo acumulado si la diferencia es positiva. Si falta estimación o la diferencia es ≤0, ND, no cero. El usuario puede actualizar explícitamente el esfuerzo restante; descontar ejecución posterior a esa actualización. No sustituir la estimación original. Una estimación restante agotada vuelve a ND si continúa pendiente. Los agregados con esfuerzo desconocido se identifican como parciales; no afirmar capacidad suficiente con datos incompletos.
- 013 Capacidad total de periodo=max(0,duración real del periodo−unión de reservas fijas−suma de reservas flexibles aplicables). En curso, presentar también capacidad restante desde consulta hasta cierre; descontar solo tramos fijos futuros y, conservadoramente, reservas flexibles del día actual completas si su consumo es desconocido, más las de días futuros. Identificar esta última como estimada. Tiempo libre sin programar descuenta bloques aplicables a la capacidad sin duplicar intervalos ni descontar dos veces reservas fijas; identificar conflictos con reservas.
- 014 Trabajo requerido por escenario: considerar pendientes no canceladas vencidas o con plazo dentro del periodo por todo su esfuerzo restante; si su plazo es posterior o no existe, considerar bloques programados dentro del periodo. No sumar a una misma actividad su restante completo y además sus bloques. Las no programadas sin plazo permanecen en pendientes, fuera de esa carga. En periodos en curso usar esfuerzo pendiente y capacidad restante para evaluar viabilidad futura; distinguir la capacidad total. Mostrar suma conocida y advertencia de parcialidad cuando haya esfuerzo ND.
- 015 Trabajo remunerado: asociar ingresos efectivos y, opcionalmente, gastos directamente atribuibles a las actividades correspondientes, sin doble conteo. Registro válido: actividad/ocurrencia remunerada completada, tiempo efectivo positivo, sesiones válidas y finalizadas, al menos un ingreso efectivo asociado a fecha de corte. Exigir ≥5 identidades válidas del historial aplicable; si no, ND. Rendimiento histórico neto r=(suma de ingresos efectivos asociados−suma de gastos laborales efectivos asociados)/suma de horas efectivas de los mismos registros; contar cada movimiento y tramo una vez, excluir previsiones. Actualizar ante nuevos registros, pagos o correcciones. Presentar por separado rendimiento configurado e histórico cuando estén disponibles; usar cada uno en equivalencias de compra, déficit y objetivo de ingresos. No sustituir ND por cero ni usar una tasa ≤0 para convertir dinero a horas.

### RN-ANA — Analítica e historial

- 001 Conteos de creación y cumplimiento corresponden a las fechas de los eventos respectivos; el avance diario requiere registro oportuno; los indicadores de estado corresponden a la fecha consultada. Cambio neto de pendientes = pendientes al final de la ventana observada − pendientes al inicio. No contar varias veces una misma entidad en un conteo de entidades.
- 002 El tiempo efectivo global es la suma de tramos válidos registrados en el periodo sin doble conteo. No se incluye la duración planificada como ejecución real.
- 003 Comparar únicamente periodos finalizados con cobertura suficiente. Conservar periodos parciales y periodos cubiertos sin resultados; cero eventos registrados no implica ausencia de cobertura ni certifica inactividad fuera del sistema. Variación absoluta entre valores comparables A (anterior) y B (posterior) = B−A.
- 004 Aplicar configuraciones según su vigencia en cada fecha analizada. Cambiar condiciones de deuda o reservas temporales no reinterpreta periodos anteriores con nuevos parámetros. Mantener estimaciones originales independientes de las ajustadas.

- 005 Comparabilidad: misma granularidad (día, semana o mes), mismo indicador y criterios; periodos completos y finalizados. Meses de distinta duración son comparables como totales. Excluir periodos parcialmente cubiertos de comparaciones, no del historial. Variación porcentual=100×(B−A)/A si A≠0 y es conocido; en indicadores porcentuales mostrar además B−A puntos porcentuales.
- 006 Cumplimiento en plazo=100×responsabilidades completadas a más tardar en su fecha límite/comprometidas con plazo en el periodo. Cumplimiento eventual=100×comprometidas completadas a fecha de consulta/comprometidas. Excluir cancelaciones válidas antes del vencimiento; no excluir incumplimientos mediante cancelación posterior. Metas y actividades se miden por separado. Actividades independientes sin plazo cuentan en totales, no en tasas en plazo. Consistencia=100×ocurrencias confirmadas dentro de su ventana/ocurrencias exigibles no canceladas; no contar ocurrencias futuras como exigibles. Distinguir conteos de completadas tarde de cumplimiento oportuno. Para una tasa provisional en periodo en curso usar compromisos ya exigibles a la fecha de corte.
- 007 Correcciones legítimas de registros históricos recalculan los indicadores afectados con la configuración vigente en la fecha histórica y conservan evidencia de corrección. Un cambio de configuración prospectivo no reinterpreta resultados anteriores. El cumplimiento no se acredita retrospectivamente en ocurrencias incumplidas ni el avance diario en días cerrados.

### RN-ALE — Alertas y recuperación

- 001 Avance registrado: confirmación de actividad/checkpoint, tiempo efectivo positivo, horas remuneradas registradas, abono a deuda o aportación monetaria a ahorro. No lo constituyen gasto, alta de responsabilidades, consulta, reprogramación ni cambio de configuración. Deduplicar la misma operación cuando satisface varias condiciones de avance.
- 002 Una alerta activa por condición de origen; activa → resuelta cuando la condición cesa. Descartar su presentación no resuelve la condición. Los recordatorios corresponden a alertas activas y se muestran al ingresar según la periodicidad configurada; no crean alertas equivalentes.
- 003 Recuperación: se activa manualmente o al alcanzar el umbral configurable de días consecutivos sin avances registrados. Puede finalizarse por el usuario. No borra incumplimientos, altera fechas automáticamente ni reinicia mediciones.

- 004 Medir inactividad por días naturales completos consecutivos sin avance registrado en el día, no por intervalos de 24 h desde el último avance. El día en curso no cuenta como incumplido. Usar un calendario local coherente; excluir días anteriores al inicio del seguimiento y el primer día si su cobertura es parcial. Un registro posterior no cambia el resultado de avance de un día cerrado; las sesiones retrospectivas válidas conservan su fecha efectiva para medir tiempo, sin otorgar crédito de avance a esa fecha. No hay penalización adicional.
- 005 Al cesar una condición de alerta, resolverla; si reaparece, generar alerta nueva para el nuevo episodio. Una alerta descartada sigue activa y puede recordarse al ingresar. No emitir notificaciones externas.
- 006 Finalizar recuperación únicamente por acción del usuario. La finalización manual no vuelve a activar recuperación por el mismo episodio de inactividad; un nuevo avance registrado cierra el episodio de inactividad y permite una futura activación por otro episodio. No borrar responsabilidades pendientes al finalizar.

### RN-INT — Integridad y conservación

- 001 Operaciones relacionadas (abono/movimiento, confirmación/previsión, transferencia entre cuentas) son indivisibles: no deben persistir resultados parciales ni referencias huérfanas. Las correcciones de movimientos se reflejan en saldos y obligaciones correspondientes.
- 002 Archivar cuentas/categorías o suspender recurrencias/metas no elimina su historial. Retirar una reserva temporal de la configuración vigente conserva las vigencias anteriores. Conservar ocurrencias incumplidas, tiempo real y cambios de cumplimiento.
- 003 Una proyección, indicador o vista no modifica datos efectivos; Dashboard utiliza el mismo resultado del módulo responsable. Las asociaciones entre dominios no duplican operaciones ni recursos.

- 004 Eliminación: metas/actividades sin historial ni dependencias conservables pueden eliminarse; con historial, cancelar o archivar. Checkpoints sin historial ni dependencias pueden eliminarse; con historial, retirar del alcance vigente conservándolo. No borrar ocurrencias incumplidas por incumplimiento. Movimientos financieros incorrectos se anulan/corrigen; cuentas con movimientos y categorías utilizadas se archivan. Deudas con abonos se archivan o corrigen, sin extinguir obligaciones pendientes por archivar. Recurrencias con historial se suspenden/finalizan conservando registros. Presupuestos finalizados se conservan o corrigen; mantener vigencias históricas de configuración.
- 005 Registrar evidencia de correcciones legítimas (registro afectado, valor anterior/nuevo o anulación y fecha de corrección); los registros incorrectos anulados no participan en indicadores efectivos. No utilizar la corrección para borrar incumplimientos legítimos. Cancelar, archivar y suspender no equivalen a eliminar. No crear referencias huérfanas ni duplicar recursos al retirar vínculos.

- 006 Recurrencias financieras y de actividades: conservar día original del patrón mensual; si no existe en el mes, usar su último día válido, sin alterar el patrón de meses posteriores. Patrón anual del 29 de febrero: usar 28 de febrero en años no bisiestos. Una ocurrencia por periodo del patrón, sin duplicar al regenerar.

## 5. Requisitos no funcionales

Cada ID se completa con `RNF-<prefijo>-<número>`. Los límites temporales se verifican mediante §5.9; son máximos por medición, no promedios. Las reglas RN conservan su obligatoriedad y se prueban por separado; no duplicarlas como RNF.

### REN — Rendimiento

- 001 Abrir la aplicación web hasta que la vista inicial sea utilizable en ≤3 s, con servidor disponible.
- 002 Completar la navegación entre vistas principales en ≤500 ms.
- 003 Confirmar el guardado persistente de un movimiento efectivo válido en ≤500 ms.
- 004 Presentar el resultado inicial de consultas habituales en ≤1 s.
- 005 Presentar el Dashboard con sus indicadores visibles disponibles en ≤2 s.
- 006 Presentar los indicadores seleccionados de un periodo anual en ≤2 s.
- 007 Reflejar en los indicadores visibles afectados una operación confirmada en ≤1 s desde su confirmación.
- 008 Presentar el resultado de una proyección financiera solicitada en ≤2 s.
- 009 Mantener disponible la navegación de consulta durante la generación de copias de seguridad.

### USA — Usabilidad

- 001 Permitir registrar un gasto frecuente en <5 s.
- 002 Permitir registrar un ingreso frecuente en <5 s.
- 003 Permitir registrar una meta básica sin checkpoints en <5 s.
- 004 Permitir registrar una actividad básica en ≤15 s.
- 005 Confirmar cumplimiento de una actividad/ocurrencia con una acción desde su vista operativa.
- 006 Confirmar cumplimiento de un checkpoint con una acción desde su vista operativa.
- 007 Iniciar una sesión con una acción desde su vista operativa si no existe otra activa.
- 008 Pausar una sesión activa con una acción desde su vista operativa.
- 009 Reanudar una sesión pausada con una acción desde su vista operativa si no existe otra activa.
- 010 Finalizar una sesión activa o pausada con una acción desde su vista operativa.
- 011 Acceder a cada módulo principal (Finanzas, Metas y Actividades) desde el Dashboard en ≤2 acciones de navegación.
- 012 No exigir recapturar información válida ya disponible ni ingresar manualmente resultados derivados de registros/configuraciones existentes.
- 016 Identificar cada entrada inválida y el motivo del rechazo.
- 017 Conservar los datos válidos introducidos cuando se rechace una captura por validación.
- 018 Solicitar confirmación explícita antes de ejecutar eliminaciones irreversibles permitidas.
- 019 Diferenciar visualmente controles habilitados y deshabilitados.
- 020 Utilizar los términos del dominio de manera consistente entre vistas para un mismo concepto.

### INT — Interfaz y accesibilidad

- 001 Mantener una navegación principal reconocible y consistente entre vistas para un mismo dispositivo.
- 003 Representar estados de negocio equivalentes con convenciones visuales consistentes.
- 004 Admitir tema claro en todas las vistas.
- 005 Admitir tema oscuro en todas las vistas.
- 006 Mantener contraste texto/fondo ≥4.5:1 para texto normal, en ambos temas.
- 007 Mantener contraste texto/fondo ≥3:1 para texto grande (≥18 pt normal o ≥14 pt en negrita), en ambos temas.
- 008 No utilizar exclusivamente el color para comunicar estados, alertas, errores o cumplimiento.
- 009 Presentar importes con formato monetario consistente y moneda identificable.
- 010 Presentar duraciones con formato consistente y precisión apropiada a su contexto, sin alterar los registros originales.
- 011 Identificar las unidades de los indicadores cuantitativos.
- 012 Identificar el periodo o fecha de corte de los indicadores temporales.
- 013 Permitir operar los controles interactivos mediante teclado, sin depender del ratón.
- 014 Mantener visible el foco de teclado.
- 015 Permitir consultar y operar las funciones del alcance en ordenador sin solapamientos ni recortes de controles.
- 016 Permitir consultar y operar las funciones del alcance en móvil sin solapamientos ni recortes de controles; no exigir desplazamiento horizontal de la página para operaciones básicas (se admite dentro de calendarios, tablas o gráficos que lo requieran).

### FIA — Fiabilidad y recuperación

- 001 Conservar registros confirmados tras cierre y reapertura normales de aplicación/navegador.
- 002 Conservar registros confirmados tras interrupción inesperada y reinicio del proceso servidor, sin depender de un cierre normal.
- 015 Conservar intactos los registros preexistentes si una restauración falla.
- 016 Restaurar todos los registros, relaciones, historial y configuraciones incluidos en una copia válida, con integridad referencial.

### EXA — Exactitud y consistencia

- 001 Representar importes en MXN con dos decimales; respetar la moneda de presentación configurada (no implica conversión de divisas).
- 002 Efectuar aritmética monetaria sin errores acumulados por representación numérica en operaciones expresables en centavos.
- 004 Obtener el mismo resultado derivado ante los mismos registros, configuraciones, periodo y fecha de corte.
- 007 Diferenciar explícitamente valores efectivos, previstos y simulados al presentarlos.

### SEG — Seguridad y privacidad

- 001 Restringir acceso, consulta y modificación de datos a los dispositivos autorizados mediante infraestructura privada; no exponer los servicios de aplicación a conexiones públicas no autorizadas.
- 005 Cifrar las comunicaciones cliente-servidor, también en acceso remoto.
- 006 No transmitir contenido de registros a servicios externos sin autorización explícita del usuario; el transporte cifrado mediante la infraestructura de acceso autorizada no constituye cesión del contenido.
- 008 Validar entradas en el límite que acepta cambios persistentes, sin depender exclusivamente de la validación visual del cliente.
- 009 Impedir que entradas no autorizadas se interpreten como instrucciones ejecutables o alteren consultas/operaciones fuera de su propósito.

### MAN — Mantenibilidad y verificabilidad

- 001 Permitir identificar los artefactos de implementación responsables de cada dominio funcional.
- 004 Disponer de pruebas automatizadas de cada fórmula y regla de negocio determinista, incluyendo condiciones límite y ND cuando corresponda.
- 007 Disponer de pruebas automatizadas de persistencia y operaciones indivisibles que afecten saldos, obligaciones, cumplimiento, sesiones o historial.
- 008 Documentar un procedimiento reproducible para ejecutar la suite automatizada completa y consultar su resultado.
- 009 Registrar errores inesperados con contexto suficiente para identificar la operación afectada, sin incluir contenido financiero personal ni secretos innecesarios para el diagnóstico.
- 010 Permitir identificar la versión desplegada del sistema.
- 011 Conservar registros, relaciones, historial y configuraciones tras actualizar entre versiones declaradas compatibles.

### CAP — Capacidad

- 001 Admitir al menos 100 000 movimientos financieros.
- 002 Admitir al menos 1 000 metas.
- 003 Admitir al menos 10 000 checkpoints.
- 004 Admitir al menos 100 000 ocurrencias de actividades.
- 005 Admitir al menos 100 000 sesiones de ejecución.
- 006 Mantener consultables diez años de historial cuando existan registros válidos correspondientes.

### 5.9. Condiciones de verificación

- **Entorno:** utilizar como referencia el equipamiento y red reales de despliegue/uso, caracterizados antes de implementar y aceptar los RNF de rendimiento. Registrar versión desplegada, cliente/navegador, sistema operativo, CPU, RAM, almacenamiento, configuración de servidor, red (latencia y caudal), zona horaria y dataset. Ejecutar en dispositivos autorizados de ordenador y móvil. Conservar las condiciones para repetir y comparar pruebas. No atribuir resultados a un entorno no medido.
- **Carga:** datos sintéticos válidos, sin datos personales; probar CAP con los volúmenes mínimos coexistentes y distribuidos en diez años, incluidas relaciones e historial. Verificar registro adicional, consulta y conservación de datos. Para REN usar este dataset con un solo usuario; medir por separado acceso local y remoto dentro del entorno de referencia. Consultas habituales: lista inicial de movimientos, metas, actividades y calendario; periodo de un mes cuando proceda. Indicadores anuales: 12 meses; proyección: 90 días, con previsiones y obligaciones. Dashboard: todos los indicadores disponibles en la entrega habilitados.
- **REN:** medir tiempo de pared en el cliente desde la acción hasta resultado utilizable o confirmación persistente; excluir tiempo humano anterior a la acción. REN-001: navegador con caché de aplicación limpia, conexión privada establecida y servidor operativo. Demás operaciones: sesión abierta, tres ejecuciones de familiarización no computadas y 30 mediciones por operación/entorno; REN-001: 30 aperturas independientes. Cada medición debe cumplir su máximo. REN-007: medir desde confirmación hasta valor actualizado sin exigir recaptura ni recarga manual. REN-009: durante copia en curso verificar navegación de consulta exitosa y sin corrupción de datos. Registrar tiempos individuales, máximo y condiciones; no ocultar fallos mediante promedios.
- **USA:** usuario familiarizado con el flujo, datos conocidos, opciones válidas existentes y vista operativa abierta; sin interrupciones externas. En captura medir desde la primera acción de registro hasta confirmación persistente, incluidos escritura y selección; diez registros válidos distintos por tipo y dispositivo. Gasto/ingreso frecuente: importe, cuenta y demás datos mínimos del flujo; meta básica sin checkpoints; actividad básica sin recurrencia, asociaciones ni programación. No contar como éxito una captura incompleta. Para acciones individuales, contar activaciones intencionales (clic, toque o activación por teclado), incluida confirmación adicional si se exige; verificar precondiciones y resultado. Inspeccionar también errores de validación, conservación de entradas y ausencia de recaptura.
- **INT:** inspeccionar vistas y flujos en escritorio (1366×768 CSS px) y móvil (360×800 CSS px), ambos temas, con registros reales de prueba; incluir calendario, captura, configuración y Dashboard. Verificar contraste de texto por luminancia relativa de colores efectivos, teclado, foco, estados sin color, unidades y ausencia de controles inaccesibles. Los umbrales de contraste no equivalen por sí solos a certificar conformidad integral WCAG AA.
- **FIA/EXA:** cerrar y reabrir, interrumpir el servidor después de confirmar escrituras y durante operaciones relacionadas; comparar registros y efectos antes/después. Probar restauración válida y fallida (copia inválida o interrupción); comparar contenido y relaciones. Usar resultados esperados calculados independientemente, casos de cero/ND, valores fraccionarios y acumulación de centavos; comprobar consistencia entre módulos y repetición con misma fecha de corte. Probar invariantes RN con casos normales, límite y rechazo.
- **SEG:** probar acceso autorizado y no autorizado (incluido origen fuera de red privada), lectura y modificación; verificar cifrado de transporte, ausencia de exposición pública y destinos externos no autorizados. Enviar entradas inválidas o manipuladas directamente al límite de persistencia, sin depender del formulario; comprobar rechazo y conservación de datos. Inspeccionar registros de diagnóstico.
- **MAN:** inspeccionar correspondencia entre dominio y artefactos, ejecutar suite documentada y comprobar cobertura de reglas por casos de prueba (no exigir porcentaje de líneas). Provocar error controlado, comprobar versión y ensayar actualización compatible con copia de dataset; comparar datos antes/después.

## 6. Alcance de entregas

Entregas acumulativas; E1 = MVP. La asignación indica la primera entrega que satisface **íntegramente** cada RF; los IDs de E3 con alcance parcial en E1 se detallan abajo. No eliminar RF de entregas posteriores ni implementar funciones excluidas. Todas las RN y RNF aplicables rigen desde que exista la capacidad correspondiente; no posponer integridad, exactitud, privacidad, pruebas, accesibilidad ni conservación histórica.

- **E1 — MVP operativo:** cuentas, movimientos, gastos por categoría, deudas/cargos/obligaciones, previsiones individuales y recurrentes, liquidez y déficits, reservas monetarias básicas; metas/checkpoints; actividades, calendario, recurrencias, sesiones exclusivas, reservas temporales, esfuerzo restante original, indicadores básicos e inactividad diaria; Inicio operativo centrado en agenda diaria, responsabilidades, metas y disponibilidad temporal, con acceso a planificación semanal, anticipación configurable de vencimientos, acceso privado, respaldos y restauración. No incluye presupuestos, compras potenciales, integración con trabajo remunerado, ajuste estadístico, comparaciones históricas especializadas ni modo de recuperación. Cierre: registrar y consultar operaciones de los tres dominios desde ordenador/móvil; conservar datos al reiniciar; demostrar proyección de déficit, carga original y ocurrencia incumplida; restaurar una copia válida y rechazar una inválida; comprobar acceso privado.
- **E2 — Planificación económica integrada:** presupuestos, ahorro presupuestario y asignación a metas, compras potenciales, proyección de meta de ahorro, trabajo remunerado y equivalencias monetarias/temporales; indicadores asociados a metas. Depende de E1 (movimientos, reservas, metas, sesiones y capacidad). Cierre: conciliar presupuestos/ahorros sin doble conteo, simular compras sin alterar saldos y calcular necesidades laborales por ambos rendimientos disponibles.
- **E3 — Analítica adaptativa:** factores global y por recurrencia, estimación ajustada, carga/déficit por ambos escenarios, histórico de factores, comparaciones de periodos elegibles y variaciones. Depende de E1 (estimaciones originales, sesiones, eventos, vigencias, cobertura); acumula E2. Cierre: verificar umbral de cinco registros, actualización y recálculo, ND y resultados parciales, exclusión de periodos no comparables y consistencia del Dashboard.
- **E4 — Seguimiento proactivo:** alertas persistentes, recordatorios internos, recuperación, preferencias del Dashboard. Depende de condiciones financieras/temporales y avances de E1–E3. Cierre: verificar alerta sin duplicados, resolución y reaparición por nuevo episodio, recordatorios al ingresar, recuperación automática/manual sin borrar historial y selección de indicadores.

### 6.1. Asignación de RF

Cada número usa el prefijo RF del módulo; los rangos son inclusivos. Total: 323 RF (E1 222; E2 46; E3 32; E4 23).

| Módulo | E1 | E2 | E3 | E4 |
|---|---|---|---|---|
| FIN | 001–015, 017–020, 024–037, 039–045, 056–057, 066–071, 074–079, 082–085, 092–101 | 046–053, 058–065, 072–073, 080–081, 086–091, 102 | — | — |
| MET | 001–004, 006–007, 009–018, 020–035 | 036–038, 040–041 | — | — |
| ACT | 001–004, 006–021, 024–034, 036–043, 045–050, 059–060, 063–067, 071 | 051–058, 068–069, 072 | 061–062 | — |
| ANA | 001–006, 010–015, 018–024, 029, 033–037, 042–043, 048, 053, 056, 061–063, 067 | 046–047 | 007–009, 016–017, 026–028, 030–032, 038–041, 044–045, 054–055, 057–060, 068 | — |
| DAS | 005–007, 010–012, 014, 016, 019 | — | 008–009, 013, 015, 018, 020 | 017 |
| ALE | 013 | — | — | 001–012, 014–020, 022 |
| CFG | 001–004, 007–025, 027–028 | 006 | — | 005, 026 |

**Cortes parciales E1 → E3:** RF-ACT-061/062, RF-ANA-038–041/068 y RF-DAS-008/009/018/020: E1 implementa esfuerzo restante (incluido global), insuficiencia de programación, requerido, carga, déficit, sobrecarga y estado operativo actual con los indicadores disponibles, exclusivamente con estimación original (incluidos ND/parcialidad y actualización explícita de restante); E3 añade escenario ajustado al estado operativo actual y habilita la consulta de comparaciones/evolución elegibles en Analítica, completa esos RF y verifica ambos. No presentar una estimación ajustada ficticia. RF-ANA-048/053/056/061–063 y RF-DAS-016 operan sobre indicadores disponibles en cada entrega; ampliar cobertura al incorporarlos, sin duplicar fórmulas. Los indicadores asociados (RF-MET-036–038/040/041) y las equivalencias de horas/importe entran en E2; no impedir el cumplimiento de metas por su ausencia en E1.

### 6.2. Orden de construcción y control de cambios

- E1: (1) acceso privado, persistencia, integridad, convenciones temporales y vigencias; (2) cuentas/categorías/movimientos/reservas; (3) metas/checkpoints; (4) actividades, recurrencias, bloques, sesiones y vínculos; (5) reservas temporales/capacidad y carga original; (6) deudas, obligaciones, cargos y previsiones; (7) indicadores/Dashboard, inactividad y respaldo/restauración. Los cortes internos son integrables y comprobables; E1 solo se libera cuando todos estén cerrados.
- E2: presupuestos y asignación de ahorro → trabajo remunerado y rendimientos → compras potenciales, proyecciones de metas e indicadores asociados. E3: comparabilidad y eventos históricos → aprendizaje estadístico → escenarios ajustados y presentación. E4: condiciones y ciclo de alertas → recordatorios → recuperación → preferencias de Dashboard.
- Para cada incremento: delimitar RF/RN/RNF aplicables y dependencias; establecer criterios de aceptación antes de cambiar código; implementar cambios pequeños y verificables con pruebas; revisar integridad, seguridad y regresiones antes de integrar; actualizar documentación y trazabilidad. Los agentes no pueden inventar reglas ni convertir decisiones de implementación en requisitos. No declarar un RF completo si solo se ha implementado su corte parcial.
- Cada entrega conserva datos y compatibilidad con las anteriores; validar instalación/actualización, operaciones críticas, suite de regresión, acceso privado y RNF aplicables en escritorio/móvil. Las mediciones de calidad cubren todas las funciones habilitadas; en E4 se verifican nuevamente con todo el alcance. No desplegar datos reales sin acceso privado y recuperación verificados.

## 7. Aceptación y trazabilidad

### 7.1. Contrato de verificación

Cada RF se asigna a una familia CA en §7.2 y una entrega en §6.1. Cada RN y RNF se asigna a §7.3 y §7.4. Los rangos son inclusivos; cada ID requiere evidencia individual, aunque comparta escenario. Objetivo por dominio: FIN recursos y déficits económicos; MET cumplimiento; ACT planificación y ejecución; ANA medición, precisión y carga; DAS consulta integrada; ALE atención y recuperación; CFG parametrización y continuidad. RNF: calidad transversal.

- Prueba = precondiciones/dataset y fecha de corte + acción + resultado esperado independiente de implementación + resultado observado. Para cada ID ejecutar variantes aplicables de éxito, límite, rechazo y persistencia; rechazar cambios inválidos sin efectos parciales. CRUD: verificar cada operación individual, consulta posterior, identidad, datos no afectados y restricciones de historial. Consultas: contrastar conjuntos/valores exactos, incluidos registros fuera del filtro, vacío y ND cuando proceda. Transiciones: comprobar origen válido, destino y rechazo de transición prohibida.
- Usar las RN como oráculo normativo, no copiar la lógica productiva en las pruebas. Las cifras de las familias son fixtures mínimos, no límites del dominio. Fijar reloj/fecha de corte, vigencias y dataset reproducibles; probar justo antes, en y después de plazos relevantes. Verificar integraciones y repetición de operaciones; cuando haya concurrencia, usar dos dispositivos/sesiones cliente autorizados.
- Evidencia por ID y variante: entrega, versión, identificador de caso, precondiciones, esperado, observado, resultado (aprobado/fallido/no ejecutado/bloqueado/no aplicable con justificación), referencia a prueba y registro de ejecución. No equiparar caso diseñado a caso aprobado. Un requisito con escenarios parciales solo se cierra cuando todos los escenarios de su entrega de cobertura íntegra aprueban.
- Cierre de incremento: todos los RF/RN/RNF aplicables aprobados, sin defectos que incumplan la especificación; regresión de capacidades previas, integridad, acceso privado, respaldo/restauración y compatibilidad verificados según alcance. Si falta una definición necesaria para un oráculo inequívoco, bloquear ese caso y resolverla antes de implementarlo o aceptarlo; no inventar reglas. Cambios de comportamiento requieren aprobación y actualización de especificación, trazabilidad y pruebas.

### 7.2. Familias CA-RF

Cada fila cubre los IDs RF del módulo indicado; RN citadas por prefijo abreviado (p. ej. FIN-001 = RN-FIN-001). Aplicar también reglas transversales pertinentes.

| CA | RF módulo: IDs | RN principales | Oráculo y escenarios mínimos |
|---|---|---|---|
| F01 | FIN: 001–005, 008 | FIN-001/002; INT-002/004 | Alta, consulta y edición: identidad y datos persistentes; archivar retira del uso activo sin borrar movimientos, reactivar recupera acceso operativo; ajuste firmado modifica solo su cuenta. Verificar cada operación por separado. |
| F02 | FIN: 006–007, 009–014, 020 | FIN-001–003; INT-001/005 | A=1000, B=200; gasto 100, ingreso 50 en A, transferencia A→B de 200: A=750, B=400, total=1150. Corregir gasto a 80: total=1170; anularlo: 1250. Consultar cada registro y su evidencia; fecha económica anterior afecta el periodo correspondiente. Rechazar transferencia a sí misma y comprobar atomicidad. |
| F03 | FIN: 015, 017–019, 056–057 | FIN-003/007 | Con gastos de 20 Hormiga y 80 de otra categoría, total hormiga=20 y proporción=20%; sin gastos, proporción ND. Cambiar categoría y verificar cálculo; filtrar periodo, categoría y cuenta por separado con registros incluidos/excluidos. |
| F04 | FIN: 024–036, 075–079, 096–101 | FIN-003/004/012/014/016/017; INT-001/004/005 | Deuda principal 1000, cargo confirmado 100, abono 300: pendiente=800, una salida de 300; cargo previsto no altera saldo; repetir confirmación no duplica cargo. Liquidar pendiente, identificar deuda liquidada; consultar historial y total; probar obligaciones antes/en/después del vencimiento y anticipación configurada, modificar una pendiente. Cambiar tasa no altera cargo confirmado; archivar no extingue obligaciones; eliminación solo sin historial/dependencias. Liquidación=300/1100×100≈27.27%; cargo adicional aumenta denominador, no pagos; total reconocido cero → ND. Principal 10000, intereses 500, comisiones 200, abono 2000: orden comisiones/intereses/principal deja principal 8700 y cargos 0; principal primero deja principal 8000 y cargos 700. Obligaciones 1000/1500/1500: distribución inicial 1000/1000/0; aceptar ajuste válido 500/1500/0; rechazar repartos superiores al pendiente o abono y abono superior a deuda. Una salida por abono, también al corregir. Salida que afecta reserva requiere liberación explícita. |
| F05 | FIN: 037, 039–045, 092–095 | FIN-005/015; INT-001/002/006 | Crear recurrencias de ingreso y gasto, consultar y modificar; generar previsiones según patrón (ver fechas límite de R12), sin duplicar al repetir generación; suspender/reanudar y retirar conservando historial. Alta independiente, consulta, corrección y cancelación pendiente; confirmar una sola vez, excluir cancelada/confirmada de pendientes; rechazar transición inválida. |
| F06 | FIN: 046–053, 080–081, 088–091 | FIN-006/013/014; INT-004 | Presupuesto 1000, gastos 750: disponibilidad 250 y consumo 75%; al cierre ahorro 250, siguiente periodo conserva límite sin arrastre. Con gastos 1200: disponible y ahorro 0, excedido. Consultar/modificar/eliminar según historial. General 1000 incluye particular 400; no sumar sobrantes de ambos. Asignar o transferir ahorro explícitamente sobre fondos reales; repetir asignación no duplica origen; consultar acumulado/pendiente e historial. |
| F07 | FIN: 058–065, 074 | FIN-009/011/014; INT-003 | Crear, consultar, editar y retirar compra pendiente. Compra 300 reduce liquidez simulada en 300; presupuesto con consumo 750 pasa a 1050 en simulación; rendimiento 100/h implica 3 h. Confirmar compra genera un gasto único; simular no cambia datos efectivos. |
| F08 | FIN: 066–073, 102 | FIN-010/011/015/019; ACT-015 | Saldo 500, egreso 800 antes de ingreso 600: mínimo −300 y final 300; informar déficit 300 aunque cierre positivo. Obligación y previsión vinculada cuentan una vez; canceladas/confirmadas excluidas. Con reserva 100, saldo libre inicial 400; ahorro proyectado=max(0, ingresos−egresos). A 100/h, déficit 300 equivale a 3 h; tasa no positiva/ausente → ND. Meta 20000, asignado 5000; al 1-abr-2027, aportaciones netas ene–mar 4500/90 días → 300 días; capacidad proyectada 7500/90 días → 180 días; configurar 4000/30 días → 113 días (redondeo hacia arriba). Fechas esperadas 26-ene-2028, 28-sep-2027 y 23-jul-2027; comprobar por separado, sin crear aportaciones. Tres meses sin cobertura completa → histórico ND; tasa ≤0 → ND; objetivo monetario alcanzado no confirma checkpoints. |
| F09 | FIN: 082–087 | FIN-008/014; INT-003 | Saldo 1000, reservar 400: libre 600 y total 1000; modificar a 500, liberar 100, consultar 400. Rechazar reserva superior al dinero existente. Vincular/desvincular meta sin duplicar saldo ni reserva. |
| M01 | MET: 001–004, 006–007, 009–014 | MET-001/002/004/006; INT-004/005 | Alta sin checkpoints válida y no completada; consultar, modificar, prioridad, fecha y filtrar por estado. Suspender conserva progreso; reactivar recupera estado; cancelar conserva historia y no reactiva. Vencimiento por fecha. Eliminar solo si permitido. Verificar transiciones de M02 y no aceptar avances suspendidos/cancelados. |
| M02 | MET: 015–018, 020–031 | MET-001–003; INT-002/004 | Crear 4 checkpoints, consultar, modificar fecha/orden; 1 confirmado=25%, 3 pendientes, siguiente por orden; 4 confirmados=100% y meta completada. Revertir uno=75%, deja de estar completada; retirar con historial lo conserva; sin checkpoints progreso ND. Consultar historial, fecha de confirmación, vencimiento; no completar por sesión ni indicador. |
| M03 | MET: 032–038, 040–041 | MET-003–005; ALE-001; INT-003 | Consultar último avance/días e inactividad con umbral; suspendidas excluidas. Una sesión de 60 min vinculada por dos caminos cuenta 60 min para la meta. Asociar y retirar mediciones monetaria/temporal/frecuencia, comparar cada valor con fuente, sin alterar cumplimiento. |
| A01 | ACT: 001–004, 006–015, 066–068 | ACT-001/010; INT-002/004/005 | Alta, consulta, modificación, prioridad, plazo, estimación y filtro; vincular/desvincular varias metas y checkpoints sin duplicar actividad; marcar remunerada explícitamente. Completar manualmente con 1 h real y 2 h estimadas, revertir según ejecución; cancelar sin borrar historial; vencida independiente sigue pendiente; eliminar solo sin historial/dependencias. |
| A02 | ACT: 016–021, 024–027, 059–062, 071 | ACT-004–006/012–014 | Asignar dos bloques 09–11 y 10–12: unión 3 h y conflicto; consultar día/semana/mes y bloques por actividad; reprogramar y retirar sin eliminar actividad; identificar sin programación. Día 24 h, reservas fijas 6 h y flexibles 2 h: capacidad 16 h. Pendiente estimada 3 h con 4 h ejecutadas: restante ND; actualizar restante a 2 h y ejecutar 0.5 h: 1.5 h, original intacta. Programación restante 1 h resulta insuficiente; aplicar escenarios según entrega. |
| A03 | ACT: 028–034, 036–038 | ACT-001/010; ANA-006; INT-002/004/006 | Configurar, consultar y modificar patrón recurrente; generar una ocurrencia por ventana aunque se repita operación (ver fechas límite de R12); suspender/reanudar/retirar sin borrar anteriores. Dos exigibles confirmadas y una incumplida: tasa 2/3; futura excluida. Cierre sin confirmación conserva tiempo real y no admite confirmación retrospectiva. |
| A04 | ACT: 039–043, 045–050, 063–065 | ACT-002/003/007/009/010; INT-001 | Sesión 09–09:40 y 10–11:00: 100 min efectivos; pausar, reanudar, finalizar (activa o pausada), consultar historial/activa. Dos clientes intentan iniciar/reanudar: solo uno activo. Rechazar solapamiento efectivo retrospectivo; corregir sin falsear avance cerrado. Actividad completada con original 120 min y efectivo 100: desviación −20 min; guardar fecha de confirmación y no completar por finalizar sesión. |
| A05 | ACT: 051–058, 069, 072 | ACT-008/015; FIN-011 | Objetivos 10 h y 1000; trabajo del periodo 4 h, ingreso 600, gasto 100: restan 6 h y 400. Historial de cinco trabajos válidos: horas 1/5/2/4/8 y netos 300/500/300/400/800 → 2300/20=115/h; cuatro registros → ND. Ingreso pendiente 400 → 400/115 h; tasa configurada 100/h → 4 h. Excluir sesiones abiertas, no completadas, tiempo cero e ingresos solo previstos; actualizar al corregir/pagar; no duplicar vínculos; tasa ausente/no positiva → equivalencia ND. |
| N01 | ANA: 001–010 | FIN-003/004/007/015/018; ANA-003/005 | Ingresos 1000 y gastos 400 (100 Hormiga): flujo 600 y proporción Hormiga 25%; contrastar categoría y reducción de deuda con saldos de referencia. Saldo 8000, reservado 3000, obligaciones exigibles 6000: coberturas 133.33% y 83.33%, faltantes 0 y 1000; excluir ingresos previstos, obligaciones fuera del horizonte y duplicados; pago parcial reduce pendiente; O=0 → ND; saldo consolidado negativo → cobertura 0 si O>0. Comparar gastos/ingresos/Hormiga de periodos elegibles; cero anterior → variación relativa ND. |
| N02 | ANA: 011–019 | MET-001–006; ANA-001/005/006 | Fixture de metas creadas/completadas/canceladas y checkpoints confirmados en fechas conocidas; contar cada identidad/evento según indicador, inactivas a fecha de corte, días distintos con avance y comparar periodos elegibles. 4 metas comprometidas, 3 cumplidas en plazo: tasa 75%; sin compromisos ND. |
| N03 | ANA: 020–024, 029–037, 067 | ACT-001/003/010; ANA-001–003/005/006 | 12 compromisos exigibles: 7 a tiempo, 2 tarde, 3 pendientes: oportuno 7/12, eventual 9/12, tarde 2. Excluir cancelación válida previa y no excluir incumplimiento posterior. Consultar creadas, programadas (identidades únicas), pendientes, vencidas, antigüedad, tiempo efectivo y consistencia; 4 pendientes al inicio, 6 al cierre: +2. Comparar conteos/tiempo/tasa solo entre periodos elegibles. |
| N04 | ANA: 026–028, 057–060 | ACT-007/011; ANA-004/007 | Cuatro registros válidos: sin factor. Cinco razones 1,2,3,4,5: mediana=3; sexta razón 1: factor 2.6; original 2 h → 5.2 h. Preferir factor específico suficiente; si no, global suficiente; si ninguno, original sin ajuste. Excluir no completadas, tiempos no positivos y sesiones abiertas. Corregir/retirar y recalcular en orden, consultar historial y número de observaciones. |
| N05 | ANA: 038–047, 068 | ACT-006/012–015; ANA-003/005 | Capacidad 10 h, requerido 12 h: carga 120%, déficit 2 h, sobrecarga; escenario ajustado 15 h: 150%, déficit 5 h. Capacidad cero → razón ND, déficit positivo si requerido>0. Incluir vencidas/plazo del periodo y bloques de otras pendientes sin duplicar; excluir sin plazo ni bloques; identificar estimaciones ausentes y próximos vencimientos. Esfuerzo ND → parcial y no declarar suficiencia. Comparar pendientes/déficit elegibles; objetivo laboral 12 h con 10 h restantes → 120% e insuficiencia. Para 068: pendientes con restante conocido de 2 h y 3 h (una sin plazo ni bloque), otra con ND, completada con 4 h e incumplida definitiva con 1 h; total conocido global 5 h, parcial por ND, sin duplicar vínculos o bloques. Verificar original y ajustado según entrega, cero con ninguna pendiente y no sumar capacidades históricas. |
| N06 | ANA: 048, 053–056, 061–063 | ANA-003–005/007; INT-003 | Seleccionar familia/periodo; consultar histórico, datos insuficientes, periodos en curso y parciales. Dos periodos completos de misma granularidad con 10 y 15: +5/+50%; anterior cero → relativa ND. Excluir comparación parcial/en curso; conservar cero cubierto; corregir registro histórico recalcula sin usar configuración futura. |
| D01 | DAS: 005–020 | INT-003; ANA-003/005; ACT-006/012/013/014 | Para 005–012, 014 y 018–020 contrastar valor/lista/periodo con el módulo propietario sobre el mismo fixture y corte; incluir ND, ceros y escenarios disponibles. 005 presenta el día por defecto y permite consultar la semana en Actividades; 007 distingue tiempo programado y capacidad sin programar conforme a RN-ACT-013. 013/015 abren las comparaciones de semanas elegibles en Analítica, sin reproducirlas en Inicio; 018 coincide con ANA-068; 019 cuenta cada pendiente una vez por indicador; 020 integra pendientes vigentes y disponibilidad/carga actual, remite la evolución a Analítica y no suma capacidad pasada ni limita el esfuerzo global a la semana. 016 abre registros de origen; 017 cambia selección sin ofrecer indicadores financieros ni históricos y conserva significado. Inicio no presenta resumen financiero ni comparaciones históricas ni duplica cálculos. |
| L01 | ALE: 001–012, 022 | ALE-002/005 | Provocar y resolver por separado cada condición 001–008: una alerta activa, sin duplicados al repetir evaluación. Consultar 009; descartar 010 sin resolver; deshabilitar tipo 011; al cesar resolver 012; al reaparecer nuevo episodio. 022: recordar al ingresar cuando corresponda, sin crear alerta nueva ni notificar fuera de la app. |
| L02 | ALE: 013–020 | ALE-001/003/004/006; ACT-009/010 | Tres días naturales completos sin avance con umbral 3: activar una vez; día en curso no cuenta. Registrar tiempo positivo oportunamente rompe racha; gasto/consulta no. Registro retrospectivo no acredita día cerrado. Activar manualmente; listar obligaciones vencidas pendientes, actividades vencidas/incumplidas y metas inactivas; reprogramar por acción explícita. Finalizar manualmente; no reactivar por mismo episodio. |
| C01 | CFG: 001–013, 026 | ALE-002/004/006; MET-004; INT-002 | Configurar moneda de presentación sin conversión, umbrales, anticipaciones, rendimiento, tema y periodicidad de recordatorios; consultar efecto en operación correspondiente y conservar preferencias entre accesos. Crear, consultar, editar, archivar/reactivar categoría sin borrar gastos históricos. Verificar cada parámetro de manera independiente. |
| C02 | CFG: 014–018 | INT-001/002/005 | Generar copia manual y automática según periodicidad configurada; validar copia íntegra e inválida; restaurar en entorno de prueba y comparar todos los datos, relaciones y vigencias; fallo no altera registros existentes. |
| C03 | CFG: 019–025, 027–028 | ACT-005/013; ANA-004/007; INT-002 | Alta/consulta/modificación/retiro de reserva fija y flexible, días aplicables y excepción por fecha. Intervalos fijos 00–06 y 05–07: unión 7 h; flexible 2 h: capacidad 15 h. Excepción prevalece; reservas >24 h identificadas y capacidad 0. Consultar vigencia anterior tras modificación/retiro: conserva valor histórico. |

### 7.3. Familias CA-RN

| CA | RN módulo: IDs | CA-RF relacionadas | Verificación mínima adicional |
|---|---|---|---|
| R01 | FIN: 001–003, 005, 008–009, 014, 016 | F01/F02/F05/F07/F09 | Confirmación repetida y transferencias concurrentes: efectos únicos, balance exacto, reservas respaldadas; fallo de una parte revierte toda operación. HALF_UP: 1.005→1.01, −1.005→−1.01; 333.33×2.5%=8.33325→8.33; dos cargos de 0.005 determinados por separado suman 0.02. |
| R02 | FIN: 004, 012, 017 | F04 | Cargo previsto/confirmado, abono, modificación prospectiva y corrección; verificar pendiente y no duplicar salida. |
| R03 | FIN: 006–007, 013 | F03/F06 | Cero, límite exacto, exceso, superposición general/particular; no duplicar sobrante. |
| R04 | FIN: 010–011, 015, 018–019 | F08/A05/N01 | Déficit intermedio, obligación/previsión vinculadas, tasa cero/ND y escenarios con reservas. |
| R05 | MET: 001–006 | M01–M03 | Cero checkpoints, cumplimiento completo y reversión, suspensión/cancelación, tiempo con múltiples vínculos. |
| R06 | ACT: 001–003, 009–010 | A01/A03/A04 | Cierre de ventana, exclusión mutua incluso entre dispositivos, pausa, solapamientos y corrección tardía. |
| R07 | ACT: 004–006, 012–014 | A02/N05/C03 | Unión de intervalos, excepción, capacidad restante, estimación agotada y carga parcial. |
| R08 | ACT: 007, 011 | A04/N04 | Razones válidas, mínimo cinco, actualización exponencial, retiro y factor específico/global. |
| R09 | ACT: 008, 015 | A05/F08 | Objetivos y neto por hora, escenarios, ND y no duplicación de vínculos. |
| R10 | ANA: 001–007 | N01–N06/D01 | Eventos frente a estados, periodo parcial/cero, tasas, corrección y vigencia histórica; usar oráculo independiente. |
| R11 | ALE: 001–006 | L01/L02 | Avance oportuno, día cerrado, ciclo de alerta y recuperación una vez por episodio. |
| R12 | INT: 001–006 | F02/F04/F05/M01/M02/A01/A03/C02/C03 | Interrumpir escritura compuesta; ninguna referencia huérfana. Comparar historial tras archivo/cancelación; corrección conserva evidencia; vistas y simulaciones no mutan registros efectivos. Para ambas recurrencias: día 31 → 28-feb-2027, 31-mar-2027, 30-abr-2027 y 29-feb-2028; anual 29-feb → 28-feb-2027 y 29-feb-2028; no duplicar ni cambiar el patrón original. |

### 7.4. Familias CA-RNF

| CA | RNF categoría: IDs | Verificación |
|---|---|---|
| Q01 | REN: 001–009 | §5.9 REN: cada operación y entorno, máximo por medición; comprobar consulta durante respaldo. |
| Q02 | USA: 001–012, 016–020 | §5.9 USA: diez capturas por tipo/dispositivo; cada tiempo dentro de límite; contar acciones por flujo; verificar rechazo, preservación, confirmación y consistencia. |
| Q03 | INT: 001, 003–016 | §5.9 INT: cada vista/tema/dispositivo; medir contraste y verificar teclado, foco, unidades, formatos, controles y navegación. |
| Q04 | FIA: 001–002, 015–016 | §5.9 FIA: reinicios normal/inesperado, copia válida e inválida/interrumpida; comparar contenido y relaciones. |
| Q05 | EXA: 001–002, 004, 007 | §5.9 EXA: 10 000×0.10=1000.00 MXN; redondeo conforme R01; misma entrada y corte, mismo resultado; diferenciar efectivo/previsto/simulado. |
| Q06 | SEG: 001, 005–006, 008–009 | §5.9 SEG: negar acceso externo no autorizado, verificar cifrado y destinos; entradas inválidas/manipuladas no modifican datos ni ejecutan instrucciones. |
| Q07 | MAN: 001, 004, 007–011 | §5.9 MAN: inspección de correspondencia, suite reproducible, evidencia de pruebas RN/persistencia, diagnóstico sin datos sensibles, versión y actualización compatible. |
| Q08 | CAP: 001–006 | §5.9 Carga: volúmenes mínimos coexistentes, diez años consultables y operación adicional válida; verificar persistencia. |

### 7.5. Control de línea base

La línea base identifica 323 RF, 59 RN y 67 RNF. Mantener IDs estables; aprobar cambios semánticos antes de modificar alcance, oráculos o asignación a entregas. Aprobación documental no significa software implementado ni pruebas ejecutadas. En cada entrega contrastar el catálogo vigente con las evidencias individuales y aplicar §6.1 para determinar el alcance completo; un ID bloqueado no cuenta como satisfecho.
