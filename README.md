![Hi, I’m Void · Nuera Network · Python, applied AI and web development](assets/circuit.svg)

<p align="center">
  <a href="#predict-the-output"><strong>Try a puzzle</strong></a> &nbsp; · &nbsp;
  <a href="#python-labs"><strong>Explore the labs</strong></a> &nbsp; · &nbsp;
  <a href="#toolkit"><strong>My toolkit</strong></a>
</p>

I build web apps and AI assistants. My favorite part is testing the cases that are easy to miss, like two people signing in on the same computer or a model trying to book a meeting before it checks the calendar.

## Predict the output

Three puzzles from my Python labs. Open an answer to check your reasoning.

### What does the encoder do with punctuation?

```python
>>> encode("!!!")
```

<details>
<summary><strong>A</strong> &nbsp; An empty list &nbsp; <code>[]</code></summary>

The tokenizer does return an empty list. The encoder takes one more step. What does Python do with the right side of `or` when the left side is empty?

[Read the return statement](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/RNN_LSTM.py#L65-L67)

</details>

<details>
<summary><strong>B</strong> &nbsp; One unknown token &nbsp; <code>[1]</code></summary>

**Exactly.** The tokenizer finds no words in `"!!!"`. The expression `ids or [UNK_ID]` falls back to a single unknown token, so the model still gets a sequence of length one.

[Trace the vocabulary and encoder](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/RNN_LSTM.py#L49-L67)

</details>

<details>
<summary><strong>C</strong> &nbsp; Three unknown tokens &nbsp; <code>[1, 1, 1]</code></summary>

The tokenizer looks for words. It skips punctuation entirely. Try changing the input to `"quasar nebula pulsar"` to get three words outside this tiny vocabulary.

[Inspect the tokenizer](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/RNN_LSTM.py#L49-L51)

</details>

### Two more to try

<details>
<summary><strong>Order lookup</strong> &nbsp; · &nbsp; Does <code>" ord-1200 "</code> match a sample order?</summary>

**Yes. The order was delivered.** The lookup calls `.upper().strip()` before searching the sample records. That turns the input into `ORD-1200`. An extra space inside the ID would still break the match.

[Check the sample records](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise1_order_lookup.py#L8-L24)

</details>

<details>
<summary><strong>Scheduling</strong> &nbsp; · &nbsp; The calendar says 3 PM is free. Can the assistant book it yet?</summary>

**Only after a successful time zone check.** The booking guard also checks the person, date and latest list of free slots. One detail I’d tighten is whether the time zone result belongs to the requested city. The current guard accepts any successful time zone lookup.

[Inspect the booking guard](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise9_meeting_scheduler.py#L53-L66) · [Read the offline tests](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/tests/test_lab6.py)

</details>

## Python labs

[**LLM engineering in Python ↗**](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065) &nbsp; · &nbsp; 22 exercises across 3 labs

| Start with a question | Open the code |
| --- | --- |
| How do I turn a customer review into a label? | [Review classifier](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%203/exercise2_review_classifier.py) |
| How do I validate a ticket before passing it on? | [Pydantic workflow](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%205/exercise1_review_to_ticket.py) |
| Can the same tool run synchronously and asynchronously? | [Stock checker](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/Lab%206/exercise5_async_stock.py) |

[Run the tests offline →](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065#run-the-tests-offline)

[**Text classification with PyTorch ↗**](https://github.com/Nuera-Network/Zaid_Shaikh_GenAI_LLM_Engineering_SCFP125065/blob/main/RNN_LSTM.py)

Two models learn from the same 20 sample sentences. Follow a review from words to numbers, then compare how an RNN and an LSTM classify new sentences.

## Toolkit

**Backend** &nbsp; Python · Django · FastAPI · PostgreSQL<br>
**Frontend** &nbsp; TypeScript · JavaScript · React · Next.js<br>
**ML and AI** &nbsp; PyTorch · LangChain · LangGraph · Pydantic · Groq<br>
**Testing and delivery** &nbsp; pytest · Playwright · GitHub Actions · Docker

**Currently exploring** how to test AI tool calls offline and keep each user’s session private across browser tabs.

[Back to the puzzles ↑](#predict-the-output)
