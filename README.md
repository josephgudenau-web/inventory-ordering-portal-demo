# Multi-Location Inventory Ordering Portal

A sanitized portfolio demonstration of a spreadsheet-based inventory and ordering workflow designed for a multi-location operation.

## Project background

In my operations role, I built and maintained an internal ordering portal used by managers across eight retail locations. The system gave store managers a shared view of available processing inventory and a consistent way to request quantities. Requests were routed into a central queue for review and tracked through order history.

I wrote and maintained the Google Apps Script behind the original workflow with assistance from ChatGPT. The original system was used in a live business environment. This repository contains a separate, recreated demonstration—not a copy of the live ordering portal.

## What this demo illustrates

- A centralized inventory master with item identifiers, product descriptions, unit costs, available quantities, categories, and status.
- Eight generic location-facing ordering tabs.
- Quantity request fields and order-total calculations.
- A central order queue with review status, notes, reviewer, and completion fields.
- An order history tab for completed and reviewed requests.
- A settings page that documents the demo environment.

## Workbook

Open `Inventory_Ordering_Portal_Sanitized_Demo.xlsx` in Excel or upload it to Google Sheets to explore the sample structure.

All data in the demo is fictional. Product names, item IDs, locations, order records, dates, and prices have been replaced with sample values. API credentials, live endpoints, company identifiers, and employee/customer information are not included.

## Workflow overview

1. Inventory is maintained in the master inventory tab.
2. Each location uses its own ordering tab to review sample products and enter requested quantities.
3. Requested quantities are represented in a centralized queue.
4. A reviewer can record approval status, notes, and completion information.
5. Order outcomes are retained in the history tab.

The Excel demonstration is a sanitized workbook model. It does not connect to Dutchie or any live inventory system, and it does not reproduce the original Google Apps Script automation. The original Apps Script source was not included in the exported workbook.

## My contribution

I designed the original workbook structure and wrote the Google Apps Script used to support the ordering workflow, with ChatGPT assisting during development and troubleshooting. I was responsible for defining the operational requirements and adapting the tool to the needs of store managers and the processing team.

## Skills demonstrated

- Process improvement and workflow design
- Google Sheets and spreadsheet-based systems
- Google Apps Script development
- Multi-location inventory coordination
- Order intake and queue management
- Operational requirements gathering
- AI-assisted development and troubleshooting

## Future improvements

- Add a sanitized Apps Script implementation for the demonstration.
- Add role-based access and validation.
- Add automated inventory refresh and order notifications in a simulated environment.
- Add dashboard reporting for request volume, fulfillment status, and location activity.

## Disclaimer

This is an independent portfolio demonstration based on the general workflow of a project I worked on. It is not affiliated with or endorsed by any former or current employer or software provider. No proprietary business data or credentials are intentionally included.
