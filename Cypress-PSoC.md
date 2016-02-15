# PSoC UDB Architecture

The architecture is shared between the three device families that currently use it.

* [PSoC 5LP](http://www.cypress.com/documentation/technical-reference-manuals/psoc-5lp-architecture-trm)
* [PSoC 4](http://www.cypress.com/documentation/technical-reference-manuals/psoc-4100-and-4200-family-psoc-4-architecture-technical)
* [PSoC 3](http://www.cypress.com/documentation/technical-reference-manuals/psoc-3-architecture-trm)

Quoth the 5LP Architecture TRM, §21.1:

> * For optimal flexibility, each UDB contains several components:
>   * ALU-based 8-bit datapath (DP) with an 8-word instruction store and multiple registers and FIFOs
>   * Two PLDs, each with 12 inputs, eight product terms and four macrocell outputs
>   * Control and status modules
>   * Clock and reset modules

The UDBs and the DSI (PLD fabric) are configured by using the ARM core to load memory-mapped registers. The only available documentation for this is in the Registers TRM for each family of PSoC.

* [PSoC 5LP](http://www.cypress.com/documentation/technical-reference-manuals/psoc-5lp-registers-trm-technical-reference-manual)
* [PSoC 4](http://www.cypress.com/documentation/technical-reference-manuals/psoc-41004200-family-psoc-4-registers-trm-technical)
* [PSoC 3](http://www.cypress.com/documentation/technical-reference-manuals/psoc-3-registers-trm)

# Development Kits

While these links point to the Cypress website, they are often available through other distributors like DigiKey and Mouser.

The best value board for developing an open toolchain is currently the [CY8CKIT-059][CY8CKIT-059] at $10, due to the fact you get two separate PSoC 5LP chips in a single kit that normally cost ~$12 each.

## PSoC 5LP

Product | Description | Price
---|---|---:
[CY8CKIT-059][CY8CKIT-059] | PSoC® 5LP Prototyping Kit With Onboard Programmer and Debugger | $10
[CY8CKIT-050][CY8CKIT-050] | PSoC® 5LP Development Kit | $99

[CY8CKIT-059]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-059-psoc-5lp-prototyping-kit-onboard-programmer-and
[CY8CKIT-050]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-050-psoc-5lp-development-kit

## PSoC 4

Product | Description | Price
---|---|---:
[CY8CKIT-043][CY8CKIT-043] | PSoC® 4 M-Series Prototyping Kit | $10
[CY8CKIT-042][CY8CKIT-042] | PSoC® 4 Pioneer Kit | $25
[CY8CKIT-044][CY8CKIT-044] | PSoC® 4 M-Series Pioneer Kit | $25
[CY8CKIT-046][CY8CKIT-046] | PSoC® 4 L-Series Pioneer Kit | $49

[CY8CKIT-043]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-043-psoc-4-m-series-prototyping-kit
[CY8CKIT-042]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-psoc-4-pioneer-kit
[CY8CKIT-044]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-044-psoc-4-m-series-pioneer-kit
[CY8CKIT-046]: http://www.cypress.com/documentation/development-kitsboards/cy8ckit-046-psoc-4-l-series-pioneer-kit