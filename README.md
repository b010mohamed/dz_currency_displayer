# Algerian Cash Machine

A visual currency helper designed to make everyday payments in Algeria easier to understand, especially for visitors and anyone unfamiliar with local money expressions.

Instead of only showing a converted number, the website shows **which Algerian banknotes and coins to hand over, and how many of each are needed**.

> **Project status:** Idea / planning stage. This README describes the intended first version; the denomination list, slang dictionary, and image collection still need to be verified and completed.

## The problem

In Algeria, people commonly switch between dinars, centimes, and colloquial expressions when talking about prices. For example, someone might say **"30k"** or **"30 ألف"** when they mean **300 DA**.

This can be confusing for visitors and even for Algerians who are not used to a particular way of expressing amounts. A numeric conversion alone is not always enough: people may also need to see what the money looks like.

## The idea

The user enters an amount, and the website:

1. Interprets the amount using the selected input mode.
2. Converts it into Algerian dinars (DA).
3. Breaks the amount down into available banknotes and coins.
4. Displays an image of each denomination with the quantity to give.
5. Shows the final total in DA so the user can check the result.

### Example

Input: `30k` (Algerian slang)

Interpreted amount: **300 DA**

Suggested cash:

| Denomination | Quantity |
| ---: | ---: |
| 200 DA | ×1 |
| 100 DA | ×1 |
| **Total** | **300 DA** |

The real interface should show pictures of the corresponding notes or coins next to these quantities.

## Input modes

The planned input selector has three modes:

| Mode | Example input | Interpreted amount |
| --- | --- | ---: |
| **Algerian slang** (default) | `30k` / `30 ألف` | 300 DA |
| **Dinars (DA)** | `300` | 300 DA |
| **Centimes (سنتيم)** | `30000` | 300 DA |

The slang mode should understand common local expressions and variants. The exact vocabulary and values must be checked with Algerian speakers before being treated as final.

## Denominations

The cash breakdown should support both banknotes and coins, not banknotes alone. It should include the **1 DA coin** and other valid denominations once the denomination list has been verified.

Each denomination will need:

- Its value in DA.
- Its type (banknote or coin).
- A clear image of the front, or another consistent visual representation.
- A display label.

The denomination list should be maintained as project data so it can be updated without redesigning the interface.

## Main features planned

- **Slang-first input:** Algerian colloquial money expressions are the default.
- **Alternative units:** Switch between slang, DA, and centimes.
- **Visual cash breakdown:** Show denomination pictures and quantities.
- **Clear conversion:** Always show the interpreted amount in DA.
- **Input validation:** Explain when an amount is invalid, incomplete, or ambiguous.
- **Responsive layout:** Usable on phones as well as desktop screens.

## Calculation approach

The amount should first be normalized into a single internal unit, preferably centimes or a precise integer representation, to avoid rounding errors. The cash breakdown can then calculate how many of each available denomination are needed.

A greedy approach may be sufficient for the final denomination set, but it should be tested against all supported amounts. If it does not always produce a valid or minimum-note/coin result, use a different approach. The result must never silently suggest an incorrect total.

## Important cases to handle

- Different ways of writing the same slang expression.
- Spaces, punctuation, and letter variations in user input.
- Amounts entered in the wrong mode.
- Expressions with more than one possible meaning.
- Amounts that cannot be represented exactly using the supported denominations.
- Large values and zero or negative inputs.

When an expression is ambiguous, the website should ask the user to choose an interpretation instead of guessing.

## Suggested development milestones

1. **Research the language:** Collect common Algerian money expressions and verify their exact values with speakers from different regions.
2. **Verify denominations:** Make a complete, accurate list of currently usable banknotes and coins, including reference images.
3. **Define input rules:** Decide how slang, DA, and centimes are written and interpreted.
4. **Build the calculator:** Convert input to DA and calculate a valid cash breakdown.
5. **Build the visual result:** Display denomination images, quantities, and the total.
6. **Test with real examples:** Ask Algerians and foreign visitors to try realistic prices and report confusing expressions.

## Scope for the first version

Keep the first version focused: one amount in, one clear visual cash breakdown out. Currency exchange rates, payments, accounts, and other financial services are outside the initial scope.

## Contributions and feedback

This is currently a solo project. Suggestions are welcome, especially corrections to Algerian slang, denomination values, and confusing real-world examples.

---

**Working title:** Algerian Cash Machine  
**Core idea:** Understand the amount. See the cash. Pay with confidence.
