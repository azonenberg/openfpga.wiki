## UDB Register mapping

[![UDB Register Mapping](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Register-Mapping.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Register-Mapping.svg)

Source: [PSoC 5LP Architecture TRM: Figure 22-5. UDB Register Mapping](http://www.cypress.com/file/123561/download#page=222&zoom=auto,-336,424)

[![UDB Array Base Addresses](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Array-Base-Addresses.svg)](https://cdn.rawgit.com/wiki/azonenberg/openfpga/images/UDB-Array-Base-Addresses.svg)

Source: [PSoC 5LP Architecture TRM: Figure 22-6. UDB Array Base Addresses](http://www.cypress.com/file/123561/download#page=223)

### Configuration Registers

#### UDB Bank Array

    2016-05-16 06:14 <cyrozap> In the first diagram, that 6400h address in Page 0 refers to address 0x40006400 and 0000h in Page 1 refers to address 0x40010000.
    2016-05-16 06:17 <cyrozap> There's 16 UDBs in bank 0 and 8 UDBs in bank 1, which adds 24 UDBs in the PSoC 5LP.
    2016-05-16 06:50 <pointfree> There are a lot of registers in the Registers TRM that start with B[0..3]_
    2016-05-16 06:51 <pointfree> I can mostly figure out their suffixes but I'm not sure what B[0..3] means. Are there 4 banks of something?
    2016-05-16 06:52 <cyrozap> pointfree: Yes, 4 banks of UDBs max. Only B0 and B1 are used.

UDBs are organized in the following manner:

    B[0..3]_P[0..7]_U[0..1]_*

...and (these UDB pairs) are addressed like so:

    ((0x40010000 + [0..3 * 0x1000]) + [0..7 * 0x200])

`B[0..3]_` refers to the UDB bank. Only bank 0 and 1 are used.

`P[0..7]_` refers to the UDB pair. Bank 0 goes from pair 0 through pair 7. Bank 1 only goes from pair 2 to pair 5. These add up to the `2*4+2*8=24` total UDBs in the PSoC 5LP.

`U[0..1]_` naturally, each UDB pair contains 2 UDBs.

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
