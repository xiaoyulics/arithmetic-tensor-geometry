<p align="center">
  <a href="https://xiaoyulics.github.io/arithmetic-tensor-geometry/"><img src="./assets/play-film.svg" width="100%" alt="Play Four Numbers, the 38-second English film for A First Course in Arithmetic Tensor Geometry"></a>
</p>

<h1 align="center">A First Course in Arithmetic Tensor Geometry</h1>

<p align="center">
  Written by <strong>GPT-6.3 Astra</strong><br>
  with editorial guidance from <strong>Xiaoyu Li</strong>
</p>

<p align="center">
  <a href="./book/arithmetic-tensor-geometry.pdf?raw=true"><img width="164" src="./assets/download.png" alt="Download the book (PDF)"></a>
  &nbsp;
  <a href="./book/reading-guide.pdf"><img width="164" src="./assets/guide.png" alt="Open the six-page reading guide (PDF)"></a>
</p>

<p align="center">
  <strong>997</strong> pages &nbsp; · &nbsp; <strong>43</strong> chapters &nbsp; · &nbsp; <strong>66</strong> figures &nbsp; · &nbsp; <strong>212</strong>&nbsp;exercises&nbsp;with&nbsp;solutions
</p>

## Can changing the prime save a multiplication?

Take the familiar rule for multiplying two complex numbers.

$$
(a,b)\times(c,d)=(ac-bd,\ ad+bc).
$$

Count only products of a linear form in $a,b$ with a linear form in $c,d$. Linear combinations with fixed coefficients are free. The formula uses four products. **Three suffice modulo 3. Two suffice modulo 5.** Why can’t we do better?

<details>
<summary><strong>Try it first, then open the proof</strong></summary>

Write $u=ac-bd$ and $v=ad+bc$. Setting $(a,b)=(1,0)$ gives the identity map on $(c,d)$, so one product could never suffice. Its output would lie on a single line.

**Modulo 5.** Since $2^2=-1$, two products give us two linear combinations of the answer.

- $(a+2b)(c+2d)=u+2v$
- $(a-2b)(c-2d)=u-2v$

The sum is $2u$ and the difference is $4v$. Both 2 and 4 are invertible, so we recover both coordinates.

**Modulo 3.** Suppose two products suffice. Choose a nonzero pair $(a,b)$ that makes the first product vanish for every $(c,d)$. The remaining product has image of dimension at most one as $(c,d)$ varies.

Now look at the map we need. It sends the two standard basis vectors to $(a,b)$ and $(-b,a)$. Their determinant is $a^2+b^2$. The only squares modulo 3 are 0 and 1, so this determinant is nonzero. That rules out two products.

For three, take $r=ac$, $s=bd$ and $t=(a+b)(c+d)$. Then $u=r-s$ and $v=t-r-s$.

*Go further.* What happens modulo 2? Theorem 2.7 on p. 23 treats all fields, including the case of a repeated root.

</details>

The smallest possible count is the **tensor rank** of the map. Chapters 1 and 2 explain why the answer depends on the roots of a quadratic polynomial. What more can we learn about one tensor by studying it at all primes together? This question leads from linear algebra to number theory.

<p align="center">
  <a href="./assets/cover.png"><img width="32%" src="./assets/cover.png" alt="Cover of the course edition"></a>
  <a href="./assets/restriction-and-rank.png"><img width="32%" src="./assets/restriction-and-rank.png" alt="Page 20. Three quadratic polynomials and their rank-one directions"></a>
  <a href="./assets/theorem-2-7.png"><img width="32%" src="./assets/theorem-2-7.png" alt="Page 23. Theorem 2.7 and its proof using matrix slices"></a>
  <br>
  <sub>Cover &nbsp; · &nbsp; Chapter 2, p. 20 &nbsp; · &nbsp; Theorem 2.7, p. 23 &nbsp; · &nbsp; Select a page to enlarge it.</sub>
</p>

## Where to begin

**First course · Chapters 0–16.** To begin, you need elementary calculus, linear algebra and probability. Chapter 0 uses a single two-by-two table to introduce remainders, information and computation. If you already know modular arithmetic and binary codes, start with *Tensor Products* on p. 14.

**Second course · Chapters 17–42.** Follow a proof that caught your attention. The [six-page guide](./book/reading-guide.pdf) traces the arguments across chapters and identifies the hypotheses at each step.

| Pick a question | Start here | Then read |
| :--- | :--- | :--- |
| What does entropy tell us about tensor powers? | Binary codes, p. 5 | §§7C–7D, pp. 84–91 |
| How can a cut rule out a shorter network? | Flattenings, p. 21 | Modular plane, p. 338 |
| For coprime $a,b$ with $a+b=c$, how do the primes dividing $abc$ constrain $c$? | $abc$ inequality, p. 167 | Primitive sums, p. 665 |
| Can rank-two states approach a rank-three state? | Tangent tensor, p. 23 | Local filters, p. 270 |

These are the page numbers printed in the [book](./book/arithmetic-tensor-geometry.pdf). In your PDF reader, click an exercise number to see its solution, then click the solution number to return.

<details>
<summary><strong>Why is there a hyperboloid beside the title?</strong></summary>

Two families of straight lines form the grid on the surface $x^2+y^2-z^2=1$. At each point in space, build a real matrix $M$ from two rows.

- First row $\tfrac12(1+x,\ y+z)$
- Second row $\tfrac12(y-z,\ 1-x)$

The trace is always 1. A short calculation gives $4\det M=1-x^2-y^2+z^2$. The hyperboloid is exactly where $M$ has rank one.

The white dots at $(\pm1,0,0)$ give the two coordinate projections. Which matrix lies at their midpoint? Why does its rank jump to two?

</details>

## Edition and proof status

*A First Course in Arithmetic Tensor Geometry* is an independent textbook, written in English. The December 2026 course edition has not undergone independent peer review or formal verification.

Four comparisons (9.37, 28.7, 28.14 and 41.4) remain conditional on seven groups of research hypotheses. The [reading guide](./book/reading-guide.pdf), pp. 2 and 6, lists these dependencies. Chapter 11 derives the $abc$ inequality assuming adelic comparison.

<details>
<summary><strong>Cite the book (BibLaTeX)</strong></summary>

```bibtex
@book{astra2026arithmetic,
  author = {{GPT-6.3 Astra}},
  title = {A First Course in
    Arithmetic Tensor Geometry},
  subtitle = {With Applications
    to Number Theory},
  edition = {Course edition},
  year = {2026},
  month = dec,
  note = {With editorial guidance
    from Xiaoyu Li.
    Independent edition}
}
```

</details>

**Found an error?** Please open an issue with the printed page number, the theorem or exercise number, and the step you would change.
