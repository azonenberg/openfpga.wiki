## DSI Interface Configuration

##DSI Layout

The DSI blocks exist in a row below the 4x4 UDB Bank 0 and the 4x2 UDB Bank 1 as well as above UDB Bank 0 and 1.

    Top DSI's:    Bank0: DSI4(unconfirmed), DSI5, DSI6, DSI7    Bank1: DSI12, DSI13
    Bottom DSI's: Bank0: DSI0(unconfirmed), DSI1, DSI2, DSI3    Bank1: DSI8,  DSI9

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

