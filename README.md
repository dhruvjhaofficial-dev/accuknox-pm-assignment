# Alert Triage Workflow

Product Management Trainee assignment, option 2: show how a security engineer might investigate and resolve a cloud security alert.

**Author:** Dhruv Jha

## Wireframe

**[Open the clickable wireframe in Figma](https://www.figma.com/make/bAn5udhdgT1Hd2mUXbUgK5/Alert-Queue-Wireframe?t=VXrE6HsMwKbY6Aj0-20&fullscreen=1&preview-route=%2F%23alert-queue)**

The wireframe has three screens, and each one answers a single question for the engineer. Every screen carries numbered annotations that explain why each element is there.

| Screen | Question it answers | How to reach it |
|---|---|---|
| 1. Alert Queue | Which alert should I attend to first? | Opens first |
| 2. Incident Investigation | What happened, where, and who owns it? | Click the first incident row |
| 3. Respond and Report | What do I do about it, and how do I record it? | Click "Choose response" |

"ClusterGuard" is a placeholder product name used in the wireframe. All data shown in the screens is sample data.
##page1 <img width="979" height="700" alt="Screenshot 2026-12-09 at 12 11 39 PM" src="https://github.com/user-attachments/assets/370aba8d-b1f8-4945-b154-ee253ad96779" />
##page2 <img width="979" height="700" alt="Screenshot 2026-12-09 at 12 11 59 PM" src="https://github.com/user-attachments/assets/fdac2d6f-1dbb-41d0-8d67-ad1e358b0aa8" />
##page3 <img width="980" height="700" alt="Screenshot 2026-12-09 at 12 12 19 PM" src="https://github.com/user-attachments/assets/fca07d89-f4f5-4528-ac8a-dcbd3438efee" />
#page3 <img width="980" height="700" alt="Screenshot 2026-12-09 at 12 12 35 PM" src="https://github.com/user-attachments/assets/0d1875b5-a42e-4201-9a3a-281413f96d8f" />
## Problem Statement and User Persona

<table>
<tr>
<th width="50%">Problem Statement</th>
<th width="50%">User Persona</th>
</tr>
<tr>
<td valign="top">
<ul>
<li>Krish is a cloud security engineer, and the biggest drain on his productivity is manually triaging runtime alerts from his Kubernetes clusters in his current tooling.</li>
<li>Most alerts are false positives or low-severity noise that needs no human attention, yet genuine threats often go unattended because they are buried in that noise.</li>
<li>When a high-priority alert does arrive, it lacks context: which team owns the affected workload, which cluster, namespace and pod it occurred in, and what its severity is. Gathering this by hand costs the security engineer unnecessary time and effort.</li>
<li>Once the alert is triaged and enriched, the final problem is choosing the response: escalate it to a senior engineer for review, terminate the workload, pause it, or quarantine it in an isolated sandbox. Nothing in the system guides that choice, and he cannot see how each option would affect the live production service before he acts.</li>
<li>After the response, he must write the incident report by hand: what happened, what action was taken and how to prevent it. Audits under standards such as SOC2 and PCI-DSS depend on this record, and it takes time away from the alerts still waiting.</li>
</ul>
</td>
<td valign="top">
<b>Krish, Cloud Security Engineer</b>
<ul>
<li><b>Experience:</b> 3 years at a mid-size fintech company</li>
<li><b>Responsible for:</b> runtime security of workloads on Kubernetes clusters across AWS and Azure</li>
<li><b>Daily work:</b> triaging runtime alerts, investigating them, responding and writing incident reports</li>
<li><b>Goal:</b> catch genuine threats quickly and respond without disrupting production</li>
<li><b>Frustrations:</b>
<ul>
<li>Real threats are buried in false positives and low-severity noise</li>
<li>Alerts arrive without the owning team, location or severity</li>
<li>Nothing guides which response to choose or shows its impact on production</li>
<li>Incident reports are written by hand</li>
</ul>
</li>
<li><b>Success means:</b> less time per alert, no genuine threat missed, and an audit-ready record without extra effort</li>
</ul>
</td>
</tr>
</table>

## Supporting Evidence

A 2022 survey of over 800 IT professionals, commissioned by Orca Security, shows both problems are common in cloud security teams.

- **Time lost on alerts:** 59% receive more than 500 cloud security alerts a day, and more than half spend over 20% of their time deciding which to handle first.
- **Alerts that need no human:** 81% say more than 20% of their alerts are false positives.
- **Real alerts left unattended:** 55% say their team has missed critical alerts.

Source: [Help Net Security, "The problem with multiple cloud security tools: Alert fatigue and burnout" (March 2022)](https://www.helpnetsecurity.com/2022/03/18/cloud-security-alert-fatigue/). The survey covers public cloud in general, not Kubernetes specifically, and was run by a cloud security vendor.

## Write-up: Features, Prioritisation and Success Metrics

The design takes a cloud security engineer from a new alert to a contained threat and a filed report in three screens.

### Design principle

One question per screen, and nothing on screen that does not help answer it. Krish sees 4 incidents instead of 348 alerts, three filters instead of a query builder, and raw technical detail only when he asks for it. There are no charts, because he came to act, not to explore.

### Proposed features

1. **Start with the right incident.** Related alerts are merged into one incident and ranked, and every row states why it has that rank.
2. **Trust what is hidden.** Low-priority alerts are handled automatically and shown as a count, with everything still one click away.
3. **Know who owns it.** The owning team is on every row, and the on-call contact can be notified from the incident.
4. **Understand it in seconds.** A plain-language summary and a timeline of the merged alerts tell one story in place of separate alerts.
5. **Choose a response knowing its cost.** Each option shows its effect on production and whether it can be undone. Disruptive options need confirmation.
6. **Get the report as a by-product.** The incident report is assembled from the investigation and the response, then sent to Jira or Slack.

### Prioritisation

Features are ranked by how much of Krish's pain they remove and how hard they are to build.

| Phase | Features | Reason |
|---|---|---|
| Must have (first release) | Merging and ranking; location and blocked status on each row; timeline; response table with effect on production | Removes the largest pains using data already present in every alert |
| Should have (second release) | Owning team and on-call contact; auto-filled report with Jira hand-off; reasons an incident is suspicious | High value, but each needs something new: a workload-to-team map, an integration, or a record of normal behaviour |
| Later | Recommended response; automatic handling that learns from dismissed alerts; confidence score | Wrong advice is worse than none, so these wait for real usage data to test against |

### Success metrics

| Problem | Metric | Target (assumed) |
|---|---|---|
| Time lost triaging | Median time from an incident appearing to its classification | 50% lower |
| Noise hiding real threats | Share of alerts needing no human; critical incidents unopened after 15 minutes | 90% or more; zero |
| Missing context | Share of incidents investigated without opening another tool | 80% or more |
| No guidance on the response | Time from classification to containment; number of responses undone | 40% lower; tracked |
| Manual reports | Time to produce the incident report | Under 5 minutes |
| Safety check | Automatically handled alerts later found to be real threats | Zero, reviewed weekly |

Targets are assumptions and would be set against a measured baseline before launch.

**Future scope:** an attack graph view, cross-cluster incident correlation, and automated response for well-understood incident types.

## Development Action Items

Three items decide whether the design can be built as drawn, one for each screen. Each is a task for the team with the open question to discuss.

| # | Screen | Action item | Question for the development team |
|---|---|---|---|
| 1 | Alert Queue | Define how an incident gets its priority label | Alerts carry a severity from 1 to 8. How do we combine that with blocked status and environment to give Critical, High, Medium or Low? |
| 2 | Incident Investigation | Generate the plain-language summary | Can a fixed template built from the alert fields do this in the first release, before any AI is involved? |
| 3 | Respond and Report | Map each response option to a real mechanism | Blocking can be a KubeArmor policy. What do quarantine, pause and terminate use, and since Kubernetes restarts a deleted pod, how do we make "terminate" stick? |
