Work in Progress

## Node

## Express

## Linting

Resource: https://eslint.org/docs/user-guide/getting-started

### 1. Install `eslint` locally for a specific project
`npm i eslint --save-dev`

### 2. Set up a configuration file
`./node_modules/.bin/eslint --init`
- follow the setup wizard to specify what linting rules are needed for this specific project
- after running `eslint --init`, you’ll have a `.eslintrc` file in your directory
<INSERT SCREENSHOT OF CL WIZARD>

### 3. Add a `lint` script to the `scripts` object in `package.json`
- `"lint": "eslint ."`

### 4. Test your lint setup
- navigate to your node project and from CL run `npm run lint`

### 5. Configuring eslint
https://eslint.org/docs/user-guide/configuring
- specify what environments (https://eslint.org/docs/user-guide/configuring#specifying-environments)
   - es6 - enable all ECMAScript 6 features except for modules (this automatically sets the ecmaVersion parser option to 6).
   - mocha, jasmine, jest - adds all of the Mocha/Jasmin/Jest testing global variables.
   - browser - browser global variables

The "extends": "eslint:recommended" property in a configuration file enables the `no-console` rule.
If you’re using Node.js, however, console is used to output information to the user and so is not strictly used for debugging purposes. If you are developing for Node.js then you most likely do not want the `no-console` rule enabled.
https://eslint.org/docs/rules/no-console
```
"rules": {
    "no-console": "warn"
}
```

## pre-commit
https://www.npmjs.com/package/pre-commit
You can still force a commit by telling git to skip the pre-commit hooks by simply committing using --no-verify.
It will ensure that your npm test (or other specified scripts) passes before you can commit your changes. This all conveniently configured in your package.json.

## logging with winston
- winston provides support for general-purpose logging
https://www.digitalocean.com/community/tutorials/how-to-use-winston-to-log-node-js-applications

## logging with morgan
- morgan provides support for http request logging