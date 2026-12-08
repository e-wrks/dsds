# Domain-Specific Database Solutions in CoD

The [working paper](papers/DSDS.md) asks how a domain team can share indexed data and typed data manipulation operations while specifying which updates commit together. Its [application guide](docs/BuildingADatabaseServiceInCoD.md) follows two orders competing for the final foldout, recovery after a lost reply, and a later catalog correction.

The [saved-catalog CoD example](examples/saved-catalog/native-saved-catalog-rows.cod) publishes and reopens an immutable catalog, then lends a selected row to a C callback. Its [native observer](examples/saved-catalog/native-saved-catalog-rows-observer.c) uses the generated provider header and bootstrap runtime interfaces. Together they exercise the storage and borrowing part of the design. The guide specifies separate acceptance cases for transactional reservations, retry and convergence. Those service operations remain research work.

The language-level [DBMR contract](https://github.com/e-wrks/cod-lang/blob/main/design/ConstructionAndAcquisition.md#dbmr-modes) defines publication and opening. The planned `e-wrks/cod-seed` bootstrap repository will publish milestone GitHub Releases.

For working papers, the abstract states the programming-language question, the proposed answer and what the paper shows. The conclusion states the guarantee or design choice that follows, its conditions, and what remains open.

Propose changes and record user decisions in this repository’s [issues](https://github.com/e-wrks/dsds/issues) and [pull requests](https://github.com/e-wrks/dsds/pulls).
