# Data Representation

**Category:** Pre Security / Fundamentals
**Date Completed:** 2026-12-15
**Room Link:** [TryHackMe - Data Representation](https://tryhackme.com/room/datarepresentation)

## Room Overview

Learned how computers represent numbers and colors using different numeral systems (Decimal, Binary, Hexadecimal). This is crucial for understanding how data is stored and transmitted at the lowest level.

## Key Concepts Learned

1. **Number Systems:**
   - **Decimal (Base-10):** Everyday numbers (0-9). Each position is a power of 10.
   - **Binary (Base-2):** Computer language (0 and 1). Each position is a power of 2.
   - **Hexadecimal (Base-16):** Shorthand for binary (0-9, A-F). Each position is a power of 16. 4 bits = 1 hex digit.

2. **Conversions:**
   - **Binary to Decimal:** Multiply each bit by 2 to the power of its position (starting from 0 on the right).
   - **Hex to Decimal:** Multiply each digit by 16 to the power of its position.
   - **RGB Colors:** Represented as Hex codes (e.g., `#FFFFFF` where FF=Red, FF=Green, FF=Blue).

## Practical Answers (Task 3)

- What is the hexadecimal FF in binary? **1111 1111**
- What is the hexadecimal AB in decimal? **171** *(A=10, B=11 -> 10×16 + 11 = 171)*
- Convert the hexadecimal FFFFFF to decimal, rounded to nearest million? **17 Million** *(Exact: 16,777,215)*

## Tools Used

- TryHackMe built-in Color Decoder site.

## Key Takeaways

- Hexadecimal is heavily used in cybersecurity (e.g., file hashes, memory addresses, packet headers).
- Understanding bitwise operations and base conversions is essential for low-level analysis.
