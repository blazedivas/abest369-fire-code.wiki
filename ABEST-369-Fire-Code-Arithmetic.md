# Fire Arithmetic — Manual Order

ABEST 369 Fire Code uses Manual Order Arithmetic (MOA), a chronological arithmetic evaluation system.

Unlike conventional programming languages that prioritize multiplication and division over addition and subtraction, Fire Code processes arithmetic operations from left to right in the order specified by the programmer.

All fundamental arithmetic operators have equal precedence.

## Example

```fire
[(va(si, compute, 10 + 5 * 2))] (of)
```

Execution:

1. 10 + 5 = 15
2. 15 * 2 = 30

Output: 30

Fire Arithmetic does not automatically apply PEMDAS or BODMAS precedence.

The Manual Order Arithmetic standard is intended for the Fire compiler, interpreter, native virtual machine, Atomic Coding Studio and Niobium Sheet calculator.

Copyright © 2026 Donesha “Rochelle Blaze” Stancil-Potts.

All Rights Reserved.