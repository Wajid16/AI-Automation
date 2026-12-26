<div align="center">

# ⚡ AI Automation

**Ready-to-import n8n automations that take repetitive work off a business's plate.**
Each folder is one automation, with its workflow, prompt, diagram and setup guide.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=for-the-badge&logo=shopify&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

</div>

---

## Automations

| Automation | What it does | Built with |
|---|---|---|
| [Shopify order-status (WISMO) agent](Customer-Support/shopify-wismo-agent/) | Reads "where is my order?" emails, finds the order in Shopify by order number or email, and replies with the real status. If details are missing, it asks for them instead of guessing | n8n AI Agent, Gemini, Gmail, Shopify |
| [Shopify returns and exchanges agent](Customer-Support/shopify-returns-agent/) | Reads return request emails, checks the order and the return window against the store's policy, replies to the customer, and passes unusual cases to a person | n8n AI Agent, Gemini, Gmail, Shopify API |

## How they work

```mermaid
flowchart LR
    E[Customer email] --> T[Gmail trigger]
    T --> A[AI agent<br/>Gemini]
    A -->|tool| S[Shopify<br/>order lookup]
    A --> P{Enough info?<br/>Policy allows?}
    P -->|yes| R[Reply with real<br/>order details]
    P -->|no| Q[Ask for missing info<br/>or hand to a person]
```

Both agents only answer from real Shopify data, so they never invent an order status.

## Repository layout

```
AI-Automation/
└── Customer-Support/
    ├── shopify-wismo-agent/      # order-status email agent
    └── shopify-returns-agent/    # returns and exchanges email agent
```

New automations go in a folder for their area, such as `Sales/` or `Operations/`, with the same parts: workflow, prompt, diagram and setup guide.

## Use one

1. Open the automation's folder and read its setup guide.
2. In n8n, import the workflow JSON file.
3. Connect Gmail, Shopify and Gemini credentials.
4. Send a test email from the examples and check the reply.

## Author

Built by **Wajid Javed**, AI Automation Engineer in Lahore. [LinkedIn](https://www.linkedin.com/in/wajid-javed160/) · [Portfolio](https://wajid-javed-portfolio.vercel.app/) · [YouTube](https://youtube.com/@PhotiqAI)

Want an automation like these for your business? Reach out on LinkedIn.

## License

MIT, see [LICENSE](LICENSE).
