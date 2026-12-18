# AGENTS.md — places-serper-leads

Instructions for Codex and other agents. Follow repository-specific security, architecture and change-control requirements.


## Mandatory: persist Markdown deliverables in Google Drive (2026-11-11)

Applies to Codex and every coding agent working on VecinoDigital / Localia. Canonical policy: https://drive.google.com/file/d/18Eo3riavCK3AmhtqY7tp-AVqqLWMdAyE/view . Tracking task: https://app.asana.com/1/1220185338283469/project/1220190107410939/task/1220449811980650 .

1. Whenever you create or materially revise a `.md` file as a **requested deliverable, formal evidence, review, report, handoff, decision record or milestone artifact**, retain the repository copy where appropriate AND archive the complete `.md` in the designated Google Drive project folder. This also applies to Markdown deliverables produced outside the repo. Do not upload every incidental README/dependency edit or temporary note unless it is a deliverable.
2. Default Localia evidence folder: https://drive.google.com/drive/folders/13JNQ31_0i6d5ZT4exSgN1-Y3oikAk6fV . Use the existing more specific project folder when applicable; do not create redundant folders or overwrite an existing file without checking version history.
3. Use a descriptive filename, project, UTC or Madrid date, version when relevant, source repository, PR and commit SHA. Preserve original text; do not upload secrets, tokens, passwords, private keys or personal data not required for the deliverable. Redact sensitive information before upload.
4. After uploading, **read back or verify Drive metadata** and include the verified Google Drive URL in the handoff/PR/Asana task. A chat attachment or sandbox link alone is not a persistent archive.
5. If Google Drive access or upload is unavailable, **do not claim completion or invent a link**. Explicitly report `DRIVE_ARCHIVE_BLOCKED`, preserve the Markdown safely in Git/artifacts, and ask for connection/permissions. Never block security fixes solely because Drive is unavailable, but keep archival follow-up open.
6. These rules do not authorize merges, deployments, production changes, external sharing or publication. Respect the existing branch-per-change, approval, security and anti-duplication rules.

## Evals obligatorias en cada encargo

Antes de empezar, deja en el plan o encargo el resultado observable, el riesgo y la prueba mínima que detectaría un fallo. Aplica las filas pertinentes según el impacto real. Una misma prueba puede cubrir varios criterios.

| Encargo | Evaluación mínima |
| --- | --- |
| Consulta o documentación | Contrasta la respuesta con la fuente vigente. En cambios, revisa el diff, los enlaces y la coherencia de las instrucciones afectadas. Respeta el modo de solo lectura. |
| Texto visible o interfaz | Comprueba el resultado renderizado y el flujo afectado. Para cambios visuales aporta capturas en los tamaños relevantes y verifica accesibilidad e interacción. |
| Funcionalidad o contrato | Prueba el caso esperado, un límite o error y la regresión del flujo vecino. Si cambia un contrato, comprueba productor y consumidor. |
| Corrección de un fallo | Reproduce el fallo en la base y repite la misma prueba tras la corrección. Conserva una regresión reproducible. |
| Refactorización | Compara el comportamiento antes y después con las mismas entradas y verifica reutilización y ausencia de duplicados. |
| Riesgo alto, incluidos acceso, permisos, reservas, pagos y migraciones | Añade integración y regresión con casos permitidos y rechazados. Según el riesgo verifica aislamiento entre negocios, concurrencia, idempotencia o reversión. Ejecuta los E2E exigidos. |

Reutiliza pruebas y datos sintéticos. Empieza en local por el área afectada. Amplía si hay fallos, impacto transversal o riesgo sin cubrir. No repitas pruebas equivalentes sobre la misma revisión y entorno sin motivo. Reserva el benchmark completo para evaluaciones comparativas justificadas. Conserva todos los controles obligatorios de CI, seguridad y entrega.

Al cerrar, incluye en las evidencias de entrega cada criterio, prueba o comando, entorno, resultado esperado y observado y referencia verificable. Marca PASS, FAIL o PENDING. Si falta una prueba requerida, explica el bloqueo y el siguiente paso. No declares terminado con fallos o pendientes obligatorios. Indica si el caso merece entrar en el banco permanente por riesgo o recurrencia y por qué. Reutiliza el registro de entrega existente.

[Política de origen](https://github.com/vecinodigital/Vecino-Digital/blob/791976ecb68eda1582c92128a32ecad0dbc45b66/engineering/AGENTS.global.md)
