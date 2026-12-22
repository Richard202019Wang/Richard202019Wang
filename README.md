<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="banner.png">
    <img width="100%" src="toronto.gif" alt="Richard Wang’s pixel desk at sunset. A terminal runs whoami, the CN Tower blinks and a ginger cat naps by the window.">
  </picture>
</p>

**Hey, I’m Richard.** I build backend systems and local AI tools in Toronto.

At **Alphawave Semi**, I automated job scheduling and result checks in Python. At **Geotab**, I helped people tell an empty dashboard from a ClickHouse outage and retry failed queries.

[Personal site](https://richard202019wang.github.io/Personal-CV/) · [LinkedIn](https://www.linkedin.com/in/canyang-wang-758b58254) · [Email me](mailto:canyangwangrichard@gmail.com)

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="assets/stack-mobile.png">
    <img width="100%" src="assets/stack.png" alt="Tech stack. Languages — Java, C#, Python, TypeScript, JavaScript, SQL, C++, R, Bash. Backend &amp; web — Spring Boot, ASP.NET Core, Django REST, React, Node.js. Data systems — PostgreSQL, pgvector, Redis, BigQuery, ClickHouse, SQLite. AI &amp; retrieval — Ollama, RAG, Vector search, Reranking, PyTorch, scikit-learn. Infrastructure — Docker, Kubernetes, Terraform, Helm, Argo CD, GitHub Actions. Observability &amp; testing — OpenTelemetry, Grafana, Tempo, Prometheus, Playwright, JUnit.">
  </picture>
</p>

## <img src="assets/data.png" width="28" alt=""> Geotab · The extra 51%

Our SQL ran cleanly, but the count of open Jira issues was **51% too high**. The first thing I’d check now is which table the agent chose.

For our team challenge, I built the core of `workflow-bq-smart` to check the BigQuery catalog and DataHub for stale or deprecated tables before running SQL. With that check, the agent got the count right.

## <img src="assets/book.png" width="28" alt=""> Memora · Two birthdays

I started [**Memora**](https://github.com/Richard202019Wang/Memora) so I could find an untitled cat photo by asking in English or Chinese. It’s a local AI notebook that runs on my Mac.

> I asked *“When’s the birthday?”* and got one correct date. **There were two in my notes.**

I [tested the reading step](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/docs/retrieval.md#phase-3-multi-source-reading-trial) separately from search. For short notes, the model picks sources twice. If the picks differ, it reads the notes in reverse. [`selectTogether()`](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/assistant/NotebookAssistant.java#L346-L363) keeps each note that gets two votes, tracking it by ID as the order changes.

[Try the sample notebook](https://richard202019wang.github.io/Memora/#demo) · [Explore the code](https://github.com/Richard202019Wang/Memora)

## <img src="assets/terminal.png" width="26" alt=""> Inside Memora

[**PostgreSQL**](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/batch/BatchWorker.java#L65-L94) · How two workers share an import queue with `SKIP LOCKED`.<br>
[**React**](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/web/src/assistant/SourceReader.tsx#L101-L125) · Why I drop a citation highlight when the underlying note changes.<br>
[**Tracing**](https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/docs/tracing.md#worked-example) · A three-second request where ranking the notes took longer than reading them.

## <img src="assets/box.png" width="26" alt=""> Side projects

[**COVID-19 mortality in Canada**](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/Reasearch%20on%20factors%20influence%20new%20death%20by%20Covid-19%20using%20multiple%20linear%20regression%20model.pdf) · [Regression analysis in R](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/final%20part3.Rmd)<br>
[**Part-of-speech tagging**](https://github.com/Richard202019Wang/AI-MI-Tagger/blob/main/tagger.py#L186-L207) · Predicting word classes in Python<br>
[**TFClub**](https://github.com/Richard202019Wang/TFCLUB-Full-Stack) · Finding fitness classes in Toronto
