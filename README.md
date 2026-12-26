# FabroArriendos

**Universidad Técnica Estatal de Quevedo · Ingeniería de Software**  
Ingeniería de Requerimientos (ISR-401) · 4.º A · 2026  
Equipo ACNV-Fabro-Arriendos · Docente Dr. Gleiston Guerrero

[Leer la entrega 1](PFC/E1/main.pdf) · [Leer la entrega 2](TA-PFC-02/main.pdf) · [Consultar la matriz de trazabilidad](TA-PFC-02/evidencias/MATRIZ_TRAZABILIDAD.md)

FabroArriendos es una propuesta para administrar habitaciones de alquiler y residencias estudiantiles en Quevedo. El proyecto parte de dificultades concretas de la gestión diaria, como distinguir pagos de arrendatarios con nombres similares, mantener actualizada la disponibilidad de habitaciones y explicar los cobros de servicios básicos.

Este repositorio documenta cómo el equipo pasó de las entrevistas y el cuestionario a los requisitos candidatos, su priorización y los casos de uso.

## Entregas

| Carpeta | Contenido | Documentos |
| --- | --- | --- |
| [PFC/E1](PFC/E1/) | **Entrega 1.** Problema, alcance, partes interesadas, contexto, plan de elicitación y organización del proyecto. | [Informe PDF](PFC/E1/main.pdf) · [Fuente LaTeX](PFC/E1/main.tex) · [Guía](PFC/E1/README.md) |
| [TA-PFC-02](TA-PFC-02/) | **Entrega 2.** Evidencias, análisis de conflictos y dependencias, priorización MoSCoW y modelado de casos de uso. | [Informe PDF](TA-PFC-02/main.pdf) · [Fuente LaTeX](TA-PFC-02/main.tex) · [Guía](TA-PFC-02/README.md) |

## Diagramas

| Modelo | Qué permite consultar | Archivos |
| --- | --- | --- |
| Contexto | El límite de FabroArriendos y sus intercambios con el entorno. | [Ver PDF](PFC/E1/figuras/Diagrama_Contexto.pdf) · [Fuente .drawio](PFC/E1/modelos/Diagrama_Contexto.drawio) |
| Casos de uso | Los 12 objetivos de uso asociados a la propietaria. La sección 8 de la entrega 2 detalla CU-01, CU-02 y CU-03. | [Ver PDF](TA-PFC-02/figuras/Diagrama_Casos_de_Uso.pdf) · [Fuente .drawio](TA-PFC-02/figuras/Diagrama_Casos_de_Uso.drawio) |

## Evidencias y trazabilidad

El [manifiesto de evidencias](TA-PFC-02/evidencias/MANIFIESTO.md) identifica las fuentes y sus condiciones de acceso. La [matriz de trazabilidad](TA-PFC-02/evidencias/MATRIZ_TRAZABILIDAD.md) relaciona los hallazgos con los 16 requisitos funcionales candidatos y sus casos de uso.

Por ejemplo, la entrevista **PI-01** documenta reclamos sobre el reparto de servicios básicos (**H-07**). El equipo propone registrar el gasto (**RF-13**, **CU-11**) y consultar su detalle (**RF-14**, **CU-02**). El criterio de reparto sigue pendiente de validación.

Las grabaciones, las transcripciones con datos personales y los consentimientos firmados se mantienen bajo acceso restringido. La documentación utiliza códigos para identificar a las personas entrevistadas.

## Equipo y responsabilidades

| Integrante | Entrega 1 | Entrega 2 |
| --- | --- | --- |
| Mayra Lucila Córdova Carreño | Organización, problema, objetivos y alcance | RF-01 a RF-04, evidencias e integración del informe |
| Anderson Jeampiere Naranjo Flores | Plan e instrumentos de elicitación y anonimización | RF-05 a RF-08, conflictos, dependencias y calidad de los requisitos |
| Erick Adalberto Alvia Villegas | Partes interesadas y perspectivas del contexto | RF-09 a RF-12 y priorización MoSCoW |
| David Octavio Vaca Romero | Diagrama de contexto, planificación, riesgos e integración técnica | RF-13 a RF-16, actores, casos de uso y trazabilidad entre requisitos y casos de uso |

## Compilación de los informes

Usa MiKTeX o TeX Live con pdfLaTeX y BibTeX. Desde la raíz del repositorio, abre la carpeta de la entrega con `cd PFC/E1` o `cd TA-PFC-02`. Ejecuta estos comandos en orden dentro de la carpeta elegida.

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado es `main.pdf` en esa misma carpeta. Si modificas un diagrama, exporta su PDF a la ruta indicada en la tabla de diagramas antes de recompilar.
