# Matriz de trazabilidad de evidencias y requisitos

## 1. Datos de identificación

- Proyecto: FabroArriendos
- Equipo: ACNV-Fabro-Arriendos
- Actividad: TA-PFC-02
- Responsable inicial: Mayra Córdova
- Responsable de la ampliación RF-09 a RF-12 y priorización preliminar: Erick Alvia
- Última actualización: 25 de diciembre de 2026

## 2. Matriz de trazabilidad de la entrevista PI-01

| Requisito | Nombre | Evidencia | Hallazgo | Segmento de la entrevista |
|---|---|---|---|---|
| RF-01 | Registrar pagos de arriendo | PI-01 | H-05 | 08:34–09:31 |
| RF-02 | Consultar obligaciones pendientes | PI-01 | H-13 | 16:33–16:52 |
| RF-03 | Generar recordatorios de pago | PI-01 | H-06, H-12 | 09:39–10:25 y 16:20–16:26 |
| RF-04 | Consultar historial de pagos | PI-01 | H-12, H-13 | 16:20–16:26 y 17:01–17:23 |
| RF-05 | Registrar habitaciones | PI-01 | H-02 | 05:39–06:13 |
| RF-06 | Actualizar la disponibilidad de habitaciones | PI-01 | H-02 | 05:39–06:13 |
| RF-07 | Consultar habitaciones disponibles | PI-01 | H-02 | 05:39–06:13 |
| RF-08 | Programar visitas de interesados | PI-01 | H-03 | 06:19–07:16 |
| RF-09 | Registrar solicitudes de mantenimiento | PI-01 | H-09 | 12:35–13:36 |
| RF-10 | Actualizar el seguimiento de mantenimiento | PI-01 | H-09, H-10 | 12:35–13:36 y 13:42–14:52 |
| RF-11 | Consultar historial de mantenimiento | PI-01 | H-10 | 13:42–14:52 |
| RF-12 | Adjuntar evidencias fotográficas de daños | PI-01 | H-09 | 12:35–13:36 |

### 2.1. Fuente de información

- Evidencia: PI-01.
- Identificadores asociados: EV-02 y EV-03.
- Participante: Propietaria.
- Fecha de entrevista: 5 de diciembre de 2026.
- Duración: 18 minutos y 45 segundos.
- Modalidad: Virtual, Google Meet.
- Entrevistadores: Mayra Córdova y Anderson Naranjo.
- Base para RF-09 a RF-12: transcripción PI-01 y hallazgos H-09 y H-10 documentados en la Entrega 2.

### 2.2. Correspondencia de hallazgos de mantenimiento

| Hallazgo | Contenido documentado | Intervalo PI-01 | Requisitos vinculados |
|---|---|---|---|
| H-09 | Dificultades para registrar daños y solicitudes de reparación. | 12:35–13:36 | RF-09, RF-10, RF-12 |
| H-10 | Problemas de coordinación y ausencia de un historial organizado de reparaciones. | 13:42–14:52 | RF-10, RF-11 |

Los requisitos RF-09 a RF-12 conservan la fuente, los hallazgos y los intervalos registrados en el LaTeX de TA-PFC-02. En particular, RF-12 concreta la asociación de fotografías de daños a solicitudes de mantenimiento, descrita en el módulo de mantenimiento de ese documento.

## 3. Trazabilidad complementaria del cuestionario CC-01

La siguiente matriz relaciona los hallazgos preliminares del cuestionario complementario CC-01 con los requisitos funcionales candidatos y los elementos identificados durante su análisis. Se conserva la información ya documentada por el equipo; la presente actualización no recalcula los resultados de la encuesta.

| Hallazgo | Pregunta | Evidencia | Resultado | Elemento relacionado |
|---|---|---|---|---|
| HC-01 | P-03 | EV-05, EV-06 | 100 % señaló dificultades para conocer valores y condiciones del arriendo | Revisión de cobertura del catálogo |
| HC-02 | P-04 | EV-05, EV-06 | 100 % considera útil consultar habitaciones disponibles | RF-07 |
| HC-03 | P-04 | EV-05, EV-06 | 25 % considera útil consultar pagos pendientes | RF-02 |
| HC-04 | P-05 | EV-05, EV-06 | 100 % prefiere recibir recordatorios mediante correo electrónico | RF-03 |
| HC-05 | P-06 | EV-05, EV-06 | 75 % prefiere conservar la fecha original y registrar una prórroga acordada | RF-03, AM-02 |
| HC-06 | P-07 | EV-05, EV-06 | 100 % prefiere calcular los servicios conforme a las condiciones contractuales | CP-01 |
| HC-07 | P-04 | EV-05, EV-06 | 50 % considera útil reportar daños y revisar su seguimiento | RF-09, RF-10 |
| HC-08 | P-08 | EV-05, EV-06 | 75 % prefiere consultar el estado de atención y la fecha estimada de reparación | RF-10 |
| HC-09 | P-09 | EV-05, EV-06 | Una respuesta abierta solicita mantener la privacidad del arrendatario | TE-01, RE-04 |

### 3.1. Fuente de información

- Instrumento: CC-01.
- Técnica: Cuestionario complementario.
- Plataforma: Google Forms.
- Fecha de corte: 24 de diciembre de 2026.
- Participantes: 4.
- Consentimientos registrados: 4.
- Responsable de revisión: Mayra Córdova.
- Estado: Resultados preliminares.

### 3.2. Evidencias de respaldo

- [Instrumento del cuestionario CC-01 — EV-04](CC-01/CC-01_Instrumento_Cuestionario.pdf)
- [Resultados preliminares — EV-05](CC-01/CC-01_Resultados_Preliminares_2026-12-24.pdf)
- [Análisis preliminar — EV-06](CC-01/ANALISIS_PRELIMINAR.md)
- [Manifiesto de evidencias](MANIFIESTO.md)

## 4. Relación entre requisitos y fuentes de elicitación

| Requisito | Fuente primaria | Fuente complementaria | Hallazgos asociados |
|---|---|---|---|
| RF-01 | PI-01 | No identificada | H-05 |
| RF-02 | PI-01 | CC-01 | H-13, HC-03 |
| RF-03 | PI-01 | CC-01 | H-06, H-12, HC-04, HC-05 |
| RF-04 | PI-01 | No identificada | H-12, H-13 |
| RF-05 | PI-01 | No identificada | H-02 |
| RF-06 | PI-01 | No identificada | H-02 |
| RF-07 | PI-01 | CC-01 | H-02, HC-02 |
| RF-08 | PI-01 | No identificada | H-03 |
| RF-09 | PI-01 | CC-01; PI-02 como contexto adicional | H-09, HC-07 |
| RF-10 | PI-01 | CC-01; PI-02 como contexto adicional | H-09, H-10, HC-07, HC-08 |
| RF-11 | PI-01 | No identificada | H-10 |
| RF-12 | PI-01 | No identificada | H-09 |

La fuente principal de RF-09 a RF-12 es PI-01. PI-02 aporta información contextual sobre reportes de mantenimiento y su registro en el teléfono. AT-01 describe experiencias con interrupciones de agua y luz. Los resultados complementarios de CC-01 se presentan en la sección 3.

## 5. Trazabilidad de conflictos y ambigüedades

| Identificador | Elemento analizado | Evidencia complementaria | Hallazgo | Estado |
|---|---|---|---|---|
| CP-01 | Distribución de los costos de servicios básicos | EV-05, EV-06 | HC-06 | Pendiente de resolución |
| AM-02 | Recordatorios y fechas de pago | EV-05, EV-06 | HC-04, HC-05 | Pendiente de validación |
| TE-01 | Información personal y privacidad | EV-05, EV-06 | HC-09 | Pendiente de validación |

Los resultados complementarios aportan información para analizar estos elementos, pero no constituyen una resolución formal ni una aprobación por parte de la propietaria.

## 6. Estado y limitaciones de la trazabilidad

Los requisitos RF-01 a RF-12 corresponden al catálogo de requisitos funcionales candidatos documentado en el LaTeX de TA-PFC-02. La fuente primaria registrada es PI-01; CC-01 proporciona los hallazgos complementarios indicados en la sección 3. PI-02 y AT-01 aportan contexto adicional al módulo de mantenimiento, según la descripción incluida en el LaTeX.

Los resultados de CC-01 corresponden a cuatro respuestas, de las cuales dos pertenecen a personas que no se identificaron con las situaciones de arrendamiento previstas. Por ello, los hallazgos tienen carácter exploratorio y no son generalizables a toda la población objetivo.

El catálogo documentado en el LaTeX comprende RF-01 a RF-12; RF-13 a RF-16 no aparecen formulados en esa versión. La relación entre requisitos y casos de uso se incorporará con los modelos correspondientes.

### 6.1. Actividad de análisis adicional: priorización preliminar MoSCoW

La **priorización preliminar MoSCoW** se elaboró como análisis documental a partir del catálogo RF-01 a RF-12, de los hallazgos PI-01 y de las restricciones ya recogidas en las entregas del proyecto. No es una actividad adicional de elicitación con participantes y no generó por sí misma grabaciones, consentimientos, encuestas ni resultados empíricos nuevos.

| Categoría propuesta | Requisitos | Cantidad |
|---|---|---|
| Must Have | RF-01, RF-02, RF-05, RF-06, RF-09 | 5 |
| Should Have | RF-03, RF-04, RF-07, RF-10, RF-11 | 5 |
| Could Have | RF-08, RF-12 | 2 |
| Won't Have | Ninguno en el catálogo analizado | 0 |

**Fundamento documental:** apartado «Priorización de requisitos» del archivo LaTeX de la Entrega 2, que contiene la valoración cualitativa de valor de negocio, riesgo de omisión y justificación para cada RF. La clasificación es un resultado del análisis documental, no una respuesta de los participantes. El 41,7 % corresponde a la cantidad de requisitos Must (5 de 12), no al esfuerzo de implementación.

**Documento de análisis:** sección «Priorización de requisitos» del LaTeX TA-PFC-02. Las evidencias de origen de RF-09 a RF-12 son EV-02 y EV-03, correspondientes a PI-01.

## 7. Historial de actualizaciones

| Fecha | Actualización | Responsable |
|---|---|---|
| 22/12/2026 | Registro de la trazabilidad inicial de RF-01 a RF-04 | Mayra Córdova |
| 24/12/2026 | Incorporación de RF-05 a RF-08 | Anderson Naranjo |
| 24/12/2026 | Incorporación de los hallazgos HC-01 a HC-09 del cuestionario CC-01 | Mayra Córdova |
| 24/12/2026 | Vinculación de EV-05 y EV-06 con los requisitos, conflictos y ambigüedades correspondientes | Mayra Córdova |
| 25/12/2026 | Ampliación de la matriz con RF-09 a RF-12, H-09 y H-10 y sus intervalos de entrevista | Erick Alvia |
| 25/12/2026 | Registro de la clasificación MoSCoW preliminar y de sus límites de evidencia y validación | Erick Alvia |

---

**Universidad Técnica Estatal de Quevedo — 2026**

**Equipo ACNV-Fabro-Arriendos**

**Proyecto FabroArriendos**
