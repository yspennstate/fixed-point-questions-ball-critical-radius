# How many questions find a fixed point in the ball near the critical radius

Yitzchak Shmalo

We determine how many yes/no questions are needed to find an exact fixed point of a set-valued map on the unit ball B
in R^n near the critical radius. Each value is a compact convex set containing a ball of radius r whose center moves at most L
times as fast as the point, and fixed points exist when r is at least 1/n, the largest inradius of a simplex in B. A
question asks whether a chosen point is fixed.

For r = 1/n + eta and values that move H-Lipschitz in the Hausdorff metric, the number of questions is of order
min{eta^(-n/2), H^(n/(n+1))} for slow centers and min{eta^(-n/2), H} for fast centers when n >= 3, relative to an
explicit threshold speed, and of order eta^(-n/2) without a bound on H. On every convex body, O(1 + H) questions
suffice at the critical radius. The upper bounds use fixed lists of points, and the lower bounds hold for adaptive
randomized algorithms.

The paper builds on [Exact fixed-point search with a membership oracle at the critical
radius](https://github.com/yspennstate/exact-fixed-point-search-critical-radius/tree/v1.0).

## Contents

- `main.tex`, `main.pdf`: the paper.

## Building the PDF

    tectonic main.tex

or `pdflatex main.tex` twice.
