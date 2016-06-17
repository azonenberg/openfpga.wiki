# Macrocell Architecture

[![Macrocell Architecture](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/Macrocell-Architecture.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/Macrocell-Architecture.svg)

Source: [PSoC 5LP Architecture TRM: Figure 21-3. Macrocell Architecture](http://www.cypress.com/file/123561/download#page=178)

# Register Map

The following information comes from the [registers TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-5lp-registers-trm-technical-reference-manual).

* `COEN` and `CONST` are controlled by the `B[0..3]_P[0..7]_U[0..1]_MC_CFG_CEN_CONST` registers.
* `XORFB[1:0]` is controlled by the `B[0..3]_P[0..7]_U[0..1]_MC_CFG_XORFB` registers.
* `RSEL` and `SSEL` are controlled by the `B[0..3]_P[0..7]_U[0..1]_MC_CFG_SET_RESET` registers.
* `BYP` is controlled by the `B[0..3]_P[0..7]_U[0..1]_MC_CFG_BYPASS` registers.
