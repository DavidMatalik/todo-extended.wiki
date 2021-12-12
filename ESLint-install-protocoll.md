1. Install eslint locally with npm install eslint --save-dev or globally (not recommended)
2. Set up configuration file with npx eslint --init (Need to have a package.json already)
	- How would you like to use ESLint? To check syntax, find problems and enforce code style
	- What type of modules does your project use? JavaScript modules
	- Which framework does your project use? None of these
	- Does your project use Typescript? No
	- Where does your code run? Browser
	- What format do you want your config file to be in? JavaScript
	- Local ESLint installation not found – Would you like to install them now with npm? Yes

3. You can now run eslint on a file of your project in the console with: (npx) eslint filename 

4. Install ESLint for VS Code if you like to: http://shripalsoni.com/blog/configure-eslint-in-visual-studio-code/

5. Turn on auto-fix on save in VS Code if you want to: https://www.digitalocean.com/community/tutorials/workflow-auto-eslinting#adding-vscode-autosave


Our sample eslint config file with comments:
``/*``
  ``ESLint is a linter. Linting is something that can``
  ``AUTOMATICALLY find the dumb mistakes we all make, so you can``
  ``fix them without thinking. It’ll make your code break less``
  ``and prevent some very confusing problems.``
  ``From: https://mikecavaliere.com/javascript-linting-what-developers-need-to-know/``
``*/``

``module.exports = {``
  ``/*``
    ``"env" stands for Environments. Our script is designed to run``
    ``in the Browser and in es2021. Each environment brings with it``
    ``a certain set of predefined global variables.``
    ``More information: https://eslint.org/docs/user-guide/configuring/language-options#specifying-environments``
  ``*/``
  ``env: {``
    ``browser: true,``
    ``es2021: true``
  ``},``
  ``/*``
    ``"extends" tells ESLint if rules from another file should be applied.``
    ``Popular files or Styleguides are: Airbnb Style Guide, Google Style Guide``
    ``or JavaScript Standard Style. We use JavaScript Standard Style``
    ``More information: https://eslint.org/docs/user-guide/configuring/configuration-files#extending-configuration-files``
  ``*/``
  ``extends: [``
    ``'standard',``
    ``'eslint:recommended'``
  ``],``
  ``/*``
    ``"parserOptions" allows you to specify the JavaScript language``
    ``options you want to support.``
    ``More information: https://eslint.org/docs/user-guide/configuring/language-options#specifying-parser-options``
  ``*/``
  ``parserOptions: {``
    ``// Default of "ecmaVersion" is 5.``
    ``ecmaVersion: 12,``
    ``// Default of "sourceType" is "script".``
    ``sourceType: 'module'``
  ``}``
``}``
