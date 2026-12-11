# AI E-Commerce Support & Order Assistant Workflow

An open-source automation workflow template designed to help small businesses and developers build an AI-powered customer support agent capable of answering product inquiries, checking stock availability, and calculating shipping costs automatically.

## Features
- **Automated Customer Inquiry Handling:** Parses user questions and provides accurate responses based on product catalog data.
- **Inventory & Stock Tracking:** Connects directly with spreadsheet/database rows to check real-time item availability.
- **Dynamic Shipping Calculator:** Automatically estimates delivery fees based on customer location and order weight/size.
- **Modular Prompt Architecture:** Clean, customizable system prompts for easy adaptation to different store niches.

## Project Structure
- `prompts/system_prompt.md` — Core instructions and guardrails for the AI support agent.
- `schemas/inventory_schema.json` — Standard JSON structure for product catalog and shipping rates.
- `examples/sample_queries.md` — Example customer conversations and expected agent outputs.

## Getting Started
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/ai-ecommerce-support-workflow.git](https://github.com/YOUR_USERNAME/ai-ecommerce-support-workflow.git)
