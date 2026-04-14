# Skill Inspector

**Audit any Claude Code skill before installing it.**

Every day, skills go viral on Instagram, Twitter, and YouTube with promises of "10x productivity" and "the best Claude plugin ever". Most are fine. Some are not. This skill helps you tell the difference in under a minute.

Point it at any GitHub URL, and it produces a structured audit report with a clear verdict: **Install**, **Install with Reservations**, or **Do Not Install**.

---

## What it analyzes

- **What it actually does** — cuts through marketing language
- **Repository health** — stars, commits, issues, last update, license
- **Security** — scripts, autonomous agents, external calls, file access
- **Compatibility** — Claude.ai Chat vs Claude Code vs both
- **Real value** — does it solve a real problem or duplicate what Claude already does?
- **Risk score** — from 0 (harmless) to 10 (dangerous)

---

## Works in both environments

| Environment | How to use |
|---|---|
| **Claude Code** | Install the skill. Then just paste a GitHub URL. |
| **Claude.ai Chat** | Load the `SKILL.md` content in your Project instructions. Then paste any GitHub URL and ask for an analysis. |

---

## Installation

### Claude Code (recommended)

```bash
# Option 1: via plugin marketplace
/plugin marketplace add [your-username]/skill-inspector
/plugin install skill-inspector

# Option 2: manual
git clone https://github.com/[your-username]/skill-inspector
cp -r skill-inspector ~/.claude/skills/
```

### Claude.ai Chat

1. Open a Project in Claude.ai
2. In Project instructions, paste the contents of `SKILL.md`
3. Upload `references/context-template.txt` as a Project file
4. Start analyzing

---

## Personalize with your context

Edit `references/context-template.txt` with your profile, projects, and constraints.
Load it at the start of each session. Claude will use it to calibrate every analysis
to your actual situation — your tech level, your projects, what to avoid.

**Without context file:** generic analysis, no project-specific scores.
**With context file:** compatibility scores per project, risk adjusted to your technical capacity.

---

## Example output

```
────────────────────────────────────────────
SKILL INSPECTOR · ui-ux-pro-max
https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
────────────────────────────────────────────

VEREDICTO: INSTALAR CON RESERVAS
Bug activo en scripts Python en entornos Windows. Contenido excelente, 
instalación condicionada a verificar que el entorno funciona.

────────────────────────────────────────────
QUÉ HACE REALMENTE
────────────────────────────────────────────
Añade a Claude un motor de decisión de diseño: cuando construye una interfaz,
elige automáticamente estilo visual, paleta, tipografía y patrones de layout
en vez de usar los mismos genéricos de siempre. Útil para developers que 
quieren output visual de más calidad sin ser diseñadores.

PUNTUACIÓN
────────────────────────────────────────────
Compatibilidad  8/10  Funciona en Claude Code, compatible con React/Tailwind
Riesgo          2/10  MIT, sin scripts peligrosos, bug puntual conocido
Valor neto      7/10  Mejora real en calidad de UI generada
────────────────────────────────────────────
```

---

## What it does NOT do

- It does not install or uninstall skills for you
- It does not test skills by running them
- It cannot access private repositories
- It does not store your analysis history (each session is independent)

---

## License

MIT — free to use, modify, and distribute.

---

## Contributing

Found a red flag pattern not covered? Open a PR against `references/red-flags.md`.
Have a better report format idea? Open an issue.
