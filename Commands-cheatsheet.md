# Creating Snapshots

### Initializing a repository
`git init`

### Staging files

commands | description
---------|-------------
`git add file1.js` | Stages a single file
`git add file1.js file2.js` | Stages multiple files
`git add *.js` | Stages with a pattern
`git add .` | Stages the current directory and all its content

### Viewing the status
commands | description 
---------|-------------
`git status` | Full status
`git status -s` |  Short status

### Committing the staged files

commands | description 
---------|--------------
`git commit -m “Message”` | Commits with a one-line message
`git commit` | Opens the default editor to type a long message


### Removing files

command | Description 
---------|----------
`git rm file1.js` | Removes from working directory and staging area
`git rm --cached file1.js` | Removes from staging area only

### Renaming or moving files
git mv file1.js file1.txt