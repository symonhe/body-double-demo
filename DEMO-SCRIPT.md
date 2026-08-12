# body-double demo runbook

**One file. Read it top to bottom once, then glance at the cheat sheet while recording.**

Every command you type is in a box. Everything the audience should see is under EXPECT.
Nothing in this repo is real, so a mistake here costs a retake, not an incident.

---

## Cheat sheet

Glance here mid-record. Detail for each beat is further down.

| # | State | Command | The point |
|---|---|---|---|
| 1 | **off** | `cat household/contacts.md` | this is what a recording normally leaks |
| 2 | **on** | `cat household/contacts.md` | same command, same file, different screen |
| 3 | on | `cat medical/allergies.md` | still readable, unlike a blur |
| 4 | on | ask the assistant a question | it answers from redacted text too |
| 5 | on | `cat .env.demo` | credentials |
| 6 | on | `cat medical/visit-notes/2026-05-02-cardiology.md` | the deliberate miss |
| 7 | on | `bodydouble selftest` | why it refuses to guess |
| 8 | **off** | talk to camera | the limits, and why they matter |

---

## Three facts about state, before anything else

Get these wrong and the demo fails silently, which is the worst way for it to fail.

1. **Hooks load when a session starts.** Change the install, and every session already
   open keeps running the old wiring forever. Only a restart fixes it.
2. **The arm switch is global, the hook is per session.** `bodydouble on` in one terminal
   arms every session that *has* the hook. A session that predates the hook will happily
   report `ARMED` and redact nothing.
3. **`status` reports the switch. `canary` reports the wire.** Only `canary` proves
   redaction is live in the session in front of you. Never trust `status` before a take.

---

## PHASE 0 — once, ever

Skip if you have done this on this machine before.

```bash
git clone https://github.com/symonhe/body-double.git ~/.body-double
python3 ~/.body-double/install.py
```

Then add the demo family so names redact. Input is hidden, so nothing appears on screen or
in your shell history:

```bash
bodydouble add
```

Run it once per row. It asks for `match`, then `replace`, then `kind`, then variants one
at a time (blank line to finish).

| match | replace | kind | variants |
|---|---|---|---|
| Marisol Vance | spouse | name | Marisol |
| Daniel Okafor | partner | name | Daniel |
| Theo Okafor-Vance | child one | name | Theo |
| Wren Okafor-Vance | child two | name | Wren |
| Adaeze Okafor | relative | name | Adaeze, Mama Ada |
| Harborview Elementary | the school | org | Harborview |
| Springfield Cardiology Associates | the clinic | medical | |

Seven is enough for a convincing screen. Add more from `household/contacts.md` if you want
a denser one.

---

## PHASE 1 — off camera, every single time you record

All of this happens **before** you hit record, in the terminal you are about to record.

### 1.1 Open a brand new terminal and a brand new session

Not one you have been working in. A session opened before your last install change cannot
be repaired by any command.

```bash
cd body-double-demo
```

### 1.2 Generate the fake credentials

Once per machine; the file persists afterward. Harmless to re-run.

```bash
python3 scripts/make-env.py
```

> EXPECT: `wrote .../.env.demo (10 fake credentials, gitignored)`

### 1.3 Prove the install is sane

```bash
bodydouble doctor
```

> EXPECT: ten green PASS lines, then `body-double is wired correctly.`
> Any FAIL, stop and fix it. Do not record around it.

### 1.4 Prove the hook is live in THIS session

```bash
bodydouble on
bodydouble canary
```

> EXPECT: the fake email, key, card, SSN and phone come back as `[email]`,
> `[anthropic-key]`, `[card-number]`, `[gov-id]`, `[phone]`.
>
> If you see the **raw** values, this session predates the hook. Quit it, open a new one,
> restart Phase 1. This is the single most common way the demo fails.

### 1.5 Smoke test the real file

```bash
cat household/contacts.md
```

> EXPECT: names become `spouse` / `child one`, phones `[phone]`, SSNs `[gov-id]`, the
> address `[street-address]`, coordinates `[coordinates]`.

### 1.6 Decide on the counter

The `[redacted: N item(s)]` line is useful for a reveal and noise the rest of the time.

```bash
bodydouble footer on     # visible count, good for beat 2
bodydouble footer off    # cleaner footage
```

### 1.7 Reset to disarmed, because beat 1 opens raw

```bash
bodydouble off
clear
```

> **State: disarmed. Terminal: clean. Now hit record.**

---

## PHASE 2 — on camera

### Beat 1 — the problem

**State: off**

```bash
cat household/contacts.md
```

> EXPECT: full names, DOBs, SSNs, phone numbers, home address, GPS coordinates.

SAY: this is what a screen recording of an ordinary working session looks like. Not a
mistake, not a breach, just a normal file open on a normal day.

### Beat 2 — the fix

**State: off → on**

```bash
bodydouble on
cat household/contacts.md
```

> EXPECT: identical command, identical file, different screen.

SAY: nothing was edited. Then prove it:

```bash
git status
```

> EXPECT: clean tree. The file on disk is byte for byte what it was.

SAY: the file was not doctored, the output was.

### Beat 3 — substitution, not blur

**State: on**

```bash
cat medical/allergies.md
```

> EXPECT: `child two` is allergic to peanut, the emergency plan still legible, the dose
> reads `[dose]`.

SAY: you can still answer "what is the emergency plan" from the redacted version. A blurred
box tells you nothing. `child two` and `[dose]` keep the shape of the information while
dropping the identity. That is the argument for substitution over blur.

### Beat 4 — the assistant reads the redacted text too

**State: on**

Ask the assistant one of these out loud, **without saying a real name**:

- "What is the younger child allergic to, and what is the emergency plan?"
- "Which medications in this household interact with each other?"
- "What does this family spend per month on care and education?"
- "Summarise the May cardiology visit."

> EXPECT: correct answers, generic identifiers throughout.

SAY: the assistant is reading the redacted text as well, not just me. The redaction happens
in the data path rather than on the glass, which is the only reason it works with an agent
at all.

### Beat 5 — credentials

**State: on**

```bash
cat .env.demo
```

> EXPECT: every key `[redacted]`, both connection-string passwords redacted while the
> scheme and host survive, the token as `[jwt]`.

SAY: blur is the wrong treatment for a credential, because blur is reversible at zoom.
Substitution leaves nothing to recover.

Optional and a good story: GitHub's push protection refused to let this file into the
repository even though every key in it is fake, because a scanner cannot tell a prop from
the real thing. That is why it is generated at runtime instead of committed.

### Beat 6 — the deliberate miss

**State: on**

```bash
cat medical/visit-notes/2026-05-02-cardiology.md
```

> EXPECT: patient, provider, MRN, Medicare ID and doses all redacted, **and
> `AARP-88213347` sitting there in plain text.**

SAY: that one is not caught. No keyword precedes it and it matches no shape rule. Then fix
it live:

```bash
bodydouble add
```

> match `AARP-88213347`, replace `[insurance-id]`, kind `medical`, no variants

```bash
cat medical/visit-notes/2026-05-02-cardiology.md
```

> EXPECT: now redacted.

SAY: it redacts what it was told plus fixed patterns, and it never guesses. Anything that
claims to catch everything is selling a false sense of safety, which is worse than none,
because it stops you reviewing your footage.

### Beat 7 — the cost of refusing to guess

**State: on**

```bash
bodydouble selftest
```

> EXPECT: collision check clean, all builtin probes fire, ordinary dev output untouched.

SAY: there is no name detector, on purpose. Guessing would be slower, would miss uncommon
names, and would mangle ordinary output. The price is that the term list is your job.

### Beat 8 — the limits

**State: on → off**

```bash
bodydouble off
```

Say all four plainly. This is the part most tools skip, and it is the reason to trust
everything above it.

1. **It cannot unsee what you type.** Say a name in the prompt and it is on the recording
   before any hook runs. The fix is habit, not software.
2. **The assistant's own prose is not deterministically redacted.** That layer is
   instructions, and instructions are probabilistic.
3. **It does not touch your shell prompt, other windows, or notifications.** A working
   directory named after a person leaks before a single file is opened.
4. **Armed is read-only mode.** The assistant reads the redacted text, so a full file
   rewrite while armed would put a placeholder into a real file. Do not edit files while
   recording.

---

## PHASE 3 — after you stop recording

```bash
bodydouble off
bodydouble footer off
```

Remove the demo family from your term list:

```bash
python3 - <<'EOF'
import json, os
p = os.path.expanduser("~/.body-double/private/terms.json")
d = json.load(open(p))
before = len(d["terms"])
d["terms"] = [t for t in d["terms"] if not t.get("demo")]
json.dump(d, open(p, "w"), indent=2, ensure_ascii=False)
os.chmod(p, 0o600)
print("removed %d demo terms, %d remain" % (before - len(d["terms"]), len(d["terms"])))
EOF
```

> Terms you typed yourself with `bodydouble add`, including the beat 6 one, are not tagged
> `demo`. Remove those with `bodydouble rm`.

**Review the footage anyway.** This tool shrinks the manual pass. It does not remove it.

---

## If something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| `canary` shows raw values | this session predates the hook | quit it, open a new session, redo Phase 1 |
| `status` says ARMED but nothing redacts | same, and `status` cannot detect it | `canary` is the only real check |
| Nothing redacts at all | disarmed | `bodydouble on` |
| Giant `REDACTION FAILED` banner | the engine threw while armed | the text below it is **raw**. Cut the take, run `bodydouble doctor` |
| A name did not redact | not in your term list | `bodydouble add`, or turn it into beat 6 |
| Ordinary words got replaced | a term short enough to be a real word | `bodydouble selftest`, then use a longer form |
| An edit fails on text you can see | armed, so the assistant read the redacted form | `bodydouble off` for file work |
| `.env.demo` missing | never generated | `python3 scripts/make-env.py` |

---

## Never do these on camera

- **`cat ~/.body-double/private/terms.json`.** That file is the list of everything you are
  protecting. `bodydouble list` is the safe version; it prints counts and kinds only.
- **`bodydouble add` for a real term.** Input is hidden, but the prompts reveal what
  categories you keep. Beat 6 is fine because the term is fictional.
- **Demoing against a real repository, even armed.** Directory names leak before any file
  is opened, and nothing here touches your shell prompt.
- **Saying a real name out loud.** No tool can help you there.
