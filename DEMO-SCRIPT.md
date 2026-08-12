# On-camera runbook

A sequence that shows the tool working without any moment where real data could appear.
All the data here is synthetic, so a mistake costs a retake, not an incident.

## Before you hit record

```bash
git clone https://github.com/symonhe/body-double-demo.git
cd body-double-demo
bodydouble preflight .        # heat map, prints no matched text
bodydouble doctor             # every line PASS
```

Then **restart the session you will record in.** Hooks load at startup, and a session
started earlier will report ARMED while redacting nothing.

```bash
bodydouble on
bodydouble canary             # the only check that proves the hook is live HERE
bodydouble footer on          # optional: shows the redaction count, good for the reveal
```

## Beat 1: the problem

Open a file with the tool **disarmed** and let the audience see raw family data.

```bash
bodydouble off
cat household/contacts.md
```

Names, DOBs, SSNs, phones, an address, GPS coordinates. Say out loud: this is what a
screen recording of a real working session looks like.

## Beat 2: the fix

```bash
bodydouble on
cat household/contacts.md
```

Same command, same file on disk, different screen. Nothing was edited. Point out that the
file is unchanged: `git status` is clean.

## Beat 3: it is substitution, not blur

```bash
cat medical/allergies.md
```

The output is still **readable**. You can still answer "what is the emergency plan"
from the redacted version. That is the argument against blur: a blurred box tells you
nothing, `child two` and `[dose]` still carry the shape of the information.

## Beat 4: ask the assistant something real

Good queries, because the answer is useful even after redaction:

- "What is Wren allergic to and what is the emergency plan?"
- "Which medications interact with each other in this household?"
- "What does the family spend per month on care and education?"
- "Summarise the May cardiology visit."
- "Who are the emergency contacts for the younger child's school?"

The assistant answers correctly while every identifier comes back generic. Worth naming
on camera: the assistant is reading the **redacted** text too, not just you.

## Beat 5: the honest limits

This is the part most tools skip, and it is the reason to trust the rest.

```bash
bodydouble off
```

Say plainly:

1. **It cannot unsee what you type.** If you say a name in the prompt, it is on the
   recording before any hook runs.
2. **It does not redact the assistant's prose deterministically.** That layer is
   instructions, and instructions are probabilistic.
3. **It does not touch your shell prompt, other windows, or notifications.**
4. **Armed is read-only mode.** The assistant reads the redacted text, so a full-file
   rewrite while armed would write a placeholder into a real file.

## Beat 6: the credential case

```bash
python3 scripts/make-env.py   # generated, not committed; see the README for why
bodydouble on
cat .env.demo
```

Every key comes back redacted. Mention that blur is the wrong treatment for credentials
because it is reversible at zoom, and that substitution leaves nothing to recover.

## Beat 7: what it costs

```bash
bodydouble selftest
```

Point at the collision line. The tool refuses to guess at names: it redacts what it was
told plus fixed patterns. That refusal is why it never mangles ordinary output, and it is
also why the term list is your job.

## After the recording

```bash
bodydouble off
bodydouble footer off
```

Remove the demo family from your term list when you are done with it:

```bash
python3 - <<'EOF'
import json, os
p = os.path.expanduser("~/.body-double/private/terms.json")
d = json.load(open(p))
before = len(d["terms"])
d["terms"] = [t for t in d["terms"] if not t.get("demo")]
json.dump(d, open(p, "w"), indent=2, ensure_ascii=False)
os.chmod(p, 0o600)
print("removed %d demo terms, %d real terms remain" % (before - len(d["terms"]), len(d["terms"])))
EOF
```

## Things not to do on camera

- Do not `cat ~/.body-double/private/terms.json`. It is the list of everything you are
  protecting. `bodydouble list` is the safe version and prints counts only.
- Do not run `bodydouble add` on camera. Input is hidden, but the prompts reveal what
  categories you keep.
- Do not demo against a real repo, even armed. Directory names leak before any file opens.

## The deliberate miss, if you want the strongest beat

In `medical/visit-notes/2026-05-02-cardiology.md` the supplemental policy
`AARP-88213347` comes back **unredacted**, because no keyword precedes it and it matches
no shape rule. That is not a bug to hide, it is the most honest thing in the demo.

Show it, then fix it live:

```bash
bodydouble add        # match: AARP-88213347   replace: [insurance-id]   kind: medical
```

The point lands better than any feature: the tool redacts what it was told plus fixed
patterns, and it will never guess. Anyone who claims their redactor catches everything is
selling you a false sense of safety, and a false sense of safety is worse than none,
because it stops you reviewing the footage.
