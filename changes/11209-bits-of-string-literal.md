In detail:

- **`$bits` of a string literal was 0 (#11209):** a Verilog string literal in `$bits` took the width of the string type, 0, with no message. It is now a vector of 8 bits a character, as it is in an expression (IEEE 1800-2017 5.9): `$bits("ABC")` is 24, `$bits("A")` is 8, as `$bits({"A", "B"})` already was (16). A string variable's width is unchanged (`packages/silinx-hdl/src/elab-call.js`).
