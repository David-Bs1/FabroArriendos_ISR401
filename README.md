# FabroArriendos

**Universidad Técnica Estatal de Quevedo · Ingeniería de Software**  
Ingeniería de Requerimientos (ISR-401) · 4to Software "A" · 2026  
Equipo ACNV-Fabro-Arriendos · Docente Dr. Gleiston Guerrero  

**Última actualización:** 26 de diciembre de 2026.

[Leer la entrega 1](PFC/E1/main.pdf) · [Leer la entrega 2](TA-PFC-02/main.pdf) · [Consultar la matriz de trazabilidad](TA-PFC-02/evidencias/MATRIZ_TRAZABILIDAD.md)

FabroArriendos es una propuesta para administrar habitaciones de alquiler y residencias estudiantiles en Quevedo. El proyecto parte de dificultades concretas de la gestión diaria, como distinguir pagos de arrendatarios con nombres similares, mantener actualizada la disponibilidad de habitaciones y explicar los cobros de servicios básicos.

Este repositorio documenta cómo el equipo pasó de las entrevistas y el cuestionario a los requisitos candidatos, su análisis, priorización y modelado mediante casos de uso.

## Entregas

| Carpeta | Contenido | Documentos |
| --- | --- | --- |
| [PFC/E1](PFC/E1/) | **Entrega 1.** Problema, alcance, partes interesadas, contexto, plan de elicitación y organización del proyecto. | [Informe PDF](PFC/E1/main.pdf) · [Fuente LaTeX](PFC/E1/main.tex) · [Guía](PFC/E1/README.md) |
| [TA-PFC-02](TA-PFC-02/) | **Entrega 2.** Evidencias, análisis de conflictos y dependencias, priorización MoSCoW y modelado de casos de uso. | [Informe PDF](TA-PFC-02/main.pdf) · [Fuente LaTeX](TA-PFC-02/main.tex) · [Guía](TA-PFC-02/README.md) |

## Diagramas

| Modelo | Qué permite consultar | Archivos |
| --- | --- | --- |
| Contexto | El límite de FabroArriendos y sus intercambios con el entorno. | [Ver PDF](PFC/E1/figuras/Diagrama_Contexto.pdf) · [Fuente .drawio](PFC/E1/modelos/Diagrama_Contexto.drawio) |
| Casos de uso | Los 12 casos de uso asociados a la propietaria. La sección de modelado de la entrega 2 detalla CU-01, CU-02 y CU-03. | [Ver PDF](TA-PFC-02/figuras/Diagrama_Casos_de_Uso.pdf) · [Fuente .drawio](TA-PFC-02/figuras/Diagrama_Casos_de_Uso.drawio) |

## Evidencias y trazabilidad

El [manifiesto de evidencias](TA-PFC-02/evidencias/MANIFIESTO.md) identifica las fuentes, sus responsables, las condiciones de acceso y las huellas de integridad SHA-256.

La [matriz de trazabilidad](TA-PFC-02/evidencias/MATRIZ_TRAZABILIDAD.md) relaciona los hallazgos con los 16 requisitos funcionales candidatos y sus casos de uso.

### Actividades de elicitación

| Código | Actividad | Participante |
| --- | --- | --- |
| PI-01 | Entrevista semiestructurada | Propietaria |
| PI-02 | Entrevista semiestructurada | Propietaria |
| AT-01 | Entrevista semiestructurada | Arrendatario |
| CC-01 | Cuestionario complementario | Cinco participantes |

Los resultados del cuestionario tienen carácter exploratorio debido al tamaño de la muestra y a las características de los participantes.

### Documentación del cuestionario CC-01

- [Instrumento del cuestionario](TA-PFC-02/evidencias/CC-01/CC-01_Instrumento_Cuestionario.pdf).
- [Resultados preliminares](TA-PFC-02/evidencias/CC-01/CC-01_Resultados_Preliminares_2026-12-24.pdf).
- [Análisis preliminar](TA-PFC-02/evidencias/CC-01/ANALISIS_PRELIMINAR.md).
- [Resultados finales](TA-PFC-02/evidencias/CC-01/CC-01_Resultados_Finales_2026-12-26.pdf).
- [Análisis final](TA-PFC-02/evidencias/CC-01/ANALISIS_FINAL.md).

### Resolución de conflictos

La entrevista PI-01 documenta reclamos sobre el reparto de servicios básicos (H-07). Los requisitos RF-13 y RF-14 permiten registrar los gastos y consultar su detalle mediante los casos de uso CU-11 y CU-02.

El 26 de diciembre de 2026, el equipo acordó las soluciones de CP-01 y CP-02 y obtuvo la conformidad de la propietaria mediante una conversación por mensajería.

| Identificador | Conflicto | Resolución acordada | Estado |
| --- | --- | --- | --- |
| CP-01 | Distribución de los costos de servicios básicos | Registrar el importe total, el criterio de distribución y las cuotas correspondientes a cada arrendatario. | Resuelto |
| CP-02 | Coincidencia de visitas y capacidad de atención | Advertir sobre horarios coincidentes y permitir la reprogramación o confirmación de una visita conjunta autorizada. | Resuelto |

El respaldo de estas decisiones se encuentra en el [registro de validación VA-01](TA-PFC-02/evidencias/VA-01_Registro_Validacion.md).

Las ambigüedades AM-01 y AM-02, así como la tensión TE-01 relacionada con la privacidad, permanecen pendientes de validación.

### Custodia de evidencias

Las grabaciones, las transcripciones con datos personales y los consentimientos firmados se mantienen bajo acceso restringido en Google Drive.

La documentación utiliza códigos para identificar a las personas entrevistadas y proteger su identidad.

[Carpeta institucional de evidencias](https://drive.google.com/drive/u/1/folders/1l8dOamMQ7HgL4nOkSwOgEw8y0IjXH0a6)

### Verificación de integridad

El 26 de diciembre de 2026 se completó el cotejo de las huellas SHA-256 de las 16 evidencias registradas en el manifiesto.

Se verificaron 14 archivos descargados de Google Drive y dos archivos conservados en el repositorio, correspondientes a EV-06 y EV-16.

| Procedencia | Archivos cotejados | Coincidencias |
| --- | ---: | ---: |
| Google Drive | 14 | 14 |
| Repositorio GitHub | 2 | 2 |
| **Total** | **16** | **16** |

Las 16 huellas calculadas coincidieron con las registradas en el manifiesto. No quedaron evidencias pendientes de cotejo SHA-256.

La comprobación se realizó mediante Windows PowerShell 5.1, utilizando el algoritmo SHA-256.

## Priorización de requisitos

Los 16 requisitos funcionales candidatos fueron clasificados mediante MoSCoW, considerando su valor de negocio y el riesgo asociado a su omisión.

| Categoría | Cantidad |
| --- | ---: |
| Must Have | 5 |
| Should Have | 8 |
| Could Have | 3 |
| Won't Have | 0 |
| **Total** | **16** |

## Equipo y responsabilidades

| Integrante | Entrega 1 | Entrega 2 |
| --- | --- | --- |
| Mayra Lucila Córdova Carreño | Organización, problema, objetivos y alcance | RF-01 a RF-04, evidencias, cuestionario, trazabilidad e integración del informe |
| Anderson Jeampiere Naranjo Flores | Plan e instrumentos de elicitación y anonimización | RF-05 a RF-08, conflictos, dependencias y calidad de los requisitos |
| Erick Adalberto Alvia Villegas | Partes interesadas y perspectivas del contexto | RF-09 a RF-12, entrevistas complementarias y priorización MoSCoW |
| David Octavio Vaca Romero | Diagrama de contexto, planificación, riesgos e integración técnica | RF-13 a RF-16, actores, casos de uso y trazabilidad entre requisitos y casos de uso |

Los aportes individuales se respaldan mediante el historial de commits y los artefactos incorporados por cada integrante.

## Compilación de los informes

Se requiere MiKTeX o TeX Live con pdfLaTeX y BibTeX.

Desde la raíz del repositorio, acceder al directorio de la entrega correspondiente:

### Entrega 1

```sh
cd PFC/E1
```

### Entrega 2

```sh
cd TA-PFC-02
```

Ejecutar los siguientes comandos en orden dentro de la carpeta elegida:

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado será el archivo `main.pdf` en la carpeta correspondiente.

Los archivos `main.tex`, `referencias.bib` y las figuras deben conservar sus rutas originales.

Si se modifica un diagrama, se deberá exportar nuevamente su PDF antes de recompilar el informe.

Las dependencias específicas de cada documento se encuentran en el README de su respectiva entrega.

## Resumen del proyecto

| Artefacto | Cantidad |
| --- | ---: |
| Entrevistas registradas | 3 |
| Cuestionarios complementarios | 1 |
| Respuestas finales del cuestionario | 5 |
| Evidencias registradas en la E2 | 16 |
| Evidencias cotejadas mediante SHA-256 | 16 |
| Evidencias pendientes de cotejo SHA-256 | 0 |
| Requisitos funcionales candidatos | 16 |
| Requisitos priorizados | 16 |
| Conflictos resueltos | 2 |
| Diagramas de contexto | 1 |
| Diagramas generales de casos de uso | 1 |
| Casos de uso generales | 12 |
| Casos de uso detallados | 3 |

---

**Universidad Técnica Estatal de Quevedo — 2026**

**Equipo ACNV-Fabro-Arriendos**
