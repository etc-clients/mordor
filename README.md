# Mordor

Mordor is the proof of work testnet of Ethereum Classic.

### Metadata

* Status: launched
* Chain ID: `63`
* Network ID: `7`
* Consensus: proof of work. Ethash up to block 2,519,999, Etchash ([ECIP-1099](https://ecips.ethereumclassic.org/ECIPs/ecip-1099)) from block 2,520,000.
* Genesis: Oct/03, 2019, 22:31:55 UTC
  * Linux epoch time: 1570141915
  * Hash: `0xa68ebde7932eccb177d38d55dcc6461a019dd795a681e59b5a3e4f3a7259a3f1`

### Forks

| Fork | Block | Specification |
| --- | ---: | --- |
| Frontier to Atlantis | 0 | [ECIP-1054](https://ecips.ethereumclassic.org/ECIPs/ecip-1054) and the forks before it |
| Agharta | 301,243 | [ECIP-1056](https://ecips.ethereumclassic.org/ECIPs/ecip-1056) |
| Phoenix | 999,983 | [ECIP-1088](https://ecips.ethereumclassic.org/ECIPs/ecip-1088) |
| Thanos | 2,520,000 | [ECIP-1099](https://ecips.ethereumclassic.org/ECIPs/ecip-1099) |
| Magneto | 3,985,893 | [ECIP-1103](https://ecips.ethereumclassic.org/ECIPs/ecip-1103) |
| Mystique | 5,520,000 | [ECIP-1104](https://ecips.ethereumclassic.org/ECIPs/ecip-1104) |
| Spiral | 9,957,000 | [ECIP-1109](https://ecips.ethereumclassic.org/ECIPs/ecip-1109) |

Mordor has no difficulty bomb: it is removed at genesis.

Other parameters:

* Monetary policy ([ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017)): eras of 2,000,000 blocks, from block 0.

### Files

* [`metadata/genesis.json`](metadata/genesis.json): the genesis block and the fork blocks, in the [Ethereum Classic genesis file format](https://github.com/etc-clients#ethereum-classic-genesis-file-format).
* [`metadata/enodes.yaml`](metadata/enodes.yaml): bootnodes.
* [`metadata/enrtree.txt`](metadata/enrtree.txt): the node list for DNS discovery ([EIP-1459](https://eips.ethereum.org/EIPS/eip-1459)).

## License

CC0 1.0 Universal. See [`LICENSE`](./LICENSE).
