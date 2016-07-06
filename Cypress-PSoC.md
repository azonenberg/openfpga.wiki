# PSoC UDB Architecture

The architecture is shared between the three device families that currently use it.

* [PSoC 5LP Architecture TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-5lp-architecture-trm)
* [PSoC 4 Architecture TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-4100-and-4200-family-psoc-4-architecture-technical)
* [PSoC 3 Architecture TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-3-architecture-trm)

Quoth the 5LP Architecture TRM, §21.1:

> * For optimal flexibility, each UDB contains several components:
>   * ALU-based 8-bit datapath (DP) with an 8-word instruction store and multiple registers and FIFOs
>   * Two PLDs, each with 12 inputs, eight product terms and four macrocell outputs
>   * Control and status modules
>   * Clock and reset modules

The UDBs (Universal Digital Blocks, see [[UDB Registers]]), their routing infrastructure, and the DSI (Digital System Interconnect, see [[DSI Registers]]) are configured by using the ARM core to load memory-mapped registers. The documentation for these registers is in the Architecture TRM (linked above) and the Registers TRM for each family of PSoC.

* [PSoC 5LP Registers TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-5lp-registers-trm-technical-reference-manual)
* [PSoC 4 Registers TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-41004200-family-psoc-4-registers-trm-technical)
* [PSoC 3 Registers TRM](http://www.cypress.com/documentation/technical-reference-manuals/psoc-3-registers-trm)

Some PSoC Creator app notes and user guides describe the lower-level operation of the UDBs:

* Application Notes
  * [Digital Design Best Practices](http://www.cypress.com/documentation/application-notes/an81623-psoc-3-psoc-4-and-psoc-5lp-digital-design-best-practices)
  * [Implementing Programmable Logic Designs with Verilog](http://www.cypress.com/documentation/application-notes/an82250-psoc-3-psoc-4-and-psoc-5lp-implementing-programmable-logic)
  * [Designing PSoC Creator™ Components with UDB Datapaths](http://www.cypress.com/documentation/application-notes/an82156-psoc-3-psoc-4-and-psoc-5lp-designing-psoc-creator-components)
* User Guides
  * [Component Author Guide](http://www.cypress.com/documentation/component-datasheets/psoc-creator-component-author-guide)
  * [Universal Digital Block Editor Guide](http://www.cypress.com/documentation/component-datasheets/psoc-creator-universal-digital-block-udb-editor-guide)
  * [Datapath Configuration Tool User Guide](http://www.cypress.com/documentation/component-datasheets/psoc-creator-datapath-configuration-tool-user-guide)

## Related Patents

See [[Patent Excerpts]] for specific patent information.

Patent | Description
---|---
[US20080258760](https://www.google.com/patents/US20080258760) | System level interconnect with programmable switching
[US20080263319](https://www.google.com/patents/US20080263319) | Universal digital block with integrated arithmetic logic unit
[US20080263334](https://www.google.com/patents/US20080263334) | Dynamically configurable and re-configurable data path
[US5502403](https://www.google.com/patents/US5502403) | High speed configuration independent programmable macrocell
[US5799176](https://www.google.com/patents/US5799176) | Method and apparatus for providing clock signals to macrocells of logic devices
[US5966027](https://www.google.com/patents/US5966027) | Symmetric logic block input/output scheme
[US6134181](https://www.google.com/patents/US6134181) | Configurable memory block
[US6140853](https://www.google.com/patents/US6140853) | Digital phase detector and charge pump system reset and balanced current source matching
[US6275117](https://www.google.com/patents/US6275117) | Circuit and method for controlling an output of a ring oscillator
[US6338109](https://www.google.com/patents/US6338109) | Microcontroller development system and applications thereof for development of a universal serial bus microcontroller
[US6526470](https://www.google.com/patents/US6526470) | Fifo bus-sizing, bus-matching datapath architecture
[US6711226](https://www.google.com/patents/US6711226) | Linearized digital phase-locked loop
[US6864710](https://www.google.com/patents/US6864710) | Programmable logic device
[US6910126](https://www.google.com/patents/US6910126) | Programming methodology and architecture for a programmable analog system
[US6971004](https://www.google.com/patents/US6971004) | System and method of dynamically reconfiguring a programmable integrated circuit
[US7068205](https://www.google.com/patents/US7068205) | Circuit, method, and apparatus for continuously variable analog to digital conversion
[US7221187](https://www.google.com/patents/US7221187) | Programmable microcontroller architecture (mixed analog/digital)
[US8026739](https://www.google.com/patents/US8026739) | System level interconnect with programmable switching
[US8476928](https://www.google.com/patents/US8476928) | System level interconnect with programmable switching
[US8601254](https://www.google.com/patents/US8601254) | Configurable reset pin for input/output port
[US8639850](https://www.google.com/patents/US8639850) | Addressing scheme to allow flexible mapping of functions in a programmable logic array
[US8736303](https://www.google.com/patents/US8736303) | PSOC architecture
[WO2008131136A1](https://www.google.com/patents/WO2008131136A1) | Universal digital block interconnection and channel routing


# Development Kits

While these links in the tables below point to the Cypress website, they are often available through other distributors like [DigiKey](https://www.digikey.com/en/product-highlight/c/cypress/psoc-family) and [Mouser](http://www.mouser.com/cypress-psoc/).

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
