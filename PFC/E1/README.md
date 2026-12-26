# TA-PFC-E1 — FabroArriendos

## Datos de identificación

| Campo | Información |
|---|---|
| Universidad | Universidad Técnica Estatal de Quevedo |
| Carrera | Ingeniería de Software |
| Asignatura | Ingeniería de Requerimientos (ISR-401) |
| Curso | 4to Software "A" |
| Docente | Dr. Gleiston Guerrero |
| Equipo | ACNV-Fabro-Arriendos |
| Proyecto | FabroArriendos |
| Actividad | TA-PFC-E1 — Visión, alcance, partes interesadas, contexto y plan de elicitación |
| Modalidad | Grupal, con calificación individual |
| Fecha límite original | 21 de noviembre de 2026, 23:59 |

## Descripción

Recuperación de la base documental del proyecto correspondiente a la primera entrega: identificación de la organización, visión y alcance, partes interesadas, contexto, plan de elicitación, ética y gestión del proyecto. La E1 no fue presentada en su plazo original.

## Integrantes y distribución de responsabilidades

| Integrante | Responsabilidades asignadas |
|---|---|
| Córdova Carreño Mayra Lucila | Organización real, carta de aceptación y registro del primer contacto, problema, visión, al menos tres objetivos medibles, alcance, restricciones y modelo de consentimiento informado. |
| Naranjo Flores Anderson Jeampiere | Plan de elicitación, selección y justificación de técnicas, cronograma de sesiones, guion de entrevista, cuestionario, guía de observación o taller y procedimiento de anonimización y custodia de evidencias. |
| Alvia Villegas Erick Adalberto | Identificación de al menos ocho partes interesadas, interés, influencia, disponibilidad, matriz poder–interés, estrategias de participación y tabla de las ocho perspectivas del contexto. |
| Vaca Romero David Octavio | Diagrama de contexto y fuente editable, roles del equipo, cronograma hasta la semana 17, plan de comunicación, registro de riesgos e integración y verificación técnica del documento. |

Cada integrante redactará sus apartados, incorporará las fuentes consultadas y registrará sus aportes verificables desde su cuenta. La revisión final del informe corresponde a todo el equipo.

## Productos esperados

- Documento LaTeX de 12 a 20 páginas de contenido y PDF compilado.
- Referencias bibliográficas en estilo IEEE: al menos cinco, dos de los últimos cinco años.
- Tres instrumentos de elicitación: entrevista, cuestionario y guía de observación o taller.
- Registro del primer contacto y manifiesto de evidencias, incluida la carta de aceptación bajo custodia privada.
- Diagrama de contexto y matriz poder–interés con sus fuentes editables.

## Estructura prevista

```text
PFC/E1/
├── README.md
├── main.tex
├── main.pdf
├── referencias.bib
├── instrumentos/
├── evidencias/
│   └── MANIFIESTO.md
├── modelos/
└── figuras/
```

Las evidencias que contengan datos personales se custodiarán en un espacio privado institucional, sin publicarlas en el repositorio.

## Compilación

Se necesita una instalación de MiKTeX o TeX Live con pdfLaTeX, BibTeX y el estilo `ieeetr.bst`. Desde la raíz del repositorio, ejecuta los comandos en orden. Si alguno falla, corrige el error antes de continuar.

```sh
cd PFC/E1
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado es `PFC/E1/main.pdf`. El archivo `referencias.bib` debe estar junto a `main.tex`. La figura se importa desde `figuras/Diagrama_Contexto.pdf`. Si editas `modelos/Diagrama_Contexto.drawio`, vuelve a exportar el diagrama en esa ruta antes de compilar.

El documento utiliza inputenc, fontenc, babel con español, etoolbox, lmodern, geometry, graphicx, xcolor, array, tabularx, longtable, enumitem, titlesec, fancyhdr, setspace, microtype, needspace e hyperref. Si falta un paquete, instálalo con el administrador de tu distribución.

Para verificar la generación desde cero, compila en una copia limpia sin archivos auxiliares. Comprueba que el PDF contiene el diagrama de contexto, las tablas de gestión y las cinco referencias numeradas. Revisa `main.log` y `main.blg` para descartar citas o referencias sin resolver.
