## Windows
- Split horizontally: `window hs`
  - Split window into two windows on top of each other (top / bottom)
- Split vertically: `window vs`
  - Split window into two windows side by side (left / right)
- Adjust size & position: `window {left / right / top / bottom} [shift value]`
- Merge two adjacent windows: `window merge [first window id] [second window id]`
  - Merge with current window: `window merge [other window id]`
  - Merge all windows: `window merge all`

## Workspaces
- Add new workspace: `workspace add`
- Remove workspace: `workspace remove [workspace id]`

## File System
- Navigate file system: `cd [path]`
- List directory contents: `ls`
- Create new directory: `mkdir [new directory name]`
- Output text file contents: `cat [file name]`
- Remove file / directory: `rm [file / directory name]`
  - In case of a file and directory sharing names, use `-f` and `-d` to specify
  - i.e. `rm -f [file name]` or `rm -d [directory name]`

## File / Text Editors
- Simple text editor: `micro`
  - Create / edit file: `micro [file name]`
- Text editor with JavaScript syntax highlighting: `ace [file name]`
- For both editors, press [Ctrl-C] to close

## Environmental variables
- Show list of set environmental variables: `env`
- Show value of env. variable: `env [variable name]`
- Set value of env. variable: `env [variable name] [value]`
- Special env. variables:
  - Background color / image: `env background`
  - Username: `env username` (appears bottom right)
  - Prompt: `env prompt`
    - `%w` replaced with current directory
    - `%u` replaced with username
  - Title of tab: `env title`

## MercuryWM Module Manager (mmm)
- About mmm: `mmm`
- Install module: `mmm [module name]`

## Other
- Reset all data: `reset`
- yum spaghetti sauce: `yum`