**どんどん書き足して**


## Commands that need to be implemented
- echo with option -n
- cd with only a relative or absolute path
- pwd with no options
- export with no options
- unset with no options
- env with no options or arguments
- exit with no options

## Quarts
- ’ inhibit all interpretation of a sequence of characters.
- " inhibit all interpretation of a sequence of characters except for $.

## Redirections
- "<" should redirect input
- ">" should redirect output
- “<<” read input from the current source until a line containing only the delimiter is seen. it doesn’t need to update history
- “>>” should redirect output with append mode.

## Pipes |
- The output of each command in the pipeline is connected via a pipe to the input of the next command.

## Environment variables
- Environment variables ($ followed by characters) should expand to their values.

## ctl-
- ctrl-C print a new prompt on a newline.
- ctrl-D exit the shell.
- ctrl-\ do nothing.

## $?
$? should expand to the exit status of the most recently executed foreground
pipeline.