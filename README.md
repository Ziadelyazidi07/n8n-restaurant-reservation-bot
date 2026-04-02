 🍽️ Restaurant Reservation Bot (n8n)

 📌 Description

This project is an automated restaurant reservation system built with n8n.
It captures reservation requests via webhook, stores them in Google Sheets, checks availability, and sends notifications via email and Telegram.

 ⚙️ Technologies Used

* n8n (workflow automation)
* Webhook (reservation input)
* Google Sheets
* Gmail API
* Telegram Bot

 🔄 Workflow Steps

1. Webhook → receives reservation request
2. Edit Fields → processes reservation data
3. Append Row → stores reservation in Google Sheets
4. Get Rows → checks existing reservations
5. IF Node → verifies availability
6. Actions:

   * Send confirmation email
   * Send Telegram notification
   * Send rejection message if not available

 📸 Workflow Screenshot

![Workflow](workflow.png)

 🛠️ How to Use

1. Import `workflow.json` into n8n
2. Configure webhook endpoint
3. Connect Google Sheets
4. Set up Gmail account
5. Configure Telegram bot
6. Activate the workflow

 🎯 Use Case

Automate restaurant reservation management with real-time validation and notifications.

 👨‍💻 Author

Ziad El Yazidi
