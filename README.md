# Indie Marketing Skills

**8 marketing skills for solo/indie builders with zero budget and zero audience — for Claude Code and any [Agent Skills](https://agentskills.io)-compatible tool.**

Not a 44-skill B2B SaaS suite. Each skill here fills a gap that generic marketing advice doesn't cover, grounded in specific, sourced 2026 data (not "post consistently" platitudes) — and each one **calibrates itself with a results log**, so the playbook improves with real use instead of staying frozen at whatever it assumed on day one.

Built while marketing [KODEMON](https://kodemon.app), a solo-developed native macOS app. Pairs well with [`council`](https://github.com/rogercg/council) (a revenue-first advisory board) as the strategic layer above these — the council decides direction, these skills execute it.

## Why these 8, not 44

Most marketing-skill packs assume a team, a budget, and existing traffic. These assume one person, six weeks, and a product nobody's heard of yet:

| Skill | Fills the gap generic playbooks miss |
|---|---|
| `devlog` | Turns real git history into publishable content — code-grounded, not template-filled |
| `reveal-clip` | The specific short-video *format* (reveal/reaction) that outperforms generic hooks for ambient/companion products |
| `creator-outreach` | The exact YouTuber/streamer sub-count sweet spot with real response-rate data, not "reach out to influencers" |
| `community-lead` | Density over headcount — Discord philosophy for a pre-launch product, not a grown community |
| `subreddit-post` | The unwritten rules (karma gates, the 10% rule, megathreads) that get accounts shadowbanned if ignored |
| `pricing-copy` | Where the "never resets" trust signal actually needs to live for one-time-purchase pricing, and why |
| `press-kit` | A maintained checklist + indie press list, not a one-off ask |
| `geo-visibility` | LLM citation (ChatGPT/Perplexity) as a distinct channel from classic SEO — most packs don't cover this yet |

## The self-calibration mechanic

Every skill ends with a **Registro de resultados / results log** table. Each real use gets logged — what was tried, what happened. After 3+ real entries, the skill's own guidance should be revised against what actually worked, not what the skill assumed when it was written. A skill that's never been used is a hypothesis; a skill with a filled-in log is a playbook.

## Install

### Claude Code
```bash
git clone https://github.com/rogercg/indie-marketing-skills.git
cp -r indie-marketing-skills/skills/* ~/.claude/skills/
```

Or with [`npx skills`](https://github.com/vercel-labs/skills):
```bash
npx skills add rogercg/indie-marketing-skills -a claude-code
```

### Any other Agent Skills-compatible tool
```bash
npx skillkit install rogercg/indie-marketing-skills
```

## Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [devlog](skills/devlog/) | Convierte trabajo real reciente (git log, PENDINGS.md) en un devlog, Screenshot Saturday o guión de clip. |
| [reveal-clip](skills/reveal-clip/) | Guiones de video corto formato "reveal/reacción" para productos con hook visual ambiente. |
| [creator-outreach](skills/creator-outreach/) | Encuentra y redacta pitch a YouTubers/streamers indie en el rango 5K-250K subs. |
| [community-lead](skills/community-lead/) | Filosofía y estructura de Discord/comunidad pre-lanzamiento — densidad sobre tamaño. |
| [subreddit-post](skills/subreddit-post/) | Mecánica de riesgo (karma, 10% rule, megathreads) para postear sin shadowban. |
| [pricing-copy](skills/pricing-copy/) | Mensajería de pago único / anti-suscripción, dónde ubicar la garantía de confianza. |
| [press-kit](skills/press-kit/) | Checklist + lista de prensa indie mantenida, para contacto sin fricción. |
| [geo-visibility](skills/geo-visibility/) | Audita citabilidad por motores de IA (ChatGPT, Perplexity) — canal distinto a SEO. |
<!-- SKILLS:END -->

Each `SKILL.md` is self-contained: role, why it exists, a workflow, and (where a real judgment call is involved) a vertical + lateral thinking pass before acting — not just a checklist.

## Contributing

Found a gap or have a skill that fills one these don't? PRs welcome — keep the same shape: a real gap, sourced grounding, a results log.

## License

MIT
