# Chapter 9: Zsh Fundamentals - Beyond Bash

> "Zsh is what happens when Bash goes to college, discovers philosophy, and comes back with opinions about everything." - A Bash Purist

Welcome to Zsh, the Z shell, where arrays start at 1 (because computer scientists were wrong all along), tab completion actually works, and your prompt can display information you didn't even know existed. It's like Bash's overachieving younger sibling who went to MIT.

## Why Zsh? The Compelling Arguments

```bash
#!/bin/zsh
# why_zsh.zsh - Reasons to switch

# 1. Better tab completion out of the box
cd /u/l/b<TAB>  # Expands to /usr/local/bin

# 2. Spelling correction
$ sl
zsh: correct 'sl' to 'ls' [nyae]?

# 3. Better globbing
ls **/*.txt  # Recursive search without find

# 4. Floating point arithmetic
$ echo $(( 3.14 * 2.5 ))
7.85  # Bash would cry here

# 5. Better array handling (we'll get to the 1-indexing)
array=(one two three)
echo $array  # Prints all elements (not just first!)

# 6. Powerful prompt customization
# Your prompt can show git status, battery level, weather...

# 7. Shared command history by default
# All terminals share the same history immediately
```

## The Great Index Debate: Arrays Start at 1

### Zsh's 1-Based Arrays

```zsh
#!/bin/zsh
# array_indexing.zsh - The controversial choice

# Create an array
fruits=(apple banana cherry date elderberry)

# Access elements (1-indexed!)
echo $fruits[1]    # apple (not banana!)
echo $fruits[2]    # banana
echo $fruits[-1]   # elderberry (last element)
echo $fruits[-2]   # date (second to last)

# This will blow your mind if you're from Bash
echo ${fruits[0]}  # Empty! There is no index 0!

# Range selection
echo ${fruits[2,4]}     # banana cherry date
echo ${fruits[2,-1]}    # banana to elderberry
echo ${fruits[-3,-1]}   # cherry date elderberry

# Array length (same as Bash)
echo ${#fruits}         # 5
echo ${#fruits[@]}      # 5 (also works)

# But wait, there's more!
# You can make Zsh use 0-indexing if you're stubborn
setopt KSH_ARRAYS  # Now arrays are 0-indexed
echo $fruits[0]    # apple (sanity restored?)
unsetopt KSH_ARRAYS  # Back to 1-indexing

# The philosophical argument for 1-indexing
# "The first element" naturally maps to index 1
# "The second element" naturally maps to index 2
# It's how humans count!

# Converting Bash scripts to Zsh
convert_bash_arrays() {
    # Bash way (0-indexed)
    bash_array[0]="first"
    bash_array[1]="second"

    # Zsh way (1-indexed)
    zsh_array[1]="first"
    zsh_array[2]="second"

    # Or just increment all indices by 1
}
```

### Advanced Array Operations

```zsh
#!/bin/zsh
# array_operations.zsh - Zsh array superpowers

# Array creation methods
array1=(one two three)                    # Standard
array2=(${(f)"$(cat file.txt)"})         # From file lines
array3=(${(s/:/)PATH})                   # Split string on delimiter
array4=({1..10})                          # Range expansion
array5=(*.txt(N))                         # Glob with null glob option

# Associative arrays (like Bash but better)
typeset -A hash
hash[name]="Alice"
hash[age]=30
hash[city]="New York"

# Key-value initialization
typeset -A colors=(
    red    "#FF0000"
    green  "#00FF00"
    blue   "#0000FF"
)

# Array transformations
array=(one two three four five)

# Uppercase all elements
echo ${(U)array}  # ONE TWO THREE FOUR FIVE

# Lowercase
echo ${(L)array}  # one two three four five

# Capitalize
echo ${(C)array}  # One Two Three Four Five

# Quote each element
echo ${(q)array}  # 'one' 'two' 'three' 'four' 'five'

# Join with delimiter
echo ${(j:,:)array}  # one,two,three,four,five

# Sort array
echo ${(o)array}   # Ascending order
echo ${(O)array}   # Descending order

# Unique elements
array_with_dupes=(a b c a b d)
echo ${(u)array_with_dupes}  # a b c d

# Array filtering
numbers=(1 2 3 4 5 6 7 8 9 10)
# Get elements matching pattern
echo ${(M)numbers:#[2468]*}  # 2 4 6 8 10

# Array arithmetic
values=(10 20 30 40 50)
# Sum all elements
sum=0
for val in $values; do
    (( sum += val ))
done
echo "Sum: $sum"

# Or using reduce-like operation
echo $(( ${(j:+:)values} ))  # 150

# Nested arrays (sort of)
declare -A matrix
matrix[1,1]=a
matrix[1,2]=b
matrix[2,1]=c
matrix[2,2]=d

echo ${matrix[1,2]}  # b
```

## Parameter Expansion: Zsh's Swiss Army Knife

```zsh
#!/bin/zsh
# parameter_expansion.zsh - More flags than the UN

text="Hello World from Zsh"

# Basic expansions (like Bash)
echo ${text:6}       # World from Zsh
echo ${text:6:5}     # World
echo ${#text}        # 21 (length)

# Zsh-specific flags (the magic happens here)
# Format: ${(flags)variable}

# (U) - Uppercase
echo ${(U)text}      # HELLO WORLD FROM ZSH

# (L) - Lowercase
echo ${(L)text}      # hello world from zsh

# (C) - Capitalize each word
echo ${(C)text}      # Hello World From Zsh

# (V) - Make visible (show special characters)
special="Hello\tWorld\n"
echo ${(V)special}   # Hello^IWorld^J

# (q) - Quote for re-input
dangerous='$USER `whoami` $(date)'
echo ${(q)dangerous}  # \$USER\ \`whoami\`\ \$\(date\)

# (Q) - Remove one level of quotes
quoted="'Hello World'"
echo ${(Q)quoted}    # Hello World

# (z) - Split into words using shell parsing
command="ls -la /home"
words=(${(z)command})
echo $words[1]       # ls
echo $words[2]       # -la
echo $words[3]       # /home

# (f) - Split on newlines
multiline="line1
line2
line3"
lines=(${(f)multiline})
echo $lines[2]       # line2

# (s) - Split on string
csv="apple,banana,cherry"
items=(${(s:,:)csv})
echo $items[2]       # banana

# (j) - Join with string
array=(one two three)
echo ${(j:/:)array}  # one/two/three

# (@) - Treat as array even in scalar context
array=(one two three)
for item in ${(@)array}; do
    echo "Item: $item"
done

# Combining flags
text="  HELLO WORLD  "
echo ${(L)${(V)text}}  # Shows lowercase with visible spaces

# Pattern removal with flags
files=(document.txt image.png script.sh)
echo ${files%.???}   # Remove 3-char extensions
echo ${(U)files%.???}  # Remove extensions and uppercase

# Nested expansion with flags
name="john_doe"
echo ${(C)${name//_/ }}  # John Doe (replace _ with space, then capitalize)
```

## Globbing: Pattern Matching on Steroids

### Extended Globbing

```zsh
#!/bin/zsh
# globbing.zsh - File matching wizardry

# Basic globbing (like Bash)
ls *.txt
ls file?.log

# Recursive globbing (no find needed!)
ls **/*.txt              # All .txt files recursively
ls **/node_modules/      # All node_modules directories

# Glob qualifiers (the secret sauce)
# Format: pattern(qualifier)

# File type qualifiers
ls *(.)      # Regular files only
ls *(/)      # Directories only
ls *(*)      # Executable files
ls *(@)      # Symbolic links

# Size qualifiers
ls *(Lm+10)  # Files larger than 10MB
ls *(Lm-1)   # Files smaller than 1MB
ls *(Lk+100) # Files larger than 100KB

# Time qualifiers
ls *(mh-1)   # Modified in last hour
ls *(md-7)   # Modified in last 7 days
ls *(mM-10)  # Modified in last 10 minutes
ls *(am-1)   # Accessed in last day

# Permission qualifiers
ls *(U)      # Owned by current user
ls *(G)      # Owned by current group
ls *(w)      # World-writable
ls *(W)      # World-writable (including directories)

# Combining qualifiers
ls *(.mh-1Lm+1)  # Regular files modified in last hour larger than 1MB
ls *(ULm+10)     # Files owned by me larger than 10MB

# Sorting qualifiers
ls *(om)     # Order by modification time (newest first)
ls *(Om)     # Reverse order by modification time
ls *(oL)     # Order by size (largest first)
ls *(on)     # Order by name

# Limiting results
ls *(om[1,10])   # 10 most recently modified files
ls *(OL[1,5])    # 5 smallest files

# Null glob (don't fail if no matches)
files=(*.txt(N))
if (( ${#files} > 0 )); then
    echo "Found ${#files} text files"
else
    echo "No text files found"
fi

# Numeric ranges
ls file<1-100>.txt    # file1.txt through file100.txt
ls log_<2020-2025>_*.txt  # Logs from 2020 to 2025

# Exclusion patterns
setopt EXTENDED_GLOB
ls ^*.txt           # Everything except .txt files
ls *~*.bak          # All files except .bak files
ls (^(node_modules|.git)/)#*.js  # JS files not in node_modules or .git

# Advanced pattern matching
ls (#i)*.TXT        # Case-insensitive matching
ls (#a3)pattern     # Approximate matching (up to 3 errors)
ls (#s)**.txt       # Follow symlinks in recursive glob

# Brace expansion with glob
echo {src,test}/**/*.{js,ts}  # JS and TS files in src and test
```

### Glob Operators

```zsh
#!/bin/zsh
# glob_operators.zsh - Pattern matching syntax

setopt EXTENDED_GLOB  # Enable extended patterns

# * - Zero or more characters
ls *.txt

# ? - Single character
ls file?.txt

# [...] - Character class
ls file[0-9].txt
ls [A-Z]*.txt

# ^ - Negation (with EXTENDED_GLOB)
ls ^*.txt          # Not .txt files
ls [^0-9]*         # Not starting with digit

# ~ - Exclusion (with EXTENDED_GLOB)
ls *~*.bak         # All except .bak

# | - Alternation (with EXTENDED_GLOB)
ls *.(@(jpg|png|gif))   # Image files

# # - Closure operators
ls a#.txt          # a.txt, aa.txt, aaa.txt, etc.
ls a##.txt         # aa.txt, aaa.txt, etc. (at least one)

# <-> - Numeric range
ls file<1-100>.txt
ls port<1024-65535>

# (...) - Grouping
ls (foo|bar)*.txt

# Recursive with conditions
find_large_old_files() {
    # Files larger than 100MB modified more than 30 days ago
    ls **/*(.Lm+100mM+30)
}

# Complex example: Clean build artifacts
clean_build() {
    # Remove all but source files
    rm -rf **/node_modules
    rm -f **/*.{o,pyc,class}~*.{c,py,java}
    rm -f **/._*  # macOS metadata files
    rm -rf **/.{cache,pytest_cache,mypy_cache}
}
```

## Completion System: Tab Your Way to Victory

```zsh
#!/bin/zsh
# completion.zsh - The most powerful completion system

# Initialize completion system
autoload -Uz compinit && compinit

# Basic completion
cd /u/l/b<TAB>     # Expands to /usr/local/bin

# Command specific completions
git a<TAB>         # Shows: add, am, apply, archive...
docker r<TAB>      # Shows: run, rm, rmi, restart...

# File type specific completion
vim <TAB>          # Shows only text files
gcc <TAB>          # Shows only C files

# Option completion
ls --<TAB>         # Shows all long options
tar -<TAB>         # Shows all tar options

# Smart completion
ssh <TAB>          # Shows hosts from ~/.ssh/config
git checkout <TAB> # Shows branches
kill <TAB>         # Shows running processes

# Custom completions
_my_command() {
    local -a options
    options=(
        'start:Start the service'
        'stop:Stop the service'
        'restart:Restart the service'
        'status:Check service status'
    )
    _describe 'command' options
}
compdef _my_command my_command

# Advanced completion configuration
# Case-insensitive completion
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Z}'

# Colorful completion menu
zstyle ':completion:*' menu select
zstyle ':completion:*' list-colors ${(s.:.)LS_COLORS}

# Group completions by type
zstyle ':completion:*' group-name ''
zstyle ':completion:*:descriptions' format '%B%F{yellow}── %d ──%f%b'

# Enable completion caching
zstyle ':completion:*' use-cache on
zstyle ':completion:*' cache-path ~/.zsh/cache

# Fuzzy completion
zstyle ':completion:*' matcher-list '' \
    'm:{a-z\-}={A-Z\_}' \
    'r:[^[:alpha:]]||[[:alpha:]]=** r:|=* m:{a-z\-}={A-Z\_}' \
    'r:|?=** m:{a-z\-}={A-Z\_}'

# Complete in word
setopt COMPLETE_IN_WORD

# Move cursor to end after completion
setopt ALWAYS_TO_END

# Completion for aliases
setopt COMPLETE_ALIASES

# Custom widget for completion
zle -C complete-files complete-word _generic
zstyle ':completion:complete-files:*' completer _files
bindkey '^F' complete-files

# Directory stack completion
setopt AUTO_PUSHD
setopt PUSHD_IGNORE_DUPS
setopt PUSHD_MINUS
alias d='dirs -v'
# Now cd -<TAB> shows directory stack

# Host completion from various sources
zstyle ':completion:*:hosts' hosts \
    ${=${${(f)"$(cat {/etc/ssh_,~/.ssh/known_}hosts(|2)(N) 2>/dev/null)"}%%[#| ]*}//,/ }

# Process completion with colors
zstyle ':completion:*:*:kill:*:processes' list-colors '=(#b) #([0-9]#)*=0=01;31'
zstyle ':completion:*:kill:*' command 'ps -u $USER -o pid,%cpu,tty,cputime,cmd'
```

## Prompt Customization: Information Overload

```zsh
#!/bin/zsh
# prompt.zsh - Building the perfect prompt

# Enable prompt substitution
setopt PROMPT_SUBST

# Load colors
autoload -U colors && colors

# Simple prompt
PROMPT='%n@%m:%~ $ '  # username@hostname:path $

# Colored prompt
PROMPT='%{$fg_bold[green]%}%n@%m%{$reset_color%}:%{$fg_bold[blue]%}%~%{$reset_color%} $ '

# Multi-line prompt
PROMPT='╭─ %{$fg_bold[cyan]%}%n%{$reset_color%} at %{$fg_bold[yellow]%}%m%{$reset_color%} in %{$fg_bold[green]%}%~%{$reset_color%}
╰─$ '

# Right prompt (RPROMPT)
RPROMPT='%{$fg[green]%}[%*]%{$reset_color%}'  # Current time

# Dynamic prompt with git info
autoload -Uz vcs_info
precmd_vcs_info() { vcs_info }
precmd_functions+=( precmd_vcs_info )

zstyle ':vcs_info:git:*' formats '%F{240}on%f %F{red}%b%f'
zstyle ':vcs_info:*' enable git

PROMPT='%F{green}%n%f at %F{yellow}%m%f in %F{cyan}%~%f ${vcs_info_msg_0_}
%# '

# Conditional prompt elements
# Show exit code if non-zero
PROMPT='%(?.%F{green}✓%f.%F{red}✗ %?%f) %# '

# Show if in SSH session
[[ -n "$SSH_CLIENT" ]] && PROMPT_SSH="%F{red}[SSH]%f "
PROMPT="${PROMPT_SSH}%n@%m:%~ $ "

# Vi mode indicator
function zle-keymap-select zle-line-init {
    case $KEYMAP in
        vicmd) PROMPT_INDICATOR="%F{red}[N]%f" ;;
        viins|main) PROMPT_INDICATOR="%F{green}[I]%f" ;;
    esac
    zle reset-prompt
}
zle -N zle-line-init
zle -N zle-keymap-select

PROMPT='${PROMPT_INDICATOR} %~ $ '

# Async prompt updates
async_prompt() {
    # Start background job
    {
        sleep 1
        echo "Updated info"
    } &!

    # Update prompt when job completes
    ASYNC_DATA=$(cat)
    zle reset-prompt
}

# Transient prompt (minimal for previous commands)
transient_prompt() {
    PS1='$ '
    zle reset-prompt
}
zle -N transient_prompt
bindkey '^M' transient_prompt

# Custom prompt functions
battery_level() {
    if command -v pmset >/dev/null; then
        pmset -g batt | grep -Eo '[0-9]+%' | tr -d '%'
    fi
}

prompt_battery() {
    local level=$(battery_level)
    if [[ -n $level ]]; then
        if (( level > 50 )); then
            echo "%F{green}🔋$level%%%f"
        elif (( level > 20 )); then
            echo "%F{yellow}🔋$level%%%f"
        else
            echo "%F{red}🪫$level%%%f"
        fi
    fi
}

# Add to prompt
RPROMPT='$(prompt_battery) %*'
```

## History Management: Never Forget a Command

```zsh
#!/bin/zsh
# history.zsh - Advanced history configuration

# Basic settings
HISTFILE=~/.zsh_history
HISTSIZE=1000000
SAVEHIST=1000000

# History options
setopt EXTENDED_HISTORY          # Write timestamp
setopt HIST_EXPIRE_DUPS_FIRST   # Remove dupes first when trimming
setopt HIST_IGNORE_DUPS          # Don't record duplicate
setopt HIST_IGNORE_ALL_DUPS      # Remove old duplicate
setopt HIST_FIND_NO_DUPS         # Don't display dupes in search
setopt HIST_IGNORE_SPACE         # Don't record space-prefixed commands
setopt HIST_SAVE_NO_DUPS         # Don't write dupes to file
setopt HIST_VERIFY               # Show command before executing from history
setopt SHARE_HISTORY             # Share history between sessions
setopt HIST_REDUCE_BLANKS        # Remove extra blanks

# History expansion
setopt BANG_HIST                 # Enable ! history expansion

# History search
bindkey '^R' history-incremental-search-backward
bindkey '^S' history-incremental-search-forward

# History substring search (requires plugin)
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down

# Custom history functions
h() {
    if [ -z "$*" ]; then
        history 1
    else
        history 1 | grep -E --color=auto "$@"
    fi
}

# Show most used commands
most_used() {
    history | \
    awk '{CMD[$2]++;count++;}END { for (a in CMD)print CMD[a] " " CMD[a]/count*100 "% " a;}' | \
    grep -v "./" | \
    column -c3 -s " " -t | \
    sort -nr | nl | head -n${1:-10}
}

# Search history with fzf
fh() {
    local cmd=$(history -n 1 | fzf --tac --query="$1" --no-sort)
    if [[ -n "$cmd" ]]; then
        print -z "$cmd"
    fi
}

# History statistics
history_stats() {
    echo "History Statistics:"
    echo "==================="
    echo "Total commands: $(history | wc -l)"
    echo "Unique commands: $(history | awk '{print $2}' | sort -u | wc -l)"
    echo "Most recent: $(history | tail -1)"
    echo ""
    echo "Top 10 commands:"
    most_used 10
}

# Time-based history
today() {
    history -t '%Y-%m-%d' | grep "$(date +%Y-%m-%d)"
}

yesterday() {
    history -t '%Y-%m-%d' | grep "$(date -d yesterday +%Y-%m-%d 2>/dev/null || date -v-1d +%Y-%m-%d)"
}

# Persistent history across sessions
# Add to .zshrc
HISTFILE="$HOME/.zsh_history"
HISTSIZE=1000000
SAVEHIST=$HISTSIZE

# Immediately append to history
setopt INC_APPEND_HISTORY

# Import from bash history (one-time)
import_bash_history() {
    if [[ -f ~/.bash_history ]]; then
        cat ~/.bash_history | while read line; do
            print -S "$line"
        done
        echo "Imported $(wc -l < ~/.bash_history) commands from bash history"
    fi
}
```

## Hooks and Widgets: Event-Driven Shell

```zsh
#!/bin/zsh
# hooks_widgets.zsh - Responding to events

# Precmd hook - runs before each prompt
precmd() {
    # Update terminal title
    print -Pn "\e]0;%n@%m: %~\a"

    # Save last command to file
    echo "$(date): $(fc -ln -1)" >> ~/.zsh_command_log

    # Check for updates
    if [[ -f ~/.check_updates ]]; then
        check_for_updates
        rm ~/.check_updates
    fi
}

# Preexec hook - runs before command execution
preexec() {
    # Timer start
    timer=$(($(date +%s%N)/1000000))

    # Log command
    echo "Executing: $1" >> ~/.zsh_command_log

    # Notify long-running commands
    cmd=$1
    if [[ "$cmd" =~ ^(npm|yarn|docker|make) ]]; then
        echo "Starting potentially long command: $cmd"
    fi
}

# Chpwd hook - runs on directory change
chpwd() {
    # Auto-ls on cd
    ls -la

    # Activate virtual environment
    if [[ -f .venv/bin/activate ]]; then
        source .venv/bin/activate
    fi

    # Load .envrc if exists
    if [[ -f .envrc ]]; then
        source .envrc
    fi

    # Show git status
    if git rev-parse --git-dir > /dev/null 2>&1; then
        echo "Git repository detected:"
        git status -sb
    fi
}

# Periodic hook - runs periodically
PERIOD=300  # Every 5 minutes
periodic() {
    # Check for mail
    if [[ -f /var/mail/$USER ]]; then
        echo "You have new mail!"
    fi

    # Reminder system
    if [[ -f ~/.reminders ]]; then
        while IFS= read -r reminder; do
            echo "Reminder: $reminder"
        done < ~/.reminders
    fi
}

# Zle hooks (line editor)
zle -N zle-line-init
zle -N zle-keymap-select

zle-line-init() {
    # Initialize line editor
    echo -ne "\e[5 q"  # Blinking bar cursor
}

zle-keymap-select() {
    # Vi mode cursor change
    if [[ $KEYMAP == vicmd ]]; then
        echo -ne "\e[2 q"  # Block cursor
    else
        echo -ne "\e[5 q"  # Bar cursor
    fi
}

# Custom widgets
delete-word-or-char() {
    if [[ -n "$BUFFER" ]]; then
        zle backward-delete-word
    else
        zle backward-delete-char
    fi
}
zle -N delete-word-or-char
bindkey '^W' delete-word-or-char

# Accept and run suggestion
accept-and-run() {
    zle accept-line
    zle reset-prompt
}
zle -N accept-and-run
bindkey '^J' accept-and-run

# Edit command line in editor
autoload -z edit-command-line
zle -N edit-command-line
bindkey '^X^E' edit-command-line

# Custom completion widget
expand-or-complete-with-dots() {
    echo -n "..."
    zle expand-or-complete
    zle redisplay
}
zle -N expand-or-complete-with-dots
bindkey "^I" expand-or-complete-with-dots
```

Zsh takes everything Bash does and asks "but what if we made it better?" The result is a shell that's more powerful, more customizable, and yes, arrays that start at 1. Once you get used to its quirks, going back to Bash feels like downgrading from a smartphone to a flip phone.

---

*Next Chapter: Advanced Zsh Magic (Where We Push Zsh Beyond Its Limits and Into Another Dimension)*