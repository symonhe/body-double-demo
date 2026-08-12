# body-double demo data

**Everything in this repository is invented.** No real person, address, account,
diagnosis, or credential appears anywhere in it. It exists so
[body-double](https://github.com/symonhe/body-double) can be demonstrated against
realistic-looking family data without exposing a real family.

## The synthetic household

The Vance-Okafor family of Springfield, Illinois:

| Person | Role | What their records contain |
|---|---|---|
| Marisol Vance, 41 | parent | employment, banking, a private prescription |
| Daniel Okafor, 43 | parent | employment, banking |
| Theo Okafor-Vance, 9 | child | asthma plan, school enrollment |
| Wren Okafor-Vance, 5 | child | peanut and tree-nut anaphylaxis, EpiPen plan |
| Adaeze Okafor, 74 | grandmother | type 2 diabetes, hypertension, atrial fibrillation |

Chosen so the data spans every category the tool handles: names, relationships,
providers, doses, MRNs, insurance IDs, SSNs, card numbers, routing and account numbers,
addresses, coordinates, phone numbers, emails, and credential-shaped strings.

## Layout

```
household/contacts.md        names, DOBs, SSNs, phones, emails, address, coordinates
household/accounts.md        banks, cards, brokerage, recurring obligations
household/budget-2026.csv    transactions referencing accounts and providers
medical/allergies.md         anaphylaxis plan, doses, MRN, insurance policy
medical/medications.md       active meds, conditions, interactions, pharmacy account
medical/visit-notes/         a full cardiology encounter with billing
school/enrollment.md         student IDs, teachers, bus route, emergency contacts
scripts/make-env.py          generates .env.demo, fake credentials shaped like real ones
```

## Safety of the fake values

Chosen so nothing here can collide with a real record:

- Phone numbers use the `555-0100` to `555-0199` range, reserved for fiction
- SSNs use a `900` area number, which is never issued
- Card numbers are the standard published test values, and they pass Luhn on purpose,
  because the redactor validates before masking
- Emails use `example.com`, `example.org` and `example.net`, reserved by RFC 2606
- API keys are obviously fake but shaped correctly so the patterns fire

**The credentials are generated, not committed.** GitHub push protection rejected the
original `.env.demo`: a fake Stripe key still matches the `sk_live_` detector, and
scanning cannot tell a prop from the real thing. That is scanning working correctly.
Weakening the fakes would have weakened the demo, since the redactor needs real-looking
shapes to catch, so `scripts/make-env.py` assembles them at runtime and the output is
gitignored. Run it before the credential beat:

```bash
python3 scripts/make-env.py
```

## Running the demo

See [DEMO-SCRIPT.md](DEMO-SCRIPT.md).

Quick version:

```bash
bodydouble on
bodydouble canary          # confirm the hook is live in this session
cat household/contacts.md  # watch it come back redacted
```

## A caveat this data is good at showing

The redactor covers **tool output**. It does not cover what you type, and it does not
cover the assistant's own prose. If you say a name out loud, or type it into the prompt,
that is on the recording. The file paths in this repo are deliberately boring for the same
reason: a directory named after a person or a diagnosis leaks before any file is opened.
