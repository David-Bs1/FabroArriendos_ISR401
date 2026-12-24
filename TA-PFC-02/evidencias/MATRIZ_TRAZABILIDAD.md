# Matriz de trazabilidad de evidencias y requisitos

## 1. Datos de identificación

- Proyecto: FabroArriendos
- Equipo: ACNV-Fabro-Arriendos
- Actividad: TA-PFC-02
- Responsable inicial: Mayra Córdova
- Última actualización: 24 de diciembre de 2026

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

### 2.1. Fuente de información

- Evidencia: PI-01.
- Identificadores asociados: EV-02 y EV-03.
- Participante: Propietaria.
- Fecha de entrevista: 5 de diciembre de 2026.
- Duración: 18 minutos y 45 segundos.
- Modalidad: Virtual, Google Meet.
- Entrevistadores: Mayra Córdova y Anderson Naranjo.

## 3. Trazabilidad complementaria del cuestionario CC-01

La siguiente matriz relaciona los hallazgos
preliminares del cuestionario complementario CC-01
con los requisitos funcionales candidatos y los
elementos identificados durante su análisis.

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
| RF-09 | PI-01 | CC-01 | H-09, HC-07 |
| RF-10 | PI-01 | CC-01 | H-09, H-10, HC-07, HC-08 |

Los requisitos RF-09 y RF-10 se incluyen en esta
tabla de correspondencias por su relación con el
cuestionario CC-01. Sus registros detallados de
entrevista deberán incorporarse en la sección 2
junto con los requisitos RF-11 y RF-12.

## 5. Trazabilidad de conflictos y ambigüedades

| Identificador | Elemento analizado | Evidencia complementaria | Hallazgo | Estado |
|---|---|---|---|---|
| CP-01 | Distribución de los costos de servicios básicos | EV-05, EV-06 | HC-06 | Pendiente de resolución |
| AM-02 | Recordatorios y fechas de pago | EV-05, EV-06 | HC-04, HC-05 | Pendiente de validación |
| TE-01 | Información personal y privacidad | EV-05, EV-06 | HC-09 | Pendiente de validación |

Los resultados complementarios aportan información
para analizar estos elementos, pero no constituyen
una resolución formal ni una aprobación por parte
de la propietaria.

## 6. Estado y limitaciones de la trazabilidad

Los requisitos registrados corresponden a candidatos
obtenidos del análisis de la entrevista inicial y
contrastados parcialmente con los resultados del
cuestionario complementario.

Los resultados de CC-01 corresponden a cuatro
respuestas, de las cuales dos pertenecen a personas
que no se identificaron con las situaciones de
arrendamiento previstas. Por ello, los hallazgos
tienen carácter exploratorio.

La matriz se actualizará progresivamente con los
requisitos de los demás integrantes, los resultados
definitivos de elicitación y la relación entre
requisitos funcionales y casos de uso.

## 7. Historial de actualizaciones

| Fecha | Actualización | Responsable |
|---|---|---|
| 22/12/2026 | Registro de la trazabilidad inicial de RF-01 a RF-04 | Mayra Córdova |
| 24/12/2026 | Incorporación de RF-05 a RF-08 | Anderson Naranjo |
| 24/12/2026 | Incorporación de los hallazgos HC-01 a HC-09 del cuestionario CC-01 | Mayra Córdova |
| 24/12/2026 | Vinculación de EV-05 y EV-06 con los requisitos, conflictos y ambigüedades correspondientes | Mayra Córdova |

---

**Universidad Técnica Estatal de Quevedo — 2026**

**Equipo ACNV-Fabro-Arriendos**

**Proyecto FabroArriendos**
