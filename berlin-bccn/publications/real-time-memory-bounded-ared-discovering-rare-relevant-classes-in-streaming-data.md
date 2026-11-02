---
title: "Real-Time Memory-Bounded A/RED: Discovering Rare Relevant Classes in Streaming Data"
authors:
  - "Rohan Loveland"
  - "Nathaniel Clark"
  - "Jason Gentile"
  - "Christopher Ritter"
year: 2026
journal: "International Journal of Semantic Computing"
doi: "10.1142/s1793351x26450029"
url: "https://doi.org/10.1142/s1793351x26450029"
lab: "berlin-bccn"
faculty:
  - "Petra Ritter"
tags:
  - "publication"
  - "berlin-bccn"
abstract: |
  <jats:p>
                      We present a memory-bounded, real-time Anomalous/Relevant Event Detection (A/RED) system for indefinitely long data streams. Extending prior work, our algorithm maintains bounded memory using a circular buffer of queried points and accelerates nearest-neighbor search via ball trees, reducing complexity from O(n
                      <jats:sup>2</jats:sup>
                      ) to O(d log(n) + kd) per point. Small clusters are periodically merged to control model size, while a tunable paranoia parameter κ regulates query rate. Evaluated on synthetic (NICE), skewed MNIST, Extended MNIST (EMNIST), and industrial inspection (MVTec) datasets as streams, A/RED achieves near-perfect relevant recall and query precision on well-separated data, and significantly outperforms random querying on realworld distributions — discovering rare relevant classes with reduced user burden. This work enables scalable, human-in-the-loop anomaly detection in continuous, high-volume sensor environments.
                    </jats:p>
fulltext_available: false
fulltext_source: "none"
created: "2026-11-02T19:16:03.469610"
---

# Real-Time Memory-Bounded A/RED: Discovering Rare Relevant Classes in Streaming Data

## Abstract

<jats:p>
                    We present a memory-bounded, real-time Anomalous/Relevant Event Detection (A/RED) system for indefinitely long data streams. Extending prior work, our algorithm maintains bounded memory using a circular buffer of queried points and accelerates nearest-neighbor search via ball trees, reducing complexity from O(n
                    <jats:sup>2</jats:sup>
                    ) to O(d log(n) + kd) per point. Small clusters are periodically merged to control model size, while a tunable paranoia parameter κ regulates query rate. Evaluated on synthetic (NICE), skewed MNIST, Extended MNIST (EMNIST), and industrial inspection (MVTec) datasets as streams, A/RED achieves near-perfect relevant recall and query precision on well-separated data, and significantly outperforms random querying on realworld distributions — discovering rare relevant classes with reduced user burden. This work enables scalable, human-in-the-loop anomaly detection in continuous, high-volume sensor environments.
                  </jats:p>

## Links

- DOI: [10.1142/s1793351x26450029](https://doi.org/10.1142/s1793351x26450029)
- URL: [Link](https://doi.org/10.1142/s1793351x26450029)

## Faculty

- [[berlin-bccn/faculty#petra-ritter|Petra Ritter]]
