![Nuera Network · Python, web development and applied AI](assets/header.svg)

[**Selected work**](#selected-work) &nbsp; / &nbsp; [**Engineering toolkit**](#engineering-toolkit) &nbsp; / &nbsp; [**Design challenge**](#design-challenge)

I build Python web applications and AI assistants. I’m particularly interested in what happens when a tool times out, a database write is still in progress, or two users try to access the same record.

## Selected work

### [LLM engineering with Python](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065)

**22 exercises** &nbsp; · &nbsp; **3 labs** &nbsp; · &nbsp; **Offline tests**

A progression from a single prompt to an assistant that calls Python functions. Each example pairs a specific engineering question with code you can inspect.

| Focus | Example | Engineering question |
| --- | --- | --- |
| Prompt design | [Review classifier](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%203/exercise2_review_classifier.py) | How do I constrain the answer to a useful label? |
| Data validation | [Support ticket workflow](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%205/exercise1_review_to_ticket.py) | What should the next stage receive? |
| Tool calling | [Order lookup](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise1_order_lookup.py) | How does Python check and execute a model's request? |
| Async Python | [Stock tool](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise5_async_stock.py) | How can one tool support sync and async execution? |

[Run the offline tests →](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065#run-the-tests-offline) &nbsp; · &nbsp; [Explore the test cases](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/tests/test_lab6.py)

### [Text classification with PyTorch](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/RNN_LSTM.py)

A small experiment with recurrent networks. Follow a sentence from vocabulary lookup to an RNN or LSTM prediction, then compare the training results with predictions on new sentences.

## Engineering toolkit

| Area | Tools and practices |
| --- | --- |
| Backend | Python, Django, FastAPI, SQL, PostgreSQL |
| Frontend | JavaScript, TypeScript, React, Next.js |
| Applied AI | LangChain, LangGraph, Groq, Pydantic, PyTorch |
| Testing and delivery | pytest, Playwright, GitHub Actions, Docker |

**Currently exploring** how to evaluate tool calls, preserve session privacy and make database-backed workflows recoverable after interruptions.

## Design challenge

A customer asks **“Where’s my order?”** The lookup times out. The assistant replies **“It shipped yesterday.”** What would you change?

<details>
<summary><strong>A</strong> &nbsp; Ask the model to sound less certain</summary>

“Your order probably shipped yesterday” still invents a shipment. The missing piece is a confirmed result from the order service.

</details>

<details>
<summary><strong>B</strong> &nbsp; Require a successful lookup before stating a status</summary>

I’d represent a timeout separately from a missing order. When the lookup times out, the application can say “I couldn’t retrieve the order status. Please try again.” A regression test should verify that no shipping date appears in that response.

[Inspect the order tool](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise1_order_lookup.py)

</details>
