# CLAUDE.md — corpus-core

You are in **`rasa.corpus.core`**, the template every RasaOS corpus forks from
(canon SA-038 §6a). It holds no real data.

## Rules

1. **Keep it generic.** Anything about a particular dataset belongs in a fork.
2. **Corpus, not brain.** Rules, framework and vocabulary belong in the domain, role or module that uses the corpus. Here: `corpus.json`, the data, and the one skill that explains how to use it.
3. **Never a secret in a file.** External stores name a secret (`connection`, UPPER_SNAKE). The value lives in the environment or the vault.
4. **One version everywhere:** `VERSION`, `rasa.json`, the top `CHANGELOG.md` heading, the README `**Version:**` line.
5. **Gate:** `<rasa.core checkout>/content/bin/rasa check --root .` passes before every commit. `bin/init` is rasa.core's, byte for byte; change it in core first.
