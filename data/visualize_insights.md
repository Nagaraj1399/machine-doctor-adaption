# Adaption Visualize — dataset insights (msme_machine_troubleshooting, 1,000 rows)

Generated with Adaption **Visualize** (chat over the dataset), 17 Dec 2026.

## Adaption dataset metrics (Measure tab)
- Dataset size: 1,000 rows
- Avg prompt length: 25 words · Avg completion length: 178 words
- Quality Score: **7.4 (Grade B)**
- Subdomains: Workplace Safety & Health, Mechanical Engineering, Electrical Engineering, Multilingual Communication

## Machine coverage
- Hydraulic presses: 291 rows (most covered)
- Motors: 140 rows
- Pumps: 109 rows
- CNC lathes and air compressors: about 50 rows each
- All remaining machine types: 14 rows or fewer each
- 89 prompts mention more than one machine type

## Prompt language style
- Tanglish: 768 rows (76.8%)
- English: 232 rows (23.2%)
- Tamil script: 0 rows

## Safety behaviour in completions
- 96.9% of completions start with a safety / lockout-tagout check
- 2.6% ask a clarifying question first

## What this tells us (and what to fix next)
- The safety-first behaviour is strongly represented, which is the core requirement for a shop-floor assistant.
- Coverage is skewed toward hydraulic presses; VMCs, injection moulding, conveyors, welding and gearboxes are under-represented → next iteration: use **Expand** to grow those machine types.
- No Tamil-script prompts → next iteration: use **Expand** (localization) to add Tamil-script variants.
- Clarifying-question cases are rare (2.6%) → add more ambiguous prompts.
