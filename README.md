# `rattle-erasure`

Systematic **Cauchy Reed-Solomon $(k, m)$ Erasure Coding** over $\text{GF}(2^8)$ ($x^8 + x^4 + x^3 + x^2 + 1$) written in 100% pure Rattle with zero external dependencies.

## Features

- **Guaranteed-Invertible Systematic Cauchy Matrix**: Top $k \times k$ identity rows leave data shards unmodified while bottom $m \times k$ Cauchy parity rows guarantee every $k \times k$ surviving subset is invertible over $\text{GF}(2^8)$.
- **Arbitrary $m$-Shard Loss Recovery**: Reconstructs all missing data and parity shards from **any** $k$ surviving shards out of $k + m$, with parity integrity verification and payload splitting/joining helpers.

## License

Apache-2.0
