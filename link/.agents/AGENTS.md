## Session artifacts and investigation history

- Do not use `/tmp` to store task artifacts, including test scripts, logs, command output, worker reports, analysis results, or intermediate files. Create them directly under the repository's `session/` directory from the start. When a tool supports a temporary-directory setting, point it to a directory under the current session instead of `/tmp`.
- Organize work in execution order using numbered, descriptive directories such as `session/001-baseline-measurement/` and `session/002-disable-aggregation/`. Keep scripts, logs, and results in clearly named subdirectories of each step. Record repeated runs in execution order as well.
- Maintain an index explaining what was done, in what order, under which conditions, and with what outcome. Distinguish planned work, canceled runs, controller failures, and completed measurements. Check existing records before repeating an investigation; record the reason and changed conditions when a repeat is necessary.
- Preserve the scripts and evidence needed to reproduce and review each result. Keep credentials and private keys out of session artifacts, and exclude sensitive raw logs and large generated artifacts from Git as appropriate.

## Documentation, comments, and naming

Do not embed conversation history, task instructions, progress reports,
or the sequence of attempted solutions in maintained documentation,
code comments, names, or code structure. Keep investigation records
in `session/`, following the session artifact rules.

- Prefer clear code, names, and interfaces over explanatory prose.
  Use comments only for non-obvious constraints or intent needed for
  maintenance. Before adding a long comment, consider simplifying the code.
- Record technical rationale only when its omission would make future
  changes unsafe or likely incorrect. State the constraint directly,
  without recounting how it was discovered or who requested the change.
- Document stable usage and enduring constraints. Do not document every
  implementation detail or transient state.
- For temporary workarounds, add a `TODO:` comment only when the condition
  for removing or replacing the workaround is known and not evident from
  the code. State that condition directly. Do not add vague reminders,
  speculative improvements, or implementation history.
- Update existing documentation instead of creating overlapping documents.
  Replace obsolete text rather than appending corrections or status sections.
  Do not duplicate information readily available from the code.
