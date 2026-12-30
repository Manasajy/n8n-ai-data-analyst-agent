# AI Data Analyst Agent (n8n)

A no-code AI agent built in n8n that answers business questions about sales data stored in Google Sheets, through a chat interface.

## What it does
You type a question in a chat window, for example "Which order has the highest sales, and who ordered it?". The agent reads the sales data from a Google Sheet, works out the answer, and replies with the numbers and the columns it used. It can also send a sales summary by email through a Gmail tool.

## Workflow components
| Component | Purpose |
|---|---|
| **When chat message received** (Chat Trigger) | Starts the workflow when a user sends a chat message |
| **AI Agent** | Decides which tool to use and writes the answer |
| **Groq Chat Model** | The language model (LLM) that powers the agent, accessed through Groq's free API |
| **Simple Memory** | Remembers the last 10 messages so follow-up questions like "these orders" work |
| **Google Sheets tool** (Get row(s)) | Lets the agent read the sales data |
| **Gmail tool** (Send a message) | Lets the agent send an email summary |

## System prompt (summary)
The agent is told to:
- act as a data analyst and answer using the Google Sheet only
- read the sheet before answering and never guess numbers
- show exact numbers and name the columns used
- say so when the data cannot answer a question
- write email reports in a fixed format (subject, key numbers, insights, recommendation)

## Data
Google Sheet based on the public Sales_Data_Sample dataset (orders with columns such as ORDERNUMBER, QUANTITYORDERED, PRICEEACH, SALES, ORDERDATE, STATUS, PRODUCTLINE, CUSTOMERNAME, CITY, COUNTRY, DEALSIZE).

For testing, the sheet was reduced to a small sample (6 rows) because the agent could not process a large sheet in one go.

## Example questions tested
| Question | Agent answer |
|---|---|
| Which order has the highest sales, and who ordered it? | Order 10159, sales $5,205.27, Corporate Gift Ideas Co. (columns used: ORDERNUMBER, SALES, CUSTOMERNAME) |
| What are the total sales of these orders? | $21,952.97 (column used: SALES) |
| Which city is each customer in? | Table of customer names and cities, for example Land of Toys Inc. in NYC and Reims Collectables in Reims |
| Email me a sales summary report | Agent used the Gmail tool and replied "Email sent successfully." (the Gmail node ran with a green tick in n8n) |

The answers matched the 6-row test sample.

## Screenshots
The screenshots in this repository show:
- the full workflow in n8n (workflow architecture)
- the AI Agent node with the system message and the email output
- the chat answers for highest-sales order, customer cities and total sales
- the email-sent reply in the chat

## Limitations
- Tested on a small sample (6 rows). On the full sheet, the agent read only the first rows, so totals and "highest" answers would be wrong without extra setup.
- The language model calculates answers from the text it receives, so it can make mistakes on larger data. Sums and rankings are safer when calculated by the sheet or a code step.
- Built on n8n Cloud's free trial, so the workflow is no longer live.

## Possible improvements
- Turn on **Return All** in the Google Sheets node, and calculate totals in the sheet (pivot table) or in an n8n Code node, so the model only explains the results
- Add a scheduled weekly email report
- Check the agent's answers against the sheet automatically

## Tools
n8n, Groq (LLM API), Google Sheets, Gmail

## Author
Manasa J Y
