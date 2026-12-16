# Workflow templates

Three importable n8n workflows that use the **Bosco Labs** node (`n8n-nodes-boscolabs`, a
verified community node that works on n8n Cloud and self-hosted) and built-in n8n nodes (Manual
Trigger, Schedule Trigger, If, Edit Fields, Sticky Note, Google Sheets, Stop and Error). Import
one with **Workflows > Import from File**, add a **Bosco Labs API** credential
([get a key](https://boscolabs.dev/api.html?src=n8n#key)) and pick it in each Bosco Labs node. The
supplier and weekly templates write to Google Sheets and need a Google credential too. Each
workflow has a sticky note with the setup steps, the cost and what the result does not cover.

The titles and descriptions below are written for the n8n template library.

## Validate a new customer's VAT number and company before invoicing

File: `validate-vat-and-company-before-invoicing.json`

Checks a new customer's EU VAT number live in VIES, with the company name you expect, and
stops there when the number is not confirmed. For a valid number it runs a counterparty check
on the company (register status, insolvency, sanctions, and whether the VAT number belongs to
that company) and ends in one of three outcomes: OK to invoice, review before invoicing, or
do not invoice yet, and logs each decision with its reason and source link as a row in a Google Sheet. Costs $0.002 for the VAT check plus $0.05 for the company check.

## Screen a new supplier: register status, insolvency and sanctions, logged to Google Sheets

File: `screen-new-supplier.json`

Runs one counterparty check on a supplier from official registers and the OFAC, UN, UK, EU and
US export lists, then appends one dated row per supplier to a Google Sheet with one of four
outcomes: needs attention (every failed or review check with its source link), clear, pick the
right company (a name that fits several companies, with the candidates, at no cost) or check
did not run (with the error message). Costs $0.05 per supplier checked; checks without a source
for the supplier's country are reported as unverified, not as passed. Needs a Google Sheets
credential and a sheet with the column names given in the workflow's note. Give a registration
number or LEI where you can: it is matched exactly, while a name is matched to the closest company,
so check the `company` column.

## Weekly list of newly registered UK companies by SIC code

File: `weekly-new-uk-companies-by-sic-code.json`

Every Monday at 08:00 it lists the companies incorporated in the UK in the last 7 days for the
SIC codes you choose, from the Companies House register: number, name, incorporation date, SIC
codes, registered office and a link to the register page. Each company is added to or updated in
a Google Sheet, matched on the company number, so a rerun does not duplicate rows; if the lookup
fails, the run stops with the reason. Costs $0.002 per company, at most $0.40 per run (200
companies per call); for busier sectors, narrow the location or run it daily. Needs a Google
Sheets credential and a sheet with the column names given in the workflow's note.

## Notes

- The sample values are public companies (Novo Nordisk A/S; Carillion plc by its UK company
  number 03782379). Replace the
  **New Customer** / **New Supplier** node with your own trigger.
- The invoicing template ends in Edit Fields nodes and needs no other credential: connect your
  invoicing step or a team message after them. The supplier and weekly templates end in a
  Google Sheets node (pick your Google credential, spreadsheet and sheet in it); swap it for
  Slack, e-mail or a CRM if you prefer.
- These checks are a screening aid, not a compliance, credit or legal determination.
