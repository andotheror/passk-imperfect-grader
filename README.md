# Pass@k with an Imperfect Grader: The Quadratic Cost of False Positives

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/pass-k-with-an-imperfect-grader-the-quadratic-cost-of-false-positives.html) | [DOI](https://doi.org/10.5281/zenodo.25649200)

How many graded attempts are needed to estimate pass@k when the grader accepts some failures?

Pass@k and attack success rates ask whether at least one of k attempts succeeds, and a grader that accepts a fraction f of failures inflates them quickly: with f = 1%, a model that never succeeds shows pass@100 of 63%. We study recovery from n graded attempts on each of m tasks with arbitrary difficulty, where the governing quantity is s = k√(v/n) and v is close to f for accurate graders. An unbiased correction has error at most e^(s²/2)/√m, and once tasks receive more than about log m false positives each, consistent estimation is possible exactly when s grows more slowly than (log m)^(3/2). About f k² attempts per task are necessary and sufficient up to logarithmic factors, and about f k² human labels are needed if f is unknown. Independent regrading removes both costs.

Keywords: pass@k, LLM evaluation, imperfect grader, false positives, LLM-as-a-judge, repeated sampling, minimax estimation
