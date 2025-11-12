# CSP Merge Tool

A cross-platform command-line tool to merge multiple Content Security Policy (CSP) headers into a single unique CSP.

## Features

- Merge multiple CSP headers from various sources
- Combines directive values intelligently (union of all values)
- Handles special cases like `'none'` (removes it when other values exist)
- Removes duplicate values automatically
- **Automatically detects and preserves Apache header format** (e.g., `Header always set "Content-Security-Policy" "..."`)
- Supports multiple input methods: CLI arguments, files, or stdin
- Single-file Python script with no dependencies
- Cross-platform (Linux, macOS, Windows)

## Requirements

- Python 3.6 or higher (pre-installed on most Linux/macOS systems)

## Installation

Simply download the `csp-merge` script and make it executable:

```bash
chmod +x csp-merge
```

Optionally, move it to a directory in your PATH:

```bash
sudo mv csp-merge /usr/local/bin/
```

## Usage

### Basic Examples

**Merge CSPs from command-line arguments:**
```bash
./csp-merge "default-src 'self'" "script-src 'unsafe-inline'" "img-src *"
```
Output:
```
default-src 'self'; img-src *; script-src 'unsafe-inline'
```

**Merge overlapping directives:**
```bash
./csp-merge "default-src 'self'; script-src 'unsafe-inline'" "script-src https://cdn.example.com"
```
Output:
```
default-src 'self'; script-src 'unsafe-inline' https://cdn.example.com
```

**Handle CSP with header prefix:**
```bash
./csp-merge "Content-Security-Policy: default-src 'self'; script-src 'unsafe-inline'"
```
Output:
```
default-src 'self'; script-src 'unsafe-inline'
```

### Apache Format Support

The tool automatically detects and preserves Apache `Header` directive format. When the first input with a special format is in Apache format, the output will be in the same format - **making it directly copy-paste-able into your Apache configuration**.

**Merge Apache CSP headers:**
```bash
./csp-merge 'Header always set "Content-Security-Policy" "default-src '\''self'\''"' \
            'Header always set "Content-Security-Policy" "script-src '\''unsafe-inline'\''"'
```
Output (ready to paste into Apache config):
```apache
Header always set "Content-Security-Policy" "default-src 'self'; script-src 'unsafe-inline'"
```

**Mix Apache and plain CSPs:**
```bash
./csp-merge 'Header always set "Content-Security-Policy" "default-src '\''self'\''"' \
            "script-src 'unsafe-inline'" \
            "img-src *"
```
Output (uses Apache format from first input):
```apache
Header always set "Content-Security-Policy" "default-src 'self'; img-src *; script-src 'unsafe-inline'"
```

**Supported Apache variations:**
- `Header always set "Content-Security-Policy" "..."` - with "always"
- `Header set "Content-Security-Policy" "..."` - without "always"
- Both double quotes (`"`) and single quotes (`'`) are supported and preserved

**Using files with Apache format:**
```bash
# apache-csp.conf
Header always set "Content-Security-Policy" "default-src 'self'"
Header always set "Content-Security-Policy" "script-src 'unsafe-inline'"

# Merge them
./csp-merge -f apache-csp.conf
```

Output:
```apache
Header always set "Content-Security-Policy" "default-src 'self'; script-src 'unsafe-inline'"
```

### Reading from Files

Create files with CSP policies (one per line):

```bash
# file1.txt
default-src 'self'
script-src 'self' 'unsafe-inline'

# file2.txt
script-src https://cdn.example.com
img-src * data:
```

Merge them:
```bash
./csp-merge -f file1.txt file2.txt
```

### Reading from stdin

```bash
echo -e "default-src 'self'\nscript-src 'unsafe-inline'" | ./csp-merge
```

Or from a pipeline:
```bash
cat policies.txt | ./csp-merge
```

### Verbose Mode

See what's being merged:
```bash
./csp-merge -v "default-src 'self'" "script-src 'unsafe-inline'"
```

Output:
```
Merging 2 CSP header(s)...
  [1] default-src 'self'
  [2] script-src 'unsafe-inline'

default-src 'self'; script-src 'unsafe-inline'
```

## Input Format

- Each CSP can be on a separate line (for file/stdin input)
- Lines starting with `#` are ignored (comments)
- Headers like `Content-Security-Policy: ...` are automatically stripped
- Directives within a single CSP are separated by `;`
- Values within a directive are space-separated

## How It Works

1. **Parsing**: Each CSP string is parsed into directives and their values
2. **Merging**: For each directive, all values from all input CSPs are combined (union)
3. **Deduplication**: Duplicate values are automatically removed
4. **Special handling**: If `'none'` appears with other values, it's removed (since other values override it)
5. **Formatting**: The merged result is formatted as a valid CSP string

## Options

```
usage: csp-merge [-h] [-f FILE [FILE ...]] [-v] [csp ...]

positional arguments:
  csp                   CSP header strings to merge

options:
  -h, --help            Show this help message and exit
  -f FILE [FILE ...], --files FILE [FILE ...]
                        Read CSP headers from files
  -v, --verbose         Show verbose output
```

## Examples

**Real-world example - merging site and CDN policies:**
```bash
./csp-merge \
  "default-src 'self'; script-src 'self' 'unsafe-eval'; style-src 'self' 'unsafe-inline'" \
  "script-src https://cdn.cloudflare.com https://cdn.jsdelivr.net" \
  "font-src https://fonts.googleapis.com; style-src https://fonts.googleapis.com"
```

Output:
```
default-src 'self'; font-src https://fonts.googleapis.com; script-src 'self' 'unsafe-eval' https://cdn.cloudflare.com https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com
```

## License

This tool is provided as-is for merging CSP headers.
