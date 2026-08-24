# Salesforce Lead Management Automation

## Overview
Documentation evidence for the Salesforce Lead Management Automation Flow, consolidated from the supplied Salesforce screenshots.

## Automation Summary
- **Object:** Lead
- **Flow type:** Record-Triggered Flow
- **Trigger:** A record is created or updated
- **Entry condition shown:** `Lead Score >= 70`
- **Decision:** `Hot Lead`
- **Outcomes:** High Priority Lead, Warm Lead, Cold Lead, Default Outcome
- **High Priority action:** Update the triggering Lead record
- **Warm action:** Assign Lead Owner to the running user's ID
- **Cold/default:** End
- **High Priority update shown:** `Lead Routed = True`; `Status = Working - Contacted`

## Custom Lead Configuration Shown
- Lead Priority — Picklist: Hot, Warm, Cold
- Lead Routed — Checkbox
- Lead Score — Number(3,0)
- Lead Source Detail — Picklist
- Company Size — Picklist

## Evidence
The accompanying PDF contains the consolidated screenshots in a structured sequence covering configuration, Flow Builder logic, custom fields, execution/debug evidence, and final Lead record state.

## Files
- `Salesforce_Lead_Management_Automation_Documentation.pdf`
- `README.md`
