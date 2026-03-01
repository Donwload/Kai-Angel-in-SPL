# 🎭 Kai Angel - Shakespeare Programming Language

A program written in **Shakespeare Programming Language (SPL)** that outputs the text `Kai Angel`.

## 📌 Description

This project demonstrates the capabilities of the esoteric programming language SPL, where code is structured as a Shakespearean play.

### 🎨 How SPL Works
- Characters = Variables
- Dialogues = Operations
-  `Speak thy mind!` or `Speak your mind!` = Output value in ASCII

#### Adjectives
Adjectives multiply the base value by 2, regardless of whether they are positive, negative, or neutral:
| Adjectives | Multiplier | 
| --- | --- | 
| a cat | ×1 (2⁰) | 
| a big cat | ×2 (2¹) | 
| a big brave cat | ×4 (2²)| 
| a big brave handsome cat | ×8 (2³) | 
| a big brave handsome noble cat| ×16 (2⁴) |

#### Nouns
Nouns provide the base value (+1 or -1 depending on their type):
| Noun type	| Examples | Base value |
| --- | --- | --- | 
| Positive	| `King`, `hero`, `Lord`, `angel`	| +1 | 
| Negative	| `devil`, `coward`, `hog`, `rat`	| -1 | 
| Neutral	| `cat`, `hamster`, `tree`	| +1 | 

#### Operations
| Operation	| Syntax	| Example | 
| --- | --- | --- | 
| **Addition**	| `the sum of X and Y` | `X + Y` | 
| **Subtraction**	| `the difference between X and Y`	| `X - Y` | 
| **Multiplication**	| `the product of X and Y`	| `X × Y` | 
| **Division**	| `the quotient between X and Y`	| `X ÷ Y` | 
| **Assignment** | `Thou art as [adj] as X`	| `value = X` | 

#### Example Calculation
```shakespeare
Thou art as noble as the sum of a big brave handsome cat and a cat!
```

## 🚀 Usage

```bash
# SPL interpreter required
shakespeare run test.spl
```
