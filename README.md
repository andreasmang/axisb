<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/axisb-logo-dark.svg">
  <img src="assets/axisb-logo.svg" alt="Ax=b: Linear Algebra Toolkit" width="380">
</picture>

**Ax=b: Linear Algebra Toolkit**

A collection of MATLAB code snippets to explore conceptual ideas in linear algebra.
The toolkit is primarily designed to serve as a teaching tool.

The name is the linear system **Ax = b** read aloud: "A x is b". The logo shows
what it means: the product **Ax** is a combination of the columns of **A** (the blue
arrows), and solving the system means finding the weights **x** for which that
combination is **b** (the gold arrow).

## Getting the code

You do not need to know Git or GitHub for your linear algebra class. You can browse
the files above, or click `Code` and then `Download ZIP` to get a copy.

If you do use Git, clone the repository:

```sh
git clone https://github.com/andreasmang/axisb.git
```

To get updates later, run `git pull` in that folder. If you want to learn more about
Git, start with
[Getting Started - Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).

## Running the code

Start MATLAB in the `axisb` folder and run `startup.m`. It adds `examples`, `kernel`,
and `homework` to your path, so you can run every script without changing folders. Note
that it also clears your workspace and closes all figures.

```matlab
startup
exSolveLinSys
```

## What is in it

| Folder       | What is in it                                                          |
|--------------|------------------------------------------------------------------------|
| `examples/`  | short scripts that show how to do something in MATLAB (see below)      |
| `homework/`  | templates for the homework problems (`hw01.m`, `hw02.m`, ...)          |
| `kernel/`    | the three elementary row operations as functions                       |
| `gallery/`   | functions that generate test matrices                                  |
| `templates/` | an example of how to format a homework script                          |

In many homework templates, the parts you need to fill in are marked
`ADD YOUR CODE HERE`.

### Row operations

| Function              | What it does                                        |
|-----------------------|-----------------------------------------------------|
| `replace(A,r1,r2,s)`  | replaces row `r1` with row `r1` plus `s` times row `r2` |
| `swap(A,r1,r2)`       | interchanges rows `r1` and `r2`                     |
| `scale(A,r,s)`        | multiplies row `r` by a nonzero scalar `s`          |

### Examples

| Script              | Topic                                      |
|---------------------|--------------------------------------------|
| `exCreateVariables` | create scalars, vectors, and matrices      |
| `exAccessEntries`   | read entries of vectors and matrices       |
| `exSetEntries`      | set entries of vectors and matrices        |
| `exDisplayNumbers`  | print numbers with `fprintf`               |
| `exPlotCurves`      | plot curves                                |
| `exVectorOp`        | vector operations                          |
| `exComputeNorm`     | vector norms                               |
| `exMatrixRowOp`     | row operations                             |
| `exElementaryMat`   | elementary matrices                        |
| `exInvertMatrices`  | matrix inverses                            |
| `exSolveLinSys`     | solve linear systems                       |

## Getting help

* New to MATLAB? Start with the MathWorks guide
  [Get Started with MATLAB](https://www.mathworks.com/help/matlab/getting-started-with-matlab.html).
* To learn about a command, type `help` or `doc` and its name in the MATLAB command
  window, for example `doc rand`.
* If you are still stuck, come to office hours or send me an email.

## Contact

&copy; 2018 Prof. Dr. Andreas Mang, <andreas.mang@tufts.edu>
