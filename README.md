# Quantum Visuals

This is an experimental project for visualizing various aspects of quantum computation as I study and learn more about them.

The visual style here is drawn heavily from the core puzzle mechanic introduced in this paper:

- [The challenge and opportunities of quantum literacy for future education and transdisciplinary problem-solving](https://doi.org/10.1080/02635143.2021.1920905) - Nita et. al (2020)

The paper introduces a visual representation (p. 576, fig. 2) of the type of matrix-vector multiplication involved in quantum computation. Of course, it is much more popularly known as "the Forge" in the game [Quantum Odyssey](https://store.steampowered.com/app/2802710/Quantum_Odyssey/), by Quarks Interactive.

## Phase Rings

Around the usual gate wires in the Forge, I've introduced a "phase ring" to represent and retain global phase as the diagrams progress.  These rings are not represented in the game because the global phase turns out to be irrelevant to quantum computation, but I use them here in equational reasoning diagrams.

I'm actually not entirely sure what I'm doing, or if it even makes sense to do this, so I hope this turns out to be useful or productive in some way.

## Example

The current centerpiece shows two equivalent ways to reduce `YXY` to `-X`: grouping the product through `Y(XY)` (top path) or through `(YX)Y` (bottom path).

![Two paths from YXY to negative X](./svg/YXY-to--X.svg)

I leaned on AI (ChatGPT 5.6 Sol) to help build these in SVG format, so the underlying representation of the graphic is XML, which is highly structured data, which (in my experience) is much easier for an AI to work with than pixelated renderings. The idea is that this is easy to clone and change and continue to use AI to work with.

## The mathematical story

These diagrams heavily use the [Pauli matrices](https://en.wikipedia.org/wiki/Pauli_matrices).  I made an early decision to try to return a gate to its Pauli basis matrix as quickly as possible, "pulling out" the relevant phase and retaining it in a colored ring around the gate.  Using Pauli matrices wasn't a completely arbitrary decision: all 2x2 complex-valued matrices can be expressed in the Pauli basis (<strong>X</strong>, <strong>Y</strong>, <strong>Z</strong>, and <strong>I</strong>), and many interesting things can be done in this basis (more on this later), so it seemed like a good idea to adhere to.

Recall the standard Pauli multiplication identities:

```text
XY =  iZ       YZ =  iX       ZX =  iY
YX = -iZ       ZY = -iX       XZ = -iY

i * i       = -1
(-i) * (-i) = -1
```

The two paths in the example diagram above are:

```text
Upper: YXY = Y(iZ)  = (iX)(iI)       = i(iX)     = i(iX)
Lower: YXY = (-iZ)Y = (-iI)(-iX)     = -i(-iX)   = -i(-iX)
Both : YXY =                     ... = (-1)X     = -1X
```

Their pictures show different factorizations:

- One green ring around a green X and two green rings around a blue X both display the two factors of `i` in `i(iX)`.
- One yellow ring around a yellow X and two yellow rings around a blue X both display the two factors of `-i` in `-i(-iX)`.
- Those paired factors then combine into one red `-1` ring around a blue X.
- The final step absorbs that red phase into the wires, producing an all-red `-1X`.

## Visual grammar

Every basic gate occupies a local `180 x 100` coordinate system. Gate stacks
are formed by placing those cells at successive 100-unit vertical offsets.

| Visual element | Meaning | 2x2 matrix equivalent |
| --- | --- | --- |
| Straight blue wires | `I` | $`\begin{bmatrix}1 & 0 \\ 0 & 1\end{bmatrix}`$ |
| Two crossed blue wires | `X` | $`\begin{bmatrix}0 & 1 \\ 1 & 0\end{bmatrix}`$ |
| Crossed green/yellow wires | `Y` | $`\begin{bmatrix}0 & -i \\ i & 0\end{bmatrix}`$ |
| Straight blue/red wires | `Z` | $`\begin{bmatrix}1 & 0 \\ 0 & -1\end{bmatrix}`$ |
| Green ring | Overall phase `i` | $`iI = \begin{bmatrix}i & 0 \\ 0 & i\end{bmatrix}`$ |
| Yellow ring | Overall phase `-i` | $`-iI = \begin{bmatrix}-i & 0 \\ 0 & -i\end{bmatrix}`$ |
| Red ring | Overall phase `-1` | $`-I = \begin{bmatrix}-1 & 0 \\ 0 & -1\end{bmatrix}`$ |
| All-green X | `iX` | $`\begin{bmatrix}0 & i \\ i & 0\end{bmatrix}`$ |
| All-yellow X | `-iX` | $`\begin{bmatrix}0 & -i \\ -i & 0\end{bmatrix}`$ |
| All-red X | `-1X` | $`\begin{bmatrix}0 & -1 \\ -1 & 0\end{bmatrix}`$ |

## Other

On a whim, I had AI summarize our first big chat session about these things in a journal entry: [August 5, 2026](./Journal.md#august-5-2026--the-case-of-the-traveling-phase)

## License

Except where otherwise noted, the original content of this repository is licensed under the [Creative Commons Attribution 4.0 International license](./LICENSE). Third-party names, trademarks, and referenced works are not covered by this license.

> **Independent project:** This repository is not affiliated with, endorsed by, or sponsored by Quarks Interactive. *Quantum Odyssey* and "the Forge" are referenced for attribution and context; related names and trademarks belong to their respective owners.
