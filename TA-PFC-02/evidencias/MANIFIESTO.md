
# Manifiesto de evidencias — TA-PFC-02

## 1. Datos de identificación

| Campo | Información |
|---|---|
| Universidad | Universidad Técnica Estatal de Quevedo |
| Carrera | Ingeniería de Software |
| Asignatura | Ingeniería de Requerimientos (ISR-401) |
| Docente | Dr. Gleiston Guerrero |
| Curso | 4to Software "A" |
| Proyecto | FabroArriendos |
| Equipo | ACNV-Fabro-Arriendos |
| Actividad | TA-PFC-02 — Entrega 2 |
| Fecha de registro | 22 de diciembre de 2026 |
| Fecha límite | 26 de diciembre de 2026 |

## 2. Integrantes

- ALVIA VILLEGAS ERICK ADALBERTO
- CORDOVA CARREÑO MAYRA LUCILA
- NARANJO FLORES ANDERSON JEAMPIERE
- VACA ROMERO DAVID OCTAVIO

## 3. Registro de evidencias

| ID | Evidencia | Fecha | Responsable | Estado |
|---|---|---|---|---|
| EV-01 | Consentimiento informado PI-01 | 05/12/2026 | Mayra Córdova y Anderson Naranjo | Disponible |
| EV-02 | Grabación de la entrevista PI-01 | 05/12/2026 | Mayra Córdova y Anderson Naranjo | Disponible |
| EV-03 | Transcripción de la entrevista PI-01 | Pendiente de confirmar | Mayra Córdova y Anderson Naranjo | Disponible |
| EV-04 | Cuestionario complementario CC-01 | 22/12/2026 | Mayra Córdova | Publicado |
| EV-05 | Respuestas del cuestionario CC-01 | Pendiente | Pendiente de asignación | En recolección |
| EV-06 | Análisis de resultados CC-01 | Pendiente | Pendiente de asignación | Pendiente |

## 4. Integridad de las evidencias

El 22 de diciembre de 2026 se calcularon los hashes
SHA-256 de los archivos originales mediante Windows
PowerShell para verificar su integridad y facilitar
la comprobación posterior de los archivos.

| ID | Archivo original | SHA-256 |
|---|---|---|
| EV-01 | PI-01_Consentimiento_Firmado.pdf | `1D48F5D6A93A2E0512617DEF15CE73C2529C7DD347AC4A3C5FF9B74B6B02566E` |
| EV-02 | PI-01_Entrevista_Propietaria_2026-12-05.mp4 | `85AE6EE90957B74BDB7572BFAFFF589AE0C71D4BD18B4632C27AA3FA9FB4AB9F` |
| EV-03 | PI-01 Entrevista Propietaria 2026-12-05.txt | `73FC2D315D440DC3BE34884E74A08FA81F611A56DF05E688DDC340187A63D7E5` |
| EV-04 | Instrumento del cuestionario CC-01 | Pendiente de exportar |
| EV-05 | Respuestas CC-01 | Pendiente |
| EV-06 | Resultados CC-01 | Pendiente |

### 4.1. Comando utilizado

```powershell
Get-ChildItem -File | Get-FileHash -Algorithm SHA256 | Format-List
```

### 4.2. Herramientas de verificación

- Sistema operativo: Windows.
- Herramienta: Windows PowerShell 5.1.
- Algoritmo: SHA-256.
- Fecha de verificación: 22/12/2026.

## 5. Entrevista PI-01

| Campo | Información |
|---|---|
| Código | PI-01 |
| Técnica | Entrevista semiestructurada |
| Participante | Propietaria de habitaciones de arriendo |
| Ubicación de la organización | Quevedo, Ecuador |
| Fecha | 5 de diciembre de 2026 |
| Modalidad | Virtual |
| Plataforma | Google Meet |
| Duración | 18 minutos y 45 segundos |
| Entrevistadores | Mayra Córdova y Anderson Naranjo |
| Consentimiento informado | Firmado |
| Evidencias asociadas | EV-01, EV-02 y EV-03 |

La entrevista constituye una fuente primaria para la
identificación de necesidades, problemas y requisitos
funcionales candidatos del sistema FabroArriendos.

## 6. Cuestionario complementario CC-01

| Campo | Información |
|---|---|
| Código | CC-01 |
| Técnica | Cuestionario |
| Instrumento | Google Forms |
| Modalidad | Virtual |
| Responsable | Mayra Córdova |
| Fecha de publicación | 22/12/2026 |
| Número de preguntas | 9 |
| Participación | Voluntaria |
| Recopilación de nombres y correos | No |
| Población objetivo | Personas adultas que arriendan, han arrendado o buscan arrendar habitaciones |
| Estado | Recolección de respuestas |
| Evidencias asociadas | EV-04, EV-05 y EV-06 |

### 6.1. Enlace del instrumento

https://docs.google.com/forms/d/e/1FAIpQLSfjfY6fmQIL81M9aGotr2Vq_W5UB3eaFvfSmDFA9bjapvetcQ/viewform

### 6.2. Aspectos evaluados

- Perfil de los arrendatarios.
- Dificultades durante el arrendamiento.
- Funcionalidades requeridas.
- Recordatorios de pagos.
- Prórrogas de pagos.
- Cobro de servicios básicos.
- Seguimiento de solicitudes de mantenimiento.
- Necesidades y sugerencias adicionales.

### 6.3. Resultados

Los resultados serán incorporados después de finalizar
la recolección y el procesamiento de las respuestas
reales de los participantes.

## 7. Trazabilidad de las evidencias

La relación entre las evidencias, los hallazgos y los
requisitos funcionales se documenta en:

[MATRIZ_TRAZABILIDAD.md](MATRIZ_TRAZABILIDAD.md)

La matriz deberá actualizarse conforme se incorporen
nuevos requisitos y resultados de la elicitación.

## 8. Custodia y confidencialidad

Los documentos originales que contienen firmas,
información personal o grabaciones se conservan bajo
acceso controlado.

Las evidencias publicadas deben respetar las condiciones
establecidas en el consentimiento informado de los
participantes.

Los resultados del cuestionario se procesarán de manera
agregada, evitando la identificación de los participantes.

## 9. Estado de las evidencias

- [x] Consentimiento informado PI-01.
- [x] Grabación de la entrevista PI-01.
- [x] Transcripción de la entrevista PI-01.
- [x] Cálculo SHA-256 del consentimiento.
- [x] Cálculo SHA-256 de la grabación.
- [x] Cálculo SHA-256 de la transcripción.
- [x] Publicación del cuestionario CC-01.
- [ ] Exportación del instrumento CC-01.
- [ ] Exportación de las respuestas CC-01.
- [ ] Procesamiento de resultados CC-01.
- [ ] Cálculo SHA-256 de las evidencias complementarias.
- [ ] Actualización final de la matriz de trazabilidad.
- [ ] Verificación del acceso del docente a las evidencias.
