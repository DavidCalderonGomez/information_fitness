# Rate-Distortion Function \(R(D)\)

\(R(D)\) for a binary environment sensed through a general binary channel, computed with the procedure of Moffett & Eckford, PRE **105**, 014403 (2022), Sec. VII.

## Procedure

1. **Inner optimization:** Compute \(\Omega^*[q_{\mathrm{env}},q_{\mathrm{in}}]\) numerically on a finite grid of \((e_0,e_1)\) pairs. Every grid point requires its own inner optimization over the strategy \(\pi\) (the *bilevel* part, Eqs. 18–20).

2. **Interpolation:** Linearly interpolate the grid values to obtain \(\widetilde{\Omega}^*(e_0,e_1)\) on \([0,1/2]^2\).

3. **Outer optimization:** For each \(D\), minimize \(I(C;Y)\) over \((e_0,e_1)\), subject to

   \[
   \widetilde{\Omega}^*(e_0,e_1)\leq D.
   \]

   The resulting minimum, as a function of \(D\), is \(R(D)\) (Eq. 11).

## Notation (paper)

The Markov chain is

\[
X \longrightarrow C \longrightarrow Y \longrightarrow \hat{X}.
\]

| Variable | Meaning | Parameters |
|---|---|---|
| \(x\) | Environment: \(0=\text{slow}\), \(1=\text{fast}\) | \(p=P(x=0)\) |
| \(c\) | Cue | \(q_{\mathrm{env}}(1\mid 0)=g_0,\quad q_{\mathrm{env}}(0\mid 1)=g_1\) |
| \(y\) | Internal state | \(q_{\mathrm{in}}(1\mid 0)=e_0,\quad q_{\mathrm{in}}(0\mid 1)=e_1\) (the genotype) |
| \(\hat{x}\) | Phenotype: \(0=\text{planktonic}\), \(1=\text{biofilm}\) | Strategy \(\pi(\hat{x}\mid y)\) |

The growth factor is \(w[x,\hat{x}]\).

**Logarithms:** All logarithms are base 2 (bits).
