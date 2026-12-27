# Life OS — Diseño

Versión 0.38 | Diseño funcional cerrado; diseño de experiencia e interfaces en curso.

Documento incremental de diseño para el desarrollo asistido por agentes. Complementa `LifeOS_Consolidación.md` (línea base de requisitos v1.6), que conserva la autoridad sobre el comportamiento, alcance, reglas de negocio y criterios de aceptación.

## Criterios de documentación

- Registrar especificaciones concretas y decisiones vigentes, sin repetir requisitos, fórmulas ni criterios ya documentados.
- Mantener contenido breve, objetivo y suficiente para diseñar e implementar el sistema.
- Referenciar los IDs RF, RN y RNF cuando corresponda; conservar las entregas E1–E4 y sus cortes parciales.
- Distinguir decisiones aprobadas de propuestas pendientes. No introducir cambios de requisitos sin aprobación.
- Completar cada fase conforme se valide su contenido; integrar las decisiones finales sin conservar discusiones ni alternativas descartadas en este documento.

## Estado de diseño

| Fase | Estado |
|---|---|
| 1. Diseño funcional | Completado |
| 2. Diseño de experiencia e interfaces | En curso (2.1–2.3 aprobados; 2.4–2.5 pendientes) |
| 3. Diseño arquitectónico | Pendiente |
| 4. Diseño de persistencia | Pendiente |
| 5. Validación tecnológica | Pendiente |
| 6. Infraestructura y desarrollo asistido | Pendiente |
| 7. Planificación de implementación | Pendiente |

## 1. Diseño funcional

Definir las interacciones del usuario con el sistema mediante historias de usuario y flujos de interacción prioritarios, sin anticipar la implementación técnica ni el diseño visual.

### 1.1. Mapa funcional

Agrupación funcional consolidada, derivada de la línea base de requisitos. No representa todavía pantallas, navegación ni módulos de código.

| Área | Funcionalidades |
|---|---|
| Finanzas (FIN) | Cuentas y movimientos; deudas, obligaciones y abonos; previsiones; presupuestos; ahorro y reservas monetarias; compras potenciales; simulaciones y proyecciones. |
| Metas (MET) | Gestión de metas y checkpoints; cumplimiento; historial de progreso; indicadores asociados. |
| Actividades (ACT) | Responsabilidades y recurrencias; calendario y bloques; sesiones de ejecución; esfuerzo restante y capacidad; trabajo remunerado. |
| Analítica (ANA) | Indicadores financieros, metas, ejecución y consistencia; carga y déficit temporal; comparaciones históricas y ajuste de estimaciones. |
| Dashboard (DAS) | Agenda diaria y planificación operativa, disponibilidad, seguimiento de responsabilidades y metas; acceso a registros de origen y a análisis histórico en Analítica. |
| Alertas y recuperación (ALE) | Vencimientos, déficits, sobrecarga, inactividad, recordatorios y modo de recuperación. |
| Configuración (CFG) | Preferencias, parámetros de negocio, categorías de gastos, reservas temporales, vigencias y respaldo/restauración. |

### 1.2. Historias de usuario

Agrupar necesidades por funcionalidad. Redactar cada HU con la estructura «Como [usuario], quiero [acción] para [resultado]». Los IDs RF se indican por número dentro del área correspondiente; los rangos son inclusivos. Las HU no sustituyen las reglas ni los criterios de aceptación de la línea base.

#### Finanzas (FIN) — aprobadas

| HU-FIN | Historia de usuario | Entrega | RF-FIN |
|---|---|---|---|
| 01 | Como usuario, quiero gestionar mis cuentas bancarias y de efectivo, consultar sus saldos individuales y consolidados y mantener su historial para conocer el dinero disponible. | E1 | 001–007 |
| 02 | Como usuario, quiero registrar ingresos, gastos categorizados, transferencias propias y ajustes, incluso con fecha económica anterior para mantener actualizados mis registros financieros. | E1 | 008–011, 015, 020 |
| 03 | Como usuario, quiero consultar y filtrar movimientos, corregir o anular errores sin perder evidencia y medir gastos hormiga para entender y verificar mis gastos. | E1 | 012–014, 017–019, 056–057 |
| 04 | Como usuario, quiero gestionar deudas y sus obligaciones, consultar pendientes, vencimientos, porcentaje liquidado e historial de pagos para saber qué debo y cuándo pagarlo. | E1 | 024–027, 029–035, 077–079, 099 |
| 05 | Como usuario, quiero configurar intereses y comisiones por deuda, revisar cargos previstos y confirmar los aplicados para reconocer correctamente sus costes. | E1 | 075–076, 096–097 |
| 06 | Como usuario, quiero registrar abonos, definir el orden de aplicación y revisar el reparto entre obligaciones antes de confirmar para reducir mis deudas sin capturar dos veces el mismo pago. | E1 | 028, 036, 100–101 |
| 07 | Como usuario, quiero configurar y administrar recurrencias financieras para generar previsiones de ingresos y gastos habituales sin repetir capturas. | E1 | 037, 039–042, 044–045 |
| 08 | Como usuario, quiero registrar previsiones individuales, consultar, corregir, cancelar o confirmar las pendientes para mantener diferenciadas las operaciones futuras y efectivas. | E1 | 043, 092–095 |
| 09 | Como usuario, quiero reservar, consultar, modificar y liberar dinero de mis cuentas, identificando la reserva afectada por una salida para distinguir ahorro monetario y dinero libre. | E1 | 082–085, 098 |
| 10 | Como usuario, quiero consultar ingresos y gastos previstos, proyectar liquidez, detectar déficits durante el horizonte y simular escenarios para anticipar necesidades y capacidad de ahorro sin alterar mis registros efectivos. | E1 | 066–071, 074 |
| 11 | Como usuario, quiero gestionar presupuestos y consultar consumo, disponibilidad, excesos, historial y sobrantes al cierre para controlar el gasto por periodo y conocer el ahorro presupuestario asignable. | E2 | 046–053, 080–081, 088–089 |
| 12 | Como usuario, quiero vincular o desvincular reservas de metas de ahorro, asignar sobrantes presupuestarios sobre dinero existente y transferir esos recursos explícitamente para destinar fondos reales a mis objetivos sin duplicarlos. | E2 | 086–087, 090–091 |
| 13 | Como usuario, quiero gestionar compras potenciales, evaluar su impacto en liquidez, presupuesto y horas de trabajo y confirmar las realizadas para decidir si puedo asumirlas antes de registrar el gasto. | E2 | 058–065 |
| 14 | Como usuario, quiero consultar las horas estimadas de trabajo remunerado necesarias para cubrir un déficit para traducir la necesidad económica en esfuerzo temporal. | E2 | 072 |
| 15 | Como usuario, quiero configurar la aportación periódica objetivo y consultar las fechas proyectadas de alcance de una meta de ahorro por los escenarios disponibles para estimar cuándo podría alcanzar el importe deseado. | E2 | 073, 102 |

Cobertura de RF-FIN: 95/95 agrupados (68 E1; 27 E2). Historias aprobadas; organizan el comportamiento existente sin introducir requisitos nuevos ni acreditar implementación.

#### Metas (MET) — aprobadas

| HU-MET | Historia de usuario | Entrega | RF-MET |
|---|---|---|---|
| 01 | Como usuario, quiero crear, consultar, modificar y eliminar metas cuando sea permitido, asignarles prioridad y fecha objetivo para organizar mis objetivos personales. | E1 | 001–004, 006–007 |
| 02 | Como usuario, quiero suspender, reactivar y cancelar metas, filtrarlas por estado e identificar las vencidas para gestionar cuáles requieren mi atención. | E1 | 009–011, 013–014 |
| 03 | Como usuario, quiero crear, consultar, modificar, retirar y ordenar los checkpoints de una meta y establecer sus fechas objetivo para organizar los pasos necesarios para alcanzarla. | E1 | 015–018, 020–021 |
| 04 | Como usuario, quiero confirmar o revertir manualmente el cumplimiento de mis checkpoints con registro de la fecha de confirmación y actualización automática del cumplimiento de la meta para mantener un seguimiento fiel de mis avances. | E1 | 012, 022–024 |
| 05 | Como usuario, quiero consultar el siguiente checkpoint pendiente, los vencidos, la cantidad de completados y pendientes, el porcentaje y el historial de progreso para conocer cuánto me falta y cómo he avanzado. | E1 | 025–031 |
| 06 | Como usuario, quiero consultar la fecha y los días transcurridos desde mi último avance e identificar mis metas activas sin avances durante el umbral configurado para reconocer cuáles he dejado de atender. | E1 | 032–034 |
| 07 | Como usuario, quiero consultar el tiempo efectivo acumulado de las actividades vinculadas a cada meta para conocer cuánto tiempo he dedicado a mis objetivos sin duplicar sesiones. | E1 | 035 |
| 08 | Como usuario, quiero asociar, retirar y consultar indicadores monetarios, de duración o frecuencia de una meta para medir resultados cuantitativos sin modificar automáticamente el cumplimiento de mis checkpoints. | E2 | 036–038, 040–041 |

Cobertura de RF-MET: 37/37 agrupados (32 E1; 5 E2). Historias aprobadas; no se introducen requisitos nuevos.

#### Actividades (ACT) — aprobadas

| HU-ACT | Historia de usuario | Entrega | RF-ACT |
|---|---|---|---|
| 01 | Como usuario, quiero crear, consultar, modificar y eliminar actividades cuando sea permitido, asignarles prioridad, fecha límite y duración estimada original para organizar mis responsabilidades. | E1 | 001–004, 006–008 |
| 02 | Como usuario, quiero vincular y desvincular actividades de una o más metas y checkpoints para relacionar mis responsabilidades con mis objetivos. | E1 | 009–010, 066–067 |
| 03 | Como usuario, quiero consultar actividades por cumplimiento, confirmar o revertir manualmente su cumplimiento, cancelar y detectar vencimientos para gestionar mis pendientes sin borrar incumplimientos previos ni confirmar ocurrencias incumplidas retrospectivamente. | E1 | 011–015, 050 |
| 04 | Como usuario, quiero asignar, consultar, reprogramar y retirar bloques temporales de una actividad u ocurrencia para organizar cuándo la realizaré y conocer su duración programada. | E1 | 016–018, 059–060 |
| 05 | Como usuario, quiero consultar mi calendario diario, semanal y mensual, identificar superposiciones y actividades sin programación y conocer el tiempo programado y la capacidad total y restante para organizar mi disponibilidad real. | E1 | 019–021, 024–027 |
| 06 | Como usuario, quiero configurar, consultar, modificar, suspender, reanudar y retirar recurrencias de actividades para generar ocurrencias individuales sin repetir capturas ni perder su historial. | E1 | 028–034 |
| 07 | Como usuario, quiero consultar el historial de ocurrencias, sus tiempos efectivos, incumplimientos y tasa de cumplimiento por actividad recurrente para medir mi constancia. | E1 | 036–038 |
| 08 | Como usuario, quiero iniciar, pausar, reanudar, finalizar y consultar sesiones cronometradas, con una sola sesión activa y registro automático del tiempo efectivo sin pausas, para medir el tiempo real de ejecución. | E1 | 039–043, 063–065 |
| 09 | Como usuario, quiero registrar sesiones retrospectivas, corregir tiempos sin superposiciones y consultar el historial, el tiempo efectivo acumulado y su desviación respecto a la estimación original para mantener registros de ejecución precisos sin acreditar avances en días cerrados ni alterar incumplimientos. | E1 | 045–049 |
| 10 | Como usuario, quiero consultar y actualizar explícitamente el esfuerzo restante sin sustituir la estimación original e identificar cuando el tiempo programado restante sea insuficiente para ajustar mi planificación con información realista. | E1 parcial; E3 completo | 061–062, 071 |
| 11 | Como usuario, quiero identificar actividades remuneradas y vincular sus ingresos y gastos laborales efectivos para relacionar mi trabajo con los resultados económicos que genera. | E2 | 068–069, 072 |
| 12 | Como usuario, quiero establecer objetivos de horas e ingresos laborales, consultar lo alcanzado y lo pendiente, el rendimiento neto histórico por hora y las horas estimadas necesarias para alcanzar el objetivo de ingresos para planificar mi trabajo remunerado. | E2 | 051–058 |

HU-ACT-10: RF-ACT-071 se completa en E1; RF-ACT-061/062 se cubren parcialmente en E1 con el escenario original y completamente en E3 al incorporar el ajustado. Mostrar ND cuando no se pueda determinar el esfuerzo restante.

Cobertura de RF-ACT: 66/66 agrupados (53 E1; 11 E2; 2 E3). Historias aprobadas; no se introducen requisitos nuevos.

#### Integraciones entre dominios (INT) — aprobadas

Estas HU transversales relacionan funcionalidades existentes; no constituyen un módulo adicional ni incrementan el total de RF cubiertos. Los RF referenciados conservan su área y entrega originales.

| HU-INT | Historia de usuario | Entrega | Referencias |
|---|---|---|---|
| 01 | Como usuario, quiero vincular mis actividades a metas y checkpoints y consultar el tiempo efectivo dedicado a cada meta para relacionar mi ejecución con mis objetivos sin duplicar sesiones ni acreditar automáticamente checkpoints. | E1 | RF-ACT-009/010/066/067; RF-MET-022/035; RN-MET-003/005 |
| 02 | Como usuario, quiero vincular reservas monetarias y asignar ahorro presupuestario a metas de ahorro, así como consultar la fecha proyectada de alcance de su importe objetivo, para planificar mis objetivos económicos con dinero existente sin duplicar recursos ni confirmar checkpoints automáticamente. | E2 | RF-FIN-073/086/087/090/091/102; RN-FIN-008/014/019 |
| 03 | Como usuario, quiero consultar indicadores monetarios, de duración y de frecuencia de mis metas a partir de movimientos financieros, sesiones registradas y actividades completadas para medir sus resultados sin recapturar datos ni modificar su cumplimiento. | E2 | RF-MET-036–038/040/041; RN-MET-003; RN-INT-003 |
| 04 | Como usuario, quiero vincular ingresos y gastos laborales efectivos con actividades remuneradas y consultar su rendimiento neto histórico por hora para relacionar el tiempo trabajado con el dinero obtenido, sin duplicar movimientos ni horas. | E2 | RF-ACT-053/055/057/068/069/072; RN-ACT-015 |
| 05 | Como usuario, quiero consultar las equivalencias en horas de compras potenciales, déficits financieros y objetivos de ingresos, y contrastar mis objetivos de trabajo remunerado con mi capacidad temporal restante, para planificar el esfuerzo necesario sin que el sistema genere actividades automáticamente. | E2 | RF-FIN-063/072; RF-ACT-024/051–058; RF-ANA-046/047; RN-FIN-011; RN-ACT-008/015 |
| 06 | Como usuario, quiero que los avances registrados en Finanzas, Metas y Actividades alimenten el seguimiento de inactividad para reconocer mi constancia sin registrar el mismo avance varias veces ni acreditar días cerrados retrospectivamente. | E1 | RF-ALE-013; RN-ALE-001/004; RN-INT-003 |

Las asociaciones y consultas no modifican datos de origen ni generan operaciones duplicadas. La acreditación de avances y cumplimiento conserva las reglas específicas de cada dominio.

#### Analítica (ANA) — aprobadas

| HU-ANA | Historia de usuario | Entrega | RF-ANA |
|---|---|---|---|
| 01 | Como usuario, quiero consultar mis ingresos, gastos, distribución por categoría, flujo neto, reducción de deuda y cobertura monetaria de obligaciones próximas y vencidas con saldo total y libre de reservas para evaluar mi situación financiera. | E1 | 001–006, 010 |
| 02 | Como usuario, quiero consultar la cantidad de metas creadas, completadas, canceladas e inactivas, los checkpoints completados, los días con avances y la tasa de cumplimiento en plazo para evaluar mi progreso hacia mis objetivos. | E1 | 011–015, 018–019 |
| 03 | Como usuario, quiero consultar las actividades completadas, programadas y completadas fuera de plazo, el tiempo efectivo total y las tasas de cumplimiento oportuno, eventual y de ocurrencias recurrentes para evaluar mi ejecución y constancia. | E1 | 020–024, 029, 067 |
| 04 | Como usuario, quiero consultar las actividades creadas, pendientes, vencidas y próximas a vencer, su antigüedad, las que carecen de estimación y el cambio neto de pendientes para conocer la acumulación de responsabilidades. | E1 | 033–037, 042–043 |
| 05 | Como usuario, quiero consultar indicadores por familia y periodo, incluyendo periodos en curso o parcialmente cubiertos e identificando datos insuficientes o no determinables para interpretar los resultados según la información realmente disponible. | E1 | 048, 053, 056, 061–063 |
| 06 | Como usuario, quiero consultar el esfuerzo requerido conocido por periodo, el esfuerzo restante global, la carga, el déficit y la sobrecarga temporal por escenario e identificar resultados parciales para evaluar si mis responsabilidades caben en el tiempo disponible. | E1 parcial; E3 completo | 038–041, 068 |
| 07 | Como usuario, quiero consultar la proporción de mi capacidad temporal restante necesaria para alcanzar mis objetivos de trabajo remunerado e identificar los que la exceden para evaluar su viabilidad. | E2 | 046–047 |
| 08 | Como usuario, quiero comparar periodos finalizados con cobertura suficiente y consultar la evolución de gastos, ingresos, gastos hormiga, metas, checkpoints, actividades completadas, tiempo efectivo, cumplimiento, pendientes y déficit temporal para identificar cambios en mi situación y progreso. | E3 | 007–009, 016–017, 030–032, 044–045, 054–055 |
| 09 | Como usuario, quiero consultar la relación entre duración real y original, las estimaciones ajustadas, los factores de ajuste, su evolución y el número de registros válidos empleados para mejorar mis estimaciones sin sustituir las originales ni modificar automáticamente la planificación. | E3 | 026–028, 057–060 |

HU-ANA-06: E1 cubre únicamente el escenario original; E3 incorpora el ajustado y completa RF-ANA-038–041/068. HU-ANA-09: factor calculado automáticamente con al menos cinco registros válidos aplicables y actualizado ante incorporaciones, correcciones o retiros; consultar RN-ACT-011 y RN-ANA-007. Las consultas generales amplían su cobertura según los indicadores disponibles en cada entrega.

Cobertura de RF-ANA: 60/60 agrupados (34 E1; 2 E2; 24 E3). Historias aprobadas, incluido el esfuerzo restante global de RF-ANA-068.

#### Dashboard (DAS) — aprobadas

| HU-DAS | Historia de usuario | Entrega | RF-DAS |
|---|---|---|---|
| 01 | Como usuario, quiero consultar mi agenda diaria por defecto, con actividades, horarios y cumplimiento, y acceder a la planificación semanal en Actividades para organizar mis responsabilidades. | E1 | 005 |
| 02 | Como usuario, quiero consultar las actividades vencidas, la capacidad temporal del día, el tiempo programado y la capacidad sin programar para organizar mis responsabilidades inmediatas. | E1 | 006–007 |
| 03 | Como usuario, quiero consultar el progreso de mis metas activas y las metas inactivas para identificar los objetivos que requieren atención. | E1 | 010–011 |
| 04 | Como usuario, quiero consultar la tasa de cumplimiento de actividades de la semana en curso y la cantidad de actividades pendientes para conocer mi situación actual de ejecución. | E1 | 012, 014 |
| 05 | Como usuario, quiero consultar el estado operativo actual, esfuerzo pendiente, capacidad y carga temporal, y acceder a su evolución en Analítica para conocer mi saturación sin incorporar estadísticas históricas a Inicio. | E1 parcial; E3 completo | 008–009, 018–020 |
| 06 | Como usuario, quiero acceder desde Inicio a las comparaciones de cumplimiento y pendientes de las dos últimas semanas finalizadas comparables en Analítica para identificar cambios sin saturar Inicio. | E3 | 013, 015 |
| 07 | Como usuario, quiero acceder a los registros de origen de la información presentada en el Dashboard para consultar los detalles que explican cada indicador. | E1 | 016 |
| 08 | Como usuario, quiero seleccionar los indicadores visibles de planificación, progreso y constancia en el Dashboard para priorizar la información que necesito consultar. | E4 | 017 |

HU-DAS-05: RF-DAS-019 se completa en E1; RF-DAS-008/009/018/020 se cubren parcialmente en E1 con el escenario original y se completan en E3 con el ajustado y los indicadores históricos aplicables. Inicio consulta los módulos responsables sin cálculos propios, indicadores financieros ni comparaciones históricas. El estado operativo concentra responsabilidades pendientes vigentes y carga actual sin sumar capacidades pasadas ni duplicar responsabilidades. La agenda diaria es predeterminada; la planificación semanal y la evolución histórica se consultan en Actividades y Analítica, respectivamente. Conservar ND, parcialidad, periodos y cobertura; no evaluar salud mental ni generar una puntuación subjetiva.

Cobertura de RF-DAS: 16/16 agrupados (9 E1; 6 E3; 1 E4). Historias aprobadas y reconciliadas con la línea base v1.6.

#### Alertas y recuperación (ALE) — aprobadas

| HU-ALE | Historia de usuario | Entrega | RF-ALE |
|---|---|---|---|
| 01 | Como usuario, quiero consultar la cantidad de días naturales completos consecutivos sin avances registrados oportunamente para reconocer periodos de inactividad. | E1 | 013 |
| 02 | Como usuario, quiero recibir alertas internas sobre obligaciones financieras próximas a vencer o vencidas, déficits previstos y presupuestos excedidos para identificar situaciones económicas que requieren atención. | E4 | 001–004 |
| 03 | Como usuario, quiero recibir alertas internas sobre actividades próximas a vencer o vencidas y periodos con sobrecarga temporal para identificar responsabilidades y problemas de planificación que requieren atención. | E4 | 005–007 |
| 04 | Como usuario, quiero recibir alertas internas sobre metas inactivas para identificar los objetivos que he dejado de atender. | E4 | 008 |
| 05 | Como usuario, quiero consultar las alertas activas, descartar su presentación sin resolverlas, deshabilitar tipos y recibir recordatorios al ingresar, con resolución automática cuando cese su condición de origen, para gestionar avisos útiles sin duplicados ni notificaciones externas. | E4 | 009–012, 022 |
| 06 | Como usuario, quiero activar manualmente el modo de recuperación o que se active automáticamente al alcanzar el umbral de inactividad configurado una vez por episodio para retomar el control de mis responsabilidades. | E4 | 014–015 |
| 07 | Como usuario, quiero consultar durante la recuperación las obligaciones financieras pendientes que vencieron, las actividades vencidas y ocurrencias incumplidas durante mi inactividad y las metas inactivas, reprogramar actividades manualmente y finalizar la recuperación por decisión propia para retomar mis compromisos sin borrar mi historial ni alterar automáticamente la planificación. | E4 | 016–020 |

Cobertura de RF-ALE: 21/21 agrupados (1 E1; 20 E4). Historias aprobadas; no se introducen requisitos nuevos.

#### Configuración (CFG) — aprobadas

| HU-CFG | Historia de usuario | Entrega | RF-CFG |
|---|---|---|---|
| 01 | Como usuario, quiero configurar la moneda de presentación y el tema visual y conservar mis preferencias entre accesos para adaptar la aplicación a mis necesidades sin repetir configuraciones. | E1 | 001, 007–008 |
| 02 | Como usuario, quiero configurar el umbral de inactividad de metas y la anticipación de vencimientos financieros y de actividades para determinar cuándo requieren mi atención. | E1 | 002–004 |
| 03 | Como usuario, quiero registrar, consultar, modificar, archivar y reactivar categorías de gastos sin eliminar su historial para organizar mis movimientos financieros. | E1 | 009–013 |
| 04 | Como usuario, quiero generar copias de seguridad manualmente y programar su generación automática según una periodicidad configurable para proteger mis registros ante pérdidas de información. | E1 | 014, 017–018 |
| 05 | Como usuario, quiero restaurar mis datos desde una copia de seguridad validada previamente para recuperar mi información conservando su integridad. | E1 | 015–016 |
| 06 | Como usuario, quiero gestionar reservas temporales fijas o flexibles, definir sus días de aplicación y excepciones por fecha e identificar las que exceden la capacidad del periodo para ajustar mi disponibilidad real. | E1 | 019–025 |
| 07 | Como usuario, quiero conservar y consultar las configuraciones vigentes en cada fecha para interpretar mis indicadores históricos según los valores que correspondían en su momento. | E1 | 027–028 |
| 08 | Como usuario, quiero configurar una estimación de ingreso neto por hora de trabajo remunerado para calcular equivalencias económicas y temporales cuando no disponga de un rendimiento histórico suficiente y contrastarlas cuando ambos estén disponibles. | E2 | 006 |
| 09 | Como usuario, quiero configurar el umbral de inactividad que activa la recuperación y la periodicidad de los recordatorios de alertas para adaptar el seguimiento proactivo a mis necesidades. | E4 | 005, 026 |

Cobertura de RF-CFG: 28/28 agrupados (25 E1; 1 E2; 2 E4). Historias aprobadas; no se introducen requisitos nuevos.

Cobertura acumulada de historias: 74 HU (68 de área y 6 transversales), 323/323 RF agrupados según la línea base v1.6. Las 74 HU están aprobadas; se cierra 1.2. La validación integral de historias y flujos corresponde a 1.4.

### 1.3. Flujos de interacción — aprobados temporalmente

Representar únicamente recorridos que relacionan funcionalidades o requieren decisiones relevantes. Las operaciones individuales quedan descritas por las historias de usuario y requisitos; no duplicarlas en casos de uso ni decidir todavía pantallas, controles o navegación visual.

| Flujo | Recorrido funcional | Decisión o alternativa relevante | HU relacionadas / entrega |
|---|---|---|---|
| FL-01 · Planificar responsabilidades | Consultar Inicio (agenda diaria y estado operativo) o planificación semanal en Actividades → revisar pendientes, capacidad y esfuerzo restante → asignar o reprogramar bloques → consultar carga y déficit actualizados. | Si hay sobrecarga, superposición o información insuficiente, el usuario decide cómo reorganizarse; no se programa automáticamente ni se declara suficiencia con datos parciales. | HU-DAS-01/02/05, HU-ACT-04/05/10, HU-ANA-04/06; E1 y ajuste E3. |
| FL-02 · Ejecutar una actividad | Seleccionar actividad u ocurrencia, programada o no → iniciar sesión → pausar/reanudar o finalizar → registrar tiempo efectivo → confirmar cumplimiento manualmente cuando corresponda → actualizar indicadores. | Si hay otra sesión activa, impedir inicio o reanudación hasta pausarla o finalizarla; finalizar sesión no confirma actividad. Una ocurrencia incumplida al cierre no puede confirmarse retrospectivamente. En E3, datos válidos alimentan los factores de ajuste sin cambiar la planificación. | HU-ACT-03/07/08/09, HU-ANA-03/09, HU-INT-06; E1 y E3. |
| FL-03 · Avanzar hacia una meta | Crear meta → añadir checkpoints cuando proceda → vincular actividades opcionalmente → consultar progreso y registrar cumplimiento manual de checkpoints → recalcular cumplimiento de la meta. | Una meta sin checkpoints no se completa automáticamente; ni sesiones, ni actividades vinculadas, ni indicadores confirman checkpoints por sí solos. | HU-MET-01/03–05/07/08, HU-ACT-02, HU-INT-01/03; E1 y E2 (indicadores). |
| FL-04 · Actualizar situación financiera | Registrar un movimiento, confirmar una previsión o registrar un abono → revisar los datos y repartos aplicables → confirmar → actualizar cuentas, obligaciones, previsiones y proyecciones según la operación. | Cancelar previsión no modifica saldo efectivo; confirmar genera una única operación efectiva; si una salida consume dinero reservado, identificar y liberar explícitamente lo afectado en la misma operación. Conservar evidencia de correcciones. | HU-FIN-02/03/06/08–10, HU-INT-06; E1. |
| FL-05 · Planificar decisiones económicas | Consultar presupuesto, liquidez prevista y recursos reservados → evaluar compra potencial, déficit o meta de ahorro → consultar equivalencias de horas y rendimientos disponibles cuando apliquen → decidir si registrar gasto, asignar ahorro real o ajustar manualmente objetivos. | Simulaciones y proyecciones no modifican registros efectivos; alcanzar una meta monetaria no confirma checkpoints ni crea actividades. Sobrante presupuestario no es dinero nuevo. | HU-FIN-10–15, HU-ACT-11/12, HU-INT-02/04/05, HU-ANA-07; E2 sobre E1. |
| FL-06 · Retomar responsabilidades | Consultar alertas o activar recuperación manualmente/por umbral de inactividad → revisar obligaciones vencidas pendientes, actividades vencidas y ocurrencias incumplidas del episodio y metas inactivas → decidir reprogramaciones → finalizar recuperación manualmente. | No borrar incumplimientos, alterar automáticamente fechas ni acreditar días cerrados. Resolver alertas solo al cesar la condición; no reactivar recuperación por el mismo episodio tras finalizar. | HU-ALE-01–07, HU-INT-06, HU-CFG-09; E1 (inactividad) y E4 (alertas/recuperación). |
| FL-07 · Proteger y recuperar datos | Generar copia manual o programada → seleccionar copia para restauración → validar su integridad → restaurar solo si es válida → verificar registros, relaciones, historial y configuraciones restaurados. | Si la copia es inválida o falla la restauración, conservar intactos los registros existentes. | HU-CFG-04/05; E1. |

Los flujos son recorridos de referencia; no imponen una secuencia obligatoria cuando las operaciones son independientes. Conservar temporalmente este apartado solo para nutrir el diseño de experiencia e interfaces (fase 2); una vez utilizados y capturadas en dicho diseño las decisiones útiles, eliminarlo del documento. Las historias de usuario y requisitos permanecen vigentes.

### 1.4. Validación funcional

Validación documental completada contra la línea base v1.6:
- 74 HU aprobadas (68 de área y 6 transversales); 323/323 RF asociados a una HU de área, sin cobertura primaria duplicada ni omisiones de IDs; entregas E1/E2/E3/E4: 222/46/32/23 RF, incluidos cortes parciales.
- Los siete flujos temporales referencian HU existentes y conservan decisiones de cumplimiento manual, sesión única, integridad financiera, planificación explícita, conservación del historial y distinción de previsiones y operaciones efectivas.
- Inicio prioriza la agenda diaria y el estado operativo sin indicadores financieros ni comparaciones históricas; Actividades conserva la planificación semanal y Analítica la evolución histórica; los valores derivados se consultan sin duplicar cálculos.
- Las 59 RN y 67 RNF de la línea base siguen vigentes. La validación documental no acredita funcionamiento ni ejecución de pruebas. No se identificaron omisiones de trazabilidad que impidan iniciar la fase 2.

## 2. Diseño de experiencia e interfaces

### 2.1. Estructura de navegación — aprobada

- Navegación principal: Inicio, Finanzas, Metas, Actividades, Analítica y Configuración. Inicio es la vista predeterminada.
- Analítica es independiente; cada módulo operativo conserva indicadores básicos. Calendario pertenece provisionalmente a Actividades; revisar su integración al prototipar.
- Accesos globales: registro rápido, sesión de ejecución activa o pausada, alertas y recuperación (estas últimas según entrega). Los importes financieros no se muestran en Inicio; las alertas financieras se consultan desde su acceso global.
- Navegar a registros de origen y entidades relacionadas sin regresar al menú principal. Mantener navegación consistente en ordenador y móvil; accesos directos a los tres módulos principales desde Inicio. Ocultar funciones aún no implementadas.
- La distribución de menús secundarios y su representación visual se definen durante el prototipado.

### 2.2. Inventario de pantallas — aprobado

| Área | Pantallas propuestas |
|---|---|
| Inicio | Centro de operaciones diario. |
| Finanzas | Resumen financiero; cuentas; movimientos; deudas; detalle de deuda; previsiones; presupuestos; ahorros; proyecciones; compras potenciales. |
| Metas | Mis metas; detalle de meta (checkpoints, indicadores, relaciones e historial). |
| Actividades | Mis actividades; detalle de actividad; calendario; recurrencias; sesiones; trabajo remunerado. |
| Analítica | Una vista con cinco familias: finanzas, metas, ejecución, consistencia y carga temporal. |
| Configuración | Una vista con preferencias, parámetros financieros/categorías, reservas temporales/excepciones, seguimiento y alertas, respaldo/restauración. |
| Recuperación | Vista independiente, accesible globalmente en E4. |

22 pantallas propuestas, 17 en E1 (reservas monetarias básicas en Cuentas; Ahorros como vista propia, Presupuestos, Compras potenciales y Trabajo remunerado en E2; Recuperación en E4). Revisar fusiones y simplificaciones durante el prototipado. Registro rápido mediante formulario contextual, cronómetro persistente, panel de alertas y confirmaciones; reutilizar formularios sin crear vistas para operaciones sencillas.

### 2.3. Distribución de información — aprobada (22/22 pantallas)

#### 2.3.1. Inicio — Centro de operaciones diario — aprobado

| Bloque | Información y acciones |
|---|---|
| Resumen del día | Actividades programadas y completadas, tiempo programado y capacidad sin programar; distinguir periodo total/restante y no duplicar bloques superpuestos. |
| Agenda | Actividades y ocurrencias programadas hoy, horario y cumplimiento; abrir detalle y consultar planificación semanal en Actividades. |
| Atención operativa | Pendientes vigentes, vencimientos, actividades sin programación o estimación y metas inactivas; acceder al registro de origen. |
| Metas activas | Progreso de checkpoints; abrir detalle de meta. |
| Capacidad y carga | Indicadores operativos actuales y acceso a detalles de esfuerzo global, carga y déficit semanal; remitir la evolución y comparaciones históricas a Analítica. |

No mostrar saldos, deudas, obligaciones, gastos, ingresos, ahorros ni proyecciones económicas en Inicio. Finanzas concentra la operación económica y Analítica su análisis. Los indicadores se obtienen de los módulos responsables, respetando E1–E4; no generar cálculos, sanciones ni planificación automática propios. El orden, tamaño y formato de los bloques se ajustarán en Stitch.

#### 2.3.2. Finanzas — aprobada (10/10 pantallas)

**Pantalla 01. Resumen financiero — aprobada**

Vista principal del módulo; permite conocer la situación económica actual y acceder a operaciones habituales.

| Bloque | Contenido y acciones |
|---|---|
| Liquidez | Saldo consolidado, dinero reservado y saldo libre de reservas, sin duplicar recursos. |
| Deudas | Importe pendiente total y obligaciones próximas según anticipación configurada; acceder a deuda y obligación de origen. |
| Cuentas | Saldo de cuentas activas; acceder a Cuentas. |
| Flujo del periodo | Ingresos, gastos y flujo neto efectivos del mes actual; excluir transferencias propias del flujo consolidado. |
| Compromisos | Obligaciones vencidas y próximas, con importe pendiente y vencimiento. |
| Proyección | Déficits financieros previstos, con importe y fecha; acceder a Proyecciones. Distinguir previsiones de saldos efectivos. |

Acciones rápidas: gasto, ingreso, transferencia y abono; abrir registros de origen de indicadores. No incluir comparaciones históricas, simulaciones completas ni formularios extensos; remitir a Analítica y a las vistas operativas correspondientes. Respetar las capacidades habilitadas en cada entrega.

**Pantalla 02. Cuentas — aprobada**

- Resumen de saldo consolidado, reservado y libre de reservas. Tarjetas de cuentas con nombre, tipo, saldo efectivo, reservado y libre; mostrar activas por defecto y permitir consultar/reactivar archivadas sin perder historial.
- Al seleccionar una cuenta, abrir un panel de detalle reutilizable, no una pantalla independiente: saldo, reservas monetarias, movimientos recientes y acceso al historial filtrado por cuenta.
- Acciones: crear/editar, archivar/reactivar, transferir, ajustar saldo y gestionar reservas (crear, modificar y liberar; vincular metas cuando corresponda en E2). Reutilizar formularios contextuales. Las salidas que afectan reservas requieren liberación explícita según las reglas financieras.
- Mantener Cuentas como responsable de la administración de reservas; Ahorros consulta y remite a los registros de origen. Evitar duplicar movimientos y dinero reservado.

**Pantalla 03. Movimientos — aprobada**

- Resumen de ingresos, gastos y flujo neto efectivos del periodo consultado; transferencias propias fuera de ingresos/gastos consolidados. Historial cronológico agrupado por fecha, con descripción, tipo, cuenta, categoría cuando corresponda e importe; filtros por periodo, tipo, cuenta y categoría de gasto.
- Registro rápido reutilizable y accesible globalmente: tipo de operación, importe, cuenta, fecha actual modificable y descripción; categoría para gasto; cuenta de origen/destino para transferencia; signo para ajuste. Mostrar solo campos aplicables, sin modificar obligatoriedad de datos vigente.
- Representar transferencias como una operación entre cuentas y abonos como una salida vinculada a la deuda, sin duplicaciones. En detalle, consultar, corregir, anular y revisar evidencia histórica conforme a las restricciones; movimientos anulados identificados y excluidos de los totales. Las salidas que afectan reservas requieren identificar y liberar explícitamente los fondos correspondientes.
- Previsiones pendientes y canceladas se consultan fuera de Movimientos; las confirmadas aparecen como su operación efectiva. Priorizar rapidez de captura y conservación de datos válidos ante errores.

**Pantalla 04. Deudas — aprobada**

- Resumen: importe reconocido, liquidado, pendiente y proporción liquidada; obligaciones vencidas y próximas según anticipación configurada. No confundir una deuda pendiente con una obligación vencida. Incluir pendientes de deudas archivadas conforme a reglas vigentes.
- Listado mediante tarjetas con identidad de deuda, importe pendiente, progreso de liquidación sobre importe reconocido, obligaciones vencidas y próximo vencimiento; distinguir condiciones con texto/estado, no solo color. Filtros para pendientes, liquidadas y archivadas.
- Acciones: registrar deuda, abrir detalle independiente, registrar abono desde tarjeta y acceder a obligación de origen. Priorizar visualmente compromisos vencidos; mantener condiciones, intereses, comisiones e historial en Detalle de deuda.

**Pantalla 05. Detalle de deuda — aprobada**

- Resumen persistente al navegar por secciones: importe pendiente, reconocido, liquidado, progreso y desglose de principal, intereses y comisiones pendientes.
- Obligaciones: importe pendiente, vencimiento y condición; consultar, crear y modificar pendientes según reglas. Condiciones: tasa, periodicidad, base, aplicación de interés y comisiones; orden configurable de aplicación del abono. Historial: abonos, cargos aplicados y evidencia de correcciones; consultar cargos previstos y confirmar aplicación, diferenciándolos de efectivos.
- Formulario de abono reutilizable desde listado y detalle: importe, cuenta y fecha; mostrar aplicación a principal/intereses/comisiones según orden configurado y propuesta automática de distribución entre obligaciones, modificable antes de confirmar. Distinguir ambos repartos del mismo abono y mostrar importe pendiente resultante. Validar límites, identificar liberación de reserva cuando corresponda y confirmar deuda, repartos y salida en una única operación.
- Acciones adicionales: editar condiciones sin modificar retroactivamente importes aplicados, abrir movimientos vinculados, archivar o eliminar únicamente cuando las reglas lo permiten; conservar obligaciones e historial.

**Pantalla 06. Previsiones y recurrencias financieras — aprobada**

- Dos secciones seleccionables: Previsiones (operaciones esperadas) y Recurrencias (patrones generadores).
- Previsiones: periodo consultado, ingresos y gastos previstos pendientes; listado cronológico, importe, fecha, origen individual o recurrencia, estado; filtros pendientes, confirmadas y canceladas. Registrar previsión individual, corregir o cancelar pendiente, confirmar revisando datos definitivos mediante formulario reutilizado de Movimientos. Confirmada abre movimiento efectivo asociado; no afecta saldo antes de confirmación ni se suma nuevamente como pendiente.
- Recurrencias: nombre/descripción, tipo, importe, cuenta, categoría aplicable, frecuencia, patrón temporal, fecha de inicio y estado. Crear, consultar, editar, suspender, reanudar o retirar conservando previsiones históricas; generar sin duplicar y respetar reglas de fechas.
- Vincular obligaciones a previsiones cuando corresponda sin doble conteo en proyección; confirmar solo una operación efectiva por previsión, conservar su origen y aplicar reglas de integridad y reservas.

**Pantalla 07. Presupuestos — aprobada (E2)**

- Selector de periodo; presupuesto general y tarjetas de presupuestos particulares por ámbito/categoría. Mostrar límite, consumo efectivo, porcentaje, disponibilidad no negativa y excedente si aplica; distinguir exceso sin bloquear captura de gastos. No incluir previsiones ni simulaciones en el consumo efectivo.
- Panel contextual del presupuesto: límite, vigencia, consumo, gastos asociados e historial de periodos. Acciones de registro, modificación, eliminación sin historial y corrección de finalizados según reglas; consultar condiciones vigentes del periodo histórico.
- Al cierre mostrar sobrante presupuestario, sin crear saldo ni arrastrarlo al próximo límite; acceso a Ahorros para asignación. No sumar sobrantes superpuestos de presupuesto general y particulares.

**Pantalla 08. Ahorros — aprobada (E2)**

- Dos secciones: Monetario (dinero real reservado dentro de cuentas; total, saldo consolidado y libre, reservas vinculadas a metas con progreso monetario y reservas sin meta) y Presupuestario (periodo consultado, sobrante acumulado de finalizados, asignado y pendiente, con origen de cada sobrante y sin sumar ámbitos superpuestos).
- Acciones: consultar, gestionar y vincular/desvincular reservas utilizando los formularios de Cuentas; abrir metas relacionadas; asignar sobrantes identificando origen presupuestario, importe, cuenta y meta, reservar dinero existente y mostrar resultado antes de confirmar. Transferir recursos correspondientes mediante operación explícita reutilizada; no duplicar asignaciones ni crear ingresos ficticios.
- No sumar ambos tipos de ahorro como recursos independientes; distinguir importe reservado, sobrante y progreso monetario. Este último no confirma checkpoints; remitir fechas de alcance y escenarios a Proyecciones. En E1 las reservas básicas se gestionan en Cuentas.

**Pantalla 09. Proyecciones financieras — aprobada**

- Selector de horizonte; resumen de saldo efectivo de referencia, ingresos/egresos pendientes previstos, saldo final por escenario y capacidad de ahorro proyectada. Gráfica temporal de liquidez total y libre de reservas, identificar todos los intervalos/fechas deficitarios y sus importes aunque el cierre sea positivo. Listado de eventos y acceso a previsiones/obligaciones de origen; contar vinculadas una sola vez, incluir vencidas desde referencia y excluir confirmadas/canceladas.
- Modo de simulación contextual, claramente diferenciado de la proyección base: introducir variaciones de ingresos/egresos y fechas, seleccionar compras potenciales cuando estén disponibles, comparar liquidez y déficits y restablecer escenario. No modificar registros efectivos ni generar movimientos o actividades.
- E2: equivalencias de horas necesarias para cubrir cada déficit según rendimientos histórico/configurado disponibles. Proyecciones de meta de ahorro por escenarios histórico, capacidad proyectada y aportación objetivo configurada; mostrar objetivo, pendiente, tasas/fechas disponibles y acceso a configurar aportación. No sumar escenarios ni asignar capacidad simultáneamente a varias metas. Identificar ND y datos insuficientes; respetar RN-FIN-010/011/015/019. E1 implementa proyección de liquidez, déficits y simulación base.

**Pantalla 10. Compras potenciales — aprobada (E2)**

- Listado de adquisiciones pendientes: descripción, importe, fecha prevista, categoría aplicable y equivalencias laborales disponibles. Acciones de crear, consultar, corregir y eliminar según estado y reglas vigentes.
- Panel contextual de evaluación: comparar liquidez total/libre y déficits con y sin compra desde fecha prevista; consumo presupuestario actual frente al simulado, exceso y horas equivalentes por rendimientos histórico/configurado disponibles. Mostrar ND y mantener escenarios diferenciados.
- Incluir compras en proyecciones solo mediante simulación explícita; no modificar saldos/consumo efectivo, ni crear actividades u objetivos laborales. Confirmar compra realizada mediante formulario reutilizado de gasto, identificar reservas afectadas y vincular una sola operación efectiva. No decidir por el usuario.

#### 2.3.3. Metas — aprobada (2/2 pantallas)

**Pantalla 01. Mis metas — aprobada**

- Resumen de metas activas, completadas e inactivas (inactividad como condición de activas, no estado excluyente). Tarjetas con nombre, estado, prioridad, fecha objetivo, checkpoints completados/total, porcentaje y siguiente checkpoint según orden, fecha o días desde último avance; distinguir vencimiento e inactividad. Sin checkpoints: progreso ND, no completada.
- Mostrar activas por defecto (pendientes/en progreso) y permitir consultar completadas, suspendidas y canceladas. Sin categorías. Destacar prioridad, vencimiento e inactividad sin depender exclusivamente del color.
- Registro rápido de meta básica, sin exigir checkpoints ni captura adicional; permitir asignar prioridad y fecha objetivo. Abrir detalle de meta para administración de checkpoints, relaciones, indicadores, historial y transiciones de estado.

**Pantalla 02. Detalle de meta — aprobada**

- Resumen persistente: nombre, estado, prioridad, fecha objetivo, progreso, conteos completados/pendientes y último avance. Secciones internas: Checkpoints, Actividades, Mediciones e Historial.
- Checkpoints: listado ordenado, estado, vencimiento y siguiente pendiente; confirmar o revertir manualmente con una acción según reglas, crear/editar nombre y fecha opcional, ordenar y retirar conservando historia/dependencias. Igual peso, sin prioridad individual; cumplir todos los vigentes si hay al menos uno completa la meta, y revertir recalcula su estado. Impedir cambios de cumplimiento de suspendidas/canceladas.
- Actividades: consultar y vincular/desvincular responsabilidades con meta/checkpoints desde registros de origen; mostrar cumplimiento y tiempo efectivo, sin duplicar sesiones ni confirmar checkpoints por actividad. Mediciones: tiempo asociado en E1; indicadores monetarios, temporales y de frecuencia configurables en E2, separados del progreso de checkpoints; remitir a fuentes y proyecciones.
- Historial: confirmaciones, reversiones, retiradas y evolución de progreso con fecha. Acciones de edición, suspensión, reactivación, cancelación y eliminación exclusivamente según reglas de transición y conservación. No crear pantalla independiente de checkpoints ni exigirlos al crear meta.

#### 2.3.4. Actividades — aprobada (6/6 pantallas)

**Pantalla 01. Mis actividades — aprobada**

- Inventario de responsabilidades independiente de agenda. Resumen de pendientes vigentes, esfuerzo restante global conocido (señalar parcial/ND), vencidas y sin programación; no duplicar identidades ni confundir falta de estimación con cero.
- Listado de actividades y ocurrencias, pendientes/en progreso por defecto, con filtros de cumplimiento (incluidas completadas, incumplidas y canceladas), prioridad, vencimiento y programación. Tarjetas con nombre, condición/estado, prioridad, plazo o bloque programado, estimación/restante y marca recurrente. Sin categorías; destacar prioridad y vencimiento coherentemente.
- Registro rápido de actividad básica sin exigir programación ni configuraciones adicionales; permitir prioridad, estimación original y fecha límite. Configurar posteriormente recurrencia, vínculos y bloques. Acciones directas: confirmar cumplimiento manual con una acción si permitido, iniciar sesión incluso sin bloque si no existe otra activa, abrir detalle. Diferenciar independiente vencida de ocurrencia incumplida definitiva; no permitir confirmación retrospectiva de esta última.
- Remitir a Calendario para planificación, Sesiones para registro efectivo e historial y Analítica para estadísticas; en E1 usar escenario original; E3 añade ajustado cuando aplicable.

**Pantalla 02. Detalle de actividad — aprobada**

- Resumen: nombre, estado, prioridad, fecha límite, estimación original, tiempo programado total/restante, tiempo efectivo y esfuerzo restante por escenario disponible; E3 muestra estimación ajustada si existe factor aplicable, sin sustituir original. Identificar ND, estimaciones agotadas y programación insuficiente.
- Acciones directas: iniciar/pausar/reanudar/finalizar sesión según estado y exclusividad, confirmar/revertir cumplimiento manual independiente de sesión y duración. Consultar historial y fechas de cumplimiento; editar/cancelar/eliminar según reglas de conservación, sin acreditar retrospectivamente ocurrencias incumplidas.
- Planificación: consultar/asignar/reprogramar/retirar bloques individuales, identificar superposiciones y conflicto con reservas sin duplicar tiempo. Sesiones: listado, tiempo efectivo excluyendo pausas, registro retrospectivo y corrección válida sin superposición ni acreditar avances en días cerrados.
- Vínculos: consultar/vincular/desvincular múltiples metas y checkpoints; en E2 identificar actividad remunerada y vincular ingresos/gastos laborales efectivos sin duplicarlos.
- Formulario contextual de actualización explícita de esfuerzo restante, mostrando original y efectivo. Descontar ejecución posterior según reglas sin sustituir la estimación original; si se agota y permanece pendiente mostrar ND. Advertir sin reprogramar automáticamente.

**Pantalla 03. Calendario — aprobada**

- Dentro de Actividades, vistas diaria, semanal y mensual con selector de periodo; semanal predeterminada en ordenador, diaria en móvil. Identificar bloques por actividad/ocurrencia, horarios, cumplimiento, reservas fijas y conflictos; vencimientos visibles como referencias diferenciadas de bloques.
- Resumen del periodo: capacidad total y restante cuando esté en curso, tiempo programado y capacidad sin programar, separados del esfuerzo requerido/carga y déficit cuando correspondan. Aplicar unión de intervalos sin duplicar superposiciones; representar reservas fijas, descontar flexibles sin horario ficticio, identificar estimaciones parciales y conflictos con reservas.
- Inventario contextual de responsabilidades pendientes sin programar; seleccionar actividad y crear bloque mediante formulario (fecha, inicio y fin), mostrar duración y esfuerzo aún no cubierto si determinable. Arrastrar al calendario como alternativa en ordenador con operación por teclado/formulario. Permitir múltiples bloques, reprogramar o retirar bloques individuales sin eliminar responsabilidad; abrir detalle. No automatizar reorganización.
- Calendario complementa Mis actividades e Inicio; no crear nuevas actividades por programar una existente. Mantener navegación y representación adaptable.

**Pantalla 04. Recurrencias de actividades — aprobada**

- Listado de reglas con actividad, patrón/frecuencia, estimación por ocurrencia, estado, periodo y cumplimiento cuantitativo; filtrar activas, suspendidas y retiradas. Mostrar exigibles cumplidas/total y estados por fecha, sin rachas, recompensas ni penalizaciones.
- Formulario contextual de configuración: actividad, frecuencia/patrón, ventana de cumplimiento, fecha de inicio y estimación aplicable; adaptar campos a patrón diario, semanal, mensual o anual. Modificar, suspender, reanudar y retirar sin perder ocurrencias previas. Generar sin duplicar según calendario y vigencia, sin asignar horario automáticamente.
- Historial individual de ocurrencias por periodo: identidad/fecha, cumplimiento, tiempo efectivo incluido si incumplida, tasa y acceso a registros de origen. No contar futuras ni canceladas válidas como exigibles, conservar incumplimientos al cierre y no admitir confirmación retrospectiva. Operar ocurrencias individuales en Mis actividades/Detalle; reglas en Recurrencias.

**Pantalla 05. Sesiones de ejecución — aprobada**

- Sesión activa: actividad/ocurrencia, cronómetro efectivo y controles de pausa/finalización con una acción. Sesiones pausadas: tiempo efectivo y reanudación/finalización; iniciar/reanudar exige ausencia de otra activa incluso entre dispositivos. Señalar bloqueo y motivo. Cronómetro global persistente durante navegación en ordenador/móvil, no requiere pantalla independiente para ejecutar.
- Historial por periodo, actividad y estado: fecha, intervalos, duración efectiva sin pausas, totales del ámbito y acceso a actividad; distinguir sesiones finalizadas de las abiertas. Conservar registros de responsabilidades canceladas/incumplidas.
- Registro retrospectivo y corrección contextual: actividad/ocurrencia, fecha efectiva, inicio/fin e intervalos de pausa cuando existan, duración calculada y evidencia de captura/corrección. Rechazar superposición efectiva sin perder datos válidos; no acreditar avance en días cerrados ni cumplimiento retrospectivo de ocurrencia incumplida.
- No exigir sesión cronometrada para cumplir actividad; finalizar sesión no confirma cumplimiento. Mantener estado de sesión separado del estado de actividad.

**Pantalla 06. Trabajo remunerado — aprobada (E2)**

- Selector de periodo, objetivos independientes de horas remuneradas e ingresos efectivos, progreso y pendientes. Configurar ambos por periodo mediante formulario contextual.
- Mostrar rendimiento neto histórico ponderado por horas efectivas con número de registros válidos (mínimo cinco) y rendimiento neto configurado por separado; ND si faltan datos o rendimiento no positivo para equivalencias. Consultar horas necesarias para objetivo de ingresos por escenarios y compararlas con capacidad restante, incluyendo proporción y déficit temporal cuando corresponda.
- Listado de actividades identificadas explícitamente como remuneradas: tiempo efectivo e ingresos/gastos laborales efectivos vinculados, resultado neto y acceso a actividad/movimientos. Identificar ausencia de ingreso vinculado; no duplicar movimientos ni sesiones, ni considerar ingresos previstos como efectivos. Reutilizar detalle de actividad y selección de registros financieros. No generar actividades u objetivos automáticamente.

#### 2.3.5. Analítica — aprobada

**Pantalla única de Analítica — aprobada**

- Cinco familias seleccionables con controles compartidos de periodo, indicador y comparación. Presentar unidades, periodo/corte, cobertura (finalizado, en curso, parcial), ND y acceso a registros de origen. Comparaciones E3 solo entre periodos finalizados elegibles, misma granularidad, cobertura suficiente; mostrar diferencias absolutas/relativas según significado y ND si base cero.
- Finanzas: ingresos, gastos, flujo neto, distribución por categoría, gastos hormiga, reducción de deuda y cobertura de obligaciones exigibles por saldo total/libre; en E3 evolución y variaciones.
- Metas: creadas, completadas, canceladas, inactivas, checkpoints confirmados, días con avance y cumplimiento en plazo; evolución E3.
- Ejecución: actividades creadas/programadas/completadas, completadas tarde, tiempo efectivo y cumplimiento oportuno/eventual; en E3 relación duración real/original, estimación ajustada, factor global o por recurrencia, historial y cantidad de registros válidos.
- Consistencia: cumplimiento de ocurrencias exigibles, incumplimientos y días con avances; excluir futuras y cancelaciones válidas de denominadores, distinguir días sin avance registrado de días sin cobertura. No rachas ni puntuaciones subjetivas.
- Carga temporal: pendientes, vencidas/próximas, antigüedad, cambio neto, falta de estimación, esfuerzo restante global y esfuerzo requerido por periodo, capacidad, carga, déficit y sobrecarga. Diferenciar global de periodo, indicar parcialidad; original en E1, viabilidad laboral en E2, ajustada y comparaciones/evolución E3. No sumar capacidad pasada para evaluar pendientes actuales.
- Gráficas, tablas y tarjetas según indicador; mantener Analítica de consulta, sin modificar registros, planificación ni decisiones automáticamente. Operaciones en módulos propietarios.

#### 2.3.6. Configuración y elementos globales — aprobada

**Pantalla de Configuración — aprobada**

- Una vista con cinco secciones seleccionables. General: tema claro/oscuro y moneda de presentación sin conversión, persistencia de preferencias y acceso a personalización de Inicio en E4. Finanzas: anticipación de vencimientos, categorías de gasto con alta/edición/archivo/reactivación sin perder historial, estimación de rendimiento neto por hora en E2.
- Capacidad: reservas temporales fijas mediante intervalo y flexibles mediante duración sin horario, días de aplicación, alta/modificación/retiro, excepciones por fecha prioritarias y consulta de vigencias/valores históricos. Mostrar capacidad calculada y advertir exceso sin imponer reservas ni descontar dos veces intervalos fijos superpuestos.
- Seguimiento: umbral de inactividad de metas, anticipación de actividades; en E4 umbral de recuperación, periodicidad de recordatorios y habilitación/deshabilitación por tipo de alerta. Valores configurables, no predeterminados por ejemplos visuales.
- Respaldos: generar copia manual, consultar última realizada, configurar periodicidad automática, seleccionar/validar copia antes de confirmar restauración; fallo o copia inválida no altera registros existentes. Mantener consulta disponible durante respaldo.
- Parametrización general sin condiciones particulares de entidades; conservar vigencias históricas aplicadas a indicadores.

**Pantalla de recuperación — aprobada (E4)**

- Mostrar días naturales completos consecutivos sin avance registrado oportunamente y responsabilidades del episodio: obligaciones financieras que vencieron y siguen pendientes (acceso a detalle económico en Finanzas), actividades vencidas y ocurrencias incumplidas, metas inactivas. Distinguir vencimiento de incumplimiento definitivo; reprogramar manualmente actividades cuando sea permitido y abrir registros de origen. No confirmar retrospectivamente ocurrencias incumplidas.
- Activar manualmente o una vez por episodio al alcanzar umbral configurado; finalizar solo por acción explícita sin eliminar pendientes, incumplimientos, historial ni reiniciar mediciones. Finalizada no se reactiva automáticamente por el mismo episodio; avance oportuno permite un nuevo episodio conforme a reglas. No penalizar, juzgar ni reorganizar automáticamente.
- Medir y presentar inactividad en E1 dentro de las consultas de seguimiento/consistencia, sin activar recuperación antes de E4.

**Accesos globales — aprobados**

- Registro rápido: gasto, ingreso, meta y actividad, mediante formularios reutilizados desde cualquier módulo.
- Cronómetro: identificar actividad/ocurrencia y tiempo efectivo; pausar/finalizar sesión activa y reanudar/finalizar pausada correspondiente según exclusividad. Persistente durante navegación.
- Centro de alertas (E4): panel de alertas activas por condición, tipo/módulo, acceso a origen y descarte de presentación sin resolver; resolver al cesar condición y recordar al ingresar según configuración, sin duplicados ni notificaciones externas. Los detalles económicos se abren desde el panel o Finanzas, nunca se muestran como indicadores en Inicio.
- Recuperación (E4): activar manualmente o volver a modo activo. Ocultar accesos a capacidades no implementadas.
- Reutilizar confirmaciones explícitas en acciones irreversibles permitidas y preservar entradas válidas ante errores. Mantener la navegación adaptable y accesible.

Cierre de 2.3: 22 vistas conceptuales aprobadas (Inicio 1, Finanzas 10, Metas 2, Actividades 6, Analítica 1, Configuración 1, Recuperación 1). Los componentes globales no agregan vistas independientes. Distribución funcional y entregas aprobadas; composición visual, simplificación y validación se realizan en 2.4–2.5. No equivale a prototipo generado ni software implementado.

### 2.4. Diseño visual y prototipado — pendiente

Mockups en Stitch; adaptación a ordenador/móvil, temas, accesibilidad, estados, errores y confirmaciones.

### 2.5. Validación de la experiencia — pendiente

Validar recorridos, consistencia, captura rápida y cobertura de requisitos; ajustar y consolidar interfaces.

## 3. Diseño arquitectónico

Pendiente de desarrollo.

- Estructura del sistema, módulos y límites de responsabilidad.
- Comunicación interna y entre frontend y backend.
- Contratos de comunicación y operaciones transversales.
- Decisiones arquitectónicas y restricciones que guíen la implementación.

## 4. Diseño de persistencia

Pendiente de desarrollo.

- Modelo de datos en PostgreSQL: entidades, atributos y relaciones.
- Restricciones, integridad y operaciones indivisibles.
- Representación de historial, vigencias y correcciones.
- Estrategia de evolución del esquema y conservación de datos.

## 5. Validación tecnológica

Pendiente de desarrollo.

- Tecnologías seleccionadas y propósito de cada una.
- Compatibilidad e integración con el diseño.
- Comprobaciones técnicas necesarias y resolución de limitaciones.

## 6. Infraestructura y desarrollo asistido

Pendiente de desarrollo.

- Entornos de desarrollo y ejecución.
- Acceso privado y comunicaciones.
- Despliegue, respaldos y recuperación.
- Herramientas, agentes, convenciones y flujo de desarrollo.

## 7. Planificación de implementación

Pendiente de desarrollo.

- Desglose de las entregas E1–E4 en tareas verificables.
- Dependencias y orden de implementación.
- Trazabilidad con requisitos y criterios de aceptación.
- Pruebas, revisión e integración de cambios.
