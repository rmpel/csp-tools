# CSP Header to JSON Converter

A cross-platform command-line tool to convert Content Security Policy (CSP) headers into structured JSON format for easy manipulation, analysis, and storage.

## Features

- Convert CSP headers to clean, readable JSON format
- **Preserves Apache header format metadata** (e.g., `Header always set "Content-Security-Policy" "..."`)
- Parse multiple CSP headers at once (outputs as JSON array)
- Support for multiple input methods: stdin or files
- Single-file Python script with no dependencies beyond standard library
- Cross-platform (Linux, macOS, Windows)
- Handles both plain CSP strings and Apache configuration format

## Requirements

- Python 3.6 or higher (pre-installed on most Linux/macOS systems)

## Installation

Simply download the `csp-header-to-json` script and make it executable:

```bash
chmod +x csp-header-to-json
```

Optionally, move it to a directory in your PATH:

```bash
sudo mv csp-header-to-json /usr/local/bin/
```

## Usage

### Basic Examples

**Convert a simple CSP header from stdin:**
```bash
echo "default-src 'self'; script-src 'unsafe-inline' https://cdn.example.com" | ./csp-header-to-json
```

Output:
```json
{
  "default-src": [
    "'self'"
  ],
  "script-src": [
    "'unsafe-inline'",
    "https://cdn.example.com"
  ]
}
```

**Convert an Apache-formatted CSP header:**
```bash
echo 'Header always set "Content-Security-Policy" "default-src '\''self'\''; script-src '\''unsafe-inline'\''"' | ./csp-header-to-json
```

Output:
```json
{
  "_header_config": "Header always set \"Content-Security-Policy\"",
  "default-src": [
    "'self'"
  ],
  "script-src": [
    "'unsafe-inline'"
  ]
}
```

Note: The `_header_config` field preserves the Apache header directive so it can be reconstructed later using `csp-json-to-header`.

### Reading from Files

Create a file with CSP policies (one per line):

```bash
# policies.txt
default-src 'self'
script-src 'self' 'unsafe-inline' https://cdn.example.com
img-src * data:
```

Convert them:
```bash
./csp-header-to-json -f policies.txt
```

Output (multiple CSPs = JSON array):
```json
[
  {
    "default-src": [
      "'self'"
    ]
  },
  {
    "script-src": [
      "'self'",
      "'unsafe-inline'",
      "https://cdn.example.com"
    ]
  },
  {
    "img-src": [
      "*",
      "data:"
    ]
  }
]
```

### Multiple Files

Process multiple files at once:
```bash
./csp-header-to-json -f site-policy.txt cdn-policy.txt third-party.txt
```

### Reading from stdin

Perfect for pipelines:
```bash
cat my-csp-headers.txt | ./csp-header-to-json
```

Or directly from commands:
```bash
grep "Content-Security-Policy" apache.conf | ./csp-header-to-json
```

## Input Format

- Each line is treated as a separate CSP header
- Supports plain CSP format: `directive-name value1 value2; another-directive value`
- Supports Apache format: `Header [always] set "Content-Security-Policy" "..."`
- Blank lines are ignored
- Leading/trailing whitespace is trimmed

## Output Format

**Single CSP header:**
- Outputs a single JSON object with directive names as keys and arrays of values

**Multiple CSP headers:**
- Outputs a JSON array of objects

**Special field:**
- `_header_config`: Stores Apache/Nginx header configuration prefix when detected
- This allows round-trip conversion (header ’ JSON ’ header) without losing metadata

## Use Cases

### 1. Analyze CSP Structure
```bash
echo "default-src 'self'; script-src 'unsafe-inline' https://cdn.example.com; img-src *" | ./csp-header-to-json
```

### 2. Store CSP Configurations in Version Control
```bash
# Convert from Apache config to JSON for easier diffing
./csp-header-to-json -f apache.conf > csp-config.json
```

### 3. Prepare for Programmatic Manipulation
Convert CSP to JSON, edit with tools like `jq`, then convert back:
```bash
echo "default-src 'self'" | ./csp-header-to-json | jq '.["script-src"] = ["https://cdn.example.com"]' | ./csp-json-to-header
```

### 4. Compare CSP Policies
```bash
# Convert multiple policies to JSON for easier comparison
./csp-header-to-json -f production.csp staging.csp development.csp > all-policies.json
```

## Real-World Example

**Extract CSP from Apache config:**
```bash
# Input: apache-site.conf
Header always set "Content-Security-Policy" "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; font-src https://fonts.googleapis.com"

# Convert to JSON
./csp-header-to-json -f apache-site.conf
```

Output:
```json
{
  "_header_config": "Header always set \"Content-Security-Policy\"",
  "default-src": [
    "'self'"
  ],
  "script-src": [
    "'self'",
    "'unsafe-inline'"
  ],
  "style-src": [
    "'self'",
    "'unsafe-inline'"
  ],
  "font-src": [
    "https://fonts.googleapis.com"
  ]
}
```

## Options

```
usage: csp-header-to-json [-h] [-f FILE [FILE ...]]

options:
  -h, --help            Show this help message and exit
  -f FILE [FILE ...], --files FILE [FILE ...]
                        Input file(s) to process (default: stdin)
```

## Workflow with Other Tools

**Round-trip conversion:**
```bash
# Original CSP ’ JSON ’ Back to CSP
echo "default-src 'self'; script-src 'unsafe-inline'" | \
  ./csp-header-to-json | \
  ./csp-json-to-header
```

**Merge CSPs via JSON:**
```bash
# Convert ’ Merge ’ Convert back
./csp-header-to-json -f policy1.txt policy2.txt | \
  python3 -c "import sys, json; policies = json.load(sys.stdin); print(json.dumps({k:v for p in policies for k,v in p.items()}))" | \
  ./csp-json-to-header
```

## License

This tool is provided as-is for converting CSP headers to JSON format.
