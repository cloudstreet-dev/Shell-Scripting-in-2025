# Appendix B: Shell Comparison Chart

*Because choosing a shell is like choosing a starter Pokémon - it defines your entire journey.*

## Feature Comparison Matrix

| Feature | POSIX sh | Bash 5.2 | Zsh 5.9 | Fish 3.7 | Nushell 0.90 | Oil/Oils 0.19 |
|---------|----------|----------|---------|----------|--------------|---------------|
| **POSIX Compliant** | ✅ | ✅ | ✅* | ❌ | ❌ | ✅ |
| **License** | Varies | GPL-3.0 | MIT-like | GPL-2.0 | MIT | Apache-2.0 |
| **Written In** | C | C | C | C++/Rust | Rust | C++/Python |
| **First Release** | 1979 | 1989 | 1990 | 2005 | 2019 | 2017 |

### Data Types and Variables

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **Scalar Variables** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Indexed Arrays** | ❌ | ✅ (0-based) | ✅ (1-based) | ✅ (1-based) | ✅ | ✅ |
| **Associative Arrays** | ❌ | ✅ | ✅ | ❌ | ✅ (tables) | ✅ |
| **Typed Variables** | ❌ | `declare -i` | `typeset` | ❌ | ✅ | ✅ |
| **Floating Point** | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Local Variables** | `local`* | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Namespaces** | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |

### Control Flow

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **if/then/else** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **case/switch** | ✅ | ✅ | ✅ | `switch` | `match` | ✅ |
| **for loops** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **while loops** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **until loops** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **C-style for** | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |
| **select menu** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **repeat loop** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |

### Advanced Features

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **Command Substitution** | `` `cmd` `` / `$(cmd)` | ✅ | ✅ | `(cmd)` | `(cmd)` | ✅ |
| **Process Substitution** | ❌ | ✅ | ✅ | `psub` | ❌ | ✅ |
| **Brace Expansion** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ |
| **Glob Patterns** | Basic | Extended | Advanced | Basic | Advanced | Extended |
| **Regex Support** | External | `=~` | `=~` | `string match` | Built-in | Built-in |
| **Coprocesses** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Job Control** | Optional | ✅ | ✅ | ✅ | ✅ | ✅ |

### Interactive Features

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **Tab Completion** | Basic | ✅ | ✅++ | ✅+++ | ✅++ | ✅ |
| **Syntax Highlighting** | ❌ | ❌* | Plugin | ✅ | ✅ | ❌ |
| **Auto-suggestions** | ❌ | ❌ | Plugin | ✅ | ✅ | ❌ |
| **History Search** | Basic | ✅ | ✅ | ✅++ | ✅ | ✅ |
| **Vi Mode** | Optional | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Emacs Mode** | Optional | ✅ | ✅ | ✅ | ❌ | ✅ |
| **Themes** | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |
| **Right Prompt** | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |

### Programming Features

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **Functions** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Anonymous Functions** | ❌ | ❌ | ✅ | ❌ | ✅ | ✅ |
| **Closures** | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Modules/Libraries** | `. file` | `source` | `source` | `source` | `use` | `source` |
| **Error Handling** | Basic | `trap ERR` | `trap ERR` | Events | Try/Catch | Try/Catch |
| **Debugging** | `set -x` | `set -x` + debugger | `set -x` + debugger | `set -x` | Built-in | `set -x` |
| **Profiling** | ❌ | `time` | `zprof` | `time` | Built-in | ❌ |

### String Manipulation

| Feature | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|---------|----------|------|-----|------|---------|----------|
| **Parameter Expansion** | Basic | Extended | Extended | Different | Different | Extended |
| **Substring** | `${var#}` | ✅ | ✅ | `string sub` | Methods | ✅ |
| **Replace** | `${var/}` | ✅ | ✅ | `string replace` | Methods | ✅ |
| **Case Conversion** | ❌ | `${var^^}` | `${(U)var}` | `string upper` | Methods | ✅ |
| **Split/Join** | IFS | IFS + `mapfile` | `(s:/:)` | `string split` | Methods | ✅ |
| **Trim** | External | ✅ | ✅ | `string trim` | Methods | ✅ |

## Performance Characteristics

| Metric | POSIX sh (dash) | Bash | Zsh | Fish | Nushell | Oil/Oils |
|--------|-----------------|------|-----|------|---------|----------|
| **Startup Time** | ⚡ 2ms | 🚀 30ms | 🐌 80ms* | 🚀 35ms | 🐌 100ms | 🚀 40ms |
| **Memory Usage** | ⚡ 1MB | 🚀 4MB | 💾 8MB | 🚀 5MB | 💾 20MB | 🚀 6MB |
| **Script Execution** | ⚡⚡⚡ | ⚡⚡ | ⚡⚡ | ⚡ | ⚡⚡ | ⚡⚡ |
| **Large Data Processing** | ⚡ | ⚡⚡ | ⚡⚡ | ⚡ | ⚡⚡⚡ | ⚡⚡ |
| **Completion Speed** | N/A | ⚡⚡ | ⚡ | ⚡⚡⚡ | ⚡⚡ | ⚡⚡ |

*With Oh My Zsh, can be 150ms+

## Syntax Comparison

### Variable Assignment

```bash
# POSIX sh / Bash / Zsh / Oil
name="value"
array=(one two three)  # Not in POSIX

# Fish
set name "value"
set array one two three

# Nushell
let name = "value"
let array = [one two three]
```

### Function Definition

```bash
# POSIX sh / Bash / Oil
my_function() {
    echo "$1"
}

# Zsh
my_function() {
    echo "$1"
}
# or
function my_function {
    echo "$1"
}

# Fish
function my_function
    echo $argv[1]
end

# Nushell
def my_function [param: string] {
    echo $param
}
```

### Conditionals

```bash
# POSIX sh / Bash / Zsh / Oil
if [ "$x" -eq 5 ]; then
    echo "x is 5"
fi

# Fish
if test "$x" -eq 5
    echo "x is 5"
end

# Nushell
if $x == 5 {
    echo "x is 5"
}
```

### Loops

```bash
# POSIX sh / Bash / Zsh / Oil
for i in 1 2 3; do
    echo "$i"
done

# Fish
for i in 1 2 3
    echo $i
end

# Nushell
for i in [1 2 3] {
    echo $i
}
```

### Command Substitution

```bash
# POSIX sh / Bash / Zsh / Oil
result=$(command)
result=`command`  # Old style

# Fish
set result (command)

# Nushell
let result = (command)
```

### Pipelines

```bash
# POSIX sh / Bash / Zsh / Oil
cat file.txt | grep pattern | wc -l

# Fish
cat file.txt | grep pattern | wc -l

# Nushell (structured data)
open file.txt | lines | where $it =~ pattern | length
```

## Ecosystem and Community

| Aspect | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|--------|----------|------|-----|------|---------|----------|
| **Package Manager** | N/A | N/A | Oh My Zsh, etc | Fisher, Oh My Fish | Built-in | N/A |
| **Plugin Ecosystem** | ❌ | Limited | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ⭐ |
| **Community Size** | N/A | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| **Documentation** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Learning Curve** | 📈 Low | 📈 Medium | 📈 High | 📈 Low | 📈 High | 📈 Medium |
| **Enterprise Use** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ⭐ | ⭐ |

## Platform Support

| Platform | POSIX sh | Bash | Zsh | Fish | Nushell | Oil/Oils |
|----------|----------|------|-----|------|---------|----------|
| **Linux** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **macOS** | ✅ | ✅ | ✅ Default | ✅ | ✅ | ✅ |
| **FreeBSD** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Windows (Native)** | ❌ | Git Bash | ❌ | ❌ | ✅ | ❌ |
| **Windows (WSL)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Android (Termux)** | ✅ | ✅ | ✅ | ✅ | ✅ | ❓ |
| **Containers** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## Use Case Recommendations

### Best For System Administration
**Winner: Bash**
- Universal availability
- Massive ecosystem
- Industry standard
- Extensive documentation

### Best For Interactive Use
**Winner: Fish**
- Outstanding out-of-box experience
- Intuitive syntax
- Excellent auto-suggestions
- Beautiful defaults

### Best For Power Users
**Winner: Zsh**
- Incredible customization
- Powerful completion system
- Extensive plugin ecosystem
- Advanced globbing

### Best For Data Processing
**Winner: Nushell**
- Structured data handling
- Built-in data types
- Pipeline operations on tables
- Modern programming features

### Best For Scripts
**Winner: POSIX sh (for portability) / Bash (for features)**
- POSIX for maximum compatibility
- Bash for feature-rich scripts
- Both have excellent tooling

### Best For Learning
**Winner: Fish or Bash**
- Fish: Gentle learning curve, helpful errors
- Bash: Industry standard, vast resources

### Best For Innovation
**Winner: Oil/Oils**
- Fixing shell's historic problems
- Better error handling
- Principled design
- Compatible yet modern

## Migration Paths

### From Bash → Zsh
```bash
# Most Bash scripts work in Zsh
# Key differences:
# - Arrays are 1-indexed in Zsh
# - Word splitting behaves differently
# - Some Bash 4+ features missing

# Add to .zshrc for better compatibility:
setopt BASH_REMATCH
setopt KSH_ARRAYS  # 0-indexed arrays
```

### From Bash → Fish
```fish
# Requires syntax rewrite
# Use bass plugin for Bash script compatibility
# Tools available:
fisher install edc/bass
bass source ~/.bashrc
```

### From Any → Nushell
```nushell
# Complete paradigm shift
# Think in terms of structured data
# Gradual migration recommended
# Can shell out to other shells:
^/bin/bash -c "legacy script"
```

## Feature Availability by Version

### Bash Version Features
| Feature | 3.x | 4.x | 5.x |
|---------|-----|-----|-----|
| Associative Arrays | ❌ | ✅ | ✅ |
| `${var,,}` case conversion | ❌ | ✅ | ✅ |
| Coprocesses | ❌ | ✅ | ✅ |
| `mapfile`/`readarray` | ❌ | ✅ | ✅ |
| `${var@Q}` quoting | ❌ | ❌ | ✅ |

### Zsh Version Features
| Feature | 4.x | 5.x |
|---------|-----|-----|
| Floating point math | ✅ | ✅ |
| PCRE support | ❌ | ✅ |
| Better Unicode | Limited | ✅ |
| Improved completion | Basic | Advanced |

## Startup File Execution Order

### Bash
1. `/etc/profile` (login shell)
2. `~/.bash_profile` or `~/.bash_login` or `~/.profile` (login shell)
3. `~/.bashrc` (interactive non-login)
4. `~/.bash_logout` (login shell exit)

### Zsh
1. `/etc/zshenv` (always)
2. `~/.zshenv` (always)
3. `/etc/zprofile` (login)
4. `~/.zprofile` (login)
5. `/etc/zshrc` (interactive)
6. `~/.zshrc` (interactive)
7. `/etc/zlogin` (login)
8. `~/.zlogin` (login)
9. `~/.zlogout` (login exit)

### Fish
1. `/etc/fish/config.fish`
2. `~/.config/fish/config.fish`
3. `~/.config/fish/conf.d/*.fish`

## Decision Matrix

| If You Want... | Choose... |
|----------------|-----------|
| Maximum portability | POSIX sh |
| Industry standard | Bash |
| Best interactive experience | Fish |
| Maximum customization | Zsh |
| Modern data processing | Nushell |
| Future-proof design | Oil/Oils |
| macOS default | Zsh |
| Linux default | Bash |
| Minimal resource usage | dash (POSIX sh) |
| Windows native support | Nushell or PowerShell |

## The Bottom Line

- **POSIX sh**: The Latin of shells - dead but omnipresent
- **Bash**: The English of shells - everyone speaks it
- **Zsh**: The Swiss Army knife - does everything
- **Fish**: The Tesla of shells - modern and user-friendly
- **Nushell**: The spacecraft - advanced but different world
- **Oil/Oils**: The time machine - fixing the past's mistakes

Choose based on your needs, but learn Bash regardless - it's the lingua franca of shell scripting.