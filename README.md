# Smart Roster Management System

A browser-based tool that helps an operations manager plan, generate, validate and edit monthly rosters across multiple brands, processes and pods. Built for the Datastraw Tech Internship Assessment.

- **Live app:** (https://smart-roaster-management-app.netlify.app)
- **Demo video:** https://drive.google.com/file/d/1EoDXsS7FwbZs_0r6kYrRqKy5Gy9yv9QM/view?usp=sharing
- **Author:** Esha Kanojia |  https://www.linkedin.com/in/ek24/

---

## What it does

- Generates a monthly roster for 31 employees across 23 brands, 60 processes and 4 pods.
- Respects each brand's operating calendar (365 days, all days except holidays, or no Sundays/holidays) and minimum staffing per process.
- Detects coverage gaps and rule violations before the roster is published, and separates **mandatory errors** from **preference warnings**.
- Suggests fixes (backup cover, cancelling a weekly off) and lets the manager edit any cell with instant re-validation.
- Handles changes after generation: add a leave and see exactly which brands and processes become uncovered.
- Views: company, pod, brand, process and employee. CSV export included.

## Setup

No installation, no build step, no backend.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome recommended).

That's it. The app is a single static file (HTML + CSS + JavaScript).

**Environment variables:** none needed, so there is no `.env.example`.

**Deploying:** drag the folder onto (smart-roaster-management-app.netlify.app), or enable GitHub Pages for this repo.

## How to use it

1. Pick a month and click **Generate roster**.
2. Use the view dropdown (Company / Pod / Brand / Process / Employee) to switch views.
3. Read the coverage rows under the table: green = enough staff, red = gap, `*` = backup cover assigned (hover to see who).
4. Click any roster cell to change it (working, weekly off, leave, comp-off). Validation re-runs instantly.
5. Use **Change demo** to add a leave after the roster exists and see the impact.
6. Use the fix buttons in the **Conflicts** list to resolve gaps.
7. Use **Edit data & rules** to add or change employees, brands, processes, pods, holidays and rules as JSON, without touching the code.

### Status codes

| Code | Meaning |
|---|---|
| `·` | Working |
| WO | Weekly off |
| L | Planned leave |
| C | Comp-off |
| H | Public holiday (all of the person's processes are closed) |
| SO | Sunday off (all of the person's processes are closed on Sunday) |

### Calendar types (`cal` field)

| Value | Operating rule |
|---|---|
| A | 365 days, including Sundays and public holidays |
| B | Every day except public holidays |
| C | No Sundays and no public holidays |

## Assumptions

- Each employee gets **one weekly off per Monday to Sunday week**, unless Sunday is already a closed day for all their processes. Short weeks at the month edges (fewer than 4 days) are skipped.
- A process is **covered** on a day when the number of its assigned employees who are working (plus any assigned backup cover) is at least its required staff (`min`, or `minDow` for specific weekdays).
- **Mandatory rules:** required coverage and at least one off day per full week. **Preferences** (preferred weekly-off day, no more than 6 working days in a row) only raise warnings.
- A backup (cover) person must be working that day anyway. Each person can be auto-assigned as cover at most **8 times per month** so the load stays fair.
- Shifts within a day are not modelled. A day is simply working or not.
- Sample data is fictional: 18 of 23 brands (about 78%) have one dedicated employee, and 5 brands have 2 to 3 employees.
- Data is held in memory. Edits are lost on page refresh. Use the JSON editor to copy your data out if you want to keep it.

## Project structure

```
index.html   # the whole app: UI, sample data, scheduling and validation logic
README.md    # this file
```

Inside `index.html` the JavaScript is split into sections: sample data, global state, helper functions, roster generation, validation, views and rendering, user actions, start-up.

---

# Tell Us How You Think

**1. How did you model employees, brands, processes, pods and their relationships?**

Plain JSON with `pods`, `holidays`, `procs` and `emps`. The *process* is the unit that needs coverage (brand, calendar type, minimum staff). A brand is just the group of processes with the same brand name, so no extra table is needed. Each employee has a pod and a list of process ids, so one person can work on many processes and one process can have many people. Trade-off: simple and easy to edit, but no separate brand-level settings.

**2. How does your system generate a roster and check the constraints?**

Four steps: (1) everyone starts as working, or off if leave, comp-off or closed day;
(2) people with the fewest teammates are handled first;
(3) each weekly off goes to the day that creates the fewest coverage gaps, then the preferred day;
(4) leftover gaps are filled with backup cover. A separate validator then counts working vs required staff for every process and day. Trade-off: greedy is fast and easy to explain, but not guaranteed optimal.

**3. How did you handle single-resource brands vs brands with multiple employees?**

Same model for both. The difference shows in the coverage numbers: a single-employee brand has no internal backup, so any off day creates a gap, while two people sharing a process cover each other. If every person owns a different process, extra people do not help, so the system checks per process and per day.

**4. What happens when an employee manages all processes for a brand but is unavailable on a required day?**

Every process of that brand shows a red coverage gap on that day (for example 0/1). The system then suggests fixes: cancel a weekly off, or use a working person from another process as cover, same pod first. If nobody is available, the gap stays red for the manager.

**5. How does your system handle conflicting requirements or insufficient staffing?**

Mandatory rules (coverage, one off per week) are red errors. Preferences (preferred off day, long streaks) are orange warnings. Coverage always wins: a gap costs 100 points in the generator, a missed preference only 10. Nothing is hidden: unresolved gaps stay in the conflict list with the process, date and count.

**6. What did you automate and what is left to humans?**

Automated: weekly offs, backup cover for weekly-off gaps, validation and suggested fixes. Human-controlled: approving leaves, fixing gaps caused by leave, manual overrides and changing rules. Reason: backup choice needs judgement (skills, workload, client needs) and the manager is accountable for the final roster.

**7. If the team and brand count doubled, what would you change?**

Add a database, backend and login so data is saved and shared. Replace the greedy generator with a constraint solver (like OR-Tools) for better and provable results. Also cache coverage counts for speed and add approval workflows.

**8. With one more week, what would you improve first?**

Saving data (a small backend), because right now edits are lost on refresh. Then: automatic re-planning of the affected week after a leave, fairer distribution of offs and cover, and automated tests for the scheduler.

---

## Known limitations

- The generator is greedy, so it finds a good roster but not a provably optimal one.
- Backup cover is a person working their own process who also takes on another process that day. A real deployment would likely need a dedicated floater pool or a workload limit per day.
- No shifts, no authentication and no saved data in this version.


