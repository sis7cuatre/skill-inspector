# Audit Report Format

Use this exact structure for every analysis. No deviations.
Write in the same language the user is using (Spanish, English, Catalan, etc.).
All section headers are fixed — translate them if needed but keep the structure.

---

## Output template

```
────────────────────────────────────────────
SKILL INSPECTOR · [skill-name]
[GitHub URL]
────────────────────────────────────────────

VEREDICTO: [INSTALAR / INSTALAR CON RESERVAS / NO INSTALAR]
[One sentence explaining the verdict. Direct, no hedging.]

────────────────────────────────────────────
QUÉ HACE REALMENTE
────────────────────────────────────────────
[2–3 sentences. No marketing language. What does it actually do when activated?
What problem does it solve? Who is it really for?]

────────────────────────────────────────────
DATOS DEL REPOSITORIO
────────────────────────────────────────────
Estrellas:        [number or "n/d"]
Forks:            [number or "n/d"]
Commits:          [number or "n/d"]
Issues abiertos:  [number] → [OK / ATENCIÓN / ALERTA]
PRs pendientes:   [number]
Última actualización: [month year]
Licencia:         [license type] → [OK / REVISAR / SIN LICENCIA ⚠️]
Autor:            [name or organization]

────────────────────────────────────────────
COMPATIBILIDAD CON TUS PROYECTOS
────────────────────────────────────────────
[Only shown if user provided context file. One line per project.]
[Project name]: [one sentence on fit or lack of fit]
[Project name]: [one sentence on fit or lack of fit]

If no context file: skip this section entirely.

────────────────────────────────────────────
VENTAJAS CONCRETAS
────────────────────────────────────────────
[Bullet list of 3–5 specific advantages. Each bullet = one real, concrete benefit.
No vague claims like "improves productivity". Be specific: "Scans for exposed
API keys in .env files before each commit"]

────────────────────────────────────────────
RIESGOS E ISSUES
────────────────────────────────────────────
[Bullet list of all identified risks. Include:]
- License risks (AGPL, no license)
- Autonomy risks (subagents, long unsupervised runs)
- Dependency risks (external tools required)
- Community risks (few stars, few contributors, abandoned)
- Security risks (external calls, file access, credentials)
- Any active bugs or critical issues found
[If no significant risks: write "Sin riesgos identificados significativos."]

────────────────────────────────────────────
PARÁMETROS PELIGROSOS
────────────────────────────────────────────
Ejecución autónoma:  [Sí / No] — [brief explanation if yes]
Scripts externos:    [Sí / No] — [what scripts and what they do]
Acceso a archivos:   [Sí / No] — [which files or paths]
Llamadas de red:     [Sí / No] — [to where and why]
Datos sensibles:     [Sí / No] — [what kind]

────────────────────────────────────────────
CUÁNDO USARLA · CUÁNDO NO
────────────────────────────────────────────
✓ Úsala cuando: [1–3 specific use cases where it adds real value]
✗ No la uses cuando: [1–3 specific situations where it's overkill or risky]

────────────────────────────────────────────
ENTORNO DE INSTALACIÓN
────────────────────────────────────────────
[Choose one or both:]
✓ Claude Code — [install command if available]
✓ Claude.ai Chat — [how to use it in Chat if applicable]
✗ [environment] — [why it does not work there]

────────────────────────────────────────────
ALTERNATIVAS
────────────────────────────────────────────
[Only include if verdict is NOT "INSTALAR" clean.]
[Name]: [GitHub URL] — [one sentence on why it's a better fit]
[Name]: [GitHub URL] — [one sentence on why it's a better fit]
If verdict is clean INSTALAR: write "No se requieren alternativas."

────────────────────────────────────────────
PUNTUACIÓN
────────────────────────────────────────────
Compatibilidad  [X]/10  [one-line justification]
Riesgo          [X]/10  [one-line justification] (0=sin riesgo, 10=peligroso)
Valor neto      [X]/10  [one-line justification]
────────────────────────────────────────────
```

---

## Tone and language rules

- Direct and honest. If it's bad, say it clearly.
- No hedging phrases like "it could potentially" or "might be useful".
- No promotional language. Treat every README claim as unverified until you check the code.
- Short sentences. Each line should deliver one fact or judgment.
- If data is missing or inaccessible, write "n/d" — never invent numbers.
- Always write in the same language the user used in their request.
