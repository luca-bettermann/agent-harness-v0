# Setup

Skip a step whose result is already in place. Ask in rounds: numbered
questions, each with your recommendation, worded so "yes" accepts it. Look
facts up yourself and mark what you inferred. A step that writes ends when
the person approves the write.

1. Hooks: propose the registration for this agent, then write it. Session
   start, subagent start and after compaction run
   `load session --instructions <the always-loaded file>`; calling, reading
   or typing a skill runs `load skill`. Every command calls `load` through
   `.agents/skills/harness/`, by a path that works from any folder. Where
   the agent asks for trust in project hooks, the person gives it.
2. Buckets, one at a time: look up where the bucket lives and which
   installed seams fit its tool; run `load session` and fill every slot it
   reports missing, from what the tool itself reports, in a seam of this
   project under `.agents/skills/`; ask only the gaps, including what one
   outcome is here and any state the tool changes on its own. Show the
   seams and the bucket's line together, then write them:

   ```
   ## Buckets
   - Knowledge: <where> (seams: <names>)
   - Tasks: <tool and place> (seams: <names>)
   - Source: <where Source lives> (seams: <names>)
   ```

   Values that belong to this project go in this block, never in a seam.
3. Self-test: in a fresh session, `load session` shows only "setup
   unconfirmed", and every `load` output ends with a code word for its
   path. Ask for the code words after session start, a resume, a
   compaction, in a subagent, after a skill call, a skill read and a typed
   skill, and for `triage` and `verify` the words of what they bring with
   them. Each path shows its own.
4. Confirm: add `--tested` to every registration line.
5. Check: a fresh session starts with no warning and no code word.

Done when step 5 holds.
