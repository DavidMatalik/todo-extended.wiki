# Git
### Open help
`git --help`

### Delete local branch (useful after Pull Request, when remote branch was deleted)
`git branch -d **local-branch**`

### Force delete local branch
`git branch -D **local-branch**`

### Change branch to 'main' branch
`git checkout main`

### Merge 'Main' branch with 'local' branch (check that you are on your local branch, in that you wish to merge the changes from the 'Main' branch)
`git merge main`

# Webpack
### Open help
`webpack --help`

### Use webpack locally
`npx webpack`

### Use webpack in production mode (to minify code)
`webpack -p (maybe outdated in newer webpack version)`

### Analyzing Bundle (webpack-bundle-analyzer must be installed)
`webpack --analyze`

### Start webpack dev server in development mode
`webpack serve --mode development`

# Firebase
### Update to the latest CLI version
`npm install -g firebase-tools`

# NPM
### install latest package
`npm i <package-name>@latest`

### uninstall package
`npm uninstall <package-name>`

### install under devDependencies
`npm install --save-dev <package-name>`