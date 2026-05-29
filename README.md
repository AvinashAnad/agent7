Query A. Shannon Wikipedia (artifact attach, carryover)
uv run agent7.py "Fetch https://en.wikipedia.org/wiki/Claude_Shannon and tell me his
birth date, death date, and three key contributions to information
theory." > QueryA.txt 2>&1


Query B. Tokyo activities and weather (multi-goal, memory carryover, carryover)

uv run agent7.py "Find 3 family-friendly things to do in Tokyo this weekend.
Check Saturday's weather forecast there and tell me which one
is most appropriate."  > QueryB.txt 2>&1

Query C. Mom's birthday (durable memory across runs, carryover)

Run 1: uv run agent7.py "My mom's birthday is 15 May 2026. Remember that and create
       reminders for two weeks before and on the day." > QueryC1.txt 2>&1
Run 2: uv run agent7.py "When is mom's birthday?" > QueryC2.txt 2>&1


Query D. Asyncio research (multi-source synthesis, carryover)

uv run agent7.py "Search for 'Python asyncio best practices', read the top 3 results,
and give me a short numbered list of the advice they agree on."  > QueryD.txt 2>&1    


Query E. Single-document index and extract

uv run agent7.py "Index the file papers/attention.md and tell me what the three key
contributions of the Transformer architecture are according to this
paper." > QueryE.txt 2>&1


Query F. Cross-run document recall (FAISS persistence)

Run 1: uv run agent7.py "Index every .md file under papers/. Confirm how many chunks
       were indexed in total." > QueryF1.txt 2>&1
Run 2 (fresh process, persisted state):
       uv run agent7.py "Across the papers I have indexed, what do they say about
       chain-of-thought reasoning?" > QueryF2.txt 2>&1

Query G. Synonym recall (vector beats keyword)

uv run agent7.py "Across these papers, how do they handle the credit assignment
problem?" > QueryG.txt 2>&1

Query H. Cross-document synthesis

uv run agent7.py "Compare how the ReAct paper and the Chain-of-Thought paper differ
in their treatment of intermediate reasoning."  > QueryH.txt 2>&1 