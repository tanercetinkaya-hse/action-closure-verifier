# Action Closure Verifier

**Has this corrective action earned closure?**

A free, single-file tool that tests each corrective action against five gates before it is closed. Built by Taner Cetinkaya on the [HSE Tool Template](https://github.com/tanercetinkaya-hse/hse-tool-template).

## Live tool

https://tanercetinkaya-hse.github.io/action-closure-verifier/

## The five gates

| Gate | Test | Hard gate |
|---|---|---|
| 1. Ownership | A named person owns the action, not a role or department | **Yes** |
| 2. Time | A due date exists and was met, or a revised date has a recorded reason | No |
| 3. Adequacy | A root cause is recorded and the control level suits the risk | No |
| 4. Evidence | Evidence type, description and date are recorded | **Yes** |
| 5. Verification | Someone other than the owner verified it, with a date | **Yes** |

Each gate is scored pass (20), partial (10) or fail (0), giving a closure score out of 100. An action cannot close while gate 1, 4 or 5 is not passed, whatever its score. A High-risk action that relies only on administrative or PPE controls fails gate 3.

## Outcomes

* **Verified closed:** gates 1, 4 and 5 pass and, for High risk, the effectiveness check was recorded as effective.
* **Closed, effectiveness check pending:** a High-risk action is closed, but its effectiveness check (default 30 days after completion) is not yet recorded.
* **Not ready to close:** no completion date, gate 1, 4 or 5 not passed, or the effectiveness check found the action not effective.

## Standard references

* ISO 45001:2018 clause 10.2: review the effectiveness of corrective action.
* ISO 45001:2018 clause 8.1.2: the hierarchy of controls used in gate 3.

## Features

* Import the action CSV exported by [Safety Snapshot](https://tanercetinkaya-hse.github.io/safety-snapshot/), so findings flow from inspection to closure.
* Register summary: verified-closure rate, pending checks, not-ready actions, overdue actions, self-verified closures and High-risk actions on administrative or PPE controls only.
* Export JSON and CSV (with gate results), print or save as PDF.
* A demo register with one example of each outcome.
* No login, no backend, no external libraries. Data stays in your browser.

## Disclaimer

Prototype for practical use and demonstration. It tests whether a corrective action is documented for closure; it does not verify the action on site. It is not a certified management system and does not replace your organisation's procedures, legal requirements or professional judgement.

## Author

Taner Cetinkaya
https://www.linkedin.com/in/tanercetinkaya/
