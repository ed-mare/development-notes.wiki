## Links

- https://www.npmjs.com
- https://docs.npmjs.com/cli/install
- https://www.npmjs.com/package/npm-check

## Overview

- NPM is a package manager for Node.js packages. NPM + package.json is like Bundler + Gemfile.
- Best Practices https://snyk.io/blog/ten-npm-security-best-practices/
- Be careful about packages you download:
  - Read https://blog.liftsecurity.io/2015/01/27/a-malicious-module-on-npm/.
  - Installing with `--ignore-scripts` flag stops script hooks from executing immediately on installation.
  - It can be set globally for all NPM packages but beware, it can cause things to stop working: 
    `npm config set ignore-scripts true`
 
## Commands

```shell
npm --help
npm -l # full list of commands and description

# version of node
node -v

# version of npm
npm --version

# run security checks 
npm audit

# creates a package.json file
npm init

# list all packages and dependencies
npm list
npm list --depth=0

# check the version of an installed npm package
npm view package-name-here version

# Check for outdated, incorrect, and unused dependencies.
# https://www.npmjs.com/package/npm-check
npm-check

# Show outdated packages.
npm outdated

Package                       Current  Wanted  Latest  Location
@babel/preset-env               7.3.0   7.3.0   7.3.1  web
bootstrap                       4.1.1   4.1.1   4.2.1  web
core-js                         2.6.2   2.6.2   2.6.3  web
events                          2.1.0   2.1.0   3.0.0  web

# like bundle install - installs/updates packages in package.json file
# https://docs.npmjs.com/cli/install
npm install
npm uninstall <name> --save (or --save-dev)
npm install <name> --save (or --save-dev)

# run scripts - see example package.json above.
npm run test
npm run-script test-junit
npm run-script test-grep "./**/*obj.spec.js”
 ```

## Private Packages

- Gemfury hosts private packages: https://gemfury.com/l/private-npm
- Or point to git repo https://docs.npmjs.com/files/package.json#git-urls-as-dependencies

```shell
# Git urls can be of the form:
git://github.com/user/project.git#commit-ish
git+ssh://user@hostname:project.git#commit-ish
git+ssh://user@hostname/project.git#commit-ish
git+http://user@hostname/project/blah.git#commit-ish
git+https://user@hostname/project/blah.git#commit-ish
```

 ### Troubleshooting

 - https://docs.npmjs.com/troubleshooting/common-errors