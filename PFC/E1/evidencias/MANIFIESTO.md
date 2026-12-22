# Manifiesto de evidencias — TA-PFC-E1

## 1. Datos de identificación

| Campo | Información |
|---|---|
| Proyecto | FabroArriendos |
| Equipo | ACNV-Fabro-Arriendos |
| Asignatura | Ingeniería de Requerimientos — ISR-401 |
| Curso | 4to Software "A" |
| Responsable del registro | Mayra Lucila Córdova Carreño |
| Fecha de registro | 22 de diciembre de 2026 |
| Algoritmo de verificación | SHA-256 |

## 2. Registro de evidencias

### CA-01 — Carta de aceptación

- Archivo: `Carta_Aceptacion_FabroArriendos.pdf`
- Descripción: Carta de aceptación de participación de la organización.
- Estado: Firmada.
- Fecha de registro: 22/12/2026.
- Responsable: Mayra Córdova.
- Acceso: Privado.
- SHA-256:

  `022FFA6CC03C11425571531041130154F806FDA0E974D994760B3A287A1CFBA5`

### PC-01 — Registro del primer contacto

- Archivo: `PC-01_Registro_Primer_Contacto.pdf`
- Descripción: Registro del primer acercamiento con la propietaria.
- Fecha del contacto: 05/12/2026.
- Fecha de elaboración del registro: 22/12/2026.
- Modalidad: Virtual, mediante Google Meet.
- Duración de la reunión: 18 minutos y 45 segundos.
- Responsables: Mayra Córdova y Anderson Naranjo.
- Acceso: Público, mediante registro anonimizado.
- Ubicación: `PFC/E1/evidencias/`
- SHA-256:

  `C75D59401735D4428EAD3362D0E174D05E2EE3A958649B852098368EFBB4B69D`

### CI-01 — Consentimiento informado

- Archivo: `PI-01_Consentimiento_Firmado.pdf`
- Descripción: Consentimiento informado para la participación
  y grabación de la entrevista PI-01.
- Actividad asociada: Entrevista del 05/12/2026.
- Estado: Firmado.
- Responsables: Mayra Córdova y Anderson Naranjo.
- Acceso: Privado.
- SHA-256:

  `1D48F5D6A93A2E0512617DEF15CE73C2529C7DD347AC4A3C5FF9B74B6B02566E`

### PI-01 — Grabación de la entrevista

- Archivo: `PI-01_Entrevista_Propietaria_2026-12-05.mp4`
- Descripción: Grabación de la entrevista semiestructurada
  realizada a la propietaria de los inmuebles.
- Fecha: 05/12/2026.
- Duración: 18 minutos y 45 segundos.
- Plataforma: Google Meet.
- Participante: PI-01 — Propietaria.
- Entrevistadores: Mayra Córdova y Anderson Naranjo.
- Acceso: Privado.
- SHA-256:

  `85AE6EE90957B74BDB7572BFAFFF589AE0C71D4BD18B4632C27AA3FA9FB4AB9F`

## 3. Trazabilidad de evidencias

| Evidencia | Apartados respaldados |
|---|---|
| CA-01 | Vinculación y aceptación de la organización |
| PC-01 | Caracterización de la organización y primer contacto |
| CI-01 | Consentimiento informado y participación voluntaria |
| PI-01 | Contexto organizacional, problemas PR-01 a PR-06, visión, objetivos y alcance propuesto |

## 4. Protección y custodia de evidencias

Las evidencias que contienen datos personales, firmas
o grabaciones de participantes se conservarán en una
carpeta institucional de Google Drive con acceso
restringido.

El repositorio público únicamente contiene registros
anonimizados y las huellas digitales correspondientes
a las evidencias privadas.

La identidad de la participante se protege mediante
el identificador PI-01.

El acceso a las evidencias privadas deberá habilitarse
al docente responsable de la asignatura.

## 5. Verificación de integridad

Las huellas digitales SHA-256 fueron obtenidas
el 22 de diciembre de 2026 mediante Windows PowerShell,
utilizando el siguiente comando:

    Get-ChildItem -File | Get-FileHash -Algorithm SHA256 | Format-List

Estas huellas permiten comprobar que los archivos
verificados no han sido modificados posteriormente.
