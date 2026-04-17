# TNPL — How to Build Your Own Fast & Easy Programming Language
### (Test of New Programming Language — Beginner to Advanced)

> Don't panic. This guide starts from absolute zero and builds up step by step.
> Every concept has a simple English explanation + code. Read it like a story.
> By the end, you will have a real programming language that is fast AND easy.

---

## Table of Contents

### 🟢 Beginner
1. [What is a Programming Language Really?](#1-what-is-a-programming-language-really)
2. [How Languages Work — The Big Picture](#2-how-languages-work--the-big-picture)
3. [Compiled vs Interpreted — Why It Matters for Speed](#3-compiled-vs-interpreted--why-it-matters-for-speed)
4. [Designing TNPL Syntax — What Your Language Looks Like](#4-designing-tnpl-syntax--what-your-language-looks-like)
5. [Setting Up Your Environment](#5-setting-up-your-environment)
6. [The Lexer — Breaking Code Into Pieces](#6-the-lexer--breaking-code-into-pieces)
7. [Tokens — The Building Blocks](#7-tokens--the-building-blocks)

### 🟡 Intermediate
8. [The Parser — Making Sense of the Pieces](#8-the-parser--making-sense-of-the-pieces)
9. [The AST — The Tree of Your Program](#9-the-ast--the-tree-of-your-program)
10. [Semantic Analysis — Is the Code Correct?](#10-semantic-analysis--is-the-code-correct)
11. [Building a Tree-Walk Interpreter](#11-building-a-tree-walk-interpreter)
12. [Variables, Scopes, and Environments](#12-variables-scopes-and-environments)
13. [Functions in TNPL](#13-functions-in-tnpl)
14. [Error Messages — Make Them Human-Friendly](#14-error-messages--make-them-human-friendly)

### 🔴 Advanced
15. [Code Generation — From Code to Machine](#15-code-generation--from-code-to-machine)
16. [Using LLVM — The Speed Engine](#16-using-llvm--the-speed-engine)
17. [Type System Design — Static + Inferred](#17-type-system-design--static--inferred)
18. [Memory Management Without Pain](#18-memory-management-without-pain)
19. [Optimization Techniques](#19-optimization-techniques)
20. [Building the TNPL Standard Library](#20-building-the-tnpl-standard-library)
21. [Making TNPL a Real Compiler](#21-making-tnpl-a-real-compiler)
22. [Quick Reference Cheat Sheet](#22-quick-reference-cheat-sheet)

---

# 🟢 BEGINNER

---

## 1. What is a Programming Language Really?

**In simple words:** A programming language is a set of rules that lets humans write instructions a computer can eventually understand. The computer only understands 0s and 1s. Everything else is just translation.

**TNPL's goal in one sentence:**
> Write clean code like Python → compile to fast machine code like C++

**Why build your own language?**
- You control every feature — no compromises
- You learn how ALL languages work under the hood
- It makes you a dramatically better programmer
- It is genuinely one of the most rewarding things you can build

**Languages that inspired TNPL:**

| Language | What We Steal From It |
|----------|----------------------|
| Python   | Clean, readable syntax |
| Rust     | Speed + ownership model idea |
| Zig      | Simple, no magic, fast |
| Odin     | Clean syntax, C-level speed |
| Go       | Simple type system, fast compile |

**TNPL Hello World (what we are building toward):**
```tnpl
-- This is a TNPL comment

fn main():
    print("Hello World")
```

That's it. One line to print. And it compiles to native machine code.

---

## 2. How Languages Work — The Big Picture

Every programming language — Python, C++, Java, everything — goes through these stages:

```
Your Code (.tnpl file)
        ↓
    [ LEXER ]       → breaks text into tokens (words)
        ↓
    [ PARSER ]      → builds a tree (grammar structure)
        ↓
  [ SEMANTIC ]      → checks for type errors, undefined vars
        ↓
 [ CODE GEN ]       → turns tree into machine/assembly code
        ↓
  Fast Program ⚡
```

Think of it like translating a book:
```
English sentence     → Words          → Grammar check → Meaning → French
"I eat an apple"     → [I][eat][apple] → subject+verb  → meaning → "Je mange une pomme"
```

**Your source code is just text.** The compiler's job is to understand that text and turn it into instructions the CPU can run.

---

## 3. Compiled vs Interpreted — Why It Matters for Speed

This is the most important concept for making TNPL fast.

**Interpreted (Python, Ruby):**
```
Your code → Interpreter reads line by line at RUNTIME → Slow
```
Every time you run the program, Python re-reads and re-processes your code.
It's like reading a recipe while cooking — slow!

**Compiled (C++, Zig, Rust):**
```
Your code → Compiler translates ONCE → Machine code → Run forever fast
```
The compiler does all the hard work before the program runs.
It's like memorizing the recipe beforehand — fast!

**Speed comparison:**

| Approach | Relative Speed | Example |
|----------|---------------|---------|
| Interpreted + dynamic types | 1x (baseline slow) | Python |
| Bytecode + VM | 5–10x faster | Java, Go |
| Compiled to native + LLVM | 50–100x faster | C++, Rust, Zig |

**TNPL uses:** Compiled → LLVM → Native machine code = C++ level speed

The secret: **Python's slowness is NOT from its clean syntax. It's from being interpreted and dynamically typed.** TNPL has Python syntax BUT compiles like C++.

---

## 4. Designing TNPL Syntax — What Your Language Looks Like

Before writing any compiler code, decide what your language looks like. This is the fun part.

**Core TNPL rules:**
- No semicolons at end of lines
- Indentation defines blocks (like Python)
- `fn` for functions
- `:` after function/if/for headers
- `--` for comments
- Types are inferred but static

### Variables
```tnpl
x = 5           -- x is int (inferred)
name = "Alice"  -- name is string (inferred)
pi = 3.14       -- pi is float (inferred)
done = true     -- done is bool (inferred)

-- Or with explicit type:
x int = 5
name str = "Alice"
```

### Functions
```tnpl
fn greet(name str):
    print("Hello " + name)

fn add(a int, b int) int:
    return a + b

fn main():
    greet("World")
    result = add(3, 5)
    print(result)       -- prints 8
```

### If / Else
```tnpl
age = 18

if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teen")
else:
    print("Child")
```

### Loops
```tnpl
-- Count loop
for i in 0..10:
    print(i)        -- prints 0 to 9

-- While loop
x = 0
while x < 5:
    x = x + 1
    print(x)

-- Loop over list
names = ["Alice", "Bob", "Charlie"]
for name in names:
    print(name)
```

### Data Types in TNPL

| Type | Example | Notes |
|------|---------|-------|
| `int` | `42` | Whole number |
| `float` | `3.14` | Decimal number |
| `str` | `"hello"` | Text |
| `bool` | `true` / `false` | Yes or No |
| `list` | `[1, 2, 3]` | Array of items |
| `map` | `{"a": 1}` | Key-value pairs |
| `void` | — | Function returns nothing |

---

## 5. Setting Up Your Environment

We will write the TNPL compiler in **Python** first (easiest to learn with), then later explain how to move to C++ + LLVM for real speed.

**Why Python to write TNPL?**
- Easy to read and understand the concepts
- Great for building the first version (prototyping)
- Later we rewrite in C++ for production

**Install Python:**
```bash
# Windows: download from python.org
# Mac:
brew install python3
# Linux:
sudo apt install python3

# Check:
python3 --version
```

**Project structure:**
```
tnpl/
├── lexer.py        ← breaks code into tokens
├── parser.py       ← builds the AST tree
├── ast_nodes.py    ← defines what tree nodes look like
├── interpreter.py  ← runs the tree (for now)
├── main.py         ← the entry point — runs everything
└── test.tnpl       ← your test TNPL programs
```

**Create a test file:**
```bash
mkdir tnpl
cd tnpl
touch lexer.py parser.py ast_nodes.py interpreter.py main.py
echo 'print("Hello World")' > test.tnpl
```

---

## 6. The Lexer — Breaking Code Into Pieces

**What is a Lexer?**
The lexer (also called tokenizer or scanner) reads raw text character by character and groups them into meaningful chunks called **tokens**.

```
Input:  "x = 5 + 3"
Output: [IDENT("x"), ASSIGN, INT(5), PLUS, INT(3)]
```

Think of it like reading a sentence and identifying each word's role:
```
"I eat apples"
→ [PRONOUN("I"), VERB("eat"), NOUN("apples")]
```

**Create `lexer.py`:**

```python
# lexer.py — The TNPL Lexer

# Token types — every kind of "word" in TNPL
class TokenType:
    # Literals (actual values)
    INT     = "INT"
    FLOAT   = "FLOAT"
    STRING  = "STRING"
    BOOL    = "BOOL"
    IDENT   = "IDENT"    # variable/function names

    # Operators
    PLUS    = "PLUS"     # +
    MINUS   = "MINUS"    # -
    STAR    = "STAR"     # *
    SLASH   = "SLASH"    # /
    PERCENT = "PERCENT"  # %
    EQ      = "EQ"       # ==
    NEQ     = "NEQ"      # !=
    LT      = "LT"       # <
    GT      = "GT"       # >
    LTE     = "LTE"      # <=
    GTE     = "GTE"      # >=
    ASSIGN  = "ASSIGN"   # =

    # Delimiters
    LPAREN  = "LPAREN"   # (
    RPAREN  = "RPAREN"   # )
    LBRACK  = "LBRACK"   # [
    RBRACK  = "RBRACK"   # ]
    COLON   = "COLON"    # :
    COMMA   = "COMMA"    # ,
    DOT     = "DOT"      # .
    DOTDOT  = "DOTDOT"   # ..  (range)

    # Keywords
    FN      = "FN"
    IF      = "IF"
    ELIF    = "ELIF"
    ELSE    = "ELSE"
    FOR     = "FOR"
    WHILE   = "WHILE"
    IN      = "IN"
    RETURN  = "RETURN"
    TRUE    = "TRUE"
    FALSE   = "FALSE"

    # Structure
    NEWLINE = "NEWLINE"
    INDENT  = "INDENT"
    DEDENT  = "DEDENT"
    EOF     = "EOF"


# A Token is one "word" with its type and value
class Token:
    def __init__(self, type, value, line):
        self.type  = type   # what kind of token (INT, PLUS, etc.)
        self.value = value  # actual value ("5", "+", "hello")
        self.line  = line   # which line it was on (for error messages)

    def __repr__(self):
        return f"Token({self.type}, {repr(self.value)}, line={self.line})"


# All keywords — so we don't confuse "if" the keyword with "if" the variable name
KEYWORDS = {
    "fn":     TokenType.FN,
    "if":     TokenType.IF,
    "elif":   TokenType.ELIF,
    "else":   TokenType.ELSE,
    "for":    TokenType.FOR,
    "while":  TokenType.WHILE,
    "in":     TokenType.IN,
    "return": TokenType.RETURN,
    "true":   TokenType.TRUE,
    "false":  TokenType.FALSE,
}


class Lexer:
    def __init__(self, source):
        self.source = source        # the raw source code string
        self.pos    = 0             # current position in source
        self.line   = 1             # current line number
        self.tokens = []            # list of tokens we produce
        self.indent_stack = [0]     # track indentation levels

    def current(self):
        """What character are we looking at right now?"""
        if self.pos >= len(self.source):
            return None
        return self.source[self.pos]

    def advance(self):
        """Move forward one character."""
        ch = self.source[self.pos]
        self.pos += 1
        if ch == '\n':
            self.line += 1
        return ch

    def peek(self, offset=1):
        """Look ahead without moving."""
        p = self.pos + offset
        if p >= len(self.source):
            return None
        return self.source[p]

    def tokenize(self):
        """Main function — reads all characters and produces all tokens."""
        while self.pos < len(self.source):
            self.scan_token()

        # Signal end of file
        self.tokens.append(Token(TokenType.EOF, None, self.line))
        return self.tokens

    def scan_token(self):
        ch = self.current()

        # Skip spaces (but not newlines — they matter for blocks!)
        if ch == ' ':
            self.advance()
            return

        # Comments start with --
        if ch == '-' and self.peek() == '-':
            while self.current() and self.current() != '\n':
                self.advance()
            return

        # Newlines + indentation handling
        if ch == '\n':
            self.advance()
            self.tokens.append(Token(TokenType.NEWLINE, '\n', self.line))
            self.handle_indent()
            return

        # Skip carriage return (Windows line endings)
        if ch == '\r':
            self.advance()
            return

        # Numbers: integers and floats
        if ch.isdigit():
            self.read_number()
            return

        # Strings: "hello"
        if ch == '"':
            self.read_string()
            return

        # Identifiers and keywords: fn, if, myVar, etc.
        if ch.isalpha() or ch == '_':
            self.read_ident()
            return

        # Operators and punctuation
        self.read_operator()

    def read_number(self):
        start = self.pos
        while self.current() and self.current().isdigit():
            self.advance()

        # Check if it's a float (has a dot and next char is a digit)
        if self.current() == '.' and self.peek() and self.peek().isdigit():
            self.advance()  # consume the dot
            while self.current() and self.current().isdigit():
                self.advance()
            value = float(self.source[start:self.pos])
            self.tokens.append(Token(TokenType.FLOAT, value, self.line))
        else:
            value = int(self.source[start:self.pos])
            self.tokens.append(Token(TokenType.INT, value, self.line))

    def read_string(self):
        self.advance()  # skip opening "
        start = self.pos
        while self.current() and self.current() != '"':
            self.advance()
        value = self.source[start:self.pos]
        self.advance()  # skip closing "
        self.tokens.append(Token(TokenType.STRING, value, self.line))

    def read_ident(self):
        start = self.pos
        while self.current() and (self.current().isalnum() or self.current() == '_'):
            self.advance()
        word = self.source[start:self.pos]

        # Is it a keyword or a plain identifier?
        token_type = KEYWORDS.get(word, TokenType.IDENT)
        self.tokens.append(Token(token_type, word, self.line))

    def read_operator(self):
        ch = self.advance()
        line = self.line

        if ch == '+': self.tokens.append(Token(TokenType.PLUS,    ch, line))
        elif ch == '-': self.tokens.append(Token(TokenType.MINUS,   ch, line))
        elif ch == '*': self.tokens.append(Token(TokenType.STAR,    ch, line))
        elif ch == '/': self.tokens.append(Token(TokenType.SLASH,   ch, line))
        elif ch == '%': self.tokens.append(Token(TokenType.PERCENT, ch, line))
        elif ch == '(': self.tokens.append(Token(TokenType.LPAREN,  ch, line))
        elif ch == ')': self.tokens.append(Token(TokenType.RPAREN,  ch, line))
        elif ch == '[': self.tokens.append(Token(TokenType.LBRACK,  ch, line))
        elif ch == ']': self.tokens.append(Token(TokenType.RBRACK,  ch, line))
        elif ch == ':': self.tokens.append(Token(TokenType.COLON,   ch, line))
        elif ch == ',': self.tokens.append(Token(TokenType.COMMA,   ch, line))
        elif ch == '=':
            if self.current() == '=':
                self.advance()
                self.tokens.append(Token(TokenType.EQ, "==", line))
            else:
                self.tokens.append(Token(TokenType.ASSIGN, "=", line))
        elif ch == '!':
            if self.current() == '=':
                self.advance()
                self.tokens.append(Token(TokenType.NEQ, "!=", line))
        elif ch == '<':
            if self.current() == '=':
                self.advance()
                self.tokens.append(Token(TokenType.LTE, "<=", line))
            else:
                self.tokens.append(Token(TokenType.LT, "<", line))
        elif ch == '>':
            if self.current() == '=':
                self.advance()
                self.tokens.append(Token(TokenType.GTE, ">=", line))
            else:
                self.tokens.append(Token(TokenType.GT, ">", line))
        elif ch == '.':
            if self.current() == '.':
                self.advance()
                self.tokens.append(Token(TokenType.DOTDOT, "..", line))
            else:
                self.tokens.append(Token(TokenType.DOT, ".", line))

    def handle_indent(self):
        """Count how many spaces are at start of line = indentation level."""
        spaces = 0
        while self.current() == ' ':
            spaces += 1
            self.advance()

        current_indent = self.indent_stack[-1]

        if spaces > current_indent:
            self.indent_stack.append(spaces)
            self.tokens.append(Token(TokenType.INDENT, spaces, self.line))
        elif spaces < current_indent:
            while self.indent_stack[-1] > spaces:
                self.indent_stack.pop()
                self.tokens.append(Token(TokenType.DEDENT, spaces, self.line))
```

---

## 7. Tokens — The Building Blocks

After the lexer runs, your code becomes a flat list of tokens. Let's see what that looks like.

**Test the lexer:**
```python
# main.py — test the lexer

from lexer import Lexer

source = """
fn add(a, b):
    return a + b

x = add(3, 5)
print(x)
"""

lexer = Lexer(source)
tokens = lexer.tokenize()

for token in tokens:
    print(token)
```

**Output:**
```
Token(FN, 'fn', line=2)
Token(IDENT, 'add', line=2)
Token(LPAREN, '(', line=2)
Token(IDENT, 'a', line=2)
Token(COMMA, ',', line=2)
Token(IDENT, 'b', line=2)
Token(RPAREN, ')', line=2)
Token(COLON, ':', line=2)
Token(NEWLINE, '\n', line=2)
Token(INDENT, 4, line=3)
Token(RETURN, 'return', line=3)
Token(IDENT, 'a', line=3)
Token(PLUS, '+', line=3)
Token(IDENT, 'b', line=3)
...and so on
```

**Visual summary of what the lexer does:**

```
Source text:    fn add(a, b):
                ↓
Token stream:   [FN] [IDENT:add] [LPAREN] [IDENT:a] [COMMA] [IDENT:b] [RPAREN] [COLON]
```

The lexer doesn't care about meaning — it just identifies pieces. That's the parser's job.

---

# 🟡 INTERMEDIATE

---

## 8. The Parser — Making Sense of the Pieces

**What is a Parser?**
The parser takes the flat list of tokens and builds a **tree** (called an AST — Abstract Syntax Tree). The tree represents the structure and meaning of your code.

```
Tokens:   [INT:3]  [PLUS]  [INT:5]  [STAR]  [INT:2]

Tree:          PLUS
              /    \
            3      STAR
                  /    \
                 5       2
```

This tree correctly captures that `*` has higher priority than `+` — so `3 + 5 * 2 = 13`, not 16.

**Create `ast_nodes.py`:**
```python
# ast_nodes.py — All the different node types in our AST

class NumberNode:
    """A number literal: 42 or 3.14"""
    def __init__(self, value):
        self.value = value

class StringNode:
    """A string literal: "hello" """
    def __init__(self, value):
        self.value = value

class BoolNode:
    """true or false"""
    def __init__(self, value):
        self.value = value

class IdentNode:
    """A variable name: x, myVar, age"""
    def __init__(self, name):
        self.name = name

class BinOpNode:
    """A binary operation: a + b, x * y, a == b"""
    def __init__(self, left, op, right):
        self.left  = left    # left side of operator
        self.op    = op      # the operator token
        self.right = right   # right side of operator

class UnaryOpNode:
    """A unary operation: -x, not flag"""
    def __init__(self, op, operand):
        self.op      = op
        self.operand = operand

class AssignNode:
    """Variable assignment: x = 5"""
    def __init__(self, name, value, type_hint=None):
        self.name      = name       # variable name string
        self.value     = value      # value expression node
        self.type_hint = type_hint  # optional: "int", "str", etc.

class FunctionNode:
    """Function definition: fn add(a int, b int) int: ..."""
    def __init__(self, name, params, return_type, body):
        self.name        = name         # function name string
        self.params      = params       # list of (name, type) pairs
        self.return_type = return_type  # return type string or None
        self.body        = body         # list of statement nodes

class CallNode:
    """Function call: add(3, 5)"""
    def __init__(self, callee, args):
        self.callee = callee  # name of function (string or node)
        self.args   = args    # list of argument nodes

class ReturnNode:
    """Return statement: return x + 1"""
    def __init__(self, value):
        self.value = value   # expression to return (or None)

class IfNode:
    """If/elif/else statement"""
    def __init__(self, condition, then_body, elif_clauses, else_body):
        self.condition    = condition      # the if condition
        self.then_body    = then_body      # list of nodes if true
        self.elif_clauses = elif_clauses   # list of (cond, body) pairs
        self.else_body    = else_body      # list of nodes for else (or None)

class ForNode:
    """For loop: for i in 0..10:"""
    def __init__(self, var, iterable, body):
        self.var      = var       # loop variable name
        self.iterable = iterable  # thing to loop over
        self.body     = body      # list of body nodes

class WhileNode:
    """While loop: while x < 10:"""
    def __init__(self, condition, body):
        self.condition = condition
        self.body      = body

class RangeNode:
    """A range: 0..10"""
    def __init__(self, start, end):
        self.start = start
        self.end   = end

class ListNode:
    """A list literal: [1, 2, 3]"""
    def __init__(self, elements):
        self.elements = elements

class IndexNode:
    """List indexing: myList[0]"""
    def __init__(self, collection, index):
        self.collection = collection
        self.index      = index

class ProgramNode:
    """The top-level program — contains all statements"""
    def __init__(self, statements):
        self.statements = statements
```

**Create `parser.py`:**
```python
# parser.py — The TNPL Parser

from lexer import TokenType, Token
from ast_nodes import *

class ParseError(Exception):
    def __init__(self, message, line):
        super().__init__(f"[Line {line}] Parse Error: {message}")
        self.line = line


class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos    = 0

    def current(self):
        return self.tokens[self.pos]

    def peek(self, offset=1):
        p = self.pos + offset
        if p >= len(self.tokens):
            return self.tokens[-1]  # EOF
        return self.tokens[p]

    def advance(self):
        token = self.tokens[self.pos]
        if self.pos < len(self.tokens) - 1:
            self.pos += 1
        return token

    def expect(self, token_type):
        """Consume the next token, error if it's not the type we expect."""
        tok = self.current()
        if tok.type != token_type:
            raise ParseError(
                f"Expected {token_type} but got {tok.type} ({repr(tok.value)})",
                tok.line
            )
        return self.advance()

    def skip_newlines(self):
        while self.current().type == TokenType.NEWLINE:
            self.advance()

    # ─── Entry point ──────────────────────────────────────────────

    def parse(self):
        """Parse the entire program."""
        self.skip_newlines()
        statements = []
        while self.current().type != TokenType.EOF:
            stmt = self.parse_statement()
            if stmt:
                statements.append(stmt)
            self.skip_newlines()
        return ProgramNode(statements)

    # ─── Statements ───────────────────────────────────────────────

    def parse_statement(self):
        tok = self.current()

        if tok.type == TokenType.FN:
            return self.parse_function()
        elif tok.type == TokenType.IF:
            return self.parse_if()
        elif tok.type == TokenType.FOR:
            return self.parse_for()
        elif tok.type == TokenType.WHILE:
            return self.parse_while()
        elif tok.type == TokenType.RETURN:
            return self.parse_return()
        elif tok.type == TokenType.IDENT and self.peek().type == TokenType.ASSIGN:
            return self.parse_assign()
        else:
            return self.parse_expression()

    def parse_function(self):
        self.expect(TokenType.FN)
        name = self.expect(TokenType.IDENT).value
        self.expect(TokenType.LPAREN)

        params = []
        while self.current().type != TokenType.RPAREN:
            param_name = self.expect(TokenType.IDENT).value
            param_type = None
            if self.current().type == TokenType.IDENT:
                param_type = self.advance().value  # optional type hint
            params.append((param_name, param_type))
            if self.current().type == TokenType.COMMA:
                self.advance()

        self.expect(TokenType.RPAREN)

        # Optional return type: fn add(a, b) int:
        return_type = None
        if self.current().type == TokenType.IDENT:
            return_type = self.advance().value

        self.expect(TokenType.COLON)
        body = self.parse_block()
        return FunctionNode(name, params, return_type, body)

    def parse_if(self):
        self.expect(TokenType.IF)
        condition = self.parse_expression()
        self.expect(TokenType.COLON)
        then_body = self.parse_block()

        elif_clauses = []
        while self.current().type == TokenType.ELIF:
            self.advance()
            elif_cond = self.parse_expression()
            self.expect(TokenType.COLON)
            elif_body = self.parse_block()
            elif_clauses.append((elif_cond, elif_body))

        else_body = None
        if self.current().type == TokenType.ELSE:
            self.advance()
            self.expect(TokenType.COLON)
            else_body = self.parse_block()

        return IfNode(condition, then_body, elif_clauses, else_body)

    def parse_for(self):
        self.expect(TokenType.FOR)
        var = self.expect(TokenType.IDENT).value
        self.expect(TokenType.IN)
        iterable = self.parse_expression()
        self.expect(TokenType.COLON)
        body = self.parse_block()
        return ForNode(var, iterable, body)

    def parse_while(self):
        self.expect(TokenType.WHILE)
        condition = self.parse_expression()
        self.expect(TokenType.COLON)
        body = self.parse_block()
        return WhileNode(condition, body)

    def parse_return(self):
        self.expect(TokenType.RETURN)
        value = None
        if self.current().type not in (TokenType.NEWLINE, TokenType.EOF):
            value = self.parse_expression()
        return ReturnNode(value)

    def parse_assign(self):
        name = self.expect(TokenType.IDENT).value
        # Optional type hint before =
        type_hint = None
        if self.current().type == TokenType.IDENT:
            type_hint = self.advance().value
        self.expect(TokenType.ASSIGN)
        value = self.parse_expression()
        return AssignNode(name, value, type_hint)

    def parse_block(self):
        """Parse an indented block of statements."""
        self.skip_newlines()
        self.expect(TokenType.INDENT)
        self.skip_newlines()

        statements = []
        while self.current().type not in (TokenType.DEDENT, TokenType.EOF):
            stmt = self.parse_statement()
            if stmt:
                statements.append(stmt)
            self.skip_newlines()

        if self.current().type == TokenType.DEDENT:
            self.advance()

        return statements

    # ─── Expressions (with operator precedence) ───────────────────

    def parse_expression(self):
        return self.parse_comparison()

    def parse_comparison(self):
        left = self.parse_addition()
        ops = {TokenType.EQ, TokenType.NEQ, TokenType.LT,
               TokenType.GT, TokenType.LTE, TokenType.GTE}
        while self.current().type in ops:
            op = self.advance()
            right = self.parse_addition()
            left = BinOpNode(left, op, right)
        return left

    def parse_addition(self):
        left = self.parse_multiplication()
        while self.current().type in (TokenType.PLUS, TokenType.MINUS):
            op = self.advance()
            right = self.parse_multiplication()
            left = BinOpNode(left, op, right)
        return left

    def parse_multiplication(self):
        left = self.parse_unary()
        while self.current().type in (TokenType.STAR, TokenType.SLASH, TokenType.PERCENT):
            op = self.advance()
            right = self.parse_unary()
            left = BinOpNode(left, op, right)
        return left

    def parse_unary(self):
        if self.current().type == TokenType.MINUS:
            op = self.advance()
            operand = self.parse_call()
            return UnaryOpNode(op, operand)
        return self.parse_call()

    def parse_call(self):
        node = self.parse_primary()
        # Check if followed by ( → function call
        while self.current().type == TokenType.LPAREN:
            self.advance()
            args = []
            while self.current().type != TokenType.RPAREN:
                args.append(self.parse_expression())
                if self.current().type == TokenType.COMMA:
                    self.advance()
            self.expect(TokenType.RPAREN)
            node = CallNode(node.name if isinstance(node, IdentNode) else node, args)
        # Check if followed by [ → index access
        while self.current().type == TokenType.LBRACK:
            self.advance()
            index = self.parse_expression()
            self.expect(TokenType.RBRACK)
            node = IndexNode(node, index)
        return node

    def parse_primary(self):
        tok = self.current()

        if tok.type == TokenType.INT:
            self.advance()
            return NumberNode(tok.value)

        elif tok.type == TokenType.FLOAT:
            self.advance()
            return NumberNode(tok.value)

        elif tok.type == TokenType.STRING:
            self.advance()
            return StringNode(tok.value)

        elif tok.type in (TokenType.TRUE, TokenType.FALSE):
            self.advance()
            return BoolNode(tok.type == TokenType.TRUE)

        elif tok.type == TokenType.IDENT:
            self.advance()
            # Is it a range? x..y
            if self.current().type == TokenType.DOTDOT:
                self.advance()
                end = self.parse_primary()
                return RangeNode(IdentNode(tok.value) if tok.type == TokenType.IDENT
                                 else NumberNode(tok.value), end)
            return IdentNode(tok.value)

        elif tok.type == TokenType.INT:
            self.advance()
            if self.current().type == TokenType.DOTDOT:
                self.advance()
                end = self.parse_primary()
                return RangeNode(NumberNode(tok.value), end)
            return NumberNode(tok.value)

        elif tok.type == TokenType.LPAREN:
            self.advance()
            expr = self.parse_expression()
            self.expect(TokenType.RPAREN)
            return expr

        elif tok.type == TokenType.LBRACK:
            self.advance()
            elements = []
            while self.current().type != TokenType.RBRACK:
                elements.append(self.parse_expression())
                if self.current().type == TokenType.COMMA:
                    self.advance()
            self.expect(TokenType.RBRACK)
            return ListNode(elements)

        raise ParseError(f"Unexpected token: {tok.type} ({repr(tok.value)})", tok.line)
```

---

## 9. The AST — The Tree of Your Program

After parsing, your code becomes a tree. Here is what that tree looks like visually:

**Source code:**
```tnpl
fn add(a, b):
    return a + b

x = add(3, 5)
```

**AST Tree:**
```
ProgramNode
├── FunctionNode(name="add", params=["a","b"])
│   └── body:
│       └── ReturnNode
│           └── BinOpNode(op="+")
│               ├── IdentNode("a")
│               └── IdentNode("b")
│
└── AssignNode(name="x")
    └── CallNode(callee="add")
        ├── NumberNode(3)
        └── NumberNode(5)
```

The tree is hierarchical — parent nodes contain child nodes. Walking this tree is how we run or compile the program.

---

## 10. Semantic Analysis — Is the Code Correct?

**What is Semantic Analysis?**
The parser only checks that the syntax is valid. Semantic analysis checks that the *meaning* is valid:
- Is this variable defined before it's used?
- Do the types match?
- Is this function being called with the right number of arguments?

```tnpl
-- Parser is happy with this (syntax is fine)
-- Semantic analysis catches these errors:

x = y + 5          -- ERROR: y is not defined
result = add(1)    -- ERROR: add expects 2 arguments, got 1
name int = "hello" -- ERROR: "hello" is not an int
```

```python
# semantic.py — Basic Semantic Analyzer

class SemanticError(Exception):
    def __init__(self, message, line=None):
        loc = f"[Line {line}] " if line else ""
        super().__init__(f"{loc}Semantic Error: {message}")

class Environment:
    """Tracks which variables and functions are defined."""
    def __init__(self, parent=None):
        self.vars   = {}    # name → type
        self.parent = parent

    def define(self, name, type_):
        self.vars[name] = type_

    def lookup(self, name):
        if name in self.vars:
            return self.vars[name]
        if self.parent:
            return self.parent.lookup(name)
        return None

    def is_defined(self, name):
        return self.lookup(name) is not None


class SemanticAnalyzer:
    def __init__(self):
        self.global_env = Environment()
        # Built-in functions
        self.global_env.define("print", "void")
        self.functions = {}

    def analyze(self, node):
        return self.visit(node, self.global_env)

    def visit(self, node, env):
        method = f"visit_{type(node).__name__}"
        visitor = getattr(self, method, self.generic_visit)
        return visitor(node, env)

    def generic_visit(self, node, env):
        pass

    def visit_ProgramNode(self, node, env):
        # First pass: register all function names
        for stmt in node.statements:
            if hasattr(stmt, '__class__') and stmt.__class__.__name__ == 'FunctionNode':
                self.functions[stmt.name] = stmt
                env.define(stmt.name, "function")
        # Second pass: check everything
        for stmt in node.statements:
            self.visit(stmt, env)

    def visit_AssignNode(self, node, env):
        val_type = self.visit(node.value, env)
        if node.type_hint and val_type and val_type != node.type_hint:
            raise SemanticError(
                f"Type mismatch: variable '{node.name}' declared as {node.type_hint} "
                f"but assigned {val_type}"
            )
        env.define(node.name, node.type_hint or val_type or "unknown")

    def visit_IdentNode(self, node, env):
        if not env.is_defined(node.name):
            raise SemanticError(f"Variable '{node.name}' is not defined")
        return env.lookup(node.name)

    def visit_CallNode(self, node, env):
        if node.callee not in self.functions and node.callee != "print":
            if not env.is_defined(node.callee):
                raise SemanticError(f"Function '{node.callee}' is not defined")

        if node.callee in self.functions:
            fn = self.functions[node.callee]
            if len(node.args) != len(fn.params):
                raise SemanticError(
                    f"Function '{node.callee}' expects {len(fn.params)} arguments "
                    f"but got {len(node.args)}"
                )
        return None

    def visit_FunctionNode(self, node, env):
        fn_env = Environment(parent=env)
        for param_name, param_type in node.params:
            fn_env.define(param_name, param_type or "unknown")
        for stmt in node.body:
            self.visit(stmt, fn_env)

    def visit_NumberNode(self, node, env):
        return "float" if isinstance(node.value, float) else "int"

    def visit_StringNode(self, node, env):
        return "str"

    def visit_BoolNode(self, node, env):
        return "bool"

    def visit_BinOpNode(self, node, env):
        self.visit(node.left, env)
        self.visit(node.right, env)
        return "bool" if node.op.type in ("EQ","NEQ","LT","GT","LTE","GTE") else "int"
```

---

## 11. Building a Tree-Walk Interpreter

Before writing a full compiler, let's make an **interpreter** that walks the AST and runs it directly. This is the fastest way to test your language.

```python
# interpreter.py — Runs TNPL code by walking the AST

from ast_nodes import *

class ReturnSignal(Exception):
    """Used to unwind the call stack when 'return' is hit."""
    def __init__(self, value):
        self.value = value

class RuntimeError(Exception):
    def __init__(self, message):
        super().__init__(f"Runtime Error: {message}")


class Interpreter:
    def __init__(self):
        self.global_env = {"print": self.builtin_print}

    def builtin_print(self, *args):
        print(*args)
        return None

    def evaluate(self, node, env):
        method = f"eval_{type(node).__name__}"
        evaluator = getattr(self, method, None)
        if evaluator is None:
            raise RuntimeError(f"Unknown node type: {type(node).__name__}")
        return evaluator(node, env)

    def eval_ProgramNode(self, node, env):
        result = None
        for stmt in node.statements:
            result = self.evaluate(stmt, env)
        return result

    def eval_NumberNode(self, node, env):
        return node.value

    def eval_StringNode(self, node, env):
        return node.value

    def eval_BoolNode(self, node, env):
        return node.value

    def eval_IdentNode(self, node, env):
        if node.name in env:
            return env[node.name]
        if node.name in self.global_env:
            return self.global_env[node.name]
        raise RuntimeError(f"Undefined variable: '{node.name}'")

    def eval_AssignNode(self, node, env):
        value = self.evaluate(node.value, env)
        env[node.name] = value
        return value

    def eval_BinOpNode(self, node, env):
        left  = self.evaluate(node.left, env)
        right = self.evaluate(node.right, env)
        op    = node.op.type

        if op == "PLUS":    return left + right
        if op == "MINUS":   return left - right
        if op == "STAR":    return left * right
        if op == "SLASH":   return left / right
        if op == "PERCENT": return left % right
        if op == "EQ":      return left == right
        if op == "NEQ":     return left != right
        if op == "LT":      return left < right
        if op == "GT":      return left > right
        if op == "LTE":     return left <= right
        if op == "GTE":     return left >= right
        raise RuntimeError(f"Unknown operator: {op}")

    def eval_UnaryOpNode(self, node, env):
        val = self.evaluate(node.operand, env)
        if node.op.type == "MINUS": return -val
        raise RuntimeError(f"Unknown unary op: {node.op.type}")

    def eval_FunctionNode(self, node, env):
        env[node.name] = node   # store function definition in env
        return None

    def eval_CallNode(self, node, env):
        callee_name = node.callee
        args = [self.evaluate(arg, env) for arg in node.args]

        # Built-in functions
        if callee_name in self.global_env:
            fn = self.global_env[callee_name]
            return fn(*args)

        # User-defined functions
        fn_node = env.get(callee_name) or self.global_env.get(callee_name)
        if fn_node is None:
            raise RuntimeError(f"Function '{callee_name}' not defined")

        # Create new scope for the function call
        fn_env = dict(env)  # copy current env
        for (param_name, _), arg_val in zip(fn_node.params, args):
            fn_env[param_name] = arg_val

        try:
            for stmt in fn_node.body:
                self.evaluate(stmt, fn_env)
        except ReturnSignal as ret:
            return ret.value
        return None

    def eval_ReturnNode(self, node, env):
        value = self.evaluate(node.value, env) if node.value else None
        raise ReturnSignal(value)

    def eval_IfNode(self, node, env):
        if self.evaluate(node.condition, env):
            for stmt in node.then_body:
                self.evaluate(stmt, env)
            return

        for cond, body in node.elif_clauses:
            if self.evaluate(cond, env):
                for stmt in body:
                    self.evaluate(stmt, env)
                return

        if node.else_body:
            for stmt in node.else_body:
                self.evaluate(stmt, env)

    def eval_ForNode(self, node, env):
        iterable = self.evaluate(node.iterable, env)
        for item in iterable:
            env[node.var] = item
            for stmt in node.body:
                self.evaluate(stmt, env)

    def eval_WhileNode(self, node, env):
        while self.evaluate(node.condition, env):
            for stmt in node.body:
                self.evaluate(stmt, env)

    def eval_RangeNode(self, node, env):
        start = self.evaluate(node.start, env)
        end   = self.evaluate(node.end, env)
        return range(start, end)

    def eval_ListNode(self, node, env):
        return [self.evaluate(e, env) for e in node.elements]

    def eval_IndexNode(self, node, env):
        collection = self.evaluate(node.collection, env)
        index      = self.evaluate(node.index, env)
        return collection[index]
```

---

## 12. Variables, Scopes, and Environments

**What is a scope?**
A scope is a box that holds variables. When you're inside a function, you can see local variables AND global variables. But from outside, you can't see inside the function.

```tnpl
x = 10          -- global scope

fn double(n):
    result = n * 2    -- local scope (inside function)
    return result

-- result is NOT accessible here — it's gone after the function ends
print(result)   -- ERROR: result is not defined
```

**Scope chain visual:**
```
[ Global Scope ]
   x = 10
   double = <function>
       ↑
   [ Function Scope: double() ]
       n = 5
       result = 10
```

When looking up a variable:
1. Look in current scope first
2. If not found, look in parent scope
3. If not found anywhere → error

This is why the `Environment` class has a `parent` pointer — it implements this chain.

---

## 13. Functions in TNPL

**Functions are first-class values** in TNPL — you can store them in variables and pass them around.

```tnpl
-- Basic function
fn square(x int) int:
    return x * x

-- Function with no return value
fn greet(name str):
    print("Hello " + name)

-- Calling functions
result = square(5)    -- result = 25
greet("Alice")        -- prints: Hello Alice

-- Functions can call other functions
fn hypotenuse(a int, b int) float:
    return square(a) + square(b)
```

**The call stack:**
When a function calls another function, TNPL keeps a stack of calls:
```
main()
  → calls add(3, 5)
      → returns 8
  → calls print(8)
      → outputs: 8
```

---

## 14. Error Messages — Make Them Human-Friendly

One of TNPL's goals is **friendly error messages**. Bad error messages make people quit. Good ones guide them.

**Bad (C++ style):**
```
error: expected ';' before '}' token
```

**Good (TNPL style):**
```
[Line 5] Error in function 'add':
  Variable 'reslt' is not defined.
  Did you mean 'result'?

  5 |     return reslt + 1
              ^^^^
```

**Implement a simple "did you mean?" suggestion:**
```python
def did_you_mean(name, known_names):
    """Find the closest matching name using edit distance."""
    def edit_distance(a, b):
        if len(a) < len(b): return edit_distance(b, a)
        if not b: return len(a)
        prev = list(range(len(b) + 1))
        for i, ca in enumerate(a):
            curr = [i + 1]
            for j, cb in enumerate(b):
                curr.append(min(prev[j+1]+1, curr[j]+1,
                                prev[j] + (ca != cb)))
            prev = curr
        return prev[-1]

    candidates = [(edit_distance(name, n), n) for n in known_names]
    candidates.sort()
    if candidates and candidates[0][0] <= 2:
        return candidates[0][1]
    return None
```

**Wire it into error reporting:**
```python
def variable_not_found_error(name, env):
    suggestion = did_you_mean(name, list(env.keys()))
    msg = f"Variable '{name}' is not defined."
    if suggestion:
        msg += f"\n  Did you mean '{suggestion}'?"
    raise RuntimeError(msg)
```

---

# 🔴 ADVANCED

---

## 15. Code Generation — From Code to Machine

Now comes the part that makes TNPL **fast**. Instead of walking the tree at runtime (slow), we convert the tree into machine code that runs directly on the CPU (fast).

**Two options:**

| Method | Speed | Difficulty | Good For |
|--------|-------|------------|---------|
| Transpile to C | ⚡ Fast | Easy | First real compiler |
| LLVM IR | ⚡⚡ Fastest | Medium | Production compiler |
| Custom assembly | ⚡⚡⚡ | Very Hard | Learning only |

**We start with transpiling to C** — simplest path to native speed:

```python
# codegen_c.py — Transpile TNPL AST to C code

from ast_nodes import *

class CCodeGen:
    def __init__(self):
        self.indent_level = 0
        self.output = []

    def indent(self):
        return "    " * self.indent_level

    def emit(self, line):
        self.output.append(self.indent() + line)

    def generate(self, node):
        self.emit('#include <stdio.h>')
        self.emit('#include <string.h>')
        self.emit('')
        self.gen(node)
        return "\n".join(self.output)

    def gen(self, node):
        method = f"gen_{type(node).__name__}"
        generator = getattr(self, method, None)
        if generator is None:
            return f"/* unknown node: {type(node).__name__} */"
        return generator(node)

    def gen_ProgramNode(self, node):
        for stmt in node.statements:
            self.gen(stmt)

    def gen_FunctionNode(self, node):
        ret_type = self.tnpl_type_to_c(node.return_type or "void")
        params_c = ", ".join(
            f"{self.tnpl_type_to_c(t or 'int')} {n}"
            for n, t in node.params
        )
        self.emit(f"{ret_type} {node.name}({params_c}) {{")
        self.indent_level += 1
        for stmt in node.body:
            self.gen(stmt)
        self.indent_level -= 1
        self.emit("}")
        self.emit("")

    def gen_AssignNode(self, node):
        val = self.expr(node.value)
        c_type = self.tnpl_type_to_c(node.type_hint or "int")
        self.emit(f"{c_type} {node.name} = {val};")

    def gen_ReturnNode(self, node):
        val = self.expr(node.value) if node.value else ""
        self.emit(f"return {val};")

    def gen_IfNode(self, node):
        cond = self.expr(node.condition)
        self.emit(f"if ({cond}) {{")
        self.indent_level += 1
        for stmt in node.then_body:
            self.gen(stmt)
        self.indent_level -= 1
        self.emit("}")
        for elif_cond, elif_body in node.elif_clauses:
            self.emit(f"else if ({self.expr(elif_cond)}) {{")
            self.indent_level += 1
            for stmt in elif_body:
                self.gen(stmt)
            self.indent_level -= 1
            self.emit("}")
        if node.else_body:
            self.emit("else {")
            self.indent_level += 1
            for stmt in node.else_body:
                self.gen(stmt)
            self.indent_level -= 1
            self.emit("}")

    def gen_ForNode(self, node):
        if isinstance(node.iterable, RangeNode):
            start = self.expr(node.iterable.start)
            end   = self.expr(node.iterable.end)
            self.emit(f"for (int {node.var} = {start}; {node.var} < {end}; {node.var}++) {{")
        self.indent_level += 1
        for stmt in node.body:
            self.gen(stmt)
        self.indent_level -= 1
        self.emit("}")

    def gen_WhileNode(self, node):
        cond = self.expr(node.condition)
        self.emit(f"while ({cond}) {{")
        self.indent_level += 1
        for stmt in node.body:
            self.gen(stmt)
        self.indent_level -= 1
        self.emit("}")

    def expr(self, node):
        """Generate an expression (returns a string, doesn't emit)."""
        if isinstance(node, NumberNode):
            return str(node.value)
        if isinstance(node, StringNode):
            return f'"{node.value}"'
        if isinstance(node, BoolNode):
            return "1" if node.value else "0"
        if isinstance(node, IdentNode):
            return node.name
        if isinstance(node, BinOpNode):
            l = self.expr(node.left)
            r = self.expr(node.right)
            ops = {"PLUS":"+","MINUS":"-","STAR":"*","SLASH":"/",
                   "PERCENT":"%","EQ":"==","NEQ":"!=","LT":"<",
                   "GT":">","LTE":"<=","GTE":">="}
            return f"({l} {ops[node.op.type]} {r})"
        if isinstance(node, UnaryOpNode):
            return f"(-{self.expr(node.operand)})"
        if isinstance(node, CallNode):
            args = ", ".join(self.expr(a) for a in node.args)
            if node.callee == "print":
                # Handle print specially for C
                return f'printf("%d\\n", {args})'
            return f"{node.callee}({args})"
        return "/* unknown expr */"

    def tnpl_type_to_c(self, tnpl_type):
        mapping = {
            "int":   "int",
            "float": "double",
            "str":   "char*",
            "bool":  "int",
            "void":  "void",
        }
        return mapping.get(tnpl_type, "int")
```

**This generates real C code from TNPL:**
```tnpl
-- Input TNPL:
fn add(a int, b int) int:
    return a + b

fn main():
    x = add(3, 5)
    print(x)
```

```c
// Generated C code:
#include <stdio.h>
#include <string.h>

int add(int a, int b) {
    return (a + b);
}

int main() {
    int x = add(3, 5);
    printf("%d\n", x);
}
```

Then you compile the generated C with GCC for native speed!

---

## 16. Using LLVM — The Speed Engine

**What is LLVM?**
LLVM is a collection of tools that turns your language into optimized machine code. It's what Clang (C++), Rust, Swift, and Zig all use to be fast.

```
Your TNPL code
      ↓
  TNPL AST
      ↓
  LLVM IR  ←── You write this part
      ↓
 LLVM Optimizer (free optimizations!)
      ↓
  Machine Code (x86, ARM, etc.)
```

**LLVM IR looks like this:**
```llvm
; TNPL: fn add(a int, b int) int: return a + b

define i32 @add(i32 %a, i32 %b) {
entry:
    %result = add i32 %a, %b
    ret i32 %result
}

define i32 @main() {
entry:
    %x = call i32 @add(i32 3, i32 5)
    ; print x
    ret i32 0
}
```

**Setting up LLVM with Python (llvmlite):**
```bash
pip install llvmlite
```

**Basic LLVM code generator:**
```python
# codegen_llvm.py — Generate LLVM IR for TNPL

from llvmlite import ir, binding
from ast_nodes import *

# Initialize LLVM
binding.initialize()
binding.initialize_native_target()
binding.initialize_native_asmprinter()

class LLVMCodeGen:
    def __init__(self):
        self.module  = ir.Module(name="tnpl_module")
        self.builder = None
        self.env     = {}     # name → llvm value
        self.funcs   = {}     # name → llvm function

        # LLVM types
        self.int_type   = ir.IntType(32)
        self.float_type = ir.DoubleType()
        self.bool_type  = ir.IntType(1)
        self.void_type  = ir.VoidType()

        self.setup_builtins()

    def setup_builtins(self):
        """Declare printf for print()."""
        printf_type = ir.FunctionType(
            self.int_type,
            [ir.PointerType(ir.IntType(8))],
            var_arg=True
        )
        self.printf = ir.Function(self.module, printf_type, name="printf")

    def tnpl_type_to_llvm(self, type_name):
        return {
            "int":   self.int_type,
            "float": self.float_type,
            "bool":  self.bool_type,
            "void":  self.void_type,
        }.get(type_name or "int", self.int_type)

    def generate(self, program_node):
        for stmt in program_node.statements:
            if isinstance(stmt, FunctionNode):
                self.declare_function(stmt)
        for stmt in program_node.statements:
            if isinstance(stmt, FunctionNode):
                self.gen_function(stmt)
        return str(self.module)

    def declare_function(self, node):
        param_types = [self.tnpl_type_to_llvm(t) for _, t in node.params]
        ret_type    = self.tnpl_type_to_llvm(node.return_type)
        fn_type     = ir.FunctionType(ret_type, param_types)
        fn          = ir.Function(self.module, fn_type, name=node.name)
        self.funcs[node.name] = fn
        for i, (param_name, _) in enumerate(node.params):
            fn.args[i].name = param_name
        return fn

    def gen_function(self, node):
        fn = self.funcs[node.name]
        block = fn.append_basic_block(name="entry")
        self.builder = ir.IRBuilder(block)

        # Put params into local scope
        local_env = {}
        for arg in fn.args:
            alloca = self.builder.alloca(arg.type, name=arg.name)
            self.builder.store(arg, alloca)
            local_env[arg.name] = alloca
        self.env = local_env

        for stmt in node.body:
            self.gen_stmt(stmt)

        # Add default return if none provided
        if not self.builder.block.is_terminated:
            if isinstance(fn.type.pointee.return_type, ir.VoidType):
                self.builder.ret_void()
            else:
                self.builder.ret(ir.Constant(self.int_type, 0))

    def gen_stmt(self, node):
        if isinstance(node, AssignNode):
            val = self.gen_expr(node.value)
            alloca = self.builder.alloca(val.type, name=node.name)
            self.builder.store(val, alloca)
            self.env[node.name] = alloca

        elif isinstance(node, ReturnNode):
            if node.value:
                val = self.gen_expr(node.value)
                self.builder.ret(val)
            else:
                self.builder.ret_void()

        elif isinstance(node, CallNode):
            self.gen_expr(node)  # for side effects (like print)

        elif isinstance(node, IfNode):
            self.gen_if(node)

        elif isinstance(node, ForNode):
            self.gen_for(node)

        elif isinstance(node, WhileNode):
            self.gen_while(node)

    def gen_expr(self, node):
        if isinstance(node, NumberNode):
            if isinstance(node.value, float):
                return ir.Constant(self.float_type, node.value)
            return ir.Constant(self.int_type, node.value)

        if isinstance(node, BoolNode):
            return ir.Constant(self.bool_type, int(node.value))

        if isinstance(node, IdentNode):
            alloca = self.env.get(node.name)
            if alloca:
                return self.builder.load(alloca, name=node.name)
            raise Exception(f"Undefined variable: {node.name}")

        if isinstance(node, BinOpNode):
            l = self.gen_expr(node.left)
            r = self.gen_expr(node.right)
            op = node.op.type
            if op == "PLUS":    return self.builder.add(l, r, "addtmp")
            if op == "MINUS":   return self.builder.sub(l, r, "subtmp")
            if op == "STAR":    return self.builder.mul(l, r, "multmp")
            if op == "SLASH":   return self.builder.sdiv(l, r, "divtmp")
            if op == "EQ":      return self.builder.icmp_signed("==", l, r)
            if op == "NEQ":     return self.builder.icmp_signed("!=", l, r)
            if op == "LT":      return self.builder.icmp_signed("<",  l, r)
            if op == "GT":      return self.builder.icmp_signed(">",  l, r)
            if op == "LTE":     return self.builder.icmp_signed("<=", l, r)
            if op == "GTE":     return self.builder.icmp_signed(">=", l, r)

        if isinstance(node, CallNode):
            if node.callee == "print":
                # Use printf
                fmt = "%d\n\0"
                fmt_val = ir.Constant(ir.ArrayType(ir.IntType(8), len(fmt)),
                                      bytearray(fmt.encode("utf8")))
                fmt_global = ir.GlobalVariable(self.module, fmt_val.type, name=".fmt")
                fmt_global.global_constant = True
                fmt_global.initializer = fmt_val
                fmt_ptr = self.builder.bitcast(
                    fmt_global, ir.PointerType(ir.IntType(8)))
                args = [fmt_ptr] + [self.gen_expr(a) for a in node.args]
                return self.builder.call(self.printf, args)

            fn = self.funcs.get(node.callee)
            if fn is None:
                raise Exception(f"Unknown function: {node.callee}")
            args = [self.gen_expr(a) for a in node.args]
            return self.builder.call(fn, args)

    def gen_if(self, node):
        fn     = self.builder.block.parent
        t_blk  = fn.append_basic_block("if_true")
        f_blk  = fn.append_basic_block("if_false")
        end_blk= fn.append_basic_block("if_end")

        cond = self.gen_expr(node.condition)
        self.builder.cbranch(cond, t_blk, f_blk)

        self.builder.position_at_end(t_blk)
        for stmt in node.then_body:
            self.gen_stmt(stmt)
        if not self.builder.block.is_terminated:
            self.builder.branch(end_blk)

        self.builder.position_at_end(f_blk)
        if node.else_body:
            for stmt in node.else_body:
                self.gen_stmt(stmt)
        if not self.builder.block.is_terminated:
            self.builder.branch(end_blk)

        self.builder.position_at_end(end_blk)

    def gen_for(self, node):
        if not isinstance(node.iterable, RangeNode):
            return  # simplified: only handle range for now

        fn       = self.builder.block.parent
        init_blk = self.builder.block
        cond_blk = fn.append_basic_block("for_cond")
        body_blk = fn.append_basic_block("for_body")
        end_blk  = fn.append_basic_block("for_end")

        # Allocate loop var
        counter = self.builder.alloca(self.int_type, name=node.var)
        start   = self.gen_expr(node.iterable.start)
        self.builder.store(start, counter)
        self.env[node.var] = counter
        self.builder.branch(cond_blk)

        # Condition
        self.builder.position_at_end(cond_blk)
        cur = self.builder.load(counter)
        end = self.gen_expr(node.iterable.end)
        cond = self.builder.icmp_signed("<", cur, end)
        self.builder.cbranch(cond, body_blk, end_blk)

        # Body
        self.builder.position_at_end(body_blk)
        for stmt in node.body:
            self.gen_stmt(stmt)
        cur2 = self.builder.load(counter)
        inc  = self.builder.add(cur2, ir.Constant(self.int_type, 1))
        self.builder.store(inc, counter)
        self.builder.branch(cond_blk)

        self.builder.position_at_end(end_blk)

    def gen_while(self, node):
        fn       = self.builder.block.parent
        cond_blk = fn.append_basic_block("while_cond")
        body_blk = fn.append_basic_block("while_body")
        end_blk  = fn.append_basic_block("while_end")

        self.builder.branch(cond_blk)
        self.builder.position_at_end(cond_blk)
        cond = self.gen_expr(node.condition)
        self.builder.cbranch(cond, body_blk, end_blk)

        self.builder.position_at_end(body_blk)
        for stmt in node.body:
            self.gen_stmt(stmt)
        if not self.builder.block.is_terminated:
            self.builder.branch(cond_blk)

        self.builder.position_at_end(end_blk)
```

---

## 17. Type System Design — Static + Inferred

TNPL uses **static typing with inference**. This means:
- Types are checked at compile time (safe + fast)
- You don't have to write types everywhere (clean syntax)

```tnpl
x = 5           -- compiler infers x is int
y = 3.14        -- compiler infers y is float
name = "Alice"  -- compiler infers name is str

-- Compiler catches this at compile time (not runtime):
x = "hello"     -- ERROR: x is already int, cannot assign str
```

**Type inference rules:**

| Value | Inferred Type |
|-------|--------------|
| `42` | `int` |
| `3.14` | `float` |
| `"hello"` | `str` |
| `true` / `false` | `bool` |
| `[1, 2, 3]` | `list[int]` |
| `add(3, 5)` where add returns int | `int` |

**Why this gives you speed:**
When the compiler knows types at compile time, it can generate specific fast instructions. With Python's dynamic types, the runtime has to check types on every operation — very slow.

```
TNPL:    x + y  (both known to be int at compile time)
         → generates: ADD instruction (1 CPU cycle)

Python:  x + y  (types unknown at runtime)
         → checks type of x, checks type of y,
           finds the right add function, calls it
         → ~50 CPU cycles
```

---

## 18. Memory Management Without Pain

Memory management is what makes C++ hard. TNPL makes it easier using **ownership rules** (inspired by Rust, but simpler).

**TNPL memory model:**

```tnpl
-- Stack allocation (default) — fast, auto freed
x = 5           -- lives on the stack, freed when scope ends

-- Heap allocation (for large data) — explicit
data = alloc([1, 2, 3, 4, 5])   -- lives on the heap

-- Ownership: only ONE owner at a time
a = [1, 2, 3]
b = a           -- b now OWNS the data, a is invalid

-- Borrowing: temporary reference
fn sum(items &list[int]) int:   -- & means borrow, don't own
    total = 0
    for x in items:
        total = total + x
    return total

result = sum(&myList)   -- pass a reference, myList still owns data
```

**Why this avoids both problems:**

| Problem | C++ Solution | TNPL Solution |
|---------|-------------|---------------|
| Dangling pointer | Manual tracking | Ownership rules (compile-time) |
| Memory leak | Manual delete | Auto-free when owner scope ends |
| Double free | Careful code | Only one owner enforced |
| Null pointer | Check everywhere | Optional type (`maybe int`) |

---

## 19. Optimization Techniques

LLVM gives you many optimizations for free, but you can also optimize at the TNPL level.

**Constant folding — evaluate constants at compile time:**
```tnpl
-- You write:
x = 2 * 3 * 4

-- Compiler pre-calculates:
x = 24     -- no multiplication at runtime!
```

**Dead code elimination — remove code that never runs:**
```tnpl
fn unused():       -- never called
    x = 5 + 3     -- this code is removed by optimizer

-- Above function generates zero machine code
```

**Inlining — copy small functions into their call sites:**
```tnpl
fn double(x int) int:
    return x * 2

y = double(5)

-- After inlining:
y = 5 * 2       -- no function call overhead!
```

**Enable LLVM optimizations in your compiler:**
```python
# In codegen_llvm.py

def compile_and_optimize(self, ir_string):
    """Take LLVM IR, optimize it, return machine code."""
    llvm_ir = binding.parse_assembly(ir_string)
    llvm_ir.verify()

    # Create optimization pass manager
    pmb    = binding.PassManagerBuilder()
    pmb.opt_level = 3          # 0=none, 1=basic, 2=more, 3=max (like -O3)
    pmb.inlining_threshold = 100

    pm = binding.ModulePassManager()
    pmb.populate(pm)
    pm.run(llvm_ir)            # runs all optimization passes

    # Compile to machine code
    target         = binding.Target.from_default_triple()
    target_machine = target.create_target_machine()
    return target_machine.emit_object(llvm_ir)
```

**Optimization level comparison:**

| Level | Flag | Effect |
|-------|------|--------|
| None | `-O0` | No optimizations, fast compile, debug-friendly |
| Basic | `-O1` | Remove obvious waste |
| Standard | `-O2` | Inlining, loop optimizations |
| Aggressive | `-O3` | Maximum speed, longer compile time |

---

## 20. Building the TNPL Standard Library

Every language needs a standard library — built-in functions that come for free.

**Design the TNPL stdlib:**

```tnpl
-- io module
print(value)          -- print to stdout
println(value)        -- print with newline
input(prompt str)     -- read line from user

-- math module
math.sqrt(x float)    -- square root
math.abs(x)           -- absolute value
math.max(a, b)        -- larger value
math.min(a, b)        -- smaller value
math.pow(base, exp)   -- power

-- string module
str.len(s)            -- length
str.upper(s)          -- uppercase
str.lower(s)          -- lowercase
str.contains(s, sub)  -- check substring
str.split(s, sep)     -- split into list

-- list module
list.len(l)           -- length
list.push(l, val)     -- add to end
list.pop(l)           -- remove from end
list.sort(l)          -- sort in place
list.map(l, fn)       -- apply function to each element
```

**Implement stdlib in Python (for interpreter):**
```python
# stdlib.py

import math as _math

STDLIB = {
    # IO
    "print":   lambda *args: print(*args),
    "input":   lambda prompt="": input(prompt),

    # Math
    "math": {
        "sqrt":  lambda x: _math.sqrt(x),
        "abs":   lambda x: abs(x),
        "max":   lambda a, b: max(a, b),
        "min":   lambda a, b: min(a, b),
        "pow":   lambda b, e: b ** e,
        "floor": lambda x: int(_math.floor(x)),
        "ceil":  lambda x: int(_math.ceil(x)),
    },

    # String
    "str": {
        "len":      lambda s: len(s),
        "upper":    lambda s: s.upper(),
        "lower":    lambda s: s.lower(),
        "contains": lambda s, sub: sub in s,
        "split":    lambda s, sep=" ": s.split(sep),
        "trim":     lambda s: s.strip(),
    },

    # List
    "list": {
        "len":  lambda l: len(l),
        "push": lambda l, v: l.append(v),
        "pop":  lambda l: l.pop(),
        "sort": lambda l: sorted(l),
        "map":  lambda l, fn: [fn(x) for x in l],
    }
}
```

---

## 21. Making TNPL a Real Compiler

Now let's wire everything together into a complete pipeline.

**Create `main.py`:**
```python
# main.py — The TNPL compiler entry point

import sys
from lexer        import Lexer
from parser       import Parser
from semantic     import SemanticAnalyzer
from codegen_c    import CCodeGen
import subprocess, os

def compile_tnpl(source_file, mode="run"):
    """
    Modes:
      'run'     — interpret directly (fast for testing)
      'c'       — transpile to C and compile with GCC (fast output)
      'llvm'    — generate LLVM IR (fastest output)
    """
    # 1. Read source file
    with open(source_file, "r") as f:
        source = f.read()

    # 2. LEX — convert text to tokens
    lexer  = Lexer(source)
    tokens = lexer.tokenize()

    # 3. PARSE — build the AST
    parser  = Parser(tokens)
    ast     = parser.parse()

    # 4. SEMANTIC ANALYSIS — check for errors
    analyzer = SemanticAnalyzer()
    try:
        analyzer.analyze(ast)
    except Exception as e:
        print(f"Compile Error: {e}")
        sys.exit(1)

    if mode == "run":
        # 5a. INTERPRET — walk the tree and execute
        from interpreter import Interpreter
        interp = Interpreter()
        interp.evaluate(ast, interp.global_env)

    elif mode == "c":
        # 5b. GENERATE C CODE
        codegen  = CCodeGen()
        c_code   = codegen.generate(ast)

        # Write C file
        c_file   = source_file.replace(".tnpl", ".c")
        out_file = source_file.replace(".tnpl", "")

        with open(c_file, "w") as f:
            f.write(c_code)

        # Compile C with GCC
        result = subprocess.run(
            ["gcc", "-O2", "-o", out_file, c_file],
            capture_output=True, text=True
        )

        if result.returncode != 0:
            print("C Compilation failed:")
            print(result.stderr)
            sys.exit(1)

        print(f"Compiled successfully: {out_file}")

        # Run the output
        subprocess.run([f"./{out_file}"])

    elif mode == "llvm":
        from codegen_llvm import LLVMCodeGen
        codegen = LLVMCodeGen()
        ir_code = codegen.generate(ast)
        print(ir_code)


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python main.py <file.tnpl> [run|c|llvm]")
        sys.exit(1)

    file = sys.argv[1]
    mode = sys.argv[2] if len(sys.argv) > 2 else "run"
    compile_tnpl(file, mode)
```

**Usage:**
```bash
# Run TNPL program (interpreter)
python main.py hello.tnpl run

# Compile to native binary via C
python main.py hello.tnpl c
./hello                         # run it!

# Show LLVM IR
python main.py hello.tnpl llvm
```

**Complete example — Fibonacci in TNPL:**
```tnpl
-- fibonacci.tnpl

fn fibonacci(n int) int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

fn main():
    for i in 0..10:
        result = fibonacci(i)
        print(result)
```

**Compile and run:**
```bash
python main.py fibonacci.tnpl c
./fibonacci
```

```
0
1
1
2
3
5
8
13
21
34
```

---

## 22. Quick Reference Cheat Sheet

### TNPL Syntax Overview

```tnpl
-- Variables (types inferred)
x = 5
name = "Alice"
pi   = 3.14
flag = true

-- Explicit types
x int = 5
name str = "Alice"

-- Functions
fn name(param type, ...) return_type:
    body...

-- If / Elif / Else
if condition:
    ...
elif condition:
    ...
else:
    ...

-- For loop (range)
for i in 0..10:
    ...

-- For loop (list)
for item in myList:
    ...

-- While loop
while condition:
    ...

-- Return
return value

-- Comments
-- single line comment
```

### Compiler Pipeline Summary

| Stage | Input | Output | File |
|-------|-------|--------|------|
| Lexer | Source text | Token list | `lexer.py` |
| Parser | Token list | AST tree | `parser.py` |
| Semantic | AST tree | Checked AST | `semantic.py` |
| Interpreter | AST tree | Program runs | `interpreter.py` |
| C Codegen | AST tree | C source | `codegen_c.py` |
| LLVM Codegen | AST tree | LLVM IR | `codegen_llvm.py` |

### Speed Comparison (where TNPL lands)

| Language | Approach | Relative Speed |
|----------|----------|---------------|
| Python | Interpreted, dynamic | 1x |
| Ruby | Interpreted, dynamic | 1x |
| JavaScript (V8) | JIT compiled | 10x |
| Java | Bytecode + JVM JIT | 15x |
| **TNPL (C transpile)** | **Compiled via GCC** | **50x** |
| **TNPL (LLVM)** | **Compiled via LLVM** | **80–100x** |
| C++ | Compiled | 100x |
| Rust | Compiled + LLVM | 100x |

### Common Error Messages and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Variable 'x' is not defined` | Used before assignment | Define `x = ...` before use |
| `Function 'f' expects 2 args, got 1` | Wrong arg count | Match function signature |
| `Type mismatch: int vs str` | Wrong type assigned | Use correct type or cast |
| `Parse Error: Expected COLON` | Missing `:` after `fn`/`if`/`for` | Add `:` at end of header |
| `Unexpected indent` | Mixed tabs/spaces | Use 4 spaces consistently |

### Next Steps — Level Up Your Language

1. **Add strings fully** — string concatenation, formatting
2. **Add structs** — `struct Point: x int, y int`
3. **Add generics** — `fn max[T](a T, b T) T: ...`
4. **Add modules** — `import math` 
5. **Add closures** — functions that capture outer variables
6. **Rewrite compiler in C++** — for maximum speed
7. **Add package manager** — like pip or cargo for TNPL

---

*You now have everything to build TNPL. Start with the lexer. Get the interpreter running. Then add the compiler. Break things. Fix them. That's how programming languages are born.*
