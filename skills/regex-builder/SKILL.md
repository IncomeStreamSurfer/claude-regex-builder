---
name: regex-builder
description: Interactive regex pattern builder for creating, testing, and explaining regular expressions. Use when building regex patterns, validating text, parsing data, or need regex explanations.
license: MIT
---

# Regex Pattern Builder

This skill provides expert guidance for creating, testing, and understanding regular expressions across multiple programming languages and regex flavors.

## When to Use This Skill

- Building regex patterns for text matching
- Validating input (email, phone, URL, etc.)
- Parsing structured text data
- Text search and replace operations
- Data extraction from logs or files
- Form validation patterns
- Sanitizing user input
- Pattern matching in code
- Converting regex between languages
- Explaining complex regex patterns

## Core Capabilities

### Regex Syntax Expertise

1. **Basic Patterns**: Literal characters, metacharacters, character classes
2. **Quantifiers**: *, +, ?, {n}, {n,m}, lazy vs greedy
3. **Anchors**: ^, $, \b, \B, \A, \Z
4. **Groups**: Capturing groups, non-capturing groups, named groups
5. **Lookarounds**: Lookahead, lookbehind, positive, negative
6. **Character Classes**: \d, \w, \s, custom classes, Unicode
7. **Alternation**: OR logic with |
8. **Escaping**: Special characters and metacharacters

### Common Use Cases

1. **Email Validation**: RFC-compliant email patterns
2. **Phone Numbers**: International and local formats
3. **URLs**: Web address validation
4. **Dates**: Various date format patterns
5. **Credit Cards**: Card number validation
6. **Passwords**: Password strength patterns
7. **IP Addresses**: IPv4 and IPv6
8. **File Paths**: Path and filename matching
9. **Log Parsing**: Extract data from log files
10. **Code Patterns**: Match specific code structures

### Language-Specific Support

1. **JavaScript**: ECMAScript regex with flags
2. **Python**: re module patterns
3. **Java**: Pattern and Matcher
4. **PHP**: PCRE patterns
5. **Ruby**: Regexp patterns
6. **Go**: regexp package
7. **Rust**: regex crate
8. **PostgreSQL**: POSIX and PCRE patterns

## Best Practices

### Email Validation

```regex
# Simple email validation (most common)
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$

# More comprehensive (RFC 5322 simplified)
^[a-zA-Z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-zA-Z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]*[a-zA-Z0-9])?\.)+[a-zA-Z0-9](?:[a-zA-Z0-9-]*[a-zA-Z0-9])?$

# Practical email validation
^[\w\.-]+@([\w-]+\.)+[\w-]{2,}$
```

**Explanation:**
- `^` - Start of string
- `[\w\.-]+` - One or more word chars, dots, or hyphens
- `@` - Literal @ symbol
- `([\w-]+\.)+` - One or more domain parts ending with dot
- `[\w-]{2,}` - Top-level domain (2+ chars)
- `$` - End of string

### Phone Number Validation

```regex
# US phone number (various formats)
^(\+1[-.]?)?(\(?\d{3}\)?[-.]?)?(\d{3}[-.]?\d{4})$

# International phone number (E.164)
^\+?[1-9]\d{1,14}$

# US phone with optional extension
^(\+1[-.]?)?(\(?\d{3}\)?[-.]?)?(\d{3}[-.]?\d{4})([\s]?x\d+)?$
```

**Matches:**
- `555-123-4567`
- `(555) 123-4567`
- `+1-555-123-4567`
- `5551234567`
- `555-123-4567 x123`

### URL Validation

```regex
# Basic URL
^https?://[\w\.-]+\.[a-zA-Z]{2,}(/.*)?$

# Comprehensive URL (with query and fragment)
^(https?://)?(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)$

# URL with optional protocol
^(https?://)?([\w\.-]+)\.([a-zA-Z]{2,})(:\d+)?(\/.*)?$
```

**Components:**
- `(https?://)?` - Optional protocol
- `([\w\.-]+)` - Subdomain/domain
- `\.([a-zA-Z]{2,})` - TLD
- `(:\d+)?` - Optional port
- `(\/.*)?` - Optional path

### Date Patterns

```regex
# MM/DD/YYYY or MM-DD-YYYY
^(0[1-9]|1[0-2])[/-](0[1-9]|[12]\d|3[01])[/-]\d{4}$

# YYYY-MM-DD (ISO 8601)
^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$

# DD/MM/YYYY
^(0[1-9]|[12]\d|3[01])[/-](0[1-9]|1[0-2])[/-]\d{4}$

# RFC 3339 DateTime
^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?(Z|[+-]\d{2}:\d{2})$
```

### Password Validation

```regex
# At least 8 chars, 1 uppercase, 1 lowercase, 1 digit
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d]{8,}$

# Complex: 8+ chars, uppercase, lowercase, digit, special char
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$

# Very strong: 12+ chars with all requirements
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{12,}$
```

**Lookahead Explanation:**
- `(?=.*[a-z])` - Ensure at least one lowercase
- `(?=.*[A-Z])` - Ensure at least one uppercase
- `(?=.*\d)` - Ensure at least one digit
- `(?=.*[@$!%*?&])` - Ensure at least one special char

### IP Address Validation

```regex
# IPv4
^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$

# IPv6 (simplified)
^(([0-9a-fA-F]{1,4}:){7}[0-9a-fA-F]{1,4})$

# IPv4 or IPv6
^(((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)|(([0-9a-fA-F]{1,4}:){7}[0-9a-fA-F]{1,4}))$
```

## Advanced Patterns

### Named Capture Groups

```regex
# JavaScript/Python/Ruby
(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})

# Extracting from log files
^\[(?<timestamp>.*?)\]\s+(?<level>\w+)\s+(?<message>.*)$
```

**Usage in Python:**
```python
import re

pattern = r'(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})'
match = re.match(pattern, '2024-12-17')
if match:
    print(match.group('year'))   # 2024
    print(match.group('month'))  # 12
    print(match.group('day'))    # 17
```

### Lookahead and Lookbehind

```regex
# Positive lookahead: Match X only if followed by Y
\d+(?= dollars)
# Matches: "100" in "100 dollars" but not in "100 euros"

# Negative lookahead: Match X only if NOT followed by Y
\d+(?! dollars)
# Matches: "100" in "100 euros" but not in "100 dollars"

# Positive lookbehind: Match X only if preceded by Y
(?<=\$)\d+
# Matches: "100" in "$100" but not in "€100"

# Negative lookbehind: Match X only if NOT preceded by Y
(?<!\$)\d+
# Matches: "100" in "€100" but not in "$100"
```

### Greedy vs Lazy Quantifiers

```regex
# Greedy (default): Match as much as possible
<.*>
# Input: "<div>Hello</div>" → Matches: "<div>Hello</div>"

# Lazy: Match as little as possible
<.*?>
# Input: "<div>Hello</div>" → Matches: "<div>" and "</div>"

# Examples
.*      # Greedy
.*?     # Lazy
.+      # Greedy
.+?     # Lazy
.{2,5}  # Greedy
.{2,5}? # Lazy
```

## Language-Specific Examples

### JavaScript

```javascript
// Basic matching
const emailRegex = /^[\w\.-]+@[\w\.-]+\.\w+$/;
const isValid = emailRegex.test('user@example.com');

// With capture groups
const dateRegex = /^(\d{4})-(\d{2})-(\d{2})$/;
const match = '2024-12-17'.match(dateRegex);
if (match) {
    const [, year, month, day] = match;
    console.log(year, month, day); // 2024 12 17
}

// Replace with regex
const text = 'Hello World';
const result = text.replace(/\s+/g, '-'); // "Hello-World"

// Named groups (ES2018+)
const regex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const { groups } = '2024-12-17'.match(regex);
console.log(groups.year); // 2024

// Flags
const regex = /hello/gi; // g: global, i: case-insensitive
```

### Python

```python
import re

# Basic matching
pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
is_valid = bool(re.match(pattern, 'user@example.com'))

# With groups
pattern = r'^(\d{4})-(\d{2})-(\d{2})$'
match = re.match(pattern, '2024-12-17')
if match:
    year, month, day = match.groups()
    print(year, month, day)  # 2024 12 17

# Named groups
pattern = r'(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})'
match = re.match(pattern, '2024-12-17')
if match:
    print(match.group('year'))  # 2024

# Find all matches
pattern = r'\d+'
text = 'There are 123 apples and 456 oranges'
numbers = re.findall(pattern, text)  # ['123', '456']

# Replace
pattern = r'\s+'
text = 'Hello   World'
result = re.sub(pattern, '-', text)  # "Hello-World"

# Compile for reuse
pattern = re.compile(r'^\d+$', re.MULTILINE)
matches = pattern.findall('123\n456\nabc')  # ['123', '456']
```

### Java

```java
import java.util.regex.*;

public class RegexExample {
    public static void main(String[] args) {
        // Basic matching
        String pattern = "^[\\w\\.-]+@[\\w\\.-]+\\.\\w+$";
        String email = "user@example.com";
        boolean isValid = Pattern.matches(pattern, email);

        // With groups
        Pattern p = Pattern.compile("^(\\d{4})-(\\d{2})-(\\d{2})$");
        Matcher m = p.matcher("2024-12-17");
        if (m.matches()) {
            String year = m.group(1);
            String month = m.group(2);
            String day = m.group(3);
        }

        // Named groups (Java 7+)
        Pattern pattern = Pattern.compile(
            "(?<year>\\d{4})-(?<month>\\d{2})-(?<day>\\d{2})"
        );
        Matcher matcher = pattern.matcher("2024-12-17");
        if (matcher.matches()) {
            String year = matcher.group("year");
        }

        // Replace
        String text = "Hello   World";
        String result = text.replaceAll("\\s+", "-");
    }
}
```

### Go

```go
package main

import (
    "fmt"
    "regexp"
)

func main() {
    // Basic matching
    pattern := `^[\w\.-]+@[\w\.-]+\.\w+$`
    matched, _ := regexp.MatchString(pattern, "user@example.com")

    // Compile and reuse
    re := regexp.MustCompile(`^(\d{4})-(\d{2})-(\d{2})$`)
    match := re.FindStringSubmatch("2024-12-17")
    if match != nil {
        year, month, day := match[1], match[2], match[3]
        fmt.Println(year, month, day)
    }

    // Named groups
    re = regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})`)
    match = re.FindStringSubmatch("2024-12-17")
    if match != nil {
        names := re.SubexpNames()
        result := make(map[string]string)
        for i, name := range names {
            if i != 0 && name != "" {
                result[name] = match[i]
            }
        }
        fmt.Println(result["year"]) // 2024
    }

    // Find all
    re = regexp.MustCompile(`\d+`)
    matches := re.FindAllString("123 apples and 456 oranges", -1)
    // matches: ["123", "456"]

    // Replace
    re = regexp.MustCompile(`\s+`)
    result := re.ReplaceAllString("Hello   World", "-")
    // result: "Hello-World"
}
```

## Common Pattern Library

### Credit Card Numbers

```regex
# Visa
^4\d{12}(?:\d{3})?$

# Mastercard
^5[1-5]\d{14}$

# American Express
^3[47]\d{13}$

# Discover
^6(?:011|5\d{2})\d{12}$

# Any major card (with optional spaces/hyphens)
^(?:4\d{3}|5[1-5]\d{2}|3[47]\d{2}|6011)([- ]?\d{4}){3}$
```

### Username Validation

```regex
# 3-16 chars, alphanumeric and underscore
^[a-zA-Z0-9_]{3,16}$

# Must start with letter, 3-20 chars
^[a-zA-Z][a-zA-Z0-9_]{2,19}$

# Alphanumeric, hyphen, underscore, 3-20 chars
^[a-zA-Z0-9_-]{3,20}$
```

### HTML/XML Tag Matching

```regex
# Opening tag
<([a-z]+)([^>]*)>

# Closing tag
</([a-z]+)>

# Self-closing tag
<([a-z]+)([^>]*)\s*/>

# Match tag content (non-greedy)
<([a-z]+)(?:[^>]*)>(.*?)</\1>
```

### File Extensions

```regex
# Image files
\.(jpg|jpeg|png|gif|bmp|svg)$

# Document files
\.(pdf|doc|docx|txt|rtf)$

# Code files
\.(js|ts|jsx|tsx|py|java|go|rs)$
```

### Hex Color Codes

```regex
# 3 or 6 digit hex
^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$

# With optional alpha (8 digits)
^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{8})$
```

## Testing and Debugging

### Online Tools
- **regex101.com** - Interactive testing with explanation
- **regexr.com** - Visual regex builder
- **regextester.com** - Simple pattern tester
- **debuggex.com** - Visual regex debugger

### Testing Strategy

```python
import re
import unittest

class TestRegexPatterns(unittest.TestCase):
    def test_email_validation(self):
        pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'

        # Valid emails
        self.assertTrue(re.match(pattern, 'user@example.com'))
        self.assertTrue(re.match(pattern, 'user.name@example.co.uk'))

        # Invalid emails
        self.assertFalse(re.match(pattern, 'invalid.email'))
        self.assertFalse(re.match(pattern, '@example.com'))
        self.assertFalse(re.match(pattern, 'user@'))

    def test_phone_number(self):
        pattern = r'^(\+1[-.]?)?(\(?\d{3}\)?[-.]?)?(\d{3}[-.]?\d{4})$'

        self.assertTrue(re.match(pattern, '555-123-4567'))
        self.assertTrue(re.match(pattern, '(555) 123-4567'))
        self.assertTrue(re.match(pattern, '+1-555-123-4567'))
```

## Performance Considerations

1. **Avoid Catastrophic Backtracking**: Be careful with nested quantifiers
2. **Use Atomic Groups**: Prevent backtracking when possible
3. **Anchor When Possible**: Use ^ and $ to limit search scope
4. **Compile Patterns**: Reuse compiled patterns in loops
5. **Be Specific**: Narrow character classes instead of broad ones

```python
# Bad (catastrophic backtracking)
pattern = r'^(a+)+$'

# Good (atomic group)
pattern = r'^(?>a+)+$'

# Bad (too broad)
pattern = r'.*@.*\..*'

# Good (specific)
pattern = r'^[\w\.-]+@[\w\.-]+\.[a-z]{2,}$'
```

## Guidelines for Regex Creation

1. **Start Simple**: Begin with basic pattern, then refine
2. **Test Thoroughly**: Test with valid and invalid inputs
3. **Document**: Add comments explaining complex patterns
4. **Escape Properly**: Escape special characters in string literals
5. **Consider Edge Cases**: Think about boundary conditions
6. **Be Specific**: Avoid overly permissive patterns
7. **Use Tools**: Leverage regex testing websites
8. **Optimize**: Profile and optimize for performance-critical code

This skill empowers you to create robust, efficient regular expressions for any text processing task.
