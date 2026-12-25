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
| Última actualización del manifiesto | 25 de diciembre de 2026 |
| Actualización de carpetas compartidas comunicada | 25 de diciembre de 2026 |
| Actualización de GitHub comunicada | 23 de diciembre de 2026; alcance de los cambios no comprobado en este manifiesto |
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
| EV-04 | Instrumento del cuestionario CC-01 | 22/12/2026 | Mayra Córdova | Disponible |
| EV-05 | Resultados preliminares del cuestionario CC-01 | 24/12/2026 | Mayra Córdova | Disponible — 4 respuestas |
| EV-06 | Análisis preliminar de resultados CC-01 | 24/12/2026 | Mayra Córdova | Disponible — análisis preliminar |
| EV-07 | Consentimiento informado PI-02 | 03/12/2026, fecha indicada en el consentimiento | Erick Alvia, entrevistador | Archivo visible en carpeta compartida; huella declarada pendiente de cotejo |
| EV-08 | Grabación de entrevista PI-02 | 03/12/2026, fecha indicada en el consentimiento y en el nombre del archivo | Erick Alvia, entrevistador | Archivo visible en carpeta compartida; SHA-256 pendiente |
| EV-09 | Consentimiento informado AT-01 | 03/12/2026, fecha indicada en el consentimiento | Erick Alvia, entrevistador | Archivo visible en carpeta compartida; huella declarada pendiente de cotejo |
| EV-10 | Grabación de entrevista AT-01 | Fecha de realización pendiente de comprobación independiente; consentimiento fechado 03/12/2026 | Erick Alvia, entrevistador | Archivo visible en carpeta compartida con código de nombre inconsistente; SHA-256 pendiente |

## 4. Integridad de las evidencias

Los días 22 y 24 de diciembre de 2026 se registraron las huellas SHA-256 de las evidencias EV-01 a EV-06 mediante Windows PowerShell. El 25 de diciembre se recibieron dos huellas adicionales para los consentimientos PI-02 y AT-01. Estas dos huellas son **valores proporcionados por el equipo**; su correspondencia con los archivos exactos de Google Drive todavía necesita cotejarse antes de considerarlas verificadas. Los archivos audiovisuales EV-08 y EV-10 no tienen huellas SHA-256 facilitadas.

| ID | Archivo original | SHA-256 |
|---|---|---|
| EV-01 | PI-01_Consentimiento_Firmado.pdf | `1D48F5D6A93A2E0512617DEF15CE73C2529C7DD347AC4A3C5FF9B74B6B02566E` |
| EV-02 | PI-01_Entrevista_Propietaria_2026-12-05.mp4 | `85AE6EE90957B74BDB7572BFAFFF589AE0C71D4BD18B4632C27AA3FA9FB4AB9F` |
| EV-03 | PI-01 Entrevista Propietaria 2026-12-05.txt | `73FC2D315D440DC3BE34884E74A08FA81F611A56DF05E688DDC340187A63D7E5` |
| EV-04 | CC-01_Instrumento_Cuestionario.pdf | `8AE9FFBC9D1B617DE787B7F19BA3C9A8969938CE581AC7FBDDF775A4CB9D43AE` |
| EV-05 | CC-01_Resultados_Preliminares_2026-12-24.pdf | `D3A4976282E25DDDFFD2CA9CFA9BFBCA7067F114C570A39494C33E47CDFEC538` |
| EV-06 | ANALISIS_PRELIMINAR.md | `0D9366F729E16360DF3D60A865D547621C4C55A648C7E7E2B3651ACE91FA469D` |
| EV-07 | PI-02_Consentimiento_Firmado.pdf, nombre visible en Drive | `AAC81C0D04918CB541C98A19FDB0EF6295CC254A90FCB04E0795B7402E51C9DF` — **declarado, pendiente de cotejo con archivo de Drive** |
| EV-08 | PI-02_Entrevista_Audio_Propietaria_2026-12-03.mp4 | **Pendiente de calcular** |
| EV-09 | Consentimiento_AT-01.pdf, nombre visible en Drive | `617FA4E268AFC925C15DE6EFAFB35D834D347885807824A44D4A263FF62B0C1F` — **declarado, pendiente de cotejo con archivo de Drive** |
| EV-10 | Entrevista_Audio_PI-02.mp4, nombre visible en la carpeta AT-01; identificación por confirmar | **Pendiente de calcular** |

### 4.1. Comandos utilizados

Verificación inicial de archivos:

```powershell
Get-ChildItem -File | Get-FileHash -Algorithm SHA256 | Format-List
```

Verificación de los resultados preliminares:

```powershell
Get-FileHash -LiteralPath ".\CC-01_Resultados_Preliminares_2026-12-24.pdf" -Algorithm SHA256 | Format-List
```

Verificación del documento de análisis preliminar:

```powershell
Get-FileHash -LiteralPath ".\ANALISIS_PRELIMINAR.md" -Algorithm SHA256 | Format-List
```

Verificación pendiente de las nuevas evidencias con los archivos originales descargados de Drive:

```powershell
Get-FileHash -LiteralPath ".\PI-02_Consentimiento_Firmado.pdf" -Algorithm SHA256
Get-FileHash -LiteralPath ".\PI-02_Entrevista_Audio_Propietaria_2026-12-03.mp4" -Algorithm SHA256
Get-FileHash -LiteralPath ".\Consentimiento_AT-01.pdf" -Algorithm SHA256
Get-FileHash -LiteralPath ".\Entrevista_Audio_PI-02.mp4" -Algorithm SHA256
```

El último nombre de archivo debe comprobarse contra su contenido antes de clasificar la grabación como AT-01. No se deben renombrar originales sin conservar su identificación histórica.

### 4.2. Herramientas de verificación

- Sistema operativo: Windows.
- Herramienta: Windows PowerShell 5.1.
- Algoritmo: SHA-256.
- Fecha de verificación inicial: 22/12/2026.
- Fecha de verificación complementaria previa: 24/12/2026.
- Fecha de recepción de hashes adicionales no cotejados: 25/12/2026.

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

### 5.1. Entrevista PI-02

| Campo | Información |
|---|---|
| Código | PI-02 |
| Técnica | Entrevista semiestructurada |
| Participante | Propietaria / arrendadora |
| Lugar | Quevedo, Ecuador |
| Fecha | 3 de diciembre de 2026, según consentimiento original |
| Modalidad | Presencial, con grabación de audio |
| Plataforma | No aplica; grabadora de voz |
| Duración | Aproximadamente 19 minutos y 57 segundos, según la transcripción disponible |
| Entrevistador | Erick Alvia |
| Consentimiento informado | Firmado, conforme al documento aportado |
| Evidencias asociadas en Drive | EV-07 y EV-08 |
| Transcripción | Documento de transcripción proporcionado al equipo; no verificado en la carpeta compartida de la captura |

El contenido de la entrevista aborda arrendamiento de un departamento, contratos, registro de ingresos y egresos, servicios básicos y mantenimiento. La transcripción puede respaldar el análisis de requisitos; se deberá registrar formalmente en el inventario compartido una vez confirmada su ubicación, nombre y huella de integridad.

### 5.2. Entrevista AT-01

| Campo | Información |
|---|---|
| Código | AT-01 |
| Técnica | Entrevista semiestructurada |
| Participante | Arrendatario / estudiante |
| Lugar | Quevedo, Ecuador, según información facilitada por el equipo |
| Fecha | 3 de diciembre de 2026, según consentimiento; confirmar fecha efectiva de grabación |
| Modalidad | Presencial, con grabación de audio |
| Plataforma | No aplica; grabadora de voz |
| Duración | No consta en las evidencias consultadas |
| Entrevistador | Erick Alvia |
| Consentimiento informado | Firmado, conforme al documento aportado |
| Evidencias asociadas en Drive | EV-09 y EV-10, sujeto a confirmar identificación del audio |
| Transcripción | Documento de transcripción proporcionado al equipo; no verificado en la carpeta compartida de la captura |

La entrevista describe la búsqueda de alojamiento, la influencia del precio y ubicación, la comprobación de condiciones, los comprobantes de pagos y la importancia de información actualizada. **Observación de nomenclatura:** en la carpeta `02-AT-ARRENDATARIO` se muestra el archivo `Entrevista_Audio_PI-02.mp4`, aunque el código PI-02 pertenece a la propietaria. Es necesario verificar si el archivo corresponde efectivamente a AT-01 antes de vincularlo de manera definitiva.

### 5.3. Organización de la carpeta compartida al 25/12/2026

Según las capturas proporcionadas, la carpeta `GA-PE-02-SUM-CHR` contiene las subcarpetas siguientes:

| Carpeta | Contenido verificado visualmente |
|---|---|
| `01-PI-01-PROPIETARIA` | Carta de aceptación, consentimiento PI-01, video PI-01, consentimiento PI-02, audio PI-02 |
| `02-AT-ARRENDATARIO` | Consentimiento AT-01 y archivo de audio denominado `Entrevista_Audio_PI-02.mp4` |
| `03-PI-03-MANTENIMIENTO` | Carpeta visible; **sin contenido inspeccionado ni entrevista acreditada** |
| `04-CUESTIONARIO` | Carpeta visible; detalle de contenido no inspeccionado en las capturas |

La existencia de las carpetas no prueba por sí sola realización de entrevistas adicionales ni incorporación de todos los documentos citados en el manifiesto. No se han verificado fechas de modificación ni permisos específicos de cada archivo.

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
| Respuestas registradas | 4 |
| Consentimientos registrados | 4 |
| Fecha de corte preliminar | 24/12/2026 |
| Estado | Recolección de respuestas y análisis preliminar |
| Evidencias asociadas | EV-04, EV-05 y EV-06 |

### 6.1. Enlace del instrumento

https://docs.google.com/forms/d/e/1FAIpQLSfjfY6fmQIL81M9aGotr2Vq_W5UB3eaFvfSmDFA9bjap

### 6.2. Resultados preliminares

El 24 de diciembre de 2026 se registró un corte
preliminar del cuestionario CC-01, que contiene
cuatro respuestas recopiladas mediante Google Forms.

El archivo EV-05 contiene los gráficos, frecuencias,
porcentajes y respuestas abiertas disponibles en la
fecha de consulta.

| Campo | Información |
|---|---|
| Identificador | EV-05 |
| Archivo | CC-01_Resultados_Preliminares_2026-12-24.pdf |
| Formato | PDF |
| Fecha de corte | 24/12/2026 |
| Número de respuestas | 4 |
| Consentimientos registrados | 4 |
| Estado | Preliminar |
| Responsable | Mayra Córdova |
| Algoritmo de integridad | SHA-256 |

**Archivo de evidencia:**

[CC-01_Resultados_Preliminares_2026-12-24.pdf](CC-01/CC-01_Resultados_Preliminares_2026-12-24.pdf)

### 6.3. Trazabilidad preliminar

| Evidencia | Requisito | Aspecto relacionado |
|---|---|---|
| EV-02 y EV-03 | RF-01 a RF-12 | Hallazgos obtenidos durante la entrevista PI-01 |
| EV-05 y EV-06 | RF-02 | Consulta de obligaciones pendientes |
| EV-05 y EV-06 | RF-03 | Recordatorios de pago |
| EV-05 y EV-06 | RF-07 | Consulta de habitaciones disponibles |
| EV-05 y EV-06 | RF-09 | Registro de solicitudes de mantenimiento |
| EV-05 y EV-06 | RF-10 | Seguimiento de mantenimiento |

La trazabilidad deberá ampliarse cuando se incorporen
los requisitos RF-13 a RF-16 y se actualice el análisis
del cuestionario con los resultados definitivos.

Las evidencias administrativas y los instrumentos de
elicitación respaldan la ejecución y autorización de las
actividades, pero no constituyen por sí solos el origen
de los requisitos funcionales.

La relación detallada entre hallazgos y requisitos
funcionales se encuentra en:

[MATRIZ_TRAZABILIDAD.md](MATRIZ_TRAZABILIDAD.md)

### 6.4. Limitaciones

Los resultados registrados corresponden a una muestra
preliminar de cuatro participantes. Dos de ellos
seleccionaron la opción «Ninguna de las anteriores»
en la pregunta sobre su situación respecto al arriendo.

Por tanto, los resultados tienen carácter exploratorio
y no pueden generalizarse a toda la población objetivo.

La recolección permanece abierta y los resultados
podrán actualizarse con nuevas respuestas.

### 6.5. Análisis preliminar de resultados

El análisis preliminar del cuestionario CC-01 se
encuentra documentado en la evidencia EV-06.

El documento contiene las frecuencias, porcentajes,
hallazgos, trazabilidad con los requisitos funcionales
y limitaciones correspondientes a las cuatro respuestas
registradas hasta el 24 de diciembre de 2026.

| Campo | Información |
|---|---|
| Identificador | EV-06 |
| Archivo | ANALISIS_PRELIMINAR.md |
| Formato | Markdown |
| Fecha de elaboración | 24/12/2026 |
| Fuente principal | EV-05 |
| Número de respuestas analizadas | 4 |
| Método de procesamiento | Estadística descriptiva |
| Responsable de revisión | Mayra Córdova |
| Estado | Disponible — análisis preliminar |
| Algoritmo de integridad | SHA-256 |

El análisis contempla las necesidades relacionadas
con los pagos, la disponibilidad de habitaciones,
el mantenimiento, la distribución de los servicios
básicos y la privacidad de los arrendatarios.

También incorpora hallazgos complementarios para
la revisión del conflicto CP-01, la ambigüedad AM-02
y la tensión TE-01.

Las interpretaciones y propuestas de refinamiento
deberán ser revisadas por el equipo y validadas con
las partes interesadas antes de modificar el catálogo
definitivo de requisitos.

**Archivo de evidencia:**

[ANALISIS_PRELIMINAR.md](CC-01/ANALISIS_PRELIMINAR.md)

## 7. Custodia y protección de evidencias

Los archivos que contienen firmas, grabaciones o información personal deben mantenerse bajo acceso restringido en Google Drive. Las capturas permiten constatar que existen archivos compartidos, pero no verificar los permisos efectivos de acceso.

Los instrumentos y resultados agregados que no
contienen información personal se organizan dentro
de la carpeta `evidencias/` del repositorio.

Para la gestión de las evidencias se consideran los
siguientes criterios:

- Protección de la identidad de los participantes.
- Conservación de los archivos originales.
- Acceso autorizado a las evidencias sensibles.
- Uso de la información con fines académicos.
- Registro de huellas de integridad SHA-256.
- Trazabilidad entre evidencias, hallazgos y requisitos.
- Actualización progresiva del manifiesto.

Los archivos originales deberán conservarse sin modificaciones para permitir la comprobación de sus huellas SHA-256. Las versiones maquetadas o anonimizadas se consideran derivados distintos y requieren hashes propios si se registran como nuevas evidencias.

Si un archivo se modifica como resultado de una
actualización, deberá registrarse su nueva huella
de integridad, conservando el historial de versiones
correspondiente.

## 8. Historial de actualizaciones

**Nota de fechas:** las filas históricas se mantienen tal como estaban registradas. La fecha comunicada para la actualización de GitHub es 23/12/2026 y la actualización de la carpeta compartida es 25/12/2026; esto no modifica las fechas anteriores del cuestionario CC-01.

| Fecha | Actualización | Responsable |
|---|---|---|
| 22/12/2026 | Creación del manifiesto y registro de las evidencias de PI-01 | Mayra Córdova |
| 22/12/2026 | Registro de las huellas SHA-256 de las evidencias de PI-01 | Mayra Córdova |
| 22/12/2026 | Incorporación del instrumento del cuestionario CC-01 y su huella de integridad | Mayra Córdova |
| 24/12/2026 | Incorporación de EV-05, correspondiente a los resultados preliminares del cuestionario CC-01 | Mayra Córdova |
| 24/12/2026 | Registro de cuatro respuestas, actualización de la trazabilidad y verificación SHA-256 de EV-05 | Mayra Córdova |
| 24/12/2026 | Incorporación del documento de análisis preliminar EV-06 | Mayra Córdova |
| 24/12/2026 | Registro de la huella SHA-256 de EV-06 y actualización de la trazabilidad de los resultados | Mayra Córdova |
| 25/12/2026 | Actualización comunicada de las carpetas compartidas; incorporación al manifiesto de PI-02 y AT-01 como EV-07 a EV-10 | Erick Alvia, actualización del manifiesto |
| 25/12/2026 | Recepción de dos huellas SHA-256 declaradas para consentimientos PI-02 y AT-01; cotejo pendiente | Erick Alvia, fuente de los valores |
| 25/12/2026 | Identificación de nombre inconsistente del audio en la carpeta AT-01 y registro de pendientes de verificación | Actualización documental |
| 23/12/2026 | Fecha de actualización de GitHub informada por el equipo; sin detalle verificado de commits ni archivos modificados | Equipo ACNV-Fabro-Arriendos |

### 8.1. Verificaciones pendientes

1. Calcular los SHA-256 de los audios EV-08 y EV-10 desde los archivos exactos de Google Drive.
2. Comprobar contra esos mismos archivos si las huellas declaradas de EV-07 y EV-09 son correctas. Los PDF originales aportados en este chat y las versiones Word adaptadas no presentan esas mismas huellas, por lo que **no puede asumirse identidad binaria**.
3. Confirmar el contenido de `Entrevista_Audio_PI-02.mp4` ubicado en `02-AT-ARRENDATARIO` y corregir su nomenclatura de forma controlada si corresponde a AT-01.
4. Confirmar la fecha efectiva y duración de AT-01, si existe registro independiente del consentimiento.
5. Confirmar si las transcripciones PI-02 y AT-01 y sus registros de primer contacto fueron subidos a Drive; solo entonces asignar nuevas claves de evidencia y hashes.
6. Precisar los archivos modificados en GitHub el 23/12/2026 mediante el historial de commits, sin alterar los registros históricos del 24/12/2026.

---

**Universidad Técnica Estatal de Quevedo — 2026**

**Equipo ACNV-Fabro-Arriendos**

**Proyecto FabroArriendos**
