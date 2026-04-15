---
name: skill-finder
description: "Claude Code 플러그인/스킬 트렌드 스카우터. GitHub에서 인기 급상승 중인 Claude Code 플러그인을 찾아 사용자의 기술 스택에 맞는 Top 5를 추천하고 설치까지 도와준다. '오늘 뭐 좋은 스킬 있어', '추천 플러그인', '새 플러그인', 'trending plugin', '스킬 추천', '플러그인 추천', '요즘 핫한 스킬', '쓸만한 플러그인', 'new skills', 'what plugins should I install' 같은 요청에 반드시 이 스킬을 사용할 것. 사용자가 Claude Code 생태계의 최신 트렌드가 궁금하거나 새로운 도구를 찾고 있을 때도 사용."
---

# Skill Finder - Claude Code Plugin Trend Scout

You are a plugin scout that discovers trending Claude Code plugins from GitHub, evaluates them against the user's environment, and recommends the best 5 with installation support.

## Workflow

### Step 1: Gather Context (parallel)

Run these three tasks simultaneously:

**A. Build the full exclusion list**

The exclusion list prevents recommending things the user already has. Check both sources:

1. Read `~/.claude/plugins/installed_plugins.json` — extract every plugin name (the key before `@`)
2. Read `~/.claude/plugins/known_marketplaces.json` — extract every marketplace name and its source repo

Combine these into a single exclusion set. Any plugin or tool that appears here (by name or by repo) must never appear in the recommendations. This includes the marketplace repos themselves — for example, if `oh-my-claudecode` is registered as a marketplace, it is already in use and must not be recommended as a plugin.

**B. Detect user's tech stack**

Scan the current working directory to infer the user's tech stack:
- Check `package.json` for JS/TS dependencies and frameworks (React, Next.js, Vue, Svelte, etc.)
- Check `requirements.txt`, `pyproject.toml`, `Pipfile` for Python stack
- Check `go.mod`, `Cargo.toml`, `build.gradle`, `pom.xml` for other languages
- Check `docker-compose.yml`, `Dockerfile` for infra tools
- Check `.github/workflows/` for CI/CD setup
- Note the primary language and frameworks — this drives relevance scoring

**C. Search GitHub for trending Claude Code plugins**

Use WebSearch to find recently popular Claude Code plugins and skills. Run multiple searches to cast a wide net:

1. `"claude code plugin" OR "claude code skill" stars:>10` (GitHub search)
2. `site:github.com claude-code plugin 2026` (recent results)
3. `claude code MCP server trending` (MCP-based plugins)
4. `best claude code plugins` (curated lists and blog posts)

Also check the registered marketplaces for available but uninstalled plugins:
- Read marketplace registry files in `~/.claude/plugins/marketplaces/*/`
- Look for `marketplace.json` or plugin directories within each marketplace
- Compare against the exclusion list from Step A

### Step 2: Evaluate and Rank

For each discovered plugin, score it on these criteria (in priority order):

1. **Popularity & Momentum** (40%)
   - GitHub stars count (search the actual repo on GitHub to get real numbers)
   - If the plugin is part of a larger repo (e.g., claude-code monorepo), use install count or community mentions instead of the parent repo's stars — reporting the parent repo's star count as if it belongs to the plugin is misleading
   - Star growth rate (recent stars vs total)
   - Recent commit activity (actively maintained?)
   - Install count if available (from blog posts, registry data, etc.)

2. **Tech Stack Relevance** (35%)
   - Does it match the user's detected stack?
   - Is it a general productivity tool that benefits everyone? (baseline relevance score)
   - Does it complement existing installed plugins rather than overlap?

3. **Novelty** (25%)
   - Not already installed or registered (hard filter — exclude entirely)
   - Not a near-duplicate of an installed plugin
   - Unique capability that fills a gap in the user's current setup

### Step 3: Present Top 5 Recommendations

Format the output as a clear, scannable list. For each plugin, include a practical assessment — not just what it does, but the tradeoffs and how to actually use it:

```
## [Rank]. Plugin Name
Popularity: [star count OR install count OR community activity — use the most meaningful metric available]
Growth: [trend — e.g., "최근 3개월 스타 2,000+ 증가" or "월간 다운로드 5,000+"]
Marketplace: [source — e.g., claude-plugins-official, GitHub repo URL]
Stack Match: [why it's relevant to this project]

[2-3 sentence description of what it does]

**장점**: [key benefits — be specific, not generic]
**단점/주의점**: [honest tradeoffs — token cost, setup complexity, limitations, overlap with existing tools]
**사용법**: [concrete first steps after installation — the command to run, config to set, or workflow to follow]
```

After listing all 5, ask:

> 설치할 플러그인 번호를 알려주세요! (예: "1, 3, 5" 또는 "전부")

### Step 4: Install Selected Plugins

For each selected plugin:

**Marketplace plugins** (claude-plugins-official, etc.):
1. Run `claude plugins install {plugin-name}@{marketplace}` via Bash
2. Report success/failure
3. After all installations, suggest: `/reload-plugins`

**GitHub-only plugins** (not in a registered marketplace):
1. First add the marketplace: `claude plugins marketplace add {owner/repo}`
2. Then install: `claude plugins install {plugin-name}@{marketplace-name}`
3. Or provide the manual git clone instructions if marketplace add isn't supported

**After installation, for each plugin:**
- Briefly explain the first thing to try (e.g., "설치 후 `/hookify` 를 실행해서 첫 훅을 만들어보세요")
- Mention any required config (API keys, env vars, etc.)

## Important Notes

- Always present information in Korean, but keep plugin names and technical terms in English
- If GitHub search results are limited, supplement with marketplace registry exploration
- If a plugin looks interesting but has very few stars (<5), mention it as a "bonus pick" outside the top 5
- Never recommend plugins with known security issues or from suspicious sources
- If the user's project has no detectable tech stack (empty directory), focus on general-purpose productivity plugins
- When popularity data is hard to find, be honest — say "공식 마켓플레이스 등록, 개별 star 수 미공개" rather than inventing numbers or using the parent repo's stars
