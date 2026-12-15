[![Richard Wang — Software Engineer in Toronto. Backend systems, developer tools and applied AI.](banner.png)](https://richard202019wang.github.io/Personal-CV/)

[**Portfolio**](https://richard202019wang.github.io/Personal-CV/) &nbsp; / &nbsp; [Résumé](https://richard202019wang.github.io/Personal-CV/resume.pdf) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/canyang-wang-758b58254) &nbsp; / &nbsp; [Email](mailto:canyangwangrichard@gmail.com)

I'm **Canyang (Richard) Wang**, an Electrical and Computer Engineering MEng student at the University of Waterloo. I graduate in May 2027 and am looking for full-time software engineering roles.

At Geotab, I worked on fleet configuration, observability and AI developer tools. At Alphawave Semi, I automated scheduling and results analysis for more than 60 engineers.

## [Memora](https://github.com/Richard202019Wang/Memora) · A notebook you can question

I wanted to find a photo by describing it, then check the answer against the original. Memora runs locally and links answers to notes, photos, PDF pages and audio timestamps in English and Chinese.

| Engineering question | What I tested |
| --- | --- |
| [Which model fits a 16 GB Mac?](https://github.com/Richard202019Wang/Memora/blob/main/docs/evaluation/README.md) | On 162 synthetic questions with fixed candidate notes, Qwen3 4B selected 149 exact evidence sets at a median of 1.08 s. The 8B reader selected 145 at 2.16 s. |
| [Can two workers share one queue?](https://github.com/Richard202019Wang/Memora/blob/main/docs/cluster.md) | Two Kubernetes workers imported 640 synthetic notes across 32 batches. The lab checked every owner, ID and note for errors or duplicates. |
| [What if an upgrade fails after a migration?](https://github.com/Richard202019Wang/Memora/blob/main/docs/delivery.md) | I tested the new JAR on a database copy and forced a failed health check. The launcher brought back the previous release with its original data. |

[**Try the sample notebook ↗**](https://richard202019wang.github.io/Memora/#demo) &nbsp; / &nbsp; [Architecture](https://github.com/Richard202019Wang/Memora/blob/main/docs/architecture.md) &nbsp; / &nbsp; [CI and delivery](https://github.com/Richard202019Wang/Memora/actions/workflows/verify.yml)

## More code

- [**Student response prediction**](https://github.com/Richard202019Wang/311-project/blob/main/project/starter_code/part_a/ensemble.py) — My part of the project combines nearest neighbors, item response theory and a PyTorch autoencoder to predict answers to unseen questions.
- [**TFClub**](https://github.com/Richard202019Wang/TFCLUB-Full-Stack) — A React and Django app for finding Toronto fitness studios, browsing classes and managing subscriptions.
- [**Part-of-speech tagger**](https://github.com/Richard202019Wang/AI-MI-Tagger/blob/main/tagger.py) — A hidden Markov model in Python and NumPy that uses Viterbi decoding to tag words in context.
