![Nuera Network · Python, web development and applied AI](assets/header.svg)

I build web apps with Python and experiment with AI assistants. My favourite part is the handoff between a model and the code that checks its answer.

[Explore the labs](#explore-the-labs) · [Try a debugging question](#try-a-debugging-question) · [Skills and interests](#skills-and-interests)

## Explore the labs

Three ways to work through my [LLM engineering exercises](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065). Each lab includes examples and tests.

| Start with a question | Open the code |
| --- | --- |
| How do I turn a customer review into a useful label? | [01 · Prompt design](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/tree/main/Lab%203) |
| How do I pass structured data between model calls? | [02 · Validated workflows](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/tree/main/Lab%205) |
| How does a model use a Python function to look up an order? | [03 · Tool calling](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/tree/main/Lab%206) |

## Try a debugging question

A customer asks **“Where’s my order?”** The assistant replies **“It shipped yesterday.”** The order lookup timed out. What would you change?

<details>
<summary><strong>A.</strong> Ask the model to sound less certain</summary>

That changes the wording. The assistant still has no shipping record. What should happen when a lookup fails?

</details>

<details>
<summary><strong>B.</strong> Check the tool result before generating a status</summary>

That’s the approach I’d take. Handle timeouts separately, tell the customer the status is unavailable, and offer to retry. I’d add a test that simulates a timeout and checks that no delivery date appears.

[Explore the order lookup exercise](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise1_order_lookup.py)

</details>

## Skills and interests

<details open>
<summary><strong>Applied AI</strong> · Python, LangChain, Groq, Pydantic</summary>

I work with prompt templates, structured outputs and tool calls. I’m interested in testing how assistants handle incomplete or conflicting information.

</details>

<details>
<summary><strong>Web development</strong> · Django, JavaScript, HTML, CSS, SQL</summary>

I like building searchable catalogues, interactive maps and dashboards where buyers and administrators have different permissions.

</details>

<details>
<summary><strong>Testing and automation</strong> · Git, GitHub Actions, Python tests</summary>

I’m interested in reproducible setup, regression tests and checks that catch mistakes before a change reaches users.

[Browse the tool-calling tests](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/tests/test_lab6.py)

</details>
