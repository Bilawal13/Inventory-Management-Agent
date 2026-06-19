# AI-Powered Inventory Management Agent (n8n + Baserow)

## Overview

This project is an AI-powered Inventory Management Assistant built using n8n, OpenRouter AI, and Baserow.

The workflow allows users to interact with inventory data using natural language. Instead of manually updating inventory records, users can simply chat with the AI agent and request inventory changes such as updating prices, renaming products, modifying categories, or retrieving inventory information.

The AI Agent intelligently determines when to access the inventory database and performs the requested operation automatically.

---

## Features

### Inventory Retrieval

* View inventory items
* Retrieve product details
* Check pricing information
* Query product categories
* Search inventory records

### Inventory Updates

* Update product prices
* Rename inventory items
* Modify product categories
* Edit inventory notes
* Update product status

### AI-Powered Interaction

* Natural language commands
* Context-aware conversations
* Memory-enabled interactions
* Intelligent tool selection
* Database integration through Baserow

---

## Workflow Architecture

```text
When Chat Message Received
            │
            ▼
       AI Agent
      /        \
     /          \
    ▼            ▼
Simple Memory   Baserow Tools
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
Get Inventory Data      Update Inventory Data
```

---

## Workflow Components

### 1. Chat Trigger

Receives user messages and starts the workflow.

Example Requests:

```text
What is the price of cover?
```

```text
Update cover price to 25 dollars.
```

```text
Rename headphones to wireless headphones.
```

```text
Show all inventory items.
```

---

### 2. AI Agent

Acts as the central controller of the workflow.

Responsibilities:

* Understand user intent
* Determine whether data should be retrieved or updated
* Select the correct Baserow tool
* Generate human-readable responses
* Maintain conversation context

---

### 3. OpenRouter Chat Model

Provides the Large Language Model (LLM) used by the AI Agent.

Supported Models:

* DeepSeek
* Qwen
* Llama
* Mistral
* OpenAI-Compatible Models

Benefits:

* Cost-effective
* Flexible model selection
* Easy scaling

---

### 4. Simple Memory

Maintains conversation context across interactions.

Examples:

```text
User: What is the price of cover?

AI: The price is $19.99.

User: Update it to $25.
```

The agent understands that "it" refers to the previously discussed item.

---

### 5. Baserow Inventory Database

Stores inventory records.

Example Table Structure:

| ID | Accessories | Category  | Price  | Notes | Active |
| -- | ----------- | --------- | ------ | ----- | ------ |
| 1  | cover       | Phone     | $19.99 | empty | false  |
| 2  | headphones  | Wearables | $20.99 | empty | false  |

---

## Database Operations

### Read Inventory Data

The AI Agent uses:

```text
Get Many Rows in Baserow
```

Examples:

```text
Show all products.
```

```text
What is the price of headphones?
```

```text
List all phone accessories.
```

---

### Update Inventory Data

The AI Agent uses:

```text
Update a Row in Baserow
```

Examples:

```text
Update cover price to $25.
```

```text
Rename cover to iPhone 16 Cover.
```

```text
Change headphones category to Audio.
```

---

## Example Conversations

### Product Price Lookup

User:

```text
What is the price of cover?
```

AI:

```text
The price of cover is $19.99.
```

---

### Product Rename

User:

```text
Rename cover to iPhone 16 Cover.
```

AI:

```text
The product has been successfully renamed to iPhone 16 Cover.
```

---

### Price Update

User:

```text
Update headphones price to $29.99.
```

AI:

```text
The price of headphones has been updated to $29.99.
```

---

## Technologies Used

### Automation Platform

* n8n

### AI

* OpenRouter
* Large Language Models (LLMs)

### Database

* Baserow

### Memory

* n8n Simple Memory

---

## Installation

### Step 1: Import Workflow

Import the workflow JSON into n8n.

### Step 2: Configure OpenRouter

Create an account:

https://openrouter.ai

Add your API key to the OpenRouter Chat Model node.

### Step 3: Configure Baserow

Create a Baserow database and inventory table.

Connect Baserow credentials inside n8n.

### Step 4: Configure Memory

Attach Simple Memory to the AI Agent.

### Step 5: Activate Workflow

Enable the workflow and begin chatting with the inventory assistant.

---

## Future Improvements

* Inventory quantity tracking
* Low stock alerts
* Sales analytics
* Product image support
* Multi-user inventory management
* Order management integration
* Email notifications
* WhatsApp integration
* Voice commands
* Role-based access control

---

## Use Cases

### E-Commerce Stores

* Product management
* Inventory updates
* Price management

### Small Businesses

* Stock tracking
* Product administration

### Warehouses

* Inventory control
* Product lookup

### Startups

* AI-powered inventory assistants
* Internal operations automation

---

## Author

**Bilawal Feroze**


AI Automation • Inventory Systems • Workflow Engineering
