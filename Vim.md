# Vim mode documentation

Welcome to Vim mode reference page. If you don't know what is Vim, what is Vim mode and how to use it, you should:

* Start Enki
* Open `Help` menu
* Select `Vim mode tutorial`
* Spend some time to learn it
* Return here to see full commands reference

## Mode switching

### Normal mode

Normal mode is a mode, which is used for the majority of time to edit the text. You can escape to it from any other mode with `Esc` button.

### Switch to Insert mode

In insert mode you can type text. Insert mode works just like Enki when Vim mode is not active. Remember, that you still can use any Enki shortcuts.

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| i       | Enter Insert mode                                                                             |
| I       | Enter Insrt mode and place cursor at the beginning of the line                                |
| a       | Enter Insert mode to Append text after cursor                                                 |
| A       | Enter Insert mode to Append text at the end of line                                           |
| o       | Open new line after current and enter Insert mode                                             |
| O       | Open new line before current and enter Insert mode                                            |
| s       | Substitute current character or selection. Remove it and enter Insert mode                    |
| S       | Substitute current line. Remove it and enter Insert mode                                      |
| C       | Change until end of line. Remove text until end of line and enter Insert mode                 |


### Visual mode

Visual mode allows you to select ranges of text to do something with it.

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| v       | Enter visual mode. In this mode any continuous peace of text can be selected.                 |
| V       | Enter Visual Lines mode. In this mode selection always contains complete lines                |


### Replace mode

Press `R` to enter Replace mode. In this mode you overwrite text instead of inserting new.


## Motion

* Up:

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| k       | Up                                                                                            |
| gg      | First line                                                                                    |

* Down:

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| j       | Down                                                                                          |
| G       | Last line                                                                                     |

* Left:

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| h       | Left                                                                                          |
| 0       | First character of the line                                                                   |
| ^       | First non-space character of the line                                                         |
| b       | Previous word (sequence of ALPHA-NUMERIC characters)                                          |
| B       | Previous word (sequence of NON-SPACE characters)                                              |

* Right:

| Command | Action                                                                                        |
|:-------:|-----------------------------------------------------------------------------------------------|
| l       | Right                                                                                         |
| $       | Last character of the line                                                                    |
| e       | End of word (sequence of ALPHA-NUMERIC characters)                                            |
| E       | End of word (sequence of NON-SPACE characters)                                                |
| w       | Beginning of next word (sequence of ALPHA-NUMERIC characters)                                 |
| W       | Beginning of next word (sequence of NON-SPACE characters)                                     |


## Text deletion
## Copy-pasting
## Searching
## Alignment
## Other commands
