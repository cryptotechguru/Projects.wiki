# Summary

[OCEAN](https://github.com/project-ocean) stands for Open Crypto Equity Assets Network, a new blockchain forked from Equibit.

The codebase is forked from [Bitcoin 0.16.3](https://github.com/bitcoin/bitcoin/releases/tag/v0.16.3). Like Equibit this blockchain has a different genesis block which makes it an alt-coin rather than a bitcoin blockchain fork like [BCH](https://www.bitcoincash.org/) and [BSV](https://bitcoinsv.io/).

Besides the rebranding, OCEAN implemented three major modifications to Bitcoin:
* The block subsidy follows a logistic curve rather than exponential decay (halving)
* The difficulty adjustment algorithm was replace with Dark Gravity Wave
* Everywhere double SHA-256 hashing was used was replaced by (single) [SHA-3](https://en.wikipedia.org/wiki/SHA-3) hashing (which is not identical to Keccak)
  * block hash
  * transaction ID
  * script hashing
  * Merkle tree