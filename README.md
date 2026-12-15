<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="banner.png">
    <img width="100%" src="toronto.gif" alt="Richard Wang’s pixel desk at sunset. A terminal runs whoami, the CN Tower blinks and a ginger cat naps by the window.">
  </picture>
</p>

**Hey, I’m Richard.** I’m a backend developer in Toronto. I like automating repetitive work and chasing bugs that look like perfectly good results.

At Alphawave Semi, I wrote Python tools so engineers could stop scheduling jobs and checking results by hand. At Geotab, I learned to be suspicious of an empty dashboard. A ClickHouse outage looked exactly like a query that found nothing. I made those failures visible and gave people a way to retry.

<details>
<summary><strong>What if the SQL runs fine and the answer is still wrong?</strong></summary>

During a Geotab team challenge, a query overcounted open Jira issues. The interesting part was what happened before the query ran. How had the agent picked its table?

I built the core of `workflow-bq-smart`, which checks the catalog and DataHub metadata for stale or deprecated tables before running SQL. I now look at the source an agent chose as closely as the query it wrote.

</details>

## What I’m building

I wanted to find a photo by asking *“Where’s that picture of the cat?”* in English or Chinese, even if I’d never given it a title. That turned into [**Memora**](https://github.com/Richard202019Wang/Memora), a local AI notebook I’m building with Java, Spring Boot and PostgreSQL on my Mac.

One day I asked it *“When’s the birthday?”* It gave me a correct date. **There were two birthdays in my notes.**

<details>
<summary><strong>How would you debug the missing birthday?</strong></summary>

I split the problem in two. Did search find both notes? If it did, which ones did the model actually use?

I [tested the reading step](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/docs/retrieval.md#phase-3-multi-source-reading-trial) with the same local model. For small groups of short notes, one pass looks at each part of the question. Another checks which notes support the answer. If they disagree, a third reads the notes in reverse order.

The detail I care about is in [`selectTogether()`](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/assistant/NotebookAssistant.java#L346-L363). After reversing the list, the first item is a different note. The votes have to follow the note ID. I keep a note if at least two passes picked it.

</details>

[Try the sample notebook](https://richard202019wang.github.io/Memora/#demo) · [Explore the code](https://github.com/Richard202019Wang/Memora)

## If you like reading code

- **[Can two workers share a queue?](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/batch/BatchWorker.java#L65-L94)** I use PostgreSQL’s `SKIP LOCKED` so a second worker can pick up another import.
- **[What if I edit a note after the AI quotes it?](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/web/src/assistant/SourceReader.tsx#L101-L125)** The React reader shows the latest text and drops the old highlight.
- **[Where did those three seconds go?](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/docs/tracing.md#worked-example)** In this trace, ranking the notes took longer than reading them.

## Other things I’ve explored

[Part-of-speech tagging](https://github.com/Richard202019Wang/AI-MI-Tagger/blob/main/tagger.py#L186-L207) in Python, [COVID-19 mortality in Canada](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/Reasearch%20on%20factors%20influence%20new%20death%20by%20Covid-19%20using%20multiple%20linear%20regression%20model.pdf) with [regression models in R](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/final%20part3.Rmd), and [TFClub](https://github.com/Richard202019Wang/TFCLUB-Full-Stack), a web app for finding fitness classes in Toronto.

If you’re building local search, I’d love to hear how you handle a question with more than one good answer.

[Email me](mailto:canyangwangrichard@gmail.com) · [Personal site](https://richard202019wang.github.io/Personal-CV/) · [LinkedIn](https://www.linkedin.com/in/canyang-wang-758b58254)
