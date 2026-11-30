# 🍽️ Restaurant Daily Sales Intelligence & Reporting Automation

<p align="center">
  <strong>AI-powered restaurant sales analysis, automated reporting, and workflow monitoring using n8n.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Automation-n8n-orange?style=flat-square&logo=n8n" />
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini" />
  <img src="https://img.shields.io/badge/Data-Google%20Sheets-34A853?style=flat-square&logo=googlesheets" />
  <img src="https://img.shields.io/badge/Reports-PDF-red?style=flat-square&logo=adobeacrobatreader" />
  <img src="https://img.shields.io/badge/Notifications-Telegram-26A5E4?style=flat-square&logo=telegram" />
</p>

---

## 📌 Overview

**Restaurant Daily Sales Intelligence & Reporting Automation** is an n8n-based automation project designed to streamline restaurant sales analysis, business reporting, and workflow reliability monitoring.

It retrieves sales records from Google Sheets, calculates key business metrics, compares performance against the same weekday of the previous week, and uses Google Gemini AI to generate actionable management insights.

The automation generates a PDF sales report, delivers it through Telegram, and updates a Google Sheets KPI dashboard.

It also incorporates AI-assisted error monitoring to analyse failed workflow executions, identify probable root causes, recommend corrective actions, maintain incident records, and send structured HTML incident reports through Gmail.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📊 Automated Data Retrieval | Fetches yesterday's sales and the corresponding day from the previous week. |
| 💰 Revenue Calculation | Calculates total daily revenue using quantity and unit price. |
| 📦 Quantity Analysis | Calculates the total quantity of items sold. |
| 🏆 Top-Selling Products | Identifies the three best-selling items by quantity. |
| 📈 Weekly Comparison | Calculates revenue changes compared with the same weekday last week. |
| 🤖 AI Sales Analysis | Uses Google Gemini to generate summaries and management recommendations. |
| 🚨 Performance Monitoring | Identifies revenue changes and sales performance indicators. |
| 📄 PDF Report Generation | Creates a formatted daily sales report for management. |
| 📲 Telegram Delivery | Automatically sends the generated PDF report through Telegram. |
| 📋 KPI Tracking | Appends daily performance metrics to Google Sheets. |
| 🛠️ AI Error Diagnosis | Analyses failed executions and identifies probable root causes. |
| 📑 Incident Logging | Records technical evidence, AI analysis, and incident status in Google Sheets. |
| 📧 Email Notifications | Sends structured HTML incident reports through Gmail. |

## 🏗️ Workflow Architecture

### Restaurant Intelligence & Automation Workflow

The n8n workflow brings together the daily sales reporting and AI-assisted error-monitoring processes.

**Daily Sales Intelligence**
- Retrieves and processes sales data.
- Calculates business KPIs and weekly performance.
- Generates AI-powered management insights.
- Creates and delivers PDF reports through Telegram.
- Updates daily KPI records in Google Sheets.

**AI Error Monitoring**
- Captures failed workflow executions.
- Analyses execution details using Google Gemini.
- Classifies incidents by severity.
- Generates recommended corrective and preventive actions.
- Records incidents and AI analysis in Google Sheets.
- Sends HTML incident reports through Gmail.

<p align="center">
  <img src="screenshots/workflow-overview.png" alt="Complete n8n Workflow Architecture" width="100%" />
</p>

## 🧮 Metrics & Analysis

The sales automation calculates and tracks:

- Total daily revenue
- Total sales records
- Total quantity sold
- Top three best-selling products
- Previous week's revenue
- Revenue percentage change
- Weekly performance status

These metrics provide a structured overview of daily restaurant performance and help management compare sales against the corresponding weekday of the previous week.

## 🚨 AI Error Monitoring & Incident Management

The error-monitoring process uses n8n's Error Trigger and Google Gemini to investigate failed executions and generate structured incident reports.

### Incident Analysis

| Diagnostic Area | Information Analysed |
|---|---|
| Failed Workflow | Workflow name and ID |
| Failed Node | Node responsible for the failure |
| Technical Evidence | Execution details, error messages, and stack traces |
| Root Cause | Probable reason for the failure |
| Severity | Critical, High, Medium, or Low |
| Confidence | AI-assigned confidence score |
| Corrective Actions | Recommended troubleshooting steps |
| Prevention | Recommendations to reduce future failures |

### Google Sheets — Error Incident Log

The incident log maintains a structured record of workflow failures, AI diagnosis, email notifications, and resolution tracking.

| Category | Logged Fields |
|---|---|
| Incident Details | Timestamp, Workflow Name, Workflow ID, Execution ID, Execution Mode, Execution URL, Failed Node |
| Technical Evidence | Error Message, Stack Trace |
| AI Diagnosis | Severity, Failure Category, Incident Summary, Root Cause, Confidence Score |
| Recommendations | Recommended Actions, Preventive Recommendations |
| Review Tracking | Human Review Required, Missing Information |
| Email Tracking | Gmail Status, Email Recipient |
| Resolution Tracking | Resolution Status |

The incident log provides a centralized record for reviewing failures, tracking corrective actions, and monitoring incident resolution.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation and orchestration |
| **Google Gemini** | AI-powered sales analysis and error diagnosis |
| **Google Sheets** | Sales data, KPI storage, and incident logging |
| **Telegram Bot API** | Automated PDF report delivery |
| **JavaScript** | Data processing, calculations, and PDF generation |
| **Gmail** | Automated HTML incident notifications |
| **PDF** | Daily management report format |

## 📁 Repository Structure

```text
Restaurant-Daily-Sales-Intelligence/
│
├── workflows/
│   └── Restaurant Daily Sales Intelligence & Reporting Automation 💻.json
│
├── screenshots/
│   └── workflow-overview.png
│
├── sample-data-&-reports/
│   ├── restaurant_sales_sample_data.xlsx
│   └── sample-daily-sales-report.pdf.pdf
│
└── README.md
```

## 📄 Sample Files

Explore the sample files included in the repository:

| File | Description |
|---|---|
| [Restaurant Sales Sample Data](sample-data-%26-reports/restaurant_sales_sample_data.xlsx) | Excel dataset used for sales analysis and KPI calculations. |
| [Sample Daily Sales Report](sample-data-%26-reports/sample-daily-sales-report.pdf.pdf) | Generated PDF report containing sales performance and AI-powered insights. |

## ⚙️ Setup & Installation

### Prerequisites

Before importing the workflow, make sure you have:

- An active n8n instance (self-hosted or cloud).
- A Google account with access to Google Sheets.
- A Google Gemini API key.
- A Telegram bot created through BotFather.
- A Gmail account with OAuth access configured in n8n.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/AllenGit05/Restaurant-Daily-Sales-Intelligence.git

cd Restaurant-Daily-Sales-Intelligence
```

### Step 2 — Import the Workflow

1. Open your n8n instance.
2. Navigate to **Workflows**.
3. Select **Import from File**.
4. Choose the workflow JSON file from the `workflows` folder.
5. Save the imported workflow.

### Step 3 — Configure Credentials

Reconnect the required credentials inside n8n:

- Google Sheets OAuth2
- Google Gemini API
- Telegram API
- Gmail OAuth2

Configure the credentials in your own n8n instance before executing the automation.

### Step 4 — Configure Google Sheets

Prepare **one Google Sheets spreadsheet** containing the following three worksheets:

**1. Sales Data**

Source data used for daily sales calculations and analysis.

| Date | Item | Category | Quantity | Price |
|---|---|---|---:|---:|
| 2026-11-01 | Burger | Main Course | 2 | 150 |
| 2026-11-01 | Coffee | Beverage | 1 | 80 |

**2. Daily KPIs**

Stores calculated daily sales metrics and weekly performance comparisons.

Use the column names expected by the workflow:

- Report Date
- Total Revenue (₹)
- Total Orders / Records
- Total Quantity Sold
- Top Item
- Top Item Quantity
- Revenue Change vs Same Day Last Week (%)
- Previous Week Revenue (₹)
- Performance

**3. Error Log**

Stores workflow execution failures, AI-generated diagnoses, recommended actions, email tracking, and incident details.

The Error Log worksheet contains fields covering:

- Timestamp, Workflow Name, Workflow ID and Execution ID
- Execution Mode, Execution URL and Failed Node
- Error Message and Stack Trace
- Resolution Status and Email Recipient
- Severity and Failure Category
- Incident Summary and Root Cause
- Confidence Score and Recommended Actions
- Preventive Recommendations
- Human Review Required and Missing Information
- Gmail Status

All three worksheets are maintained within the same Google Sheets spreadsheet and accessed by the corresponding n8n nodes.

Ensure the worksheet names, column names, and spreadsheet mappings match the workflow configuration.

### Step 5 — Configure Telegram & Gmail

**Telegram**
- Create a Telegram bot using BotFather.
- Connect its API credentials in n8n.
- Configure the destination chat ID.
- Ensure the bot has permission to send messages to the destination.

**Gmail**
- Configure Gmail OAuth2 credentials.
- Set the incident notification recipient.
- Verify that the account can send HTML email messages.

### Step 6 — Test the Automation

1. Execute the daily sales workflow manually.
2. Verify that sales records are retrieved correctly.
3. Check the calculated business metrics.
4. Verify the AI-generated sales analysis.
5. Confirm that the PDF arrives through Telegram.
6. Check that the Daily KPIs sheet receives a new row.
7. Test error detection using a failed workflow execution.
8. Verify incident logging, AI diagnosis, and Gmail notifications.

### Step 7 — Activate Automation

Once configuration and testing are complete, activate the scheduled automation.

The daily sales reporting process is configured to run at **11:06 AM**, based on the timezone configured in the n8n instance.

## 🔐 Security Considerations

Before publishing or sharing this repository:

- Remove API keys and access tokens.
- Never publish Telegram bot tokens.
- Remove private chat IDs and email addresses.
- Replace embedded spreadsheet identifiers with your own configuration.
- Review exported workflow JSON for sensitive configuration.
- Do not commit `.env` files or credentials.
- Use n8n's credential manager for authentication.
- Restrict access to sales data and incident reports.

**Important:** Always review and sanitize exported n8n workflow JSON files before making the repository public.

## 🚀 Future Improvements

Potential enhancements include:

- Interactive sales dashboards.
- Monthly and weekly performance reports.
- Inventory and stock-level monitoring.
- Profit margin and cost analysis.
- Automated low-stock alerts.
- Multi-branch restaurant reporting.
- WhatsApp report delivery.
- Historical sales trend analysis.

## 👨‍💻 Author

<p align="center">
  <strong>Allen Aji</strong>
  <br/>
  <sub>Interested in workflow automation, AI agents, business intelligence, and practical AI-powered business solutions.</sub>
</p>

<p align="center">
  <a href="https://github.com/AllenGit05">GitHub</a>
  &nbsp; • &nbsp;
  <a href="https://linkedin.com/in/allensamaji">LinkedIn</a>
</p>

---

<p align="center">
  <strong>Built with n8n + Google Gemini + Google Sheets</strong>
  <br/>
  <sub>Turning restaurant sales data into actionable business insights.</sub>
</p>
