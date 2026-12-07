# Vendor Onboarding Workflow

A workflow template that opens a vendor-onboarding run and routes it through a security review and three approvals.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Vendor onboarding** draft.
3. Map each approver slot to a role.
4. Activate the workflow.
5. Start it with the vendor name, the requester and, optionally, expected spend and data access.

## 2. What it does and does not do

**Vendor onboarding** (`vendor_onboarding`)

- Trigger: manual. An operator starts it with the vendor name, the requester and, optionally, expected spend and data access.
- Step 1: inserts a row into the `vendor_onboarding_runs` collection with status `started`.
- Step 2: when `dataAccess` is true, asks the **Security reviewer (SOC 2 / ISO 27001)** slot to approve.
- Steps 3 to 5: approvals from **Procurement director**, **CFO** and **Legal counsel**.
- Final step: sets the run's status to `approved`.

Map each approver slot to a role before activating.

**Not included.** Questionnaire and document collection, sanctions screening, risk assessment, insurance, contract tracking, vendor-master setup and banking verification are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Security reviewer (SOC 2 / ISO 27001)**, **Procurement director**, **CFO**, **Legal counsel**.
- The project collection the templates write to: `vendor_onboarding_runs`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `require_soc2_for_data_vendors` | project | on | Require SOC 2 / ISO 27001 verification for vendors handling tenant data. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| No security review is requested | `dataAccess` is not true. | Start the run with `dataAccess` set to true. |
| A branch step fails with `condition_unevaluatable` | A value used in the condition is a string that starts with `subject.`, `resource.`, `resource_new.` or `environment.`. | Start the run with a value that does not start with those prefixes. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The workflow, once you activate it, writes to the project collection named above, and approvals are recorded by the workflow engine. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
