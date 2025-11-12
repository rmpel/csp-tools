# CSP JSON to Header Converter

A cross-platform command-line tool to convert JSON-formatted Content Security Policy (CSP) data back into standard CSP header strings.

## Features

- Convert structured JSON back to CSP header format
- **Automatically restores Apache header format** when `_header_config` metadata is present
- Process single CSP or multiple CSPs from JSON arrays
- Support for multiple input methods: stdin or files
- Single-file Python script with no dependencies beyond standard library
- Cross-platform (Linux, macOS, Windows)
- Perfect companion to `csp-header-to-json` for round-trip conversions

## Requirements

- Python 3.6 or higher (pre-installed on most Linux/macOS systems)

## Installation

Simply download the `csp-json-to-header` script and make it executable:

```bash
chmod +x csp-json-to-header
```

Optionally, move it to a directory in your PATH:

```bash
sudo mv csp-json-to-header /usr/local/bin/
```

## Usage

### Basic Examples

**Convert a simple JSON object to CSP header:**
```bash
echo '{
  "default-src": ["'\''self'\''"],
  "script-src": ["'\''unsafe-inline'\''", "https://cdn.example.com"]
}' | ./csp-json-to-header
```

Output:
```
default-src 'self'; script-src 'unsafe-inline' https://cdn.example.com
```

**Convert JSON with Apache header metadata:**
```bash
echo '{
  "_header_config": "Header always set \"Content-Security-Policy\"",
  "default-src": ["'\''self'\''"],
  "script-src": ["'\''unsafe-inline'\''"]
}' | ./csp-json-to-header
```

Output (ready for Apache config):
```apache
Header always set "Content-Security-Policy" "default-src 'self'; script-src 'unsafe-inline'"
```

**Convert multiple CSPs from JSON array:**
```bash
echo '[
  {
    "default-src": ["'\''self'\''"]
  },
  {
    "script-src": ["'\''unsafe-inline'\''", "https://cdn.example.com"]
  }
]' | ./csp-json-to-header
```

Output (one per line):
```
default-src 'self'
script-src 'unsafe-inline' https://cdn.example.com
```

### Reading from Files

Create a JSON file with CSP data:

```json
{
  "default-src": ["'self'"],
  "script-src": ["'self'", "'unsafe-inline'", "https://cdn.example.com"],
  "img-src": ["*", "data:"],
  "style-src": ["'self'", "'unsafe-inline'"]
}
```

Convert it:
```bash
./csp-json-to-header -f policy.json
```

Output:
```
default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.example.com; img-src * data:; style-src 'self' 'unsafe-inline'
```

### Multiple Files

Process multiple JSON files:
```bash
./csp-json-to-header -f site-policy.json cdn-policy.json
```

### Reading from stdin

Perfect for pipelines:
```bash
cat csp-config.json | ./csp-json-to-header
```

Or from other commands:
```bash
curl -s https://example.com/csp-policy.json | ./csp-json-to-header
```

## Input Format

**Valid JSON formats:**

1. **Single CSP policy (JSON object):**
```json
{
  "directive-name": ["value1", "value2"],
  "another-directive": ["value"]
}
```

2. **Multiple CSP policies (JSON array):**
```json
[
  {"default-src": ["'self'"]},
  {"script-src": ["'unsafe-inline'"]}
]
```

3. **With Apache header metadata:**
```json
{
  "_header_config": "Header always set \"Content-Security-Policy\"",
  "default-src": ["'self'"]
}
```

**Special field:**
- `_header_config`: When present, wraps the CSP in Apache header directive format
- This field is automatically added by `csp-header-to-json` when parsing Apache configs

## Output Format

- Each CSP is output as a complete header string
- Directives are joined with `; ` (semicolon and space)
- Values within a directive are joined with spaces
- If `_header_config` exists, output is wrapped in Apache format
- Multiple CSPs are output one per line

## Use Cases

### 1. Restore CSP Headers from JSON Storage
```bash
./csp-json-to-header -f stored-policy.json > active-policy.csp
```

### 2. Round-Trip Conversion
```bash
# Original ’ JSON ’ Back to original
echo "default-src 'self'; script-src 'unsafe-inline'" | \
  ./csp-header-to-json | \
  ./csp-json-to-header
```

### 3. Modify CSP Programmatically
```bash
# Parse to JSON, modify with jq, convert back
echo "default-src 'self'" | \
  ./csp-header-to-json | \
  jq '.["script-src"] = ["https://cdn.example.com"]' | \
  ./csp-json-to-header
```

### 4. Generate Apache Config from JSON
```bash
# Create Apache-ready CSP from JSON
./csp-json-to-header -f apache-policy.json > apache-csp.conf
```

## Real-World Example

**Generate production CSP from JSON config:**

Input file `production.json`:
```json
{
  "_header_config": "Header always set \"Content-Security-Policy\"",
  "default-src": ["'self'"],
  "script-src": [
    "'self'",
    "'sha256-abc123...'",
    "https://cdn.example.com",
    "https://analytics.example.com"
  ],
  "style-src": ["'self'", "'unsafe-inline'"],
  "img-src": ["'self'", "data:", "https:"],
  "font-src": ["'self'", "https://fonts.googleapis.com"],
  "connect-src": ["'self'", "https://api.example.com"],
  "frame-ancestors": ["'none'"],
  "base-uri": ["'self'"],
  "form-action": ["'self'"]
}
```

Convert to Apache config:
```bash
./csp-json-to-header -f production.json
```

Output (ready to paste into Apache config):
```apache
Header always set "Content-Security-Policy" "default-src 'self'; script-src 'self' 'sha256-abc123...' https://cdn.example.com https://analytics.example.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https://fonts.googleapis.com; connect-src 'self' https://api.example.com; frame-ancestors 'none'; base-uri 'self'; form-action 'self'"
```

## Options

```
usage: csp-json-to-header [-h] [-f FILE [FILE ...]]

options:
  -h, --help            Show this help message and exit
  -f FILE [FILE ...], --files FILE [FILE ...]
                        Input file(s) to process (default: stdin)
```

## Error Handling

The tool validates JSON input and provides clear error messages:

```bash
# Invalid JSON
echo "not valid json" | ./csp-json-to-header
# Error: Invalid JSON - Expecting value: line 1 column 1 (char 0)

# Wrong format
echo '["string1", "string2"]' | ./csp-json-to-header
# Error: Invalid policy format in array
```

## Workflow with Other Tools

**Complete CSP management workflow:**

```bash
# 1. Extract CSPs from Apache config
grep "Content-Security-Policy" apache.conf | ./csp-header-to-json > current.json

# 2. Modify with jq or text editor
jq '.["script-src"] += ["https://new-cdn.example.com"]' current.json > updated.json

# 3. Convert back to Apache format
./csp-json-to-header -f updated.json > new-apache-csp.conf

# 4. Review before deploying
cat new-apache-csp.conf
```

**Merge multiple JSON CSP configs:**

```bash
# Combine multiple JSON CSPs and output as header
jq -s 'add' policy1.json policy2.json | ./csp-json-to-header
```

**Version control workflow:**

```bash
# Store CSP in JSON format (easier to diff)
echo "default-src 'self'; script-src 'unsafe-inline'" | \
  ./csp-header-to-json > csp-policy.json

# Commit to git
git add csp-policy.json
git commit -m "Update CSP policy"

# Deploy: convert back to header format
./csp-json-to-header -f csp-policy.json > deploy/csp-header.conf
```

## License

This tool is provided as-is for converting JSON to CSP header format.
