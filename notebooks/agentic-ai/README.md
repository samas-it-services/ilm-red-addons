# Nine agentic AI ideas, in plain Python: notebook

A runnable companion to the ilm.red post **"9 agentic AI concepts: a six-week learning path."**

Each section builds one idea as a few lines of ordinary Python around a small stand-in model, so you can see the
harness (everything around the model) without paying for one:

0. **The stand-in model**: the only part that would be a language model in real life.
1. **The harness**: context, tools, a control loop with a step limit, a log; and gates in code for rules a unit test can check.
2. **Memory and state**: memory saved to disk survives; state is thrown away after each task.
3. **Skills**: names and descriptions always, full instructions only when a task matches.
4. **RAG**: look it up before answering, and let the agent decide when to look.
5. **MCP**: a toy server answering `tools/list` and `tools/call` in JSON-RPC 2.0.
6. **Evals**: eight test cases, a score, and one honest failure.
7. **Orchestration**: a router, sequence and parallel runs.
8. **Multi-agent systems**: a researcher, a writer and a reviewer that sends drafts back.
9. **A2A**: an agent card, a task and an artifact.
10. **A real model (optional)**: the same harness and eval with Gemini (free tier) or Amazon Bedrock.

## Run it

Opens in [Google Colab](https://colab.research.google.com/github/samas-it-services/ilm-red-addons/blob/master/notebooks/agentic-ai/agentic_ai_lab.ipynb)
and runs top to bottom on a free CPU runtime. Sections 0 to 9 use the standard library only: no API keys, no
accounts, no network calls. Section 10 reads a key from Colab Secrets (`GEMINI_API_KEY` or
`AWS_BEARER_TOKEN_BEDROCK`) and skips cleanly without one.
