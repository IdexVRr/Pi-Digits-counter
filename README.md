# Pi Finder

Pi Finder is a simple browser app for exploring where numbers and short words appear in the first one million digits of pi. Enter a sequence, and the app finds its first match and shows the surrounding digits.

## How to use Pi Finder

1. Open `index.html` in a web browser with an internet connection.
2. In the search box, enter either a number, such as `1831`, or a word made of letters, such as `HI`.
3. Select **Find it** or press Enter.
4. Read the result. It shows the first matching position and highlights the matching digits in a short preview.

## Searching for numbers

Enter between one and twelve digits. The position is counted from the first digit after the decimal point: the `3` before the decimal is not included. For example, digit 1 is the `1` in `3.14159`.

## Searching for words

Words are converted to two-digit letter codes before searching:

| Letter | Code | Letter | Code |
| --- | --- | --- | --- |
| A | 01 | N | 14 |
| B | 02 | O | 15 |
| C | 03 | P | 16 |
| D | 04 | Q | 17 |
| E | 05 | R | 18 |
| F | 06 | S | 19 |
| G | 07 | T | 20 |
| H | 08 | U | 21 |
| I | 09 | V | 22 |
| J | 10 | W | 23 |
| K | 11 | X | 24 |
| L | 12 | Y | 25 |
| M | 13 | Z | 26 |

For example, `HI` becomes `08 09`. Pi Finder looks for that exact digit sequence, starting at a two-digit pair boundary. Letter searches are limited to twelve characters.

## Understanding the result

- **Digit position** tells you where a number first appears after the decimal point.
- **Letter-pair position** tells you which two-digit pair begins the encoded word. Pair 1 uses digits 1 and 2 after the decimal point.
- The preview displays nearby pi digits and highlights the match.
- If there is no match, Pi Finder reports that the sequence was not found in the first one million digits. It could occur later in pi.

## Data and internet access

The app loads a text file containing one million digits of pi from the public [eneko/Pi repository](https://github.com/eneko/Pi). An internet connection is required when the page loads. Pi Finder keeps the digit data in memory while the page remains open.
