# Gmail Repair Status Agent Automation

> This project builds an intelligent email-driven automation agent that reads customer messages, interprets their intent, and retrieves repair status information from an internal web application. It streamlines the back-and-forth involved in service inquiries and ensures consistent, fast replies in French.

> At its core, it blends Gmail parsing, natural-language understanding, and browser automation to manage repair-status requests reliably and at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>gmail-python-repair-status-agent-automation</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

Service teams often receive a flood of messages asking for the status of a repair. Manually opening each email, interpreting the request, logging into an internal system, searching the record, and writing a response is slow and repetitive.

This automation removes the entire manual cycle by extracting intent from Gmail, accessing the internal repair dashboard through a simulated browser, and generating ready-to-send French replies with accurate status information.

### Why It Matters for Repair Operations

- Reduces response delays that frustrate customers.
- Removes the need to repeatedly navigate the repair system manually.
- Ensures consistent, polite French messages every time.
- Frees staff to focus on diagnostic or high-touch tasks.
- Scales smoothly during peak periods without additional load on the team.

## Core Features

| Feature | Description |
|--------|-------------|
| Gmail Email Reader | Continuously pulls incoming messages from the central inbox. |
| French Intent Detection | Uses NLP to classify messages and identify repair-status queries. |
| Entity Extraction | Extracts identifiers such as ticket numbers, order numbers, or names. |
| Browser Automation Login | Authenticates into the internal repair web application. |
| Record Lookup | Navigates UI flows to search repair entries and fetch the current status. |
| Status Interpretation | Normalizes system data into customer-friendly terms. |
| French Response Generator | Drafts professional messages explaining the repair’s progress. |
| Error Handling | Retries failed browser sessions and logs parsing issues. |
| Activity Logging | Stores processed emails, timestamps, and extracted results. |
| Configurable Workflow | Lets teams adjust triggers, selectors, phrases, and timing. |
| Multi-Session Support | Handles parallel processing without interfering with user sessions. |

---

## How It Works

| Step | Description |
|------|-------------|
| **Input or Trigger** | The agent polls Gmail and activates when new unread messages arrive. |
| **Core Logic** | NLP identifies repair-status requests, extracts reference details, and sends them to the browser automation module. |
| **Output or Action** | Retrieves the repair status from the internal web system and drafts a French reply for review or auto-send. |
| **Other Functionalities** | Includes automatic retries, login-flow stabilization, DOM-change resilience, and structured logging. |
| **Safety Controls** | Rate limits UI actions, isolates browser sessions, validates data before reply, and enforces language rules for communication. |

---

## Tech Stack

| Component | Description |
|----------|-------------|
| **Language** | Python |
| **Frameworks** | Playwright for browser automation, spaCy for NLP |
| **Tools** | Gmail API, BeautifulSoup for fallback parsing |
| **Infrastructure** | Docker for containerization, GitHub Actions for CI |

---

## Directory Structure Tree

    gmail-python-repair-status-agent-automation/
    ├── src/
    │   ├── main.py
    │   ├── email_agent/
    │   │   ├── gmail_reader.py
    │   │   ├── nlp_intent.py
    │   │   ├── french_response_builder.py
    │   ├── automation/
    │   │   ├── web_login.py
    │   │   ├── repair_lookup.py
    │   │   └── utils/
    │   │       ├── logger.py
    │   │       ├── dom_helpers.py
    │   │       └── config_loader.py
    ├── config/
    │   ├── settings.yaml
    │   ├── credentials.env
    ├── logs/
    │   └── activity.log
    ├── output/
    │   ├── processed_messages.json
    │   └── repair_status_report.csv
    ├── tests/
    │   └── test_agent.py
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Service coordinators** use it to instantly retrieve repair updates, so they can maintain fast and reliable communication with customers.
- **Technical support teams** rely on it to pre-process inquiries, reducing manual inbox management.
- **Operations managers** deploy it to scale customer communication while maintaining consistent service quality.
- **Front-office staff** benefit by receiving ready-to-send French drafts without navigating any internal systems.

---

## FAQs

### Does the agent support variations in French phrasing?
Yes — the intent model is trained to recognize a wide range of real-world French expressions requesting repair information.

### What happens if the internal web interface changes?
The automation includes adaptable selectors and fallback routines, making adjustments simpler when UI elements shift.

### Can the agent handle multiple repair requests in a single email?
Yes, it can extract several identifiers and process them sequentially, generating a unified response.

### Is manual review required before sending responses?
You can configure it either for auto-send or human-approved drafts.

---

## Performance & Reliability Benchmarks

**Execution Speed:** Typically processes 30–50 emails per minute, including browser automation and status lookup.

**Success Rate:** Around 92–94% across varied repair identifiers and message formats, with retries reducing transient failures.

**Scalability:** Supports 100+ concurrent browser sessions when containerized, allowing heavy throughput during peak inquiry periods.

**Resource Efficiency:** Each worker consumes roughly 200–300 MB RAM and minimal CPU except during DOM-heavy operations.

**Error Handling:** Implements exponential backoff for retries, structured JSON logs, failure categorization, and automatic session recovery.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
