## DSI Interface Configuration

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

