# qa-tester: an end-to-end QA skill for Claude

A Claude skill that makes Claude test a web app the way an experienced QA lead would: follow the real user flow from start to finish, try to break every step, check that the numbers add up across screens, and finish with a bug report and an honest go/no-go.

It is not tied to any one product. Use it on web apps, SaaS tools, internal systems, ERP/CRM, e-commerce flows and websites.

## What it does

- Walks one complete real-world case end to end with realistic synthetic data.
- Tests each step with the same questions: required fields, bad formats, business-rule gates, duplicates and repeated clicks, and consistency afterwards.
- Reconciles money, quantities and counts across screens, documents and reports.
- Investigates mismatches until they are explained (defect, misleading label, or needs the developers).
- Judges usability from a first-time user's point of view.
- Writes a report: coverage, bug list with steps and severity, data-integrity findings, what worked, and a go/no-go.

## Safety rules built in

- Staging or QA environments only, with synthetic data.
- No real payments, no real people contacted.
- Does not invent prices, tax rates or business rules; reports them as blockers instead.
- No code or configuration changes, and no destructive actions without your approval.

## Install

You need a Claude plan that supports skills, and a way for Claude to drive a browser (for example the built-in browser in the Claude desktop app, or Claude in Chrome).

**Option A: Claude app (upload the zip)**
1. Download this repository as a zip, or zip the `qa-tester` folder so that `qa-tester/SKILL.md` is inside the zip.
2. In Claude, open Settings, then Capabilities, then Skills, and upload the zip.

**Option B: Claude Code (copy the folder)**
- For all your projects, copy the `qa-tester` folder to `~/.claude/skills/`
- For one project only, copy it to `<your-project>/.claude/skills/`

On Windows PowerShell:

```powershell
Copy-Item .\qa-tester "$env:USERPROFILE\.claude\skills\qa-tester" -Recurse
```

On macOS or Linux:

```bash
cp -r qa-tester ~/.claude/skills/qa-tester
```

Restart Claude Code, or start a new session, so the skill is picked up.

## How to use it

Claude loads the skill on its own when your request sounds like QA. You can also call it by name, in apps that support slash commands for skills: `/qa-tester`.

Give it a URL and tell it what environment and login you have. Examples:

```
/qa-tester Test https://staging.myapp.com end to end like a real customer.
Use my staging admin login that is already signed in. Report bugs and give a go/no-go.
```

```
Walk through the whole signup, checkout and refund flow on our QA site and tell me
if a first-time user would get stuck.
```

```
The invoice total on this order doesn't match the quote. Investigate why:
https://qa.myapp.com/orders/1234
```

Tips for better results:
- Say it is a staging/QA site. If you give a production URL, the skill will ask before writing anything.
- Sign in to the site in the browser first; the skill does not enter your passwords.
- If you have a workflow document or business rules (pricing, tax, discounts), include them. If you do not, the skill uses only what is configured in the app.
- If you have logins for several roles (admin, staff, cashier), say so; the skill can then check what each role can see.

## What you get

- A report file (for example `QA-Report.md`) with: test data register, coverage and counts, verified calculations, bugs (ID, screen, severity, steps, expected vs actual, suggested fix), financial and data-integrity findings, usability findings, and a go/no-go.
- A short summary in the chat with the verdict and the issues that matter most.

## What is in this repository

```
qa-tester/
  SKILL.md                          The skill itself: workflow, rules, method
  references/
    test-ideas-checklist.md         Things to try, grouped by area
    report-template.md              Report layout, example bug, severity guide
```

## Limitations

- It was written from a real end-to-end testing session and has not been through formal evaluation. Treat it as a first version and adjust the wording to your own team's process.
- It tests through the browser. It does not review source code, run load tests, or do a security audit.
- With only one login (for example an admin), it cannot judge permissions or what a restricted user sees. It will say so in the report.
- Always read the report: findings marked "likely" are inferred, not proven.

## Contributing

Issues and pull requests are welcome. Useful additions: checklists for specific domains (e-commerce, booking, healthcare forms), more browser tips for other front-end frameworks, and sample reports.

## License

Choose a license before publishing (MIT is a common default for sharing a skill). Add it as a `LICENSE` file at the root of the repository.
