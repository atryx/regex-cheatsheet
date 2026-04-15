<!-- GitAds-Verify: 5DKGQ271TF91HYB397IMYT3PDK5VHYHG -->

# Regex Cheat Sheet (2026)

## GitAds Sponsored
[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/regex-cheatsheet@github)](https://gitads.dev/v1/ad-track?source=atryx/regex-cheatsheet@github)

> **Every regex pattern you'll actually use.** Characters, quantifiers, groups, lookaheads, and real-world patterns for email, URL, IP, dates, and more. Test at [regex101.com](https://regex101.com). Bookmark this.

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Table of Contents

- [Basics](#-basics)
- [Character Classes](#-character-classes)
- [Quantifiers](#-quantifiers)
- [Anchors & Boundaries](#-anchors--boundaries)
- [Groups & Capturing](#-groups--capturing)
- [Lookahead & Lookbehind](#-lookahead--lookbehind)
- [Flags](#-flags)
- [Common Patterns](#-common-patterns)
- [Language Examples](#-language-examples)
- [Gotchas & Tips](#-gotchas--tips)

---

## 🔤 Basics

| Pattern | Matches | Example |
|---------|---------|---------|
| `.` | Any character (except newline) | `a.c` → **abc**, **a1c** |
| `\d` | Any digit `[0-9]` | `\d\d` → **42**, **07** |
| `\D` | Any non-digit | `\D+` → **hello** |
| `\w` | Word character `[a-zA-Z0-9_]` | `\w+` → **hello_42** |
| `\W` | Non-word character | `\W` → **@**, **!**, **space** |
| `\s` | Whitespace (space, tab, newline) | `\s+` → **spaces/tabs** |
| `\S` | Non-whitespace | `\S+` → **word** |
| `\n` | Newline | |
| `\t` | Tab | |
| `\\` | Literal backslash | `\\d` → **\d** |

### Escaping Special Characters

These characters have special meaning and need `\` to match literally:

```
. * + ? ^ $ { } [ ] ( ) | \
```

| Literal | Pattern |
|---------|---------|
| Match a period | `\.` |
| Match a dollar sign | `\$` |
| Match a question mark | `\?` |
| Match brackets | `\[` and `\]` |

---

## 🔡 Character Classes

| Pattern | Matches | Example |
|---------|---------|---------|
| `[abc]` | a, b, or c | `[aeiou]` → vowels |
| `[^abc]` | NOT a, b, or c | `[^0-9]` → non-digits |
| `[a-z]` | Lowercase letter | `[a-z]+` → **hello** |
| `[A-Z]` | Uppercase letter | `[A-Z]+` → **HELLO** |
| `[a-zA-Z]` | Any letter | `[a-zA-Z]+` → **Hello** |
| `[0-9]` | Any digit | Same as `\d` |
| `[a-zA-Z0-9_]` | Word character | Same as `\w` |

### POSIX Classes (used in grep, sed)

| Pattern | Matches |
|---------|---------|
| `[:alpha:]` | Letters |
| `[:digit:]` | Digits |
| `[:alnum:]` | Letters + digits |
| `[:space:]` | Whitespace |
| `[:upper:]` | Uppercase |
| `[:lower:]` | Lowercase |

---

## 🔢 Quantifiers

| Pattern | Meaning | Example |
|---------|---------|---------|
| `*` | 0 or more | `ab*c` → **ac**, **abc**, **abbc** |
| `+` | 1 or more | `ab+c` → **abc**, **abbc** (not ac) |
| `?` | 0 or 1 (optional) | `colou?r` → **color**, **colour** |
| `{3}` | Exactly 3 | `\d{3}` → **123** |
| `{2,5}` | Between 2 and 5 | `\d{2,5}` → **12**, **12345** |
| `{2,}` | 2 or more | `\d{2,}` → **12**, **123456** |

### Greedy vs Lazy

| Greedy | Lazy | Behavior |
|--------|------|----------|
| `.*` | `.*?` | `.* ` grabs as much as possible; `.*?` grabs as little as possible |
| `.+` | `.+?` | Same difference |
| `.{2,5}` | `.{2,5}?` | Greedy picks 5; lazy picks 2 |

```
Input:   <b>bold</b> and <b>more</b>
Greedy:  <b>.*</b>   → <b>bold</b> and <b>more</b>    (one match)
Lazy:    <b>.*?</b>  → <b>bold</b> and <b>more</b>     (two matches)
```

---

## ⚓ Anchors & Boundaries

| Pattern | Matches | Example |
|---------|---------|---------|
| `^` | Start of string/line | `^Hello` → **Hello** world |
| `$` | End of string/line | `world$` → hello **world** |
| `\b` | Word boundary | `\bcat\b` → the **cat** sat (not ca**t**ching) |
| `\B` | Non-word boundary | `\Bcat\B` → con**cat**enate |

```
\bword\b → matches "word" as a whole word
^line$   → matches an entire line that is exactly "line"
```

---

## 🎯 Groups & Capturing

| Pattern | Purpose | Example |
|---------|---------|---------|
| `(abc)` | Capture group | `(ha)+` → **haha** |
| `(?:abc)` | Non-capturing group | `(?:ha)+` → same, but no capture |
| `(a|b)` | Alternation (or) | `(cat|dog)` → **cat** or **dog** |
| `\1` | Backreference to group 1 | `(\w+)\s\1` → **the the** (duplicates) |
| `(?P<name>...)` | Named group (Python) | `(?P<year>\d{4})` |
| `(?<name>...)` | Named group (JS, .NET) | `(?<year>\d{4})` |

### Backreference examples

```regex
# Match repeated words
(\b\w+)\s+\1\b
# Matches: "the the", "is is"

# Match HTML tags (same opening/closing)
<(\w+)>.*?</\1>
# Matches: <b>text</b>, <div>content</div>
```

---

## 👀 Lookahead & Lookbehind

**Look without consuming characters (zero-width assertions).**

| Pattern | Name | Meaning |
|---------|------|---------|
| `(?=...)` | Positive lookahead | Followed by ... |
| `(?!...)` | Negative lookahead | NOT followed by ... |
| `(?<=...)` | Positive lookbehind | Preceded by ... |
| `(?<!...)` | Negative lookbehind | NOT preceded by ... |

### Examples

```regex
# Password validation: at least one digit, one uppercase, one lowercase, 8+ chars
^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$

# Match "foo" only if followed by "bar"
foo(?=bar)        → foobar ✅  foobaz ❌

# Match "foo" only if NOT followed by "bar"
foo(?!bar)        → foobaz ✅  foobar ❌

# Match amount preceded by $
(?<=\$)\d+        → $100 → 100 ✅

# Match number NOT preceded by -
(?<!-)\b\d+\b     → 42 ✅  -42 ❌
```

> ⚠️ **Lookbehind limitations:** JavaScript requires fixed-length lookbehinds (no `+` or `*` inside). Python and .NET allow variable-length.

---

## 🏳️ Flags

| Flag | Name | Effect |
|------|------|--------|
| `g` | Global | Match all occurrences (not just first) |
| `i` | Case-insensitive | `hello` matches **Hello**, **HELLO** |
| `m` | Multiline | `^` and `$` match line boundaries |
| `s` | Dotall / Single-line | `.` matches newlines too |
| `x` | Extended / Verbose | Ignore whitespace + allow comments |
| `u` | Unicode | Full Unicode support |

```python
# Python: verbose mode for readable regex
import re
pattern = re.compile(r"""
    ^                   # Start of string
    (?P<year>\d{4})     # Year
    -                   # Separator
    (?P<month>\d{2})    # Month
    -                   # Separator
    (?P<day>\d{2})      # Day
    $                   # End of string
""", re.VERBOSE)
```

---

## 🌐 Common Patterns

### Email (simplified)

```regex
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

### URL

```regex
https?://[^\s/$.?#].[^\s]*
```

### IPv4 Address

```regex
\b(\d{1,3}\.){3}\d{1,3}\b
```

### Date (YYYY-MM-DD)

```regex
\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])
```

### Phone (US, flexible)

```regex
\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}
```

### Hex Color

```regex
#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})\b
```

### Slug (URL-friendly string)

```regex
^[a-z0-9]+(?:-[a-z0-9]+)*$
```

### Semantic Version

```regex
^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-([\da-zA-Z-]+(?:\.[\da-zA-Z-]+)*))?$
```

### Trim Whitespace

```regex
^\s+|\s+$
```

### Duplicate Words

```regex
\b(\w+)\s+\1\b
```

---

## 💻 Language Examples

### JavaScript

```javascript
const regex = /\d{3}-\d{4}/g;
const match = "Call 555-1234".match(regex);      // ["555-1234"]
const test = regex.test("555-1234");             // true
const replaced = "foo bar".replace(/foo/, "baz"); // "baz bar"

// Named groups
const dateRegex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const { groups } = "2026-04-15".match(dateRegex);
console.log(groups.year);  // "2026"
```

### Python

```python
import re

# Search
match = re.search(r'\d{3}-\d{4}', 'Call 555-1234')
print(match.group())  # "555-1234"

# Find all
matches = re.findall(r'\b\w+@\w+\.\w+', text)

# Replace
result = re.sub(r'\s+', ' ', '  too   many   spaces  ')

# Named groups
m = re.match(r'(?P<year>\d{4})-(?P<month>\d{2})', '2026-04')
print(m.group('year'))  # "2026"

# Compile for reuse
pattern = re.compile(r'\d+', re.IGNORECASE)
```

### C# / .NET

```csharp
using System.Text.RegularExpressions;

var regex = new Regex(@"\d{3}-\d{4}");
bool isMatch = regex.IsMatch("555-1234");          // true
Match match = regex.Match("Call 555-1234");
string result = Regex.Replace("foo bar", "foo", "baz");

// Named groups
var dateRegex = new Regex(@"(?<year>\d{4})-(?<month>\d{2})");
var m = dateRegex.Match("2026-04");
string year = m.Groups["year"].Value;  // "2026"
```

---

## ⚠️ Gotchas & Tips

| Gotcha | Details |
|--------|---------|
| **Greedy by default** | `.*` grabs everything. Use `.*?` for lazy matching |
| **`.` doesn't match `\n`** | Use `[\s\S]` or the `s` flag to match newlines |
| **`^$` in multiline** | Without `m` flag, `^$` match start/end of entire string only |
| **Backslash hell** | In most languages, use raw strings: Python `r"..."`, C# `@"..."` |
| **Don't parse HTML with regex** | Use a proper parser. Regex + HTML = pain |
| **Catastrophic backtracking** | Nested quantifiers like `(a+)+` can hang your program |
| **`\b` in character classes** | `[\b]` matches backspace, NOT word boundary |
| **Test your regex** | Always use [regex101.com](https://regex101.com) before deploying |

---

## Related Cheat Sheets

- [Git Cheat Sheet](https://github.com/atryx/git-cheatsheet)
- [Docker Cheat Sheet](https://github.com/atryx/docker-cheatsheet)
- [SQL JOINs Cheat Sheet](https://github.com/atryx/sql-joins-cheatsheet)
- [Linux One-Liners](https://github.com/atryx/linux-one-liners)
- [Prompt Engineering Cheat Sheet](https://github.com/atryx/prompt-engineering-cheatsheet)

---

## Contributing

Found a missing pattern? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

> **Last updated:** April 2026 | Test patterns at [regex101.com](https://regex101.com)
