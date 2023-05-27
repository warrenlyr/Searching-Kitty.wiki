## Installation

1. Install Jest, the main testing framework:

```bash
npm install --save-dev jest
```

2. Install React Testing Library to render React components, fire events, and make assertions about the result:

```bash
npm install --save-dev @testing-library/react
```

3. Install Jest DOM to provide custom Jest matches for better assertions on the DOM:

```bash
npm install --save-dev @testing-library/jest-dom
```

4. Install Babel and its presets to transpile your JavaScript code so that Jest can understand it:

```bash
npm install --save-dev @babel/core @babel/preset-env @babel/preset-react
```

5. Install Babel plugin to transform ES6 modules to CommonJS, as Jest currently does not understand ES6 module syntax:

```bash
npm install --save-dev @babel/plugin-transform-modules-commonjs
```

6. Install Jest Fetch Mock to mock the fetch function in your tests, if you're using fetch for API calls:

```bash
npm install --save-dev jest-fetch-mock
```

## How to Run

1. set the environment variable

```bash
export PYTHONPATH="" # mac or linux | put path of src ""
```

```bash
$env:PYTHONPATH="" # windows | put path of src ""
```

2. cd to `CSS566-Final-Project/src/client`

```bash
npm test
```

The application has style checking using [[eslint](https://github.com/warrenlyr/CSS566-Final-Project/wiki/_new#)][eslint] for the frontend.

```bash
# Run style checking for the frontend
cd client/
npm run lint
```

[eslint]: https://eslint.org/