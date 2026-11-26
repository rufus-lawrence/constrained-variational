# Penalised and constrained geodesics: numerical example

This repository contains the code for the numerical example in

> R. Lawrence, A. Wodecki, J. Aspman and J. Mareček, *Penalised and constrained geodesics in geometric control theory*, arXiv:XXXX.XXXXX.

The notebook `martinet_shooting.ipynb` reproduces Section 5 of the paper, including Figure 1 and every number quoted in Sections 5.3 and 5.4.

## The example

A body propels itself by changing its shape $(x, y)$, while a uniform background flow carries it along a line, $z$. Its position follows its shape through a reconstruction equation, so its velocities are constrained to the Martinet distribution

$$
D = \ker\theta, \qquad \theta = dz - \tfrac{1}{2}y^2\,dx,
$$

with the metric $g = e^{2\alpha y}\,dx^2 + dy^2 + \theta^2$. The task is to change shape from $(0,0)$ to $(L,0)$ without net motion relative to the fluid. In coordinates moving with the flow, the minimiser is the curve $\bar\xi(t) = (Lt, 0, 0)$. For $\alpha \neq 0$ this curve is **strictly abnormal**: it is not a solution of the normal (Lagrange multiplier) equations, so shooting for normal extremals cannot find it.

The paper's approach is to drop the constraint and penalise motion transverse to $D$ with a parameter $q$. The resulting soft-constrained problems are geodesic problems for the penalised metric $g_q = e^{2\alpha y}\,dx^2 + dy^2 + q\,\theta^2$, and their minimisers converge to the constrained minimiser as $q \to \infty$.

The notebook compares the two approaches with the same shooting routine, changing only the Hamiltonian:

- **Soft-constrained problems** ($q = 10, \dots, 10^8$): solved to machine precision by multiple shooting with continuation in $q$. The solutions converge to $\bar\xi$, the slip stays below the paper's a priori bound, and the multiplier $|p_z|$ grows like $q^{1/3}$.
- **Hard-constrained problem**: normal shooting has no solution near $\bar\xi$. No initial guess converges, and the closest a normal extremal gets to the target tends to zero only as $|p_z| \to \infty$.

Two further checks support the shooting results:

- direct minimisation of a discretised energy, without the Hamiltonian system;
- a multi-start test of minimality: 160 random initial curves, of which 151 converge, all to the same solution.

## Contents

| File | Description |
|---|---|
| `martinet_shooting.ipynb` | The notebook, with outputs saved |
| `martinet_shooting.pdf`, `martinet_shooting.png` | Figure 1 of the paper, written by §5 of the notebook |

| Notebook section | Content | Paper |
|---|---|---|
| §1 | Problem, Hamiltonians and Hamilton's equations | §5.1 |
| §2 | Multiple-shooting routine, with Jacobians from the variational equations | §5.3 |
| §3a | Soft-constrained problems, $q = 1, \dots, 10^8$ | §5.4, Fig. 1(a, b) |
| §3b | Why multiple rather than single shooting | §5.3 |
| §3c | Independent check by direct minimisation | §5.3 |
| §3d | Multi-start check of minimality | §5.3 |
| §4 | Normal shooting for the hard-constrained problem | §5.4, Fig. 1(c) |
| §5 | Figure 1 | Fig. 1 |
| §6 | Every number quoted in the text | §5.3–5.4 |
| §7 | Notes, including a control experiment with $\alpha = 0$ | |

## Requirements

- Python 3
- NumPy 2.0 or later (the notebook uses `np.trapezoid`)
- SciPy
- Matplotlib
- Jupyter

Tested with Python 3.13, NumPy 2.5, SciPy 1.18 and Matplotlib 3.11.

```bash
pip install "numpy>=2.0" scipy matplotlib jupyter
```

## Running

Open the notebook in Jupyter and run all cells, or execute it from the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace martinet_shooting.ipynb
```

A full run takes about 10 minutes. The figure files are written to the working directory.

The parameters are set in the first code cell: $\alpha = L = 1$, as in the paper. Setting `alpha = 0` gives the flat Martinet metric, for which $\bar\xi$ is a normal extremal and normal shooting converges immediately: a useful control experiment.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{LawrenceWodeckiAspmanMarecek,
  author  = {Lawrence, Rufus and Wodecki, Ale\v{s} and Aspman, Johannes and Mare\v{c}ek, Jakub},
  title   = {Penalised and constrained geodesics in geometric control theory},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```

## Licence

[MIT](LICENSE)

## Acknowledgements

This work was partly funded by the European Union under the project ROBOPROX (reg. no. CZ.02.01.01/00/22\_008/0004590).
