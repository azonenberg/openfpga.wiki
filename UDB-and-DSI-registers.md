## UDB Register mapping

[![UDB Register Mapping](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Register-Mapping.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Register-Mapping.svg)

Source: [PSoC 5LP Architecture TRM: Figure 22-5. UDB Register Mapping](http://www.cypress.com/file/123561/download#page=222&zoom=auto,-336,424)

[![UDB Array Base Addresses](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Array-Base-Addresses.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Array-Base-Addresses.svg)

Source: [PSoC 5LP Architecture TRM: Figure 22-6. UDB Array Base Addresses](http://www.cypress.com/file/123561/download#page=223)

Page 0 address 6400h refers to memory address 0x40006400 and Page 1 address 0000h refers to memory address 0x40010000.

### Configuration Registers

#### UDB Bank Array

UDBs are organized in the following manner:

    B[0..3]_P[0..7]_U[0..1]_*

...and (these UDB pairs) are addressed like so:

    ((0x40010000 + [0..3 * 0x1000]) + [0..7 * 0x200])

`B[0..3]` refers to the UDB bank number. Only bank 0 and 1 are used.

`P[0..7]` refers to the UDB pair number in the bank.

`U[0..1]` naturally, each UDB pair contains 2 UDBs.

Bank 0 has 8 UDB pairs (numbered 0 through 7), but bank 1 only has 4 pairs (numbered 2 through 5). Since each pair contains 2 UDBs, this adds up to the maximum number of 24 UDBs in the PSoC 5LP.

##### UDB Pair Configuration

UDBs are organized in pairs and mapped to 128 bytes each. The `_HC[0..127]` offsets most likely map to the bytes within a UDB.

    _HC[0..127]

[![UDB Pair Configuration Address Map](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Pair-Configuration-Address-Map.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Pair-Configuration-Address-Map.svg)

Source: [PSoC 5LP Architecture TRM: Figure 21-47. UDB Pair Configuration Address Map](http://www.cypress.com/file/123561/download#page=214&zoom=auto,-390,722)

A UDB pair also has 128\*2=256 bytes of "UDB Pair Routing" for that UDB pair immediately after that UDB pair.

    _HV_L[0..15]
    _HV_R[0..15]

The Left and Right HV Tiles may refer to the left and right PLDs of a given UDB. The UDBs have 16-bit width and the low bytes must refer to PLD0 and the high bytes to PLD1 etc.

[![UDB Configuration Address Space](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Configuration-Address-Space.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Configuration-Address-Space.svg)

Source: [PSoC 5LP Architecture TRM: Figure 21-48. UDB Configuration Address Space](http://www.cypress.com/file/123561/download#page=214&zoom=auto,-336,515)

##### UDB Channel Interface Configuration

UDB Channel HS Tile Configuration

    B[0..3]_P[0..7]_ROUTE_HS[0..23]
    DSI[0..15]_HS[0..23]

There are 24 UDBs in a PSoC 5LP, so presumably the `*_HS[0..23]` offsets refer to each of the individual UDBs.

#### DSI Interface Configuration

#### Bank Control

### Working Registers

#### 8-Bit Working

#### 16-Bit Working

##### Concatenated

##### Default Access
