
<div align="center">

![REWEAR LAB](rewear-banner.gif)

# RE:WEAR LAB

*Turning old clothes into new opportunities.*

![HubSpot](https://img.shields.io/badge/HubSpot-CRM-B49A7D?style=flat-square&logo=hubspot)
![Excel](https://img.shields.io/badge/Excel-Analytics-292929?style=flat-square)
![Automation](https://img.shields.io/badge/Marketing-Automation-783D48?style=flat-square)

**CRM & Marketing Automation Case Study**

Personal Project · 2026 · 2 min read

</div>

---

## 01 / The Concept

RE:WEAR LAB is a fictional fashion upcycling brand that transforms old clothes into unique, personalized pieces.

My objective was to design and implement a CRM system that captures, qualifies and manages potential customers, from initial interest to a sales opportunity.

## 02 / What I Built

| Area | Implementation |
|:---|:---|
| Lead Generation | Free creative consultation form |
| CRM | Contact management and custom properties |
| Lead Scoring | Cold, Warm and Hot segmentation |
| Automation | Instant confirmation email |
| Sales | Customized sales pipeline |
| Analytics | HubSpot and Excel dashboards |

### Customer Journey & CRM Workflow

```mermaid
flowchart LR
    A[Consultation Form] --> B[HubSpot CRM]
    B --> C[Automated Email]
    C --> D[Manual Lead Qualification]
    D --> E[Sales Pipeline]
    E --> F[Analytics]

    classDef main fill:#EDE4D8,stroke:#B49A7D,color:#292929;
    classDef automation fill:#783D48,stroke:#783D48,color:#FFFFFF;

    class A,B,D,E,F main;
    class C automation;
```

## 03 / Results at a Glance

<div align="center">

| 3 | 2 | 1 | 3 |
|:---:|:---:|:---:|:---:|
| Form submissions | Unique form contacts | Tested automation | HubSpot reports |

</div>

*Results from a controlled demonstration, not a live commercial campaign.*

## 04 / Explore the Project

**Click each section to explore my implementation.**

<details>
<summary><b>01 — Marketing Strategy & Lead Generation</b></summary>

### Target audience

Fashion-conscious individuals interested in personalization, creative expression and clothing reuse.

### Acquisition strategy

Instagram before-and-after content directs potential customers towards a free creative consultation.

The consultation reduces perceived financial risk and helps build customer trust before a purchase decision.

### Lead generation form

![Lead generation form](form.png)

</details>

<details>
<summary><b>02 — CRM & Lead Scoring</b></summary>

### Customer qualification model

I designed a scoring system based on customer actions and purchase intent.

| Customer action | Score |
|:---|:---:|
| Consultation form submitted | +10 |
| Garment photo provided | +5 |
| Budget provided | +15 |
| Quote requested | +25 |

### Dynamic segmentation

| Category | Score | Next action |
|:---|:---:|:---|
| Cold | 0–10 | Educate and collect information |
| Warm | 11–35 | Follow up and evaluate |
| Hot | 36–55 | Prioritize commercial contact |

Scores and categories are updated manually. HubSpot segments update dynamically when contact categories change.

This system helps prioritize potential customers and adapt communication to their level of interest.

</details>

<details>
<summary><b>03 — Marketing Automation</b></summary>

### Tested workflow

```mermaid
flowchart TD
    A[Form Submission] --> B[Automated Confirmation Email]
    B --> C[End]

    classDef main fill:#EDE4D8,stroke:#B49A7D,color:#292929;
    classDef automation fill:#783D48,stroke:#783D48,color:#FFFFFF;

    class A,C main;
    class B automation;
```

The confirmation email requests garment photographs and personalization preferences.

**Validation:** the automated email was successfully sent and received during testing.

### Follow-up process

A manual follow-up process was designed for incomplete consultation requests:

- Wait three days.
- Check whether the required information has been received.
- Send a reminder if information is missing.
- Proceed to evaluation if information is complete.

The process is managed through CRM tasks and a reusable email template rather than an automated conditional workflow.

</details>

<details>
<summary><b>04 — Sales Pipeline</b></summary>

### Opportunity management

I configured a customized sales pipeline to track potential customers through the commercial process.

```mermaid
flowchart TD
    A[Request Received] --> B[Evaluation]
    B --> C[Quote Sent]
    C --> D[Negotiation]
    D --> E[Closed Won]
    D --> F[Closed Lost]

    classDef main fill:#EDE4D8,stroke:#B49A7D,color:#292929;
    classDef final fill:#783D48,stroke:#783D48,color:#FFFFFF;

    class A,B,C,D main;
    class E,F final;
```

### Simulated opportunity

| Metric | Value |
|:---|:---|
| Service | Denim jacket customization |
| Proposed price | 230 RON |
| Estimated materials | 40 RON |
| Estimated labor | 100 RON |
| Other estimated costs | 20 RON |
| Estimated profit | 70 RON |
| Current stage | Evaluation in progress |

![Sales pipeline](deal.png)

Financial figures are illustrative estimates, not realized revenue.

</details>

<details>
<summary><b>05 — Marketing Analytics</b></summary>

### HubSpot Dashboard

I created a dashboard to monitor email performance, contact sources and sales opportunities.

![HubSpot dashboard](hubspot.png)

### Excel Dashboard

I visualized CRM data through three reports:

- Contact Sources
- Lead Categories
- Sales Pipeline

![Excel dashboard](excel.png)

### Key findings

- Three contacts were created through forms and one through manual CRM entry, according to the account-level report.
- Two contacts were classified through the lead scoring system.
- One simulated sales opportunity reached the evaluation stage.
- The automated confirmation email was successfully tested.

These findings are based on demonstration data. They do not measure the performance of a real commercial campaign.

</details>

---

## 05 / Skills Demonstrated

![CRM](https://img.shields.io/badge/CRM_Management-EDE4D8?style=flat-square)
![Lead Generation](https://img.shields.io/badge/Lead_Generation-EDE4D8?style=flat-square)
![Lead Scoring](https://img.shields.io/badge/Lead_Scoring-EDE4D8?style=flat-square)
![Segmentation](https://img.shields.io/badge/Customer_Segmentation-EDE4D8?style=flat-square)
![Automation](https://img.shields.io/badge/Email_Automation-783D48?style=flat-square)
![Analytics](https://img.shields.io/badge/Marketing_Analytics-292929?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-292929?style=flat-square)

---

<div align="center">

**Strategy. Implementation. Analysis.**

An independent learning project built with HubSpot CRM and Microsoft Excel.

*RE:WEAR LAB · 2026*

</div>

```
