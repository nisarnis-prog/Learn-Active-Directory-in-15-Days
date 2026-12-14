# Capstone · open a branch office

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

## Capstone · open a branch office

> Brief • A small firm needs one memorable file name and a route to a partner. Deliver working DNS answers and a short fault report. No live file server is required.

**TEST01 · .50 → DNS01 · .30 → DNS02 · .31**

Use DNS-PRIVATE, /24, blank gateway and the original adapter plan. Start with your existing zones. Inspect before creating anything. Reuse correct objects. If starting clean, follow Days 05–07 using the same names.

### Acceptance requirements

| Office name | Expected result |
|---|---|
| fs01.office.test | A → 192.168.50.40 |
| files.office.test | Alias → fs01.office.test |
| 192.168.50.40 | PTR → fs01.office.test |
| pc.branch.test | Conditional route to .31 → .61 |
| pc.partner.test | Default route to .31 → .62 |

1. Prepare an inventory of assigned and reserved addresses. Verify role state on both servers. Configure TEST01 to use DNS01 only.

2. In DNS Manager build or confirm the office primary and reverse zone. Add the host, pointer and alias. Document why automatic updates stay disabled.

3. Prepare the two upstream zones on DNS02. Prove direct answers. Configure the branch route and the general forwarder. Document each rule separately.

4. Check transfer restrictions and record the SOA serial. Do not leave a secondary or stub on DNS02 for this project. Preserve the working configuration.

5. Simulate a ticket by repeating the Day 10 client fault. Record symptom, default and explicit server results, one correction and an after-test. Restore TEST01 even if interrupted.

> Submit the five results, rule settings and fault report. Passing DNS tests do not imply a file share exists. Compare your work with the independent answer section after completing the assessment.
