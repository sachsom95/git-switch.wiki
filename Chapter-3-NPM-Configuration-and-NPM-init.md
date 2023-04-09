Here we configure the `package.json`, this is specific to npm. For more info, we can use this [doc](https://docs.npmjs.com/). If we do `npm init` which will then ask us a couple of questions. However, we can set up a `.npmrc` file in our home directory which has all these data pre-populated like author name, etc, here is the [docs](https://docs.npmjs.com/cli/v8/configuring-npm/npmrc).

For example, if we want to set the author name in the `.npmrc` file we can run the command `npm config set init-author-name "Sachin Soman"`

### Initialize npm
Lets initialize package.json by running `npm init` this will ask several questions, I'll put in this projects questions and answers below

```
package name: (git-switch) 
version: (1.0.0) 
description: Node based CLI tooling to switch git profiles
entry point: (index.js) src/index.js
test command: 
git repository: (https://github.com/sachsom95/git-switch.git) 
keywords: git git-profile 
license: (ISC) MIT
```
the entry point above describes the start of execution of our project
