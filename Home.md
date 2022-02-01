Welcome to the `gh-i` wiki, and a fine day it is!

<img alt="example_image" src="https://user-images.githubusercontent.com/15387611/151801136-c765eca3-c453-453a-ad6b-469ba2e2a454.png">

## Installation
```
gh extension install gennaro-tedesco/gh-i
```
of course [gh cli](https://github.com/cli/cli) is a prerequisite.

## Common queries

![demo](https://user-images.githubusercontent.com/15387611/151810424-38095e48-84b7-4a75-8a2e-fa0fb47eaf6f.gif)

```
# all the issues you created anywhere
 gh i
╭────────────────────────────────────────────────╮
│  state:any + author:yourself + where:anywhere  │
╰────────────────────────────────────────────────╯
```
```
# all the open issues across your repositories
$ gh i -s open -u @me --me=false
╭──────────────────────────────────────────────╮
│  state:open + author:any + where:your repos  │
╰──────────────────────────────────────────────╯

# set the alias
gh alias set todo 'i -u @me --me=false -s open'
gh todo
```
```
# all the open bug fixes you are waiting for
gh i -s open -l bug,fix
╭──────────────────────────────────────────────────────────────────╮
│  state:open + author:yourself + where:anywhere + labels:bug,fix  │
╰──────────────────────────────────────────────────────────────────╯
```

## Execute commands
To execute commands you must always pass the `-o` flag, to tell `gh-i` that you are piping to `stdout`
```
# view the issue in the terminal instead
gh i -u @me -o | xargs -n1 gh issue view
```
```
# fetch specifics of the ticket
gh i -u @me -o | xargs -n1 -I {} echo {} | cut -d"/" -f4,5,7
```
```
# add comment to ticket 
gh i -u @me -o | xargs -n1 gh issue comment -b "adding comment"
```
```
# close issue
gh i -u @me -o | xargs -n1 gh issue close
```