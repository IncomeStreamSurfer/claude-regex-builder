# Claude Regex Builder Plugin

A Claude Code plugin that provides interactive regex pattern building, testing, and explanation capabilities.

## Overview

This plugin adds a specialized skill to Claude Code for creating, understanding, and debugging regular expressions across multiple programming languages.

## Features

- **Pattern Building**: Create regex patterns for any use case
- **Common Patterns**: Email, phone, URL, date, password validation
- **Language Support**: JavaScript, Python, Java, PHP, Ruby, Go, Rust
- **Named Groups**: Capture groups with meaningful names
- **Lookarounds**: Positive/negative lookahead and lookbehind
- **Quantifiers**: Greedy and lazy matching
- **Character Classes**: Custom and predefined classes
- **Testing**: Pattern validation and edge case testing
- **Explanation**: Clear explanations of complex patterns
- **Optimization**: Performance tips and best practices

## Installation

### Using Claude Code CLI

```bash
# Install from GitHub
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-regex-builder

# Or install to user scope
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-regex-builder --scope user

# Or install to project scope
claude-code plugins install https://github.com/IncomeStreamSurfer/claude-regex-builder --scope project
```

### Manual Installation

1. Clone this repository to your Claude Code plugins directory
2. The plugin will be automatically detected by Claude Code

## Usage

Once installed, Claude Code will automatically use this skill when you ask for help with:

- Creating regex patterns
- Validating input formats
- Parsing text data
- Text search and replace
- Form validation
- Data extraction
- Pattern matching

### Examples

**Email validation:**
```
Create a regex pattern to validate email addresses
```

**Phone number:**
```
Build a regex for US phone numbers with optional area code and extension
```

**Date parsing:**
```
Create a pattern to match dates in YYYY-MM-DD format
```

**URL extraction:**
```
Build a regex to extract all URLs from text
```

**Password validation:**
```
Create a regex that requires 8+ chars with uppercase, lowercase, and digit
```

**Log parsing:**
```
Build a pattern to extract timestamp, level, and message from log lines
```

## What This Skill Provides

### Common Validation Patterns

- **Email**: RFC-compliant and practical email validation
- **Phone Numbers**: US and international formats
- **URLs**: Web address validation with optional protocol
- **Dates**: Various date formats (ISO, US, EU)
- **Passwords**: Strength validation with requirements
- **IP Addresses**: IPv4 and IPv6
- **Credit Cards**: Visa, Mastercard, AmEx, Discover
- **Usernames**: Alphanumeric with constraints
- **File Extensions**: Match specific file types
- **Hex Colors**: 3, 6, and 8-digit hex codes

### Advanced Features

- **Named Capture Groups**: Extract data with meaningful names
- **Lookahead/Lookbehind**: Context-aware matching
- **Greedy vs Lazy**: Control quantifier behavior
- **Atomic Groups**: Prevent backtracking
- **Unicode Support**: Match international characters
- **Flags**: Case-insensitive, multiline, global

### Language-Specific Examples

Complete code examples for:
- **JavaScript**: ECMAScript regex with modern syntax
- **Python**: re module patterns and methods
- **Java**: Pattern and Matcher classes
- **PHP**: PCRE patterns with preg_ functions
- **Ruby**: Regexp objects and syntax
- **Go**: regexp package usage
- **Rust**: regex crate patterns

### Pattern Explanations

Each pattern includes:
- Line-by-line breakdown
- Metacharacter explanations
- Example matches and non-matches
- Edge cases to consider
- Performance implications

## Pattern Library

### Email Validation
```regex
^[\w\.-]+@[\w\.-]+\.\w+$
```
Simple and practical email validation

### US Phone Number
```regex
^(\+1[-.]?)?(\(?\d{3}\)?[-.]?)?(\d{3}[-.]?\d{4})$
```
Matches various US phone formats

### URL
```regex
^https?://[\w\.-]+\.[a-zA-Z]{2,}(/.*)?$
```
Basic URL validation

### ISO Date
```regex
^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$
```
YYYY-MM-DD format

### Strong Password
```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$
```
8+ chars with uppercase, lowercase, digit, and special char

### IPv4 Address
```regex
^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$
```
Valid IPv4 address

## Code Examples by Language

### JavaScript
```javascript
const emailRegex = /^[\w\.-]+@[\w\.-]+\.\w+$/;
const isValid = emailRegex.test('user@example.com');

// Named groups
const regex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const { groups } = '2024-12-17'.match(regex);
console.log(groups.year); // 2024
```

### Python
```python
import re

pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
is_valid = bool(re.match(pattern, 'user@example.com'))

# Named groups
pattern = r'(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})'
match = re.match(pattern, '2024-12-17')
print(match.group('year'))  # 2024
```

### Java
```java
String pattern = "^[\\w\\.-]+@[\\w\\.-]+\\.\\w+$";
boolean isValid = Pattern.matches(pattern, "user@example.com");

// Named groups
Pattern p = Pattern.compile("(?<year>\\d{4})-(?<month>\\d{2})-(?<day>\\d{2})");
Matcher m = p.matcher("2024-12-17");
if (m.matches()) {
    String year = m.group("year");
}
```

### Go
```go
pattern := `^[\w\.-]+@[\w\.-]+\.\w+$`
matched, _ := regexp.MatchString(pattern, "user@example.com")

// Named groups
re := regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})`)
match := re.FindStringSubmatch("2024-12-17")
```

## Testing Best Practices

### Unit Testing
```python
import unittest
import re

class TestRegexPatterns(unittest.TestCase):
    def test_email_validation(self):
        pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'

        # Valid
        self.assertTrue(re.match(pattern, 'user@example.com'))

        # Invalid
        self.assertFalse(re.match(pattern, 'invalid.email'))
```

### Test Cases to Consider
- Valid inputs (typical cases)
- Invalid inputs (common mistakes)
- Edge cases (empty strings, very long strings)
- Special characters
- Unicode characters
- Boundary conditions

## Performance Tips

1. **Anchor patterns**: Use ^ and $ when matching entire strings
2. **Be specific**: Narrow character classes instead of broad ones
3. **Avoid catastrophic backtracking**: Careful with nested quantifiers
4. **Compile patterns**: Reuse compiled regex in loops
5. **Use atomic groups**: Prevent unnecessary backtracking

## Tools and Resources

### Online Testing Tools
- **regex101.com** - Interactive tester with explanation
- **regexr.com** - Visual regex builder
- **regextester.com** - Simple pattern tester
- **debuggex.com** - Visual debugger

### Learning Resources
- Regular-Expressions.info - Comprehensive tutorial
- MDN Regex Guide - JavaScript-focused
- Python re documentation
- Regex Golf - Practice challenges

## Common Use Cases

### Form Validation
- Email addresses
- Phone numbers
- ZIP codes
- Credit card numbers
- Usernames
- Passwords

### Data Extraction
- Log file parsing
- Web scraping
- CSV/TSV processing
- Configuration file parsing
- Code analysis

### Text Processing
- Search and replace
- Text sanitization
- Format conversion
- Data cleaning
- Token extraction

## Regex Flavor Differences

The skill covers differences between:
- **PCRE** (PHP, grep -P)
- **ECMAScript** (JavaScript)
- **Python** (re module)
- **Java** (java.util.regex)
- **POSIX** (grep, sed, awk)
- **Go** (regexp package)
- **Rust** (regex crate)

## Requirements

- Claude Code CLI
- No additional dependencies (regex is built into most languages)

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - see LICENSE file for details

## Resources

- [Regular-Expressions.info](https://www.regular-expressions.info/)
- [MDN Regex Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)
- [Python re Documentation](https://docs.python.org/3/library/re.html)
- [regex101.com](https://regex101.com/)
- [Claude Code Documentation](https://docs.claude.com)
- [Agent Skills Best Practices](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)

## Support

For issues or questions:
- Open an issue on [GitHub](https://github.com/IncomeStreamSurfer/claude-regex-builder/issues)
- Check [Claude Code Documentation](https://docs.claude.com)

## Author

IncomeStreamSurfer

## Version

1.0.0
