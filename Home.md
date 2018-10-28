Welcome to the node-express-boilerplate wiki!

Linting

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
