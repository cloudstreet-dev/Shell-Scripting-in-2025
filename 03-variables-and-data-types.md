# Chapter 3: Variables and Data Types - Not Your Grandpa's Strings

> "In shell scripting, everything is a string until proven otherwise." - Ancient Unix Proverb (I made this up)

Welcome to the wild world of shell variables, where type safety is a myth, arrays are afterthoughts, and everything is basically a string pretending to be something else. It's like JavaScript, but with more dollar signs and less predictability.

## The Great String Conspiracy

Here's the dirty secret of shell scripting: there are no data types. That integer? String. That boolean? String. That array? Believe it or not, also a string (with delusions of grandeur).

```bash
# These all look different, but they're all strings
name="Alice"
age=30
is_happy=true
pi=3.14159
numbers="1 2 3 4 5"

# The shell doesn't care
echo "$name is $age years old"  # Works fine
sum=$((age + 10))              # Shell converts string to number
```

It's like the shell looked at strongly-typed languages and said, "That seems like a lot of work."

## Variable Names: The Rules of Engagement

```bash
# Valid variable names
NAME="valid"
_name="valid"
name2="valid"
myVeryLongVariableName="valid but why"
MY_CONSTANT="valid and shouty"

# Invalid variable names (shell will judge you)
2name="nope"        # Can't start with a number
my-name="nope"      # No hyphens allowed
my.name="nope"      # No dots either
my name="nope"      # Definitely no spaces
```

### The Naming Convention Civil War

```bash
# UPPERCASE - Traditional for environment variables
PATH="/usr/bin:/bin"
HOME="/home/user"
SHELL="/bin/bash"

# lowercase - Modern scripts tend toward this
user_name="alice"
temp_file="/tmp/data.txt"
is_verbose=false

# camelCase - If you're coming from JavaScript (we don't judge... much)
userName="alice"
tempFile="/tmp/data.txt"
isVerbose=false

# PascalCase - Please don't
UserName="alice"  # This isn't C#
```

## Assignment: The Space, The Final Frontier

The number one mistake that will make you question your life choices:

```bash
# RIGHT - No spaces around =
name="Alice"

# WRONG - Shell thinks you're running a command called 'name'
name = "Alice"

# WRONG - Shell gets confused
name= "Alice"
name ="Alice"

# This actually works but does something different
name=Alice echo "$name"  # Sets name for just this command
```

## Variable Expansion: The Many Faces of $

The dollar sign is your gateway to variable values, and it has more personalities than a method actor:

### Basic Expansion

```bash
name="World"
echo "Hello, $name"        # Hello, World
echo "Hello, ${name}"      # Hello, World (safer)
echo "Hello, $name_file"   # Hello, (oops, looking for $name_file)
echo "Hello, ${name}_file" # Hello, World_file (better!)
```

### Parameter Expansion: The Swiss Army Knife

```bash
# Default values
echo "${name:-Anonymous}"      # Use Anonymous if name is unset or empty
echo "${name:=Anonymous}"      # Set and use Anonymous if unset or empty
echo "${age:-18}"              # Default age

# Existence checking
echo "${name:?Error: name not set}"  # Exit with error if unset
echo "${name:+exists}"               # Print 'exists' only if name is set

# String manipulation (Bash/Zsh, not pure POSIX)
file="document.pdf"
echo "${file%.pdf}"            # document (remove suffix)
echo "${file#doc}"            # ument.pdf (remove prefix)
echo "${file//pdf/txt}"       # document.txt (replace)
echo "${#file}"               # 12 (length)

# Case manipulation (Bash 4+)
text="Hello World"
echo "${text,,}"              # hello world (lowercase)
echo "${text^^}"              # HELLO WORLD (uppercase)
echo "${text^}"               # Hello World (capitalize first)
```

## Arrays: The Afterthought That Became Essential

### POSIX Arrays (The One Array to Rule Them All)

POSIX only has one array: the positional parameters `$@`:

```bash
#!/bin/sh
# The only "array" in POSIX
set -- "apple" "banana" "cherry"  # Set positional parameters
echo "$1"    # apple
echo "$2"    # banana
echo "$@"    # apple banana cherry
echo "$#"    # 3 (count)

# "Iterate" over the "array"
for fruit in "$@"; do
    echo "I like $fruit"
done

# Shift through elements
while [ $# -gt 0 ]; do
    echo "Current: $1"
    shift  # Remove first element
done
```

### Bash Arrays (Indexed)

Bash gives us real arrays (well, real-ish):

```bash
#!/bin/bash
# Declare an array
fruits=("apple" "banana" "cherry")
numbers=(1 2 3 4 5)

# Or declare explicitly
declare -a my_array

# Access elements (0-indexed!)
echo "${fruits[0]}"    # apple
echo "${fruits[1]}"    # banana
echo "${fruits[2]}"    # cherry

# All elements
echo "${fruits[@]}"    # apple banana cherry
echo "${fruits[*]}"    # apple banana cherry (single string with IFS)

# Array length
echo "${#fruits[@]}"   # 3

# Add elements
fruits+=("date")
fruits[10]="elderberry"  # Sparse arrays are OK!

# Iterate
for fruit in "${fruits[@]}"; do
    echo "Fruit: $fruit"
done

# With indices
for i in "${!fruits[@]}"; do
    echo "fruits[$i] = ${fruits[$i]}"
done

# Slicing
echo "${fruits[@]:1:2}"  # banana cherry (start at 1, take 2)
```

### Bash Associative Arrays (Hash Maps)

```bash
#!/bin/bash
# Declare associative array (Bash 4+)
declare -A user

# Set values
user[name]="Alice"
user[age]=30
user[email]="alice@example.com"

# Or all at once
declare -A colors=(
    [red]="#FF0000"
    [green]="#00FF00"
    [blue]="#0000FF"
)

# Access
echo "${user[name]}"      # Alice
echo "${colors[red]}"     # #FF0000

# All keys and values
echo "${!user[@]}"        # name age email (keys)
echo "${user[@]}"         # Alice 30 alice@example.com (values)

# Iterate over keys
for key in "${!user[@]}"; do
    echo "$key: ${user[$key]}"
done

# Check if key exists
if [[ -v user[phone] ]]; then
    echo "Phone exists"
else
    echo "No phone number"
fi
```

### Zsh Arrays (1-indexed, Because Why Not?)

```bash
#!/bin/zsh
# Zsh arrays are 1-indexed!
fruits=(apple banana cherry)
echo $fruits[1]    # apple (not banana!)
echo $fruits[2]    # banana

# Negative indices work
echo $fruits[-1]   # cherry (last element)

# Array operations
echo ${#fruits}    # 3 (length)
echo $fruits       # apple banana cherry (all elements)

# Associative arrays in Zsh
typeset -A user
user[name]=Alice
user[age]=30

# Or declare like this
typeset -A colors=(
    red    "#FF0000"
    green  "#00FF00"
    blue   "#0000FF"
)
```

## Environment Variables: The Global Gossips

Environment variables are like global variables that gossip between processes:

```bash
# Setting environment variables
export MYVAR="Hello"
export PATH="$HOME/bin:$PATH"

# Or in one line
MYVAR="Hello" export MYVAR

# Temporary environment for one command
LANG=C sort file.txt  # Use C locale just for this sort

# Common environment variables
echo "$HOME"       # User's home directory
echo "$USER"       # Username
echo "$PATH"       # Command search path
echo "$PWD"        # Current directory
echo "$OLDPWD"     # Previous directory
echo "$SHELL"      # Current shell
echo "$RANDOM"     # Random number (Bash/Zsh)
echo "$SECONDS"    # Seconds since shell started (Bash/Zsh)
echo "$LINENO"     # Current line number in script
```

## Special Variables: The Magic Ones

These variables are set by the shell and have special meanings:

```bash
#!/bin/bash
# script.sh

echo "Script name: $0"
echo "First arg: $1"
echo "Second arg: $2"
echo "All args: $@"
echo "All args (string): $*"
echo "Number of args: $#"
echo "Last exit code: $?"
echo "Current PID: $$"
echo "Last background PID: $!"

# The difference between $@ and $*
for arg in "$@"; do  # Treats each argument separately
    echo "Arg: $arg"
done

for arg in "$*"; do  # Treats all arguments as one string
    echo "All: $arg"
done

# IFS (Internal Field Separator) changes $*
IFS=','
echo "$*"  # Arguments separated by comma
```

## Variable Scope: The Visibility Wars

### Global by Default (The Chaos)

```bash
#!/bin/bash
name="Global Alice"

change_name() {
    name="Function Bob"  # This changes the global!
}

echo "$name"       # Global Alice
change_name
echo "$name"       # Function Bob (oops!)
```

### Local Variables (Bash/Zsh)

```bash
#!/bin/bash
name="Global Alice"

change_name() {
    local name="Local Bob"  # Only exists in this function
    echo "Inside: $name"    # Local Bob
}

change_name
echo "Outside: $name"      # Global Alice (unchanged!)

# Local with same techniques
process_file() {
    local file=$1
    local -i count=0        # Integer attribute
    local -r readonly_var="Can't change"  # Readonly
    local -a array=()       # Array
    local -A hash=()        # Associative array (Bash 4+)
}
```

## Read-only Variables: The Constants

```bash
# Make a variable read-only
readonly PI=3.14159
declare -r GRAVITY=9.81

# Trying to change them is futile
PI=3.14  # Error: PI: readonly variable

# Check if variable is readonly
declare -p PI  # Shows attributes

# Bash/Zsh constant patterns
readonly -a FRUITS=(apple banana)  # Readonly array
readonly -A COLORS=(               # Readonly associative array
    [red]="#FF0000"
    [blue]="#0000FF"
)
```

## Integer Variables: When Strings Pretend to be Numbers

```bash
#!/bin/bash
# Declare integer variables
declare -i count=0
declare -i sum=0

# Now they act like integers
count=count+1      # No need for $((...))
sum+=5            # Arithmetic operation

# But watch out
declare -i weird="hello"  # Sets to 0!
echo $weird              # 0

# Arithmetic contexts
age=25
(( age++ ))              # Increment
(( age += 5 ))           # Add 5
(( result = age * 2 ))   # Arithmetic assignment

# Arithmetic expansion
echo $(( 10 + 5 ))       # 15
echo $(( 10 / 3 ))       # 3 (integer division)
echo $(( 10 % 3 ))       # 1 (remainder)

# Let command (old style)
let "x = 5 + 3"
let x++
```

## Variable Attributes: The Personality Traits

```bash
#!/bin/bash
# Setting attributes
declare -i num=42        # Integer
declare -l lower="HELLO" # Lowercase (becomes 'hello')
declare -u upper="world" # Uppercase (becomes 'WORLD')
declare -r const="fixed" # Readonly
declare -x export_me     # Exported
declare -a array         # Indexed array
declare -A hash          # Associative array

# View attributes
declare -p num          # Shows: declare -i num="42"

# Remove attributes
declare +i num          # Remove integer attribute
declare +x export_me    # Unexport

# Check attributes
if [[ "${num@a}" == *i* ]]; then
    echo "num is an integer"
fi
```

## Variable Indirection: The Variable's Variable

```bash
#!/bin/bash
# The variable's name is in another variable
name="user"
user="Alice"

# Bash way (indirect expansion)
echo "${!name}"         # Alice

# Older way (eval - dangerous!)
eval echo "\$$name"     # Alice (but please don't)

# Practical example
for var in HOME USER SHELL; do
    echo "$var = ${!var}"
done

# Zsh way
print ${(P)name}        # Alice
```

## Command Substitution and Variables

```bash
# Capture command output
current_date=$(date)
files=$(ls -1 | wc -l)
kernel=$(uname -r)

# Multi-line command substitution
system_info=$(
    echo "Hostname: $(hostname)"
    echo "Kernel: $(uname -r)"
    echo "Uptime: $(uptime)"
)

# Nested command substitution
backup_name="backup_$(date +%Y%m%d)_$(hostname).tar.gz"

# Process substitution (Bash/Zsh)
diff <(sort file1.txt) <(sort file2.txt)

# Reading command output into array
IFS=$'\n' read -d '' -r -a lines < <(ls -1)
```

## Here Documents and Variables

```bash
# Variables are expanded
cat << EOF
Hello, $USER!
Your home is $HOME
Today is $(date)
EOF

# Prevent expansion with quotes
cat << 'EOF'
This won't expand: $USER
Neither will this: $(date)
EOF

# Here strings (Bash/Zsh)
grep "pattern" <<< "$variable"
while read -r line; do
    echo "$line"
done <<< "$multiline_var"
```

## Best Practices: The Variable Commandments

### 1. Always Quote Your Variables
```bash
# WRONG
rm $file  # Breaks with spaces

# RIGHT
rm "$file"

# EXCEPTION: When you want word splitting
for word in $sentence; do  # Intentional splitting
    echo "$word"
done
```

### 2. Use Meaningful Names
```bash
# BAD
a=5
x="file.txt"
tmp="/tmp/data"

# GOOD
retry_count=5
config_file="file.txt"
temp_directory="/tmp/data"
```

### 3. Initialize Your Variables
```bash
# BAD
echo "$unset_var"  # Prints nothing, might cause issues

# GOOD
name=""
count=0
found=false
```

### 4. Use Local in Functions
```bash
process_data() {
    local input_file="$1"
    local output_file="$2"
    local -i line_count=0

    # Process...
}
```

### 5. Validate Variable Contents
```bash
# Check if variable is set
if [ -z "$required_var" ]; then
    echo "Error: required_var not set" >&2
    exit 1
fi

# Check if variable is a number
if ! [[ "$number" =~ ^[0-9]+$ ]]; then
    echo "Error: '$number' is not a number" >&2
    exit 1
fi
```

## Advanced Variable Tricks

### The Accumulator Pattern
```bash
# Building strings
result=""
for file in *.txt; do
    result="${result}${file}\n"
done
printf "%b" "$result"

# Building arrays
files=()
while IFS= read -r line; do
    files+=("$line")
done < input.txt
```

### The Toggle Pattern
```bash
# Boolean toggle
verbose=false
[ "$1" = "-v" ] && verbose=true

if $verbose; then
    echo "Verbose mode enabled"
fi
```

### The Cache Pattern
```bash
# Memoization in shell
get_expensive_value() {
    if [ -z "$_cached_value" ]; then
        _cached_value=$(expensive_computation)
    fi
    echo "$_cached_value"
}
```

## Variable Debugging

```bash
# Show all variables
set

# Show only environment variables
env
printenv

# Show specific variable with type
declare -p varname

# Debug expansion
set -x  # Show commands as they execute
echo "${name:-default}"
set +x  # Turn off

# Check if variable exists
if [ -n "${var+x}" ]; then
    echo "var is set"
fi

# Bash specific
echo "${var@Q}"  # Quote for re-input
echo "${var@E}"  # Expand escape sequences
echo "${var@P}"  # Expand prompt sequences
echo "${var@A}"  # Assignment form
echo "${var@a}"  # Attributes
```

## The Variable Gotchas Hall of Fame

### 1. The Subshell Surprise
```bash
# Variables set in subshells don't persist
echo "test" | while read line; do
    count=$((count + 1))
done
echo "$count"  # Still 0!

# Solution: Avoid subshell
while read line; do
    count=$((count + 1))
done < file.txt
```

### 2. The IFS Incident
```bash
# Changing IFS affects word splitting
IFS=','
data="a,b,c"
for item in $data; do  # Splits on comma
    echo "$item"
done
# Remember to reset!
IFS=$' \t\n'
```

### 3. The Quote Quote Revolution
```bash
# Nested quoting nightmares
ssh server "echo \"Hello from \$(hostname)\""

# Better: Here documents
ssh server << 'EOF'
echo "Hello from $(hostname)"
EOF
```

## Real-World Variable Management

Here's a production-ready configuration management pattern:

```bash
#!/bin/bash
# config_manager.sh - Production variable management

# Default configuration
declare -A CONFIG=(
    [app_name]="MyApp"
    [port]=8080
    [debug]=false
    [log_level]="INFO"
    [max_connections]=100
)

# Load configuration from file
load_config() {
    local config_file="${1:-config.env}"

    if [ -f "$config_file" ]; then
        while IFS='=' read -r key value; do
            # Skip comments and empty lines
            [[ "$key" =~ ^#.*$ ]] && continue
            [ -z "$key" ] && continue

            # Remove quotes and whitespace
            value="${value%\"}"
            value="${value#\"}"
            value="${value%\'}"
            value="${value#\'}"

            CONFIG[$key]="$value"
        done < "$config_file"
    fi
}

# Validate configuration
validate_config() {
    local errors=0

    # Check required fields
    for required in app_name port; do
        if [ -z "${CONFIG[$required]}" ]; then
            echo "Error: $required is required" >&2
            ((errors++))
        fi
    done

    # Validate port number
    if ! [[ "${CONFIG[port]}" =~ ^[0-9]+$ ]]; then
        echo "Error: port must be a number" >&2
        ((errors++))
    fi

    # Validate log level
    case "${CONFIG[log_level]}" in
        DEBUG|INFO|WARN|ERROR) ;;
        *) echo "Error: Invalid log_level" >&2; ((errors++)) ;;
    esac

    return $errors
}

# Export configuration as environment variables
export_config() {
    for key in "${!CONFIG[@]}"; do
        export "APP_${key^^}=${CONFIG[$key]}"
    done
}

# Main
load_config "$1"
if validate_config; then
    export_config
    echo "Configuration loaded successfully"
else
    echo "Configuration validation failed" >&2
    exit 1
fi
```

Variables: they're strings, except when they're not, they're global, except when they're local, and they're simple, except when they're not. Welcome to shell scripting!

---

*Next Chapter: Control Flow - If Then Else Your Way to Glory (Where We Learn That Everything Has an Exit Code)*