## 🍽️ AI-Powered Restaurant Ordering Chatbot Automation ##
An AI-powered restaurant ordering chatbot built using n8n, Google Gemini, and Google Sheets to automate customer conversations, food inventory enquiries, FAQs, and order recording.

📌 Project Overview
This project uses an AI Agent to handle restaurant-related customer queries and assist with food ordering. It connects Google Sheets as a data source for inventory, FAQs, and order management.

The workflow uses conversational memory to maintain context during customer interactions.

## ✨ Features ##
AI-Powered Conversations: Uses Google Gemini to understand and respond to customer messages.

Inventory Lookup: Retrieves food availability and stock information from Google Sheets.

FAQ Assistance: Answers common restaurant questions using stored FAQ data.

Order Management: Records customer names, food items, quantities, and order dates in Google Sheets.

Conversational Memory: Uses Simple Memory to maintain conversation context.

Automated Workflow: Connects all operations through n8n.

## 🔄 Workflow Architecture ##
Customer Message
       |
       v
   AI Agent
       |
       +---- Google Gemini Chat Model
       |
       +---- Simple Memory
       |
       +---- Get Inventory (Google Sheets)
       |
       +---- Get FAQ (Google Sheets)
       |
       +---- Post Orders (Google Sheets)
       
## 🛠️ Technologies Used ##
n8n – Workflow Automation

Google Gemini – AI Language Model

AI Agent – Conversational processing

Simple Memory – Conversation context

Google Sheets – Inventory, FAQ, and order storage

## 📂 Repository Structure ##
AI-Restaurant-Ordering-Chatbot-n8n/
│
├── restaurant_chatbot_github_safe.json
└── README.md

## ⚙️ Setup Instructions ##
Install or open an n8n instance.

Download the workflow JSON from this repository.

Import the JSON workflow into n8n.

Configure your Google Gemini credentials.

Connect your Google Sheets account.

Select or configure the required spreadsheet and sheets:

Inventory

FAQ

Orders

Test the workflow using sample customer messages.

Note: Credentials and private spreadsheet identifiers are not included in the exported workflow. Configure your own credentials and spreadsheet details after importing.

## 📌 Project Status

The core n8n chatbot workflow was developed with Google Gemini, Simple Memory, and Google Sheets integrations.

WhatsApp Business API integration was explored but is not fully implemented.

## 🚀 Future Enhancements

Complete WhatsApp Business API integration.

Add automated order confirmation notifications.

Implement order cancellation and tracking.

Deploy the chatbot for real-world restaurant use.

### 👩‍💻 Author

Sharvari Muley

B.Tech Computer Science Engineering

GitHub: SharvariMuley06
