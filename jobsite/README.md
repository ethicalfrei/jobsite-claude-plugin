# Jobsite for Claude

Run your construction or home-services company by talking to Claude. This plugin connects Claude to
Jobsite and adds ready-made workflows for the things you do every day: the
morning brief, the weekly safety meeting, an injury's first 24 hours, entering a vendor invoice, pay-run
prep, dispatch wrap-up, a job health check, a field brief from the drawings and specs, a punch and safety
walk, a change order draft, and the daily log with schedule progress.

You ask as yourself, behind your own Jobsite permissions. Claude reads your company's live data and
drafts work for you to finish in Jobsite.

## What's inside

- **The Jobsite connector** (in the plugin's MCP configuration). You sign in to Jobsite and approve the
  connection the first time you use it (OAuth). No API key or password is stored in the plugin.
- **Skills** (`skills/`):

  | Skill | Ask it like |
  |---|---|
  | `morning-brief` | "What needs me today?" |
  | `safety-week` | "Monday safety brief" |
  | `incident-first-24h` | "A laborer cut his hand on rebar and got stitches — is it recordable?" |
  | `invoice-to-bill` | *(share a photo of an invoice)* "Enter this bill." |
  | `pay-run-prep` | "What's due this week and what's on hold?" |
  | `dispatch-wrap` | "Wrap up dispatch for today." |
  | `job-health-check` | "How's the Main St job?" |
  | `field-brief` | "I'm on Main St doing concrete — what do the drawings and specs say?" |
  | `site-walk` | "Punch walk on Elm St: drywall ding by the unit 4 door, guardrail missing on level 3." |
  | `change-order-draft` | "Draft a PCO: the owner added a door in unit 2, $1,850, two days." |
  | `end-of-day-log` | "Write up today's daily log for the Elm St job — framing on level 2 is done." |

## What it will and won't do

- Every change can be previewed first (`dry_run`) and most can be undone (`undo_write`).
- Drafts (bills, estimates, daily logs, change orders, first incident reports) are finished by a person
  in Jobsite. A change order is never submitted or sent from Claude.
- Photos you show Claude can go on the punch item, safety observation or incident it creates, stored privately
  in your Jobsite account.
- An injury beyond first aid is filed only after Claude tells you what filing does in Jobsite (refresher
  training, any training hold, OSHA recordability, any report-to-OSHA deadline) and you say yes — every time.
- It never pays anyone, runs or releases a pay run, marks anything paid, sends an estimate or an invoice,
  messages a vendor or GC, deletes workers, changes permission roles, or overrides certifications.
- Compliance answers (OSHA recordability, who is cleared for a task) are computed by Jobsite from the
  regulation and your training records, not guessed by the model.

## What the connector's tools can send, share, remove or change

Only when you allow changes, only as you, and only what your own Jobsite permissions allow:

- **Send to your own people.** Notices, reminders, thanks and toolbox talks to your workers, foremen and
  team, in Jobsite and on their phones, and sometimes by email.
- **Send to a customer: one thing.** A payment reminder for one unpaid service invoice, by text or email.
  Claude first shows you who gets it and the exact words, and sends only after your yes. It can't be unsent.
- **Send to the Jobsite team.** Feedback you give about Jobsite, and the items of a plan to move over from
  another system.
- **Share a public link.** A read-only link to one compliance audit that opens without a login, for you to
  pass on. You can revoke it in Jobsite.
- **Remove.** Memory entries you ask it to forget, a worker from a group or from their job assignments, and
  a post category (archived). It cannot delete workers or records.
- **Change access.** Name a worker foreman on a job, which lets them file that job's daily log; fill an
  empty stop-work on-call list; change company notification settings.
- **Decide or file, final.** Your own pending approval step on a vendor bill, and a serious injury report.
  Claude asks you before every one.
- **Pay.** Nothing. No tool pays, schedules a payment or marks anything paid.
- **Publish.** Nothing beyond that audit link. Website tools edit a draft only.

## What you need

A Jobsite account on a plan that includes integrations. The first time Claude uses a Jobsite tool, Jobsite
asks you to sign in and approve the connection.

## Data handling

This plugin sends data to exactly one place: **Jobsite's own servers**, through the Jobsite connector the
plugin adds, only when Claude calls a Jobsite tool on your behalf. What it sends is the tool's input (for
example, the invoice details Claude read or the question you asked); what comes back is your company's
Jobsite data that your account may see. The skills themselves are instructions only; they contain no code
and send nothing on their own.

Jobsite's privacy policy, security page and support contact are linked from this plugin's directory
listing.

## License

MIT. The license text is in the LICENSE file.
