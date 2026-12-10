# econ3916-lab10--Correlation-Causality
# Correlation & Causality: Confounders, Colliders and the Limits of Controls

## Objective

I used simulated worlds and the LaLonde job training data to show that a correlation alone does not reveal a causal effect, and that adding controls can help or hurt depending on where the control sits in the causal graph.

## Methodology

- I simulated three worlds (true causation, pure confounding and pure selection) so that all three show a correlation near 0.65, even though the true effects are 2.0, 0.0 and 0.0.
- I drew a confounder, a collider and a mediator as directed graphs with networkx.
- I controlled for a confounder to check that it recovers the true effect.
- I controlled for a collider to see what it does to two variables that are independent.
- I built an M-bias structure in which a control measured before treatment still biases the estimate.
- I wrote a small function, `coef_on_d()`, that returns the coefficient on the treatment for any list of controls. I used it to show that also controlling for one of the hidden causes (u1) closes the opened path again.
- I reproduced the LaLonde (1986) contrast: the randomised experiment against a comparison group from the CPS. I then measured how much of the gap covariate adjustment closes.

## Key Findings

- **Three worlds:** The correlations were 0.654, 0.664 and 0.632, so they look almost the same, but the true effects are 2.0, 0.0 and 0.0. A correlation of this size cannot tell the worlds apart.
- **Confounder vs collider:** Controlling for the confounder recovered the true effect. Controlling for the collider created a large, highly significant association of -0.592 between two variables whose true association is 0.
- **M-bias:** Controlling for W, which was measured before treatment, gave an estimate of -0.191, though the true effect is zero. When I also controlled for u1, the estimate went back to 0.009. A pre-treatment control is not automatically a safe control.
- **LaLonde:** The experimental estimate was $1,794. The naive CPS comparison gave -$8,498. With controls it was $699, which closes 89% of the gap. Controls moved the estimate most of the way to the experimental result, but not all of it.
