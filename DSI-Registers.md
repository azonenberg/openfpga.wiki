## DSI Interface Configuration

##DSI Layout

The DSI blocks exist in two rows either above or below the 4x4 UDB Bank 0 and the 4x2 UDB Bank 1. UDB pairs are directly above or below their corresponding DSI blocks in the same order.

                  PRT6   PRT2                 PRT1,   PRT5
    Top DSI's:    DSI4,  DSI5,  DSI6,  DSI7,  DSI12,  DSI13
                     B0_P4, B0_P5, B0_P6, B0_P7, B1_P4, B1_P5
                     B0_P0, B0_P1, B0_P2, B0_P3, B1_P2, B1_P3,
    Bottom DSI's: DSI0,  DSI1,  DSI2,  DSI3,  DSI8,  DSI9
                  PRT4   PRT0                 PRT15  PRT12&3

There is connectivity across DSI's over or under different UDB Banks but not across internal UDB array routing of different UDB Banks. If you want to get two inputs from PRT1, implement an XOR gate in B1_P4, and then route the output to PRT2, you will need to route your output of B1_P4 back into the DSI to get to DSI5 and PRT2.

Continuing the scheme of numbering starting from the bottom left, register names containing `U0` indicate the bottom UDB in a pair. `U1` indicates the top UDB in a pair.

###DSI to Pin I/O
An output pin can be [configured to be driven by 4 of the 8 available DSIs](http://www.cypress.com/file/136211/download#page=414) using PRTx_OUT_SEL0 and PRTx_OUT_SEL1 (Bank 0 has 4 top DSIs and 4 bottom DSIs).

Input *ports* are [connected directly](http://www.cypress.com/file/302956/download#page=158&zoom=auto,-104,224) to a fixed DSI. Each port is associated with a single DSI block. The [registers of the DSI PI Tiles](http://www.cypress.com/file/136211/download#page=1595):

    DSI[0..15]_DSIINP0
    DSI[0..15]_DSIINP1
    DSI[0..15]_DSIINP2
    DSI[0..15]_DSIINP3
    DSI[0..15]_DSIINP4
    DSI[0..15]_DSIINP5

work like the [PLD PI tiles](https://github.com/azonenberg/openfpga/wiki/UDB-Routing-Configuration#pld-port-interface-pi-tiles). Each bit represents an input pin of the DSI's corresponding port for top row DSIs these bits are spread out over the bottom nybles of the aforementioned registers (but flipped). The high nyble is not implemented in top DSI blocks. For the bottom DSI blocks, same thing except the high nyble is used (not flipped) and the low nyble is not implemented.

