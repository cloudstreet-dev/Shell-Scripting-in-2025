# Appendix A: POSIX Standard Reference

*The sacred texts of shell portability - boring but essential, like vegetables or seat belts.*

## What is POSIX?

POSIX (Portable Operating System Interface) is the standard that ensures your shell scripts work everywhere from a Raspberry Pi to a supercomputer. It's the lowest common denominator of shell functionality - not exciting, but universally supported.

## POSIX Shell Built-in Commands

These commands are guaranteed to exist in any POSIX-compliant shell:

| Command | Description | Example |
|---------|-------------|---------|
| `.` (dot) | Source a script in current shell | `. ./config.sh` |
| `:` (colon) | Null command (always returns 0) | `: ${VAR:=default}` |
| `break` | Exit from loop | `break 2` |
| `cd` | Change directory | `cd /home` |
| `continue` | Skip to next loop iteration | `continue` |
| `eval` | Evaluate arguments as command | `eval "$cmd"` |
| `exec` | Replace shell with command | `exec /bin/sh` |
| `exit` | Exit shell | `exit 1` |
| `export` | Export variables to environment | `export PATH` |
| `getopts` | Parse options | `getopts "hv" opt` |
| `hash` | Remember command locations | `hash -r` |
| `pwd` | Print working directory | `pwd` |
| `readonly` | Make variables readonly | `readonly VAR` |
| `return` | Return from function | `return 0` |
| `set` | Set shell options and positional parameters | `set -e` |
| `shift` | Shift positional parameters | `shift 2` |
| `test` or `[` | Evaluate conditional expression | `test -f file` |
| `times` | Print process times | `times` |
| `trap` | Set signal handlers | `trap cleanup EXIT` |
| `type` | Display command type | `type ls` |
| `ulimit` | Set resource limits | `ulimit -n 1024` |
| `umask` | Set file creation mask | `umask 022` |
| `unset` | Unset variables or functions | `unset VAR` |
| `wait` | Wait for job completion | `wait $!` |

## POSIX Special Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `$0` | Script name | `echo "$0"` |
| `$1` to `$9` | Positional parameters | `echo "$1"` |
| `$#` | Number of positional parameters | `if [ $# -eq 0 ]` |
| `$@` | All positional parameters (array-like) | `for arg in "$@"` |
| `$*` | All positional parameters (single string) | `echo "$*"` |
| `$?` | Exit status of last command | `if [ $? -eq 0 ]` |
| `$-` | Current shell options | `echo "$-"` |
| `$$` | Process ID of shell | `echo "PID: $$"` |
| `$!` | Process ID of last background command | `kill $!` |

## POSIX Parameter Expansion

| Expansion | Description | Example |
|-----------|-------------|---------|
| `${parameter}` | Basic expansion | `${HOME}` |
| `${parameter:-word}` | Use default if unset | `${VAR:-default}` |
| `${parameter:=word}` | Assign default if unset | `${VAR:=default}` |
| `${parameter:?word}` | Error if unset | `${VAR:?Error}` |
| `${parameter:+word}` | Use alternative if set | `${VAR:+alt}` |
| `${#parameter}` | Length of parameter | `${#STRING}` |
| `${parameter%word}` | Remove smallest suffix pattern | `${FILE%.txt}` |
| `${parameter%%word}` | Remove largest suffix pattern | `${PATH%%:*}` |
| `${parameter#word}` | Remove smallest prefix pattern | `${FILE#*/}` |
| `${parameter##word}` | Remove largest prefix pattern | `${PATH##*/}` |

## POSIX Test Operators

### File Test Operators

| Operator | Description |
|----------|-------------|
| `-b file` | Block special file |
| `-c file` | Character special file |
| `-d file` | Directory |
| `-e file` | File exists |
| `-f file` | Regular file |
| `-g file` | Set-group-ID flag set |
| `-h file` | Symbolic link |
| `-L file` | Symbolic link (same as -h) |
| `-p file` | Named pipe (FIFO) |
| `-r file` | Readable |
| `-s file` | Size greater than zero |
| `-S file` | Socket |
| `-t fd` | File descriptor is terminal |
| `-u file` | Set-user-ID flag set |
| `-w file` | Writable |
| `-x file` | Executable |

### String Test Operators

| Operator | Description |
|----------|-------------|
| `-z string` | String is empty |
| `-n string` | String is not empty |
| `string1 = string2` | Strings are equal |
| `string1 != string2` | Strings are not equal |

### Numeric Test Operators

| Operator | Description |
|----------|-------------|
| `n1 -eq n2` | Equal |
| `n1 -ne n2` | Not equal |
| `n1 -lt n2` | Less than |
| `n1 -le n2` | Less than or equal |
| `n1 -gt n2` | Greater than |
| `n1 -ge n2` | Greater than or equal |

## POSIX Shell Grammar

### Command Lists

```sh
# Sequential execution
command1 ; command2

# AND list (execute command2 only if command1 succeeds)
command1 && command2

# OR list (execute command2 only if command1 fails)
command1 || command2

# Background execution
command1 &

# Pipeline
command1 | command2 | command3

# Command grouping
{ command1; command2; }  # Execute in current shell
(command1; command2)     # Execute in subshell
```

### Control Structures

```sh
# If statement
if command; then
    commands
elif command; then
    commands
else
    commands
fi

# Case statement
case word in
    pattern1)
        commands
        ;;
    pattern2|pattern3)
        commands
        ;;
    *)
        default commands
        ;;
esac

# While loop
while command; do
    commands
done

# Until loop
until command; do
    commands
done

# For loop
for var in word1 word2 word3; do
    commands
done

# For loop (C-style not in POSIX!)
# This is NOT POSIX: for ((i=0; i<10; i++))
```

## POSIX Utilities

These external commands should be available on any POSIX system:

### Text Processing
- `awk` - Pattern scanning and processing
- `cat` - Concatenate files
- `cut` - Extract columns
- `grep` - Search text patterns
- `head` - Display first lines
- `sed` - Stream editor
- `sort` - Sort lines
- `tail` - Display last lines
- `tr` - Translate characters
- `uniq` - Remove duplicate lines
- `wc` - Word, line, character count

### File Operations
- `basename` - Strip directory from filename
- `chmod` - Change file permissions
- `cp` - Copy files
- `dirname` - Extract directory from path
- `find` - Find files
- `ln` - Create links
- `ls` - List directory contents
- `mkdir` - Create directories
- `mv` - Move/rename files
- `rm` - Remove files
- `rmdir` - Remove empty directories
- `touch` - Update file timestamps

### Process Management
- `kill` - Terminate processes
- `ps` - Process status
- `sleep` - Delay execution
- `wait` - Wait for process

### System Information
- `date` - Display date and time
- `env` - Display environment
- `id` - Display user identity
- `uname` - System information
- `who` - Display who is logged in

## POSIX Regular Expressions

### Basic Regular Expressions (BRE)

| Pattern | Meaning |
|---------|---------|
| `.` | Any single character |
| `*` | Zero or more of preceding |
| `^` | Start of line |
| `$` | End of line |
| `[abc]` | Character class |
| `[^abc]` | Negated character class |
| `[a-z]` | Character range |
| `\` | Escape special character |
| `\(\)` | Grouping (escaped) |
| `\1` to `\9` | Backreferences |

### Extended Regular Expressions (ERE)

| Pattern | Meaning |
|---------|---------|
| `+` | One or more of preceding |
| `?` | Zero or one of preceding |
| `|` | Alternation |
| `()` | Grouping (unescaped) |
| `{}` | Repetition count |

## POSIX Locale Categories

| Category | Description | Example |
|----------|-------------|---------|
| `LC_ALL` | Override all other LC_* | `LC_ALL=C` |
| `LC_COLLATE` | Collation order | `LC_COLLATE=en_US.UTF-8` |
| `LC_CTYPE` | Character classification | `LC_CTYPE=en_US.UTF-8` |
| `LC_MESSAGES` | Message language | `LC_MESSAGES=en_US.UTF-8` |
| `LC_MONETARY` | Monetary formatting | `LC_MONETARY=en_US.UTF-8` |
| `LC_NUMERIC` | Numeric formatting | `LC_NUMERIC=en_US.UTF-8` |
| `LC_TIME` | Time formatting | `LC_TIME=en_US.UTF-8` |

## POSIX Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1-125 | General errors |
| 126 | Command found but not executable |
| 127 | Command not found |
| 128+n | Terminated by signal n |
| 130 | Terminated by Ctrl+C (SIGINT) |
| 255 | Exit status out of range |

## POSIX Signal Numbers

| Signal | Number | Default Action | Description |
|--------|--------|---------------|-------------|
| SIGHUP | 1 | Terminate | Hangup |
| SIGINT | 2 | Terminate | Interrupt (Ctrl+C) |
| SIGQUIT | 3 | Core dump | Quit (Ctrl+\) |
| SIGILL | 4 | Core dump | Illegal instruction |
| SIGTRAP | 5 | Core dump | Trace trap |
| SIGABRT | 6 | Core dump | Abort |
| SIGKILL | 9 | Terminate | Kill (unblockable) |
| SIGPIPE | 13 | Terminate | Broken pipe |
| SIGALRM | 14 | Terminate | Alarm clock |
| SIGTERM | 15 | Terminate | Termination |
| SIGCHLD | 17 | Ignore | Child status changed |
| SIGCONT | 18 | Continue | Continue |
| SIGSTOP | 19 | Stop | Stop (unblockable) |
| SIGTSTP | 20 | Stop | Terminal stop |

## POSIX Compliance Checking

### How to Test for POSIX Compliance

```sh
#!/bin/sh
# Run your script with sh instead of bash/zsh
sh your_script.sh

# Use shellcheck with POSIX mode
shellcheck -s sh your_script.sh

# Test on minimal POSIX shell (dash)
dash your_script.sh

# Check for bashisms
checkbashisms your_script.sh
```

### Common Non-POSIX Features to Avoid

| Feature | Non-POSIX | POSIX Alternative |
|---------|-----------|-------------------|
| Arrays | `arr=(a b c)` | Use positional parameters |
| `[[` test | `[[ -f file ]]` | `[ -f file ]` |
| Process substitution | `<(command)` | Use temp files |
| Brace expansion | `{1..10}` | Use seq or loop |
| `function` keyword | `function foo()` | `foo()` |
| `let` arithmetic | `let x=5+3` | `x=$((5+3))` |
| `select` menu | `select opt` | Use case/read |
| `source` command | `source file` | `. file` |
| `<<<` here-string | `<<< "text"` | Use echo with pipe |
| `&>` redirect | `&> file` | `> file 2>&1` |

## POSIX File Hierarchy

Standard directories defined by POSIX:

| Directory | Purpose |
|-----------|---------|
| `/` | Root directory |
| `/bin` | Essential command binaries |
| `/dev` | Device files |
| `/etc` | System configuration files |
| `/lib` | Essential shared libraries |
| `/tmp` | Temporary files |
| `/usr` | User utilities and applications |
| `/usr/bin` | User command binaries |
| `/usr/lib` | User libraries |
| `/usr/share` | Architecture-independent data |
| `/var` | Variable data |

## Quick POSIX Script Template

```sh
#!/bin/sh
# POSIX-compliant shell script template

set -e  # Exit on error
set -u  # Exit on undefined variable

# POSIX way to get script directory
SCRIPT_DIR=$(CDPATH='' cd -- "$(dirname -- "$0")" && pwd)

# POSIX-compliant function
my_function() {
    local var="$1"
    echo "Processing: $var"
    return 0
}

# Main script
main() {
    # Check arguments
    if [ $# -eq 0 ]; then
        echo "Usage: $0 <argument>" >&2
        exit 1
    fi

    # Process arguments
    for arg in "$@"; do
        my_function "$arg"
    done
}

# Run main function
main "$@"
```

## Conclusion

POSIX may be boring, but it's the bedrock of portable shell scripting. Master these fundamentals, and your scripts will run anywhere from a 1990s Unix box to the latest cloud container. It's like learning Latin - dead, but somehow still everywhere.