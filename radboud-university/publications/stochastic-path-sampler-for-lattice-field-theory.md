---
title: "Stochastic path sampler for lattice field theory"
authors:
  - "Shiyang Chen"
  - "Moxian Qian"
  - "Gert Aarts"
  - "Biagio Lucini"
  - "Kai Zhou"
year: 2026
journal: "Journal of High Energy Physics"
doi: "10.1007/jhep11(2026)164"
url: "https://doi.org/10.1007/jhep11(2026)164"
lab: "radboud-university"
faculty:
  - "Esther Aarts"
tags:
  - "publication"
  - "radboud-university"
abstract: |
  <jats:title>
                      A
                      <jats:sc>bstract</jats:sc>
                    </jats:title>
                    <jats:p>
                      In lattice field theory, target distributions are known only up to normalization,
                      <jats:inline-formula>
                        <jats:alternatives>
                          <jats:tex-math>$$ \\overset{\\sim }{\\pi}\\left(\\phi \\right)\\propto {e}^{-S\\left(\\phi \\right)} $$</jats:tex-math>
                          <mml:math xmlns:mml="http://www.w3.org/1998/Math/MathML">
                            <mml:mover>
                              <mml:mi>π</mml:mi>
                              <mml:mo>~</mml:mo>
                            </mml:mover>
                            <mml:mfenced>
                              <mml:mi>ϕ</mml:mi>
                            </mml:mfenced>
                            <mml:mo>∝</mml:mo>
                            <mml:msup>
                              <mml:mi>e</mml:mi>
                              <mml:mrow>
                                <mml:mo>−</mml:mo>
                                <mml:mi>S</mml:mi>
                                <mml:mfenced>
                                  <mml:mi>ϕ</mml:mi>
                                </mml:mfenced>
                              </mml:mrow>
                            </mml:msup>
                          </mml:math>
                        </jats:alternatives>
                      </jats:inline-formula>
                      , while the partition function is generally intractable. Markov chain Monte Carlo simulations often become inefficient near phase transitions or the continuum limit due to critical slowing down. In this work, we propose a novel sampler based on nonequilibrium thermodynamics, called Stochastic Path Sampler (SPS), which can generate configurations for the unnormalized target distribution and without a need for training data. The central idea of the SPS is to establish a trajectory-level balance for learnable forward and backward stochastic dynamics between two equilibrium states — the prior and target distributions. This is achieved by minimizing the path-space variational free energy, equivalently an entropy-production upper bound, defined by the log-ratio of forward and auxiliary backward trajectory measures, to enhance the reversibility of the forward and backward processes. The learned forward process provides independent proposals, which are subsequently corrected by an extended-space Independence Metropolis-Hastings step. In two-dimensional
                      <jats:italic>ϕ</jats:italic>
                      <jats:sup>4</jats:sup>
                      theory, we demonstrate that our neural sampler can achieve the same sampling quality as HMC but with a much shorter autocorrelation time in the pseudocritical region. This sampler offers a novel stochastic-quantization-inspired route to data-free proposal construction for lattice field theory by leveraging a variational free-energy principle derived from path-space irreversibility.
                    </jats:p>
fulltext_available: false
fulltext_source: "none"
created: "2026-11-23T20:57:46.550553"
---

# Stochastic path sampler for lattice field theory

## Abstract

<jats:title>
                    A
                    <jats:sc>bstract</jats:sc>
                  </jats:title>
                  <jats:p>
                    In lattice field theory, target distributions are known only up to normalization,
                    <jats:inline-formula>
                      <jats:alternatives>
                        <jats:tex-math>$$ \overset{\sim }{\pi}\left(\phi \right)\propto {e}^{-S\left(\phi \right)} $$</jats:tex-math>
                        <mml:math xmlns:mml="http://www.w3.org/1998/Math/MathML">
                          <mml:mover>
                            <mml:mi>π</mml:mi>
                            <mml:mo>~</mml:mo>
                          </mml:mover>
                          <mml:mfenced>
                            <mml:mi>ϕ</mml:mi>
                          </mml:mfenced>
                          <mml:mo>∝</mml:mo>
                          <mml:msup>
                            <mml:mi>e</mml:mi>
                            <mml:mrow>
                              <mml:mo>−</mml:mo>
                              <mml:mi>S</mml:mi>
                              <mml:mfenced>
                                <mml:mi>ϕ</mml:mi>
                              </mml:mfenced>
                            </mml:mrow>
                          </mml:msup>
                        </mml:math>
                      </jats:alternatives>
                    </jats:inline-formula>
                    , while the partition function is generally intractable. Markov chain Monte Carlo simulations often become inefficient near phase transitions or the continuum limit due to critical slowing down. In this work, we propose a novel sampler based on nonequilibrium thermodynamics, called Stochastic Path Sampler (SPS), which can generate configurations for the unnormalized target distribution and without a need for training data. The central idea of the SPS is to establish a trajectory-level balance for learnable forward and backward stochastic dynamics between two equilibrium states — the prior and target distributions. This is achieved by minimizing the path-space variational free energy, equivalently an entropy-production upper bound, defined by the log-ratio of forward and auxiliary backward trajectory measures, to enhance the reversibility of the forward and backward processes. The learned forward process provides independent proposals, which are subsequently corrected by an extended-space Independence Metropolis-Hastings step. In two-dimensional
                    <jats:italic>ϕ</jats:italic>
                    <jats:sup>4</jats:sup>
                    theory, we demonstrate that our neural sampler can achieve the same sampling quality as HMC but with a much shorter autocorrelation time in the pseudocritical region. This sampler offers a novel stochastic-quantization-inspired route to data-free proposal construction for lattice field theory by leveraging a variational free-energy principle derived from path-space irreversibility.
                  </jats:p>

## Links

- DOI: [10.1007/jhep11(2026)164](https://doi.org/10.1007/jhep11(2026)164)
- URL: [Link](https://doi.org/10.1007/jhep11(2026)164)

## Faculty

- [[radboud-university/faculty#esther-aarts|Esther Aarts]]
