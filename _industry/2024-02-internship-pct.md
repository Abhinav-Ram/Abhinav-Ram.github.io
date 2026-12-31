---
title: "Software Development Engineer"
collection: industry
organisation: "Purple Cube Technologies"
location: "Chennai, India"
# designation: "SDE Intern"
type: "Internship"
start_date: "02/2024"
end_date: "05/2024"
---

## Overview
As a Software Development Engineer Intern at [Purple Cube Technologies](https://purplecubetech.com/), I built a CRM web application with connected modules for leads, customers and vendors, quotations, expenses, and projects. Quotations were versioned and compared buying and selling prices, so each lead showed its estimated net profit after expenses. To power these modules, I designed a relational data model that used foreign keys to link every quotation, expense record, and project to its lead, while details such as quotation line items were stored in a more flexible format. I also implemented lead import from Excel using a downloadable template with dropdowns and validation, filtered lead exports to Excel, and a lead status chart on the dashboard. This gave the business one structured place to manage work from the first enquiry to the project, reducing the need for manual, scattered records.

That was the 2024 internship story, and the software had been dormant since. In 2026, I continued building on it, now that the company had an actual reason to deploy it on their server. I added many updates, intended to make it not just more feature-rich, but also more secure, with automated process monitoring and a better overall user experience. For example, I added options for uploading purchase orders and recording the details around them, tracking the materials purchased for each order, tracking project completion and budget plans, and generating reports on leads, purchase orders, and projects, along with a completion report for the customer to sign. The status of an order now moves automatically with each step of its lifecycle. Access control is more granular, with separate permissions for admin, sales, and technical staff, and for project managers. Security is better handled, with CSRF protection, limits on login attempts, secrets kept in environment settings, and the quotation and expense forms converted from GET to POST. I also moved crucial calculations, such as quotation and expense totals, to the server to ensure that information is stored reliably.

The application is built with Flask and SQLAlchemy on a PostgreSQL database, using JSONB for the flexible details. The interface uses Tailwind CSS and JavaScript, pandas and XlsxWriter handle the Excel files, and the charts were drawn with Matplotlib in 2024 and now use Plotly. The 2026 version also runs on Docker. I was given the opportunity to rekindle this project and implement the full-fledged CRM by [Priyadarshini Ramalingam](https://www.linkedin.com/in/priyadarshini-ramalingam-7329b9101/) and team from Purple Cube Technologies, and I would like to thank them for the same.

## Skills & Technologies
CRM Development • Relational Database Design • Data Modeling • Flask • PostgreSQL • SQLAlchemy • Docker • Role-Based Access Control • Report Generation • Business Process Optimization