# Webhook Lead Qualification Automation

## Purpose

This n8n workflow receives lead information through a webhook and automatically qualifies or rejects the lead based on the available budget.

## Workflow

Webhook → Format Lead Data → Check Budget → Qualified Lead / Rejected Lead

## Lead Data

The webhook receives the following fields:

- Name
- Email
- Budget
- Service

## Webhook Configuration

- HTTP Method: POST
- Path: lead-qualification
- Authentication: None
- Data Format: JSON

## Data Formatting

The webhook data is available inside the `body` object.

Expressions used:

- Name: `{{ $json.body.name }}`
- Email: `{{ $json.body.email }}`
- Budget: `{{ $json.body.budget }}`
- Service: `{{ $json.body.service }}`

## Qualification Condition

A lead is qualified when:

`Budget >= 50000`

The IF node uses **Convert types where required** because the formatted budget may be received as a string.

## Workflow Results

### True Branch

If the budget is ₹50,000 or more:

`Status: Qualified Lead`

### False Branch

If the budget is below ₹50,000:

`Status: Rejected Lead`

## Testing

The workflow was tested with two different lead records:

### Qualified Lead Test

- Name: Amina
- Budget: 75000
- Result: Qualified Lead

### Rejected Lead Test

- Name: Rahul
- Budget: 30000
- Result: Rejected Lead

## Test URL and Production URL

- Test URL works only while the webhook is listening for a test event.
- Production URL works after the workflow is published.
- The local production URL works only while the local n8n server is running.

## Tools Used

- n8n
- Webhook
- PowerShell
- JSON
- Visual Studio Code
- Git
- GitHub

## What I Learned

- How webhook-triggered automation works
- How to receive JSON data using a POST request
- How to access fields inside a nested `body` object
- How to format incoming webhook data
- How to handle string and number data types
- How to use an IF node for lead qualification
- How to test True and False branches
- Difference between Test URL and Production URL
- How to publish and monitor workflow executions