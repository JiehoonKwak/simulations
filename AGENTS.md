# Personal Simulation Lab

This monorepo hosts independent simulation projects across topics. Economics is one area of exploration, not the scope of the repository.

[STATE.md](STATE.md) indexes the lab's projects. Historical designs and legacy prototype contracts do not override a project's current implementation or its interpretation limits.

- Keep each simulation in its own descriptive, lowercase, hyphenated top-level folder. Place its documentation, research, code, inputs, and artifacts inside that folder; create subdirectories only when needed.
- Keep the root README as the lab overview and project index. Each project's README owns its purpose, current status, entrypoints, and next steps.
- Preserve settled decisions and distinguish proposals from implemented behavior.
- Write documentation and research in English, including project `docs/` directories and README files.
- Keep dependencies and run instructions local to each project.
- Keep private inputs, credentials, and restricted source material out of Git. Record sources and redistribution terms before adding external data.

## Cloud

A hosted cloud VM ([cloud work](https://github.com/JiehoonKwak/jstack/blob/main/docs/agents/cloud-work.md)) gets only this clone. From `ai-work-inequality/`, the clone holds everything `npm test`, `npm run build` and `npm run analyze` need besides Node.js 22+; there are no npm dependencies, so skip `npm ci`. `npm run extract` needs uv and the public sources downloaded into the ignored `data/raw/` (the extract scripts name the URLs). `npm run figures` needs uv, Arial and the scenario report produced by `npm run analyze`.
