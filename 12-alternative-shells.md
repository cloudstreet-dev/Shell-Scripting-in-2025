# Chapter 12: Alternative Shells - The Brave New World

> "There are two types of people: those who think POSIX compatibility is sacred, and those who created Fish shell." - The Shell Wars, 2025

While Bash and Zsh duke it out for supremacy, a new generation of shells has emerged, looking at 50 years of Unix tradition and saying, "What if we just... didn't do it that way?" These shells bring structured data, sane syntax, actual error messages, and other heretical ideas to the terminal.

## Fish: The Friendly Interactive Shell

Fish throws POSIX compatibility out the window in favor of actually being usable. It's like the shell equivalent of that friend who refuses to use vim because "modern text editors exist."

### Fish Philosophy: Sanity by Default

```fish
#!/usr/bin/env fish
# hello_fish.fish - Welcome to the sane side

# No more cryptic $@ or $*
function greet
    echo "Hello, $argv[1]!"  # Arrays start at 1, like Zsh
    echo "All arguments: $argv"
end

# No more [[ vs [ confusion
if test -f "file.txt"
    echo "File exists"
end

# Or use actual words!
if test -f "file.txt"; and test -r "file.txt"
    echo "File exists and is readable"
else if test -d "file.txt"
    echo "It's actually a directory"
else
    echo "File doesn't exist"
end

# Logical operators that make sense
if command -v docker; and command -v kubectl
    echo "Container tools installed"
end

# No more ; vs && confusion
cd /tmp; or echo "Failed to change directory"

# Variable scoping that isn't insane
set -l local_var "I'm local"        # Local to function
set -g global_var "I'm global"      # Global variable
set -U universal_var "I persist!"   # Persists across sessions!

# No more export nonsense
set -x PATH $PATH /new/path         # Export to environment

# Lists (arrays) are first-class citizens
set fruits apple banana cherry

for fruit in $fruits
    echo "I like $fruit"
end

# String manipulation without tears
set filename "document.pdf"
set name (string replace ".pdf" "" $filename)
set upper (string upper $name)
set length (string length $name)

echo "Name: $upper (length: $length)"

# Command substitution without backticks or $()
set current_date (date +%Y-%m-%d)
set file_count (count *.txt)

# Math without $((...)) or expr
set result (math "3.14 * 2.5")     # Floating point!
set sum (math "$argv[1] + $argv[2]")

# No more -eq, -ne, -gt nonsense
if test $sum -gt 10
    echo "Sum is greater than 10"
end

# Or use math directly
if test (math "$x > 5") = 1
    echo "x is greater than 5"
end
```

### Fish Autosuggestions and Syntax Highlighting

```fish
# Autosuggestions just work out of the box
# Type a command you've used before and see it suggested in gray

# Syntax highlighting shows errors BEFORE you run
# Red = command doesn't exist
# Blue = valid command
# Underline = valid file path

# Web-based configuration (yes, really)
fish_config  # Opens web UI for configuration

# Abbreviations (better than aliases)
abbr -a gs git status
abbr -a gp git push
abbr -a gl git pull
abbr -a gc git commit

# Now typing 'gs' and space expands to 'git status'
# You can see what it will expand to before running

# Functions are easier
function mkcd
    mkdir -p $argv[1]
    cd $argv[1]
end

# Save functions permanently
funcsave mkcd  # Saved to ~/.config/fish/functions/

# Event handlers
function on_git_commit --on-event git_commit
    echo "Commit made at "(date)
end

# Emit custom events
emit git_commit

# Prompt customization without insanity
function fish_prompt
    set -l last_status $status

    if test $last_status -eq 0
        set_color green
        echo -n "✓ "
    else
        set_color red
        echo -n "✗ "
    end

    set_color blue
    echo -n (prompt_pwd)  # Built-in abbreviated pwd

    set_color yellow
    echo -n (fish_git_prompt)  # Built-in git prompt

    set_color normal
    echo -n " → "
end

# Right prompt
function fish_right_prompt
    set_color cyan
    date "+%H:%M:%S"
    set_color normal
end
```

### Fish Completions: Actually Helpful

```fish
# Custom completions that are readable
complete -c myapp -s h -l help -d "Show help"
complete -c myapp -s v -l version -d "Show version"
complete -c myapp -s f -l file -r -d "Input file"
complete -c myapp -n "__fish_use_subcommand" -a start -d "Start the service"
complete -c myapp -n "__fish_use_subcommand" -a stop -d "Stop the service"

# Dynamic completions
function __fish_complete_users
    cat /etc/passwd | cut -d: -f1
end

complete -c myapp -s u -l user -a "(__fish_complete_users)" -d "Select user"

# Completions with conditions
complete -c git -n "__fish_seen_subcommand_from checkout" \
    -a "(git branch -a | sed 's/^[ *]*//')"

# Path completions
complete -c myapp -s p -l path -a "(__fish_complete_directories)"
```

## Nushell: Tables All the Way Down

Nushell treats everything as structured data. It's like PowerShell and Unix had a baby, and that baby went to data science school.

### Nushell: Everything is a Table

```nu
#!/usr/bin/env nu
# nushell_intro.nu - Welcome to structured data paradise

# List files as a table (not text!)
ls | where size > 1mb | sort-by modified

# Tables have real columns
ls | select name size modified | first 5

# JSON/YAML/TOML/CSV as first-class citizens
open data.json | where age > 25 | select name email

# Pipelines with structured data
ps | where cpu > 10 | select pid name cpu mem

# Math on columns
ls | where size > 1mb | math sum size

# Group and aggregate
ls | group-by extension | select extension count

# SQL-like operations
open users.csv
| where country == "USA"
| select name age city
| sort-by age --reverse
| first 10

# Working with nested data
open package.json | get dependencies | transpose

# HTTP requests return structured data
http get https://api.github.com/users/torvalds | select name public_repos

# System information as data
sys | get host | select name release version

# Environment as a record
$env | select PATH USER HOME

# Configuration as structured data
config | get table | update mode rounded

# Custom structured data
let person = {
    name: "Alice"
    age: 30
    skills: [rust python shell]
}

$person | update age 31 | insert city "New York"

# Functions with typed parameters
def greet [name: string, --excited: bool] {
    if $excited {
        echo $"Hello, ($name)!"
    } else {
        echo $"Hello, ($name)"
    }
}

# Pattern matching
match $file_extension {
    "rs" => { echo "Rust file" }
    "py" => { echo "Python file" }
    "sh" | "bash" => { echo "Shell script" }
    _ => { echo "Unknown file type" }
}
```

### Nushell Data Processing

```nu
# Real data processing examples

# Analyze git history
git log --oneline | lines | parse "{commit} {message}" | first 10

# Process log files
open app.log
| lines
| parse "{timestamp} [{level}] {message}"
| where level == "ERROR"
| select timestamp message

# System monitoring
loop {
    clear
    ps | where cpu > 5 | select pid name cpu
    sleep 1sec
}

# File analysis
ls **/*.rs
| select name size
| insert lines { |it| open $it.name | lines | length }
| sort-by lines --reverse
| first 10

# API data manipulation
http get https://jsonplaceholder.typicode.com/posts
| where userId == 1
| select title body
| to json

# Database-like joins
let users = open users.csv
let orders = open orders.csv

$users | join $orders user_id | where amount > 100

# Data transformation pipeline
open sales.csv
| where date > "2024-01-01"
| group-by region
| transpose region sales
| insert total { |it| $it.sales | math sum }
| sort-by total --reverse
| to html
| save sales_report.html

# Custom data types
def create-user [name: string, age: int, email: string] {
    {
        name: $name
        age: $age
        email: $email
        created: (date now)
    }
}

let user = create-user "Bob" 25 "bob@example.com"
```

## Oil Shell: Fixing Bash's Original Sins

Oil (now Oils) is trying to be a better Bash while maintaining compatibility. It's like Bash went to therapy and came back as a better shell.

### Oil/Osh: A Better Bash

```oil
#!/usr/bin/env osh
# oil_intro.oil - Bash but better

# Strict mode by default in Oil
shopt -s strict:all

# Or gradually upgrade
shopt -s simple_word_eval  # No word splitting by default
shopt -s simple_echo       # echo doesn't interpret backslashes

# Better error handling
try {
    ls /nonexistent
} except {
    echo "Directory doesn't exist"
}

# Proper arrays (no word splitting!)
var myarray = @(one two "three four" five)
for item in @myarray {
    echo $item  # "three four" stays together!
}

# Associative arrays that make sense
var user = {name: "Alice", age: 30, city: "NYC"}
echo $[user.name]  # Alice

# Expression mode with $(())
var x = $(( 3 + 4 * 5 ))  # 23

# Python-like expression mode with $[]
var y = $[3 + 4 * 5]      # 23
var z = $[x if x > 10 else 0]  # Ternary!

# Proper functions with return values
proc greet(name) {
    return "Hello, $name"
}

var greeting = greet("World")

# Block strings (no more heredoc pain)
var query = '''
    SELECT *
    FROM users
    WHERE age > 25
'''

# JSON literals
var config = {
    "server": "localhost",
    "port": 8080,
    "ssl": true
}

# Structured data with --json flag
ls --json | json read | where (size > 1000000)

# Tea language (Oil's expression language)
tea {
    var languages = ["python", "rust", "go"]
    var versions = languages => map(lang => `$lang --version`)

    for lang, ver in zip(languages, versions) {
        print("$lang: $ver")
    }
}

# Better command substitution
var files = $(ls -la)  # Old way (compat)
var files = @(ls -la)  # New way (array)
var files = ^(ls -la)  # Quoted array

# Ruby-like blocks
cd /tmp {
    echo "Now in /tmp"
    touch temp.txt
}  # Automatically returns to original directory

# Hay configuration language (built-in)
hay define Package

Package myapp {
    version = "1.0.0"
    dependencies = @(libc zlib openssl)

    Build {
        cmd = "make -j4"
        env = {CC: "clang", CFLAGS: "-O3"}
    }
}
```

## Xonsh: Python Meets Shell

Xonsh is what happens when Python and Bash have a baby. It's a Python-powered shell that can run both Python and shell commands.

### Xonsh: Shell + Python

```python
#!/usr/bin/env xonsh
# xonsh_intro.xsh - Python in your shell

# Run shell commands
ls -la
echo "Hello from shell"

# Run Python code
import os
print(f"Current directory: {os.getcwd()}")

# Mix them freely!
for file in $(ls *.txt):
    with open(file) as f:
        print(f"{file}: {len(f.readlines())} lines")

# Python variables in shell commands
name = "World"
echo @(f"Hello, {name}")

# Capture command output as Python
files = $(ls).split()
print(f"Found {len(files)} files")

# Use Python libraries in shell
import requests
response = requests.get("https://api.github.com")
echo @(response.status_code)

# Conditional execution
import platform
if platform.system() == "Darwin":
    brew update
else:
    apt update

# Environment variables as Python dict
$PATH.append("/new/path")
$MY_VAR = "value"
print($ENV)

# Python subprocess with shell syntax
!(ls -la | grep ".py")  # Returns CompletedCommand object

# Captured subprocess
output = !(ls -la)
print(output.out)  # stdout
print(output.err)  # stderr
print(output.rtn)  # return code

# Background jobs
long_task &

# Job control
jobs
bg
fg

# Aliases with Python
aliases['ll'] = 'ls -la'
aliases['gs'] = lambda: git status

# Prompt customization with Python
$PROMPT = lambda: f"{os.getcwd()} {datetime.now():%H:%M} > "

# History as Python objects
for cmd in __xonsh__.history[-10:]:
    print(f"{cmd.timestamp}: {cmd.cmd}")

# Event system
@events.on_precommand
def precommand(cmd):
    print(f"About to run: {cmd}")

# Custom completions
from xonsh.completers.tools import *

@xonsh_complete('myapp')
def _myapp_completer(prefix, line, begidx, endidx, ctx):
    return {"start", "stop", "restart"}
```

## Ion: The Rust-Powered Shell

Ion is Redox OS's shell, written in Rust for safety and performance.

### Ion: Safety and Speed

```ion
#!/usr/bin/env ion
# ion_intro.ion - Rust safety in shell form

# Variables with types
let name: str = "Alice"
let age: int = 30
let pi: float = 3.14159

# Arrays
let fruits: [str] = [apple banana cherry]

# Iteration
for fruit in @fruits
    echo $fruit
end

# Functions with types
fn greet name: str
    echo "Hello, $name"
end

# Pattern matching
match $filename
    case *.rs
        echo "Rust source"
    case *.py
        echo "Python source"
    case _
        echo "Unknown type"
end

# String manipulation
let upper = @upper($name)
let lower = @lower($name)
let length = @len($name)

# Method syntax
let result = @(echo $name | @upper | @replace("A", "4"))

# Error handling
try
    cd /nonexistent
catch
    echo "Failed to change directory"
end

# Scripting with let
let result = @(
    ls -la |
    grep ".rs" |
    wc -l
)

# Conditionals
if test $age -gt 18
    echo "Adult"
else if test $age -gt 12
    echo "Teenager"
else
    echo "Child"
end

# Ranges
for i in 1..10
    echo $i
end

# Hash maps
let user: hmap[str] = {
    name: "Bob"
    email: "bob@example.com"
}

echo $user[name]

# Arithmetic
let sum = @calculate($age + 5)
let product = @calculate(3.14 * 2)
```

## Elvish: Expressive Programming Language

Elvish treats the shell as a full programming language with pipelines as structured data.

### Elvish: Clean and Powerful

```elvish
#!/usr/bin/env elvish
# elvish_intro.elv - Expressive shell programming

# Variables and types
var name = "Alice"
var age = 30
var scores = [95 87 92]

# Maps (dictionaries)
var person = [
    &name=Alice
    &age=30
    &city="New York"
]

echo $person[name]

# Functions
fn greet {|name|
    echo "Hello, "$name
}

greet World

# Lambdas
var square = {|x| * $x $x }
echo (square 5)  # 25

# Pipelines with structured data
ls | each {|file|
    echo "File: "$file
}

# Exception handling
try {
    cat /nonexistent
} except e {
    echo "Error: "$e
} else {
    echo "Success"
} finally {
    echo "Cleanup"
}

# List comprehension-like
put $@scores | each {|s| + $s 10}

# Parallel execution
run-parallel {
    sleep 2
    echo "Task 1"
} {
    sleep 1
    echo "Task 2"
}

# Namespaces and modules
use str
echo (str:upper "hello")

use re
echo (re:match '^[0-9]+$' "123")

# Custom modules
# ~/.elvish/lib/mymod.elv
fn exported-fn {
    echo "From module"
}

# Use it
use mymod
mymod:exported-fn

# Interactive features
edit:binding[Alt-Enter] = { edit:insert-at-dot "\n" }

# Custom completions
edit:completion:arg-completer[git] = {|@args|
    if (eq $args[-1] checkout) {
        git branch | each {|b| str:trim $b }
    }
}

# Persistent data
use store
store:set-env MY_VAR "value"
```

## Comparison Table: Alternative Shells

| Feature | Fish | Nushell | Oil | Xonsh | Ion | Elvish |
|---------|------|---------|-----|-------|-----|--------|
| POSIX Compatible | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Syntax Highlighting | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| Autosuggestions | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ✅ |
| Structured Data | ⚠️ | ✅ | ⚠️ | ✅ | ⚠️ | ✅ |
| Floating Point | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Language | C++ | Rust | C++ | Python | Rust | Go |
| Error Messages | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Web Config | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Learning Curve | Low | Medium | Low | Medium | Medium | Medium |

## When to Use Which Shell

### Use Fish When:
- You want a better interactive experience
- You don't need POSIX compatibility
- You value user-friendliness over tradition
- You're tired of Bash's cryptic syntax

### Use Nushell When:
- You work with structured data frequently
- You want SQL-like operations in your shell
- You treat shell as a data processing tool
- You like the PowerShell concept but not Windows

### Use Oil When:
- You need better Bash with compatibility
- You're migrating from Bash gradually
- You want modern features without learning a new shell
- You value correctness and error handling

### Use Xonsh When:
- You're a Python developer
- You want to mix Python and shell freely
- You need Python libraries in your shell
- You want a scriptable shell with a real programming language

### Use Ion When:
- You care about performance and safety
- You're using Redox OS
- You like Rust's philosophy
- You want a modern shell with traditional feel

### Use Elvish When:
- You want a shell as a programming language
- You like functional programming concepts
- You want powerful interactive features
- You value clean, consistent syntax

## The Future is Structured

These alternative shells represent different visions of what a shell should be in 2025. They challenge the notion that we must forever be bound by decisions made in 1979. Whether it's Fish's user-friendliness, Nushell's structured data, or Xonsh's Python integration, each offers a glimpse of what shells could be if we're willing to let go of the past.

The question isn't whether these shells are better than Bash or Zsh. It's whether you're ready to leave the comfort of POSIX compatibility for the promised land of sane syntax, helpful error messages, and structured data. Choose your adventure wisely.

---

*Next Chapter: Shell Scripting Best Practices 2025 (Where We Learn From Decades of Mistakes)*