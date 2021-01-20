# Git
### Open help
git --help

### Delete local branch (useful after Pull Request, when remote branch was deleted)
git branch -d **local-branch**

### Force delete local branch
git branch -D **local-branch**

# Webpack
### Open help
webpack --help

### Use webpack locally
npx webpack

### Use webpack in production mode (to minify code)

# Firebase
### Update to the latest CLI version
npm install -g firebase-tools
webpack -p (maybe outdated in newer webpack version)

### Analyzing Bundle (webpack-bundle-analyzer must be installed)
webpack --analyze

### Start webpack dev server in development mode
webpack serve --mode development