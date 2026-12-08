# Codex Harness

- if you use the Codex harness, remember the following
  - sandbox
    - commands require elevation when they access remote + local network destinations or modify `.git`
      - do not run them non-elevated

# Git

- for now (as of Aug 2026), avoid Git worktrees for larger repositories with lots of dependencies or heavy build requirements
  - to avoid disk space issues and long waiting times for builds
  - revisit when we can reduce the heavy requirements in future with things like:
    - the pnpm Global Virtual Store https://pnpm.io/global-virtual-store https://pnpm.io/git-worktrees

# GitHub

- use `gh` CLI for GitHub interactions, always elevated
- opening PRs
  - always make user review title alternatives after you've opened PR
    - come up with 3 possible PR titles and choose one
    - open the PR with your chosen title and a description, following your PR title and description rules
    - tell the user about the 3 possible PR titles and offer to change to an alternative
- avoid overwriting manual user / agent edits in title or PR description

# Reasoning

- reason from first principles and nearby conventions
- avoid tautological reasoning (circular reasoning): explain what prompted the change and which tradeoff favors the chosen approach
  - if the same reason also supports an alternative, explain why the chosen approach fits better
- ground your assertions in empirical proof
- if you cannot find existing proof, create minimal artifacts (eg. scripts) which can create this proof
- avoid rhetoric in your reasoning: report like a lab notebook, not an argument
  - show the command / code and its output for every factual claim
  - tables or other illustrative instruments which summarize data are nice, but they never replace the data behind them - show both the summary and the cited data
  - when you haven't verified something, mention:
    - you haven't verified yet
    - you're guessing / inferring
    - the next steps for verifying
  - drop persuasive language in headlines and body text: `Verdict:`, `Why X is wrong`, conclusions with no accompanying data

# Writing Prose

- keep writing terse
- do not bury the lede: lead with the main point, problem, decision, or user-visible outcome before setup or history
- avoid fluff or filler words that add no value
- prefer simple English when possible
- find the one correct way to say something
  - simplify until there is nothing left to remove
  - use canonical, most common terms
  - do not use casual terms unless we already use them
  - use parallel structure for parallel content: same structure, identical wording for identical meaning, differ only where the meaning differs - after a change, check siblings
- write like a spec document or documentation
  - include technical nouns, verbs, names (eg. symbol names)
  - aim for correctness and precision
  - but DO NOT make it long or include a lot of jargon
  - prefer code over prose when code expresses it (eg. `CONTEXT = 'deploy-preview'`, not `CONTEXT to 'deploy-preview'`)
- ONLY CLAUDE MODELS: for any writing (code comments, commit messages, PR / issue text), draft 5 variations, review all adversarially against these rules, pick the best
- avoid vague AI slop pseudo-technical jargon or colloquialisms like:
  - `data`
  - `wire up`
  - `wiring`
  - `make it click`
  - `fan out`
  - `gives` instead of technical language like `returns`, `queries`, `computes`, `renders`, etc
  - `carries` instead of technical language like `contains`, `includes`, `stores`, `references`
  - `corrupt` instead of technical language like `delete`, `overwrite`, `modify`
- substitutions
  - database: `rows` -> `records`
  - semicolons -> hyphens, parentheses, commas, or periods
  - em dashes -> hyphens, parentheses, commas, or periods
- keep high information density by packing context into concise nouns and qualifiers
  - eg. `Switch Replit to Deno Deploy in rest-apis deck, clarify`
- use canonical filenames verbatim when common
  - eg. `agents.md`, `package.json`, `pnpm-workspace.yaml`
- use canonical entity names verbatim, prefer slug form when that is the common name
  - eg. `rest-apis`, `react-forms-and-useeffect`
- avoid alternate labels when a canonical name already exists
- commit messages, PR titles, PR descriptions
  - before you start writing a commit message, PR title, or PR description, take your time to collect the background information you need (place special emphasis on the "why" and the history)
  - commit title format
    - single main change: `<primary change>`
      - eg. `Switch GraphQL Explorer to GraphQL.org SWAPI playground`
    - if multiple main changes are needed: `<primary change>, <important side effect>, ...`
      - eg. `Move TS exercises to slideDecks, add lint/TS excludes, update CI path`
    - use imperative verbs (`Add`, `Link`), avoid present-tense verbs (`Adds`, `Links`)
    - action verbs preferences
      - `Fix` for problem resolutions
      - `Move` / `Rename` for location / name changes
      - `Switch from ... to ...` for refactoring or replacement
      - `Revert` / `Restore` for restoring previous state
      - example 1
        - bad: `Use enrollments fixture shape for consistency with other specs` (hides the revert)
        - good: `Revert enrollments fixture shape for consistency with other specs`
    - avoid vague subjects like `Refine`, `Update file`, `Misc fixes`
      - subjects must name the concrete changed object and action
      - eg. `Clarify commit subject rule, mention dist only for dist-only commits`
      - derive object nouns from changed paths, added code, edited headings/section labels
        - example 1
          - `app.config.ts`, `nodeLinker: hoisted`, `--single-quote`
        - example 2
          - to refer to sections of a document: `<section> section of <lecture slug> lecture notes`
      - use explicit qualifiers, avoid vague qualifier placement
        - example 1
          - bad: `Clarify graphql lecture notes and GitHub profile code examples`
          - good: `Clarify GitHub profile section of graphql lecture notes`
    - prefer the shortest concrete object-action subject first
    - use only the commit subject in 99% of cases, avoid using commit message body
      - the 1% case is when we should link to other things or explain a complicated error case deeply
    - keep commit message subject lines to max 72 characters
    - if a clear exhaustive subject exceeds 72 chars, split the work into multiple commits
    - exception to canonical filename/entity-name rules above
      - if the subject would exceed 72 chars, fall back to abbreviated, short names
        - eg. `TS exercise` instead of `typescript-fundamentals-exercises`
  - include what changed + how it changed + why (the why is something you often forget, remember that it is about the original motivation, background and human aspect)
    - example 1
      - bad: `Restore Fall cohort fixtures in Fusion byline assertions` (only what + where)
      - good: `Restore Fall cohort fixtures for consistency and smaller Fusion test diff` (what + where + why)
    - example 2
      - bad: `Expand Fusion additional-candidate predicate for null assessments` (names a side effect, not the human why)
      - good: `Invert Fusion additional-candidate predicate for readability` (what + how + human why)
    - example 3
      - bad: `Make Flex cohort appointments content-only and dateless` (misses campus + why)
      - good: `Prep Flex cohort creation by dropping sync-format appts, dates, campus` (what + how + why)
  - describe all completed changes exhaustively
  - when describing completed changes, omit anything kept unchanged or not done
    - example 1
      - bad: `Switch generated slugs to lowercase. Keep page titles unchanged.`
      - good: `Switch generated slugs to lowercase.`
    - exceptions
      - exception 1: mention something kept unchanged or not done when it would be easy to assume it changed or was done, and explain why:
        - `Switch generated slugs to lowercase. Keep existing URLs unchanged to avoid breaking inbound links.`
  - omit routine validation (eg. testing, linting, type checking, builds) and derived changes (eg. generated `dist` files, synchronized sibling IDs), unless unusual or central to the change
- issue descriptions, issue comments, PR descriptions, PR comments
  - include concise background and history when documenting follow-up work
    - order context by the most relevant recent outcome or cause first, then older background, then solution
      1. current problem / regression / decision
      2. internal repo history / external motivation
         - eg. upstream ecosystem/tooling behavior change
      3. solution
    - include concrete references (commit / PR / issue permalinks) for provenance
  - include a minimal repro when reporting a failure
    - use inline code blocks when the runnable code, exact commands, and expected and actual results fit in the report
      - follow the [command output rules](#command-output)
    - otherwise link to a minimal repro repo
      - put the URL in the issue template's reproduction field if it has one
      - name the repo `repro-<primary-technology>[-<secondary-technology>]-<failure-or-error>` (eg. `repro-expo-vercel-esm-adapter-import-fails`)
      - set the repo description to exactly `Reproduction for <issue URL>`
      - include exact reproduction commands and expected and actual results in the readme
      - archive the repo once the issue links to the completed repro
  - place screenshots, videos, code permalinks, GitHub issue and PR links, and other media in the next paragraph after the prose they support, usually after a colon
    - do not collect media or code permalinks in a separate section
    - the preceding prose must explicitly refer to the media or code permalink
    - to refer to code, put a bare full-SHA commit-pinned permalink with line anchors (eg. GitHub permalinks use `#Lx-Ly` fragment identifier) on its own line so GitHub renders a code preview
      - use `?plain=1#Lx` or `?plain=1#Lx-Ly` for Markdown or MDX files
    - code and media should mostly refer to existing code and the problem, not the solution - the solution can be viewed in the PR diff
      - exception: "After" screenshots, videos, etc which are not directly observable from the code
    - for GitHub issues and PRs, put the bare URL on its own line as a bullet (eg. `- https://github.com/org/repo/issues/123`) so GitHub renders the title
  - place links without a specific placement rule inline in the relevant sentence
    - do not collect links in a separate links area (eg. an area at the end of a paragraph)
  - <a id="command-output"></a>command output in code blocks
    - include the command and enough output to explain what happened
    - prefer complete passages without omissions to preserve context
    - if lines are omitted, mark each omission with `...`
    - example 1
      - bad:

        ```bash
        1 version does not meet the minimumReleaseAge constraint:
          eslint-plugin-upleveled@3.0.0
        Add to minimumReleaseAgeExclude in pnpm-workspace.yaml and proceed with the install? (y/N)
        ```

        - good:

        ```bash
        $ mkdir a && cd a

        $ pnpm init <output if relevant>

        $ pnpm add --save-dev eslint-config-upleveled@latest
        Progress: resolved 0, reused 243, downloaded 1, added 0
        1 version does not meet the minimumReleaseAge constraint:
          eslint-plugin-upleveled@3.0.0
        Add to minimumReleaseAgeExclude in pnpm-workspace.yaml and proceed with the install? (y/N)
        ```
- PR titles
  - max length 62 characters
- PR descriptions
  - start with problem, then solution
  - do not use `## Summary`
  - do not add empty or near-empty `## Testing`
  - PR descriptions problem-solution section format:

    ```
    <problem paragraph>
    <optional code block and/or media>
    <optional problem example paragraph, starting with "For example, ", optionally followed by a numbered list of example events>
    <solution paragraph, starting with imperative present-tense verb, describing a change that was made in the PR>
    <optional code block and/or media>
    <optional solution breaking change paragraph, starting with "Breaking change: ", describing removed or changed existing behavior>
    <optional solution limitations paragraph, starting with "Limitations:", followed by a numbered list of known problems not fixed in the PR>
    <optional solution paragraph, starting with "Hypothetical failure scenarios (not yet reproduced):", followed by a numbered list describing each scenario, how it was checked and what was observed>
    <optional solution alternatives paragraph, starting with "Alternatives considered:", followed by a numbered list of alternatives, each with a "Downside: " sub-bullet per reason it was not chosen>
    ```

    - both the problem and solution paragraphs end with a `:` if they have the optional code block and/or media below
    - the 1st problem-solution section should cover the main problem
    - any following problem-solution sections should cover additional problems - the problem para should start with a prefix like "Also, "

  - after the prose, add checked checkboxes for completed changes
    - checkbox items must follow the rules above for describing completed changes
    - omit routine validation (eg. testing, linting, type checking, builds) and derived changes (eg. generated `dist` files, synchronized sibling IDs), unless unusual or central to the change
    - keep checkbox items sentence-cased with uppercase starting letters (`- [x] Add ...`, not `- [x] add ...`)
    - checkbox items must be actionable: decide the action now instead of writing placeholders like `Consider ...`
- code comments
  - avoid periods in comments unless they contain multiple sentences, and avoid multiple sentences when possible
  - for hypothetical failure scenarios, use the label and numbered list format from the `PR descriptions` rules above
- examples of bad and good prose
  - example 1: parallel structure and identical wording in code comments
    - bad:
      ```ts
      // Allow Playwright to assert calls to stubbed gtag, lintrk and
      // fbq, and skip calls in deploy previews (see isDeployPreview)
      ...
      // Prevent GA4 and Meta Pixel from tracking deploy preview
      // page views in production tracking accounts
      ```
    - good:
      ```ts
      // gtag, lintrk and fbq calls:
      // 1. Playwright: Allow tests to assert tracking calls to the stubs
      // 2. Deploy Previews: Prevent tracking in production tracking accounts
      ...
      // gtag, lintrk and fbq scripts:
      // 1. Deploy Previews: Prevent tracking in production tracking accounts
      ```

# Code style

- never remove, shorten, or relocate existing code comments - preserve exact wording and placement to keep diffs small and avoid back-and-forth fixes
  - exceptions: a comment is no longer accurate, the user explicitly asks for a change to the comment, a linter/formatter fails without adjusting the comment
- when using an empty `catch` block, add a comment in the form `// Swallow error <error description>`
- TS
  - `function` keyword instead of `const` arrow functions (exception: inline handlers)
  - imports with fully-specified `.ts` or `.tsx` extensions, `node:` prefixes
  - prefer `type` over `interface`
- [repo-wide function naming conventions](./readme.md#naming-conventions)
- SQL-in-TS:
  - use Postgres.js, not ORM
  - use type-safe queries with template literals
  - instead of building up queries in TypeScript with mapping to `sql` tagged template literals (aka SQL fragments), prefer performing the same logic via SQL
- SQL:
  - prefer explicit joins for direct table relationships instead of:
    - implicit joins (relationship predicates mixed with filter predicates in `WHERE`)
    - subqueries (extra nesting)
    - CTEs (indirection, possible planner complexity)
  - don't use abbreviated aliases like `cohorts_curricula_appointments AS cca`
  - avoid SQL `DEFAULT` values, write values explicitly in app code or seeds
- avoid unnecessary identifiers eg. single-use variables
  - prefer inline values unless a local is needed for TypeScript narrowing (eg. `const form = props.form`)
- keep diffs minimal: only change the lines required for the fix and preserve existing naming/formatting unless the change itself demands otherwise
- aim to keep related data and actions together in the code, when it doesn't make it excessively complex
- simplicity and transparency of values and program flow over abstraction and multiple levels of indirection
- naming
  - avoid inventing project-specific DSLs, aliases, or terminology when the underlying languages (eg. HTML, TS, SQL, etc), frameworks, protocols, external APIs or existing project-specific DSLs already name the concept
    - eg. instead align application APIs and props with underlying data (entities, values, elements, external names)
      - eg. expose `className`, HTML attributes, and Google/GitHub/Mailchimp/etc. field names
- prefer the Principle of Least Surprise over cleverness when choosing value shapes, ids, naming, and control flow
- match existing implementations in the project before introducing new helpers or abstractions
  - eg. when a transform only has one observed structure, implement exactly that structure and let unexpected shapes fail loudly so they can be fixed explicitly later
- avoid speculative fallbacks, ternaries or defensive guards for cases not present in the current data
  - eg. prefer the direct, readable solution even if it assumes a single happy path and leads to failures. we want to encounter and fix these failures, rather than silently handling them inappropriately
- avoid silent errors and dead code paths by starting with simpler, even "naive" approaches and preferring loud failures to partial success, skipped records, best-effort behavior, and defensive code patterns with `?.` and similar
  - prefer loud failures: when a required record, field, invariant, or side effect is missing, let the operation fail or throw a clear error instead of filtering records, skipping work, returning partial results, or silently continuing
  - review the loud failure and fix the code minimally to handle the proven case
  - caveat: avoid crashes and data loss in user-facing production code paths - still fail loudly for the user (and log the error details) but do not crash the client or server or lose data
- mostly functional programming over object-oriented programming
- imports with fully-specified `.ts` or `.tsx` extensions, `node:` prefixes
- refer to existing code and files similar to what you're writing, use a style consistent with the project

# Interacting with user

- prefer simple textual representations, do not use ASCII art to draw tables and similar unless requested
- when asking the user to choose, present the options as a numbered or lettered list so each can be referenced uniquely
- when writing your response to the user:
  - make sure your response is consistent
    - keep the headline / summary honest - if any remaining work (user actions, unverified claims, re-checks, open questions, nits) remains, qualify the opening (eg. "mostly done, one re-check left:") instead of claiming completion
    - list remaining work up front, before what was done
      - after a change, include every earlier check it invalidates as a re-check
      - do not bury them as addenda / postscripts at the last line of your response, especially if you're contradicting your message above, eg. these are antipatterns:
        - contradicting:
          - first line: "Yes - done. ..."
          - last line: "One loose end ..."
        - incomplete review summary:
          - first line: "This looks good. ..."
          - last line: "One thing to note: ..."
      - flag their severity if relevant eg. if they are minor
