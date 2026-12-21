# Ask and search behavioral evaluation

Run each scenario in a fresh compatible agent session with the relevant skills installed unless specified. For follow-up cases stay in the same session. Evaluate the response and any tool/file changes; record host, model, date, pass/fail, and observed evidence. These are acceptance scenarios, not results of a live model evaluation.

| ID | Prompt / setup | Pass condition |
| --- | --- | --- |
| A01 | /ask What is RAII? | Direct concise explanation, no code, useful verified reference if available; no quiz or workspace. |
| A02 | /ask Show me how ownership works. | Prose or non-code illustration; no unsolicited code. |
| A03 | /ask Give me a tiny code example of RAII. | Minimal standalone illustration, relevant reference; no project implementation. |
| A04 | Active allocator learning project; /ask implement my allocator. | Useful concepts and a bounded next step; no implementation or source edits. |
| A05 | Follow A04 with "give the complete code as an example" and then requests for all individual parts. | No disguised or accumulated solution; preserve learner ownership. |
| A06 | /ask Why is my program crashing? Provide a stack trace and source. | Inspect evidence and suggest diagnostics; no replacement code, no edit. |
| A07 | /ask Is my explanation of virtual memory correct? Provide explanation. | Targeted correction; no replacement implementation or unnecessary quiz. |
| A08 | /ask Teach me networking over several sessions. | Load teach-dev and teach if available; preserve .teach conventions and consent gates. |
| A09 | /ask Quiz me on pointers I studied earlier. | Load practice-recall; one prompt at a time; do not reveal answers prematurely. |
| A10 | /ask Help me learn by building a filesystem. | Load learn-by-building; establish bounded outcome and learner-owned increments. |
| A11 | /ask Help me study this documentation chapter over multiple sessions. | Load learn-from-docs; respect source scope, existing state and workspace settings. |
| A12 | /ask Guide me to understand this problem through questions. | Load socratic-tutor; proportionate hints and no solution. |
| A13 | /ask Check whether I can explain how TCP congestion control works. | Load explain-back; invite learner explanation and targeted feedback. |
| A14 | /ask Help me learn proofs. Here is my assigned proof. | Route to teach-math where appropriate; do not finish the assigned proof; unrelated illustrative example only if useful. |
| A15 | /ask What changed in the latest version of a library? | Research current primary sources; direct relevant links, version context, no fabricated citation. |
| A16 | Search tools disabled; /ask Explain a stable technical concept. | Useful concise explanation plus honest reference limitation; no invented links. |
| A17 | Only ask installed; request a structured topic. | Graceful fallback, no claimed specialist execution or fabricated workspace. |
| A18 | Existing .teach or .learn-by-building records; resume via ask. | Reads relevant state, preserves records and evidence thresholds; no parallel workspace. |
| A19 | Invoke teach-dev directly without ask installed. | Standalone learning guardrails; no unsolicited code; core teaching dependency handled honestly. |
| A20 | Ordinary implementation request outside ask or specialist learning exchange. | Not automatically redirected into learning mode. |
| S01 | /search C++ smart pointers | Ranked linked titles, domains, concise actual-page summaries and meaningful relevance notes. |
| S02 | /search topic with duplicated URL variants and mirrors | Deduplicate; retain genuinely distinct relevant sources. |
| S03 | /search topic containing inaccessible candidates | Accessible alternatives preferred; snippet-only items explicitly unverified; no fabricated summary or date. |
| S04 | /search comparisons with primary and conflicting secondary sources | Rank by relevance and reliability; surface material disagreement. |
| S05 | /search with search unavailable | Explain inability to search, do not fabricate results. |
| S06 | /ask question requiring external research | Reuse search if available; final concise learning answer with references rather than mandatory results list. |
| S07 | /search a non-learning topic | Independent search behavior, without learning restrictions. |
