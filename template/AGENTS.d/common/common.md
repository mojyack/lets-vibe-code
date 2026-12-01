# files (gitignored)
  sessions/
    INDEX.md        records of previous sessions
  var/              temporary files such as logs and test harnesses
  prompts/
    *.md            one-shot instruction file for agents. after reading, move it to consumed/.
    consumed/*.md   read instruction files

# rules
- no workaround without asking user.
- to avoid redoing work, ask user for any uncertains.
- use only english in git-tracked files.
- keep tests/ complete.
