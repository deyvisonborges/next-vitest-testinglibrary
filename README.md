This project represents a Vitest structure for unit tests using Testing Library.

```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom vite-tsconfig-paths
```

#### Installing `@testing-library/dom`

Is a library that provides utilities that enable you to query the DOM for nodes in such a way that a user would find elements on a web page. It needs to be installed as one of your project's development dependencies devDependencies.

```bash
npm install --save-dev @testing-library/dom`.
```

#### Installing `@testing-library/jest-dom`

We want our tests to assert the exact values that we want to confirm in our components. Vitest does not support a complete list of other possible matches. Hence we will be installing testing-library/jest-dom in our project. jest-dom provides custom Jest matches and is compatible with Vitest. Install jest-dom by running the command on your terminal

```bash
npm install --save-dev @testing-library/jest-dom`.
```

Then, create a vitest-setup.js|ts file in the root directory of your project. Inside the vitest-setup.js file, import '@testing-library/jest-dom/vitest'. Here is what the file should look like:

#### Installing `@testing-library/user-event`

For you to be able to perform user interaction on selected DOM nodes on a web page, you need to install testing-library/user-event, a companion library that provides the ability to simulate user actions such as mouse events and keyboard navigation. Install user-event as one of your project's devDependencies by running this command on your terminal:

```bash
npm install --save-dev @testing-library/user-event`.
```

#### Installing `@testing-library/dom`

```bash
npm install --save-dev @testing-library/dom`.
```
