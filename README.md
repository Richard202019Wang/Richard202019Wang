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

<table>
  <tr>
    <td width="78" align="center"><img src="assets/retrieval.png" width="52" alt=""></td>
    <td>
      <strong>AI &amp; RAG</strong><br>
      I rerank notes without dropping candidates, then check which ones support the answer.<br>
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/assistant/NoteIndex.java#L331-L356">Hybrid&nbsp;search</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/assistant/LocalReranker.java#L80-L117">Reranking</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/assistant/ShortNoteReader.java#L187-L218">Evidence&nbsp;check</a>
    </td>
  </tr>
  <tr>
    <td width="78" align="center"><img src="assets/workers.png" width="52" alt=""></td>
    <td>
      <strong>Distributed Systems</strong><br>
      Workers use PostgreSQL’s <code>SKIP&nbsp;LOCKED</code> to claim separate jobs. Retries use exponential backoff.<br>
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/batch/BatchWorker.java#L65-L90">Queue&nbsp;locking</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/batch/BatchWorker.java#L91-L103">Retry&nbsp;logic</a>
    </td>
  </tr>
  <tr>
    <td width="78" align="center"><img src="assets/spans.png" width="52" alt=""></td>
    <td>
      <strong>Observability</strong><br>
      In a 3.30s trace, ranking took 1.60s and reading took 1.31s.<br>
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/memora-server/src/main/java/com/memora/ops/LocalTracing.java#L86-L124">OpenTelemetry&nbsp;spans</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/docs/tracing.md#worked-example">Grafana&nbsp;trace</a>
    </td>
  </tr>
  <tr>
    <td width="78" align="center"><img src="assets/recovery.png" width="52" alt=""></td>
    <td>
      <strong>DevOps &amp; Reliability</strong><br>
      I test upgrades on a database copy. If a health check fails, the old version restarts on the original.<br>
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/.github/workflows/verify.yml#L112-L139">CI/CD</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/scripts/delivery.py#L152-L192">Rollback</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/scripts/private-backup.py#L41-L59">Encrypted&nbsp;backups</a> ·
      <a href="https://github.com/Richard202019Wang/Memora/blob/536fd11706bf5c2b6b88316e0ff894d49a6a9569/scripts/verify-backup.sh#L24-L49">Restore&nbsp;test</a>
    </td>
  </tr>
</table>

## <img src="assets/box.png" width="26" alt=""> Side projects

[**COVID-19 mortality in Canada**](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/Reasearch%20on%20factors%20influence%20new%20death%20by%20Covid-19%20using%20multiple%20linear%20regression%20model.pdf) · [Regression analysis in R](https://github.com/Richard202019Wang/Reasearch-on-factors-influence-new-death-by-Covid-19-using-multiple-linear-regression-model/blob/main/final%20part3.Rmd)<br>
[**Part-of-speech tagging**](https://github.com/Richard202019Wang/AI-MI-Tagger/blob/main/tagger.py#L186-L207) · Predicting word classes in Python<br>
[**TFClub**](https://github.com/Richard202019Wang/TFCLUB-Full-Stack) · Finding fitness classes in Toronto
