# The BootUI family

Dr JSkill and BootUI reflect how [Julien Dubois](https://www.julien-dubois.com) builds Spring Boot applications.
Dr JSkill generates the project, and BootUI lets you inspect it while it runs.

| Tool | Color | What it does |
| ---- | ----- | ------------ |
| **Dr JSkill** | 🟤 Terracotta | An Agent Skill that **generates** Spring Boot applications from a prompt. |
| **[BootUI](https://www.julien-dubois.com/boot-ui/)** | 🟢 Green | A starter that adds a local-only, in-app **developer console** to a running app. |

## How they work together

1. **Generate with Dr JSkill.** Ask GitHub Copilot CLI (or Claude Code) to create an application. Dr JSkill
   teaches the agent how to scaffold a Spring Boot 4 + Java 25 project with PostgreSQL, a REST API, your chosen
   front-end, Docker, and production-ready defaults. → [Read the skill](https://github.com/jdubois/dr-jskill/blob/main/SKILL.md)

2. **Add the BootUI console.** Drop in the **[BootUI](https://www.julien-dubois.com/boot-ui/)** Spring Boot
   starter and the generated app gains a local-only developer console: health, metrics, memory, threads,
   configuration, data sources, diagnostics, and advisor scans — all served from the app itself, loopback-only
   by default.

## The circle of color

Dr JSkill's theme pairs its **terracotta** primary color with **BootUI green** as an accent.

## Links

- **Dr JSkill** — this site · [GitHub](https://github.com/jdubois/dr-jskill)
- **BootUI** — <https://www.julien-dubois.com/boot-ui/>
