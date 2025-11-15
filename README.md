# Email-Dispatcher

**Mini Mailchimp-like Email Campaign Tool in Golang**

## Project Description

Email-Dispatcher is a minimal and easily deployable tool for sending bulk email campaigns, designed especially for student lists and in-house communications. It is built with Golang and demonstrates how to efficiently send multiple emails concurrently using Go’s powerful concurrency features.

Commercial email sending platforms can be costly, particularly for large lists. Email-Dispatcher is a cost-effective MVP for in-house campaigns, educational demos, or small teams seeking a practical bulk mailing solution.

---

## Key Features

- **CSV-based Recipient List:** Import recipients (name, email) via a simple CSV file.
- **Producer-Consumer Pattern:** 
  - Producer reads the CSV and queues email tasks to a Go channel.
  - Multiple consumers (workers) process the channel and send emails in parallel.
- **Concurrency with Channels:** 
  - Unbuffered channels ensure correct synchronization and distribution.
- **SMTP Integration via MailPit:** 
  - Uses MailPit (in Docker) for local SMTP testing; can be switched to real SMTP services like SendGrid, Gmail, Resend.
- **HTML Email Templating:** Send personalized HTML emails with dynamic name/email insertion.
- **Robust Error Handling:** Goroutines, WaitGroups for synchronization, and defer for clean error handling and cleanup.
- **Live Demo:** Terminal output, MailPit web UI, and demonstration of sending 25+ emails concurrently, showing non-deterministic order.
- **Discussion of Deployment:** Guidance for using production SMTP services.

---

## Architecture Overview

1. **CSV File:**  
   - Store recipient data.
2. **Producer-Consumer Model:**  
   - Producer reads contacts, pushes tasks to a channel.
   - ~5 workers (consumers) concurrently process and send emails.
3. **Channels & Concurrency:**  
   - Uses unbuffered channels to coordinate data flow.
   - WaitGroups ensure all emails are sent before shutdown.
4. **SMTP Integration:**  
   - MailPit SMTP for local tests; easily switch to other providers for production.
   
---

## Demo

- Import your CSV (`emails.csv`) and template (`email.tmpl`).
- Start MailPit Docker container locally.
- Run the Go app—emails are sent concurrently by multiple workers.
- Watch live activity in MailPit web UI.
- Understand concurrency, email sending, and real-world MVP patterns.

---

## Further Improvements

- Move contacts to a database.
- Add segmentation, support multiple campaigns.
- Enhance error handling (dead letter queues).
- Advanced, styled email templates.
- Schedule emails for future delivery.
- Add a frontend UI.

---

## Setup & Usage

1. Clone the repo and install dependencies with Go modules.
2. Prepare your recipient CSV and HTML email template.
3. Start MailPit locally using Docker.
4. Configure SMTP settings as needed.
5. Run the dispatcher and monitor emails sent.
6. Switch to a live SMTP server for real deployment.

---


