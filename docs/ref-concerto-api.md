---
id: ref-concerto-api
title: Concerto API
---

Use the `@accordproject/concerto-core` JavaScript API to load Concerto models (`.cto`), validate JSON instances against a model, and introspect types at runtime in Node.js.

## Prerequisites

Before running the code examples below, make sure you have:

- **Node.js 18 or later** (the Concerto project tests on Node 22 and 24) and **npm**. You can verify your installation in a terminal:

```bash
node --version
npm --version
```

- A code editor or IDE such as **Visual Studio Code (VS Code)** and access to a terminal (VS Code's integrated terminal, Command Prompt, PowerShell, or bash).

## Project Setup

1. Open your terminal (or Command Prompt) and create a new folder for your project:

```bash
mkdir concerto-validation-demo
cd concerto-validation-demo
```

2. Initialize a Node.js project and install `@accordproject/concerto-core`:

```bash
npm init -y
npm install @accordproject/concerto-core --save
```

> **Note:** Starting in Concerto 4.0 (and continuing in 5.x), Concerto models use **strict mode** by default, which requires versioned namespaces (for example, `namespace org.acme.address@1.0.0`). The examples below were verified with `@accordproject/concerto-core` v5.2.1.

## Validating JSON Data Using a Model

### 1. Create the Script File

Open the `concerto-validation-demo` folder in **VS Code** (or your preferred editor) and create a new file named `validate.js` in the project root.

Add the following code to `validate.js`:

```js
const { ModelManager, Factory, Serializer } = require('@accordproject/concerto-core');

// 1. Load a Concerto model into ModelManager
const modelManager = new ModelManager();
modelManager.addCTOModel(`namespace org.acme.address@1.0.0
concept PostalAddress {
  o String streetAddress optional
  o String postalCode optional
  o String postOfficeBoxNumber optional
  o String addressRegion optional
  o String addressLocality optional
  o String addressCountry optional
}`, 'model.cto');

// 2. Create a Factory and Serializer bound to the ModelManager
const factory = new Factory(modelManager);
const serializer = new Serializer(factory, modelManager);

// 3. Validate a valid JSON instance
const validAddress = {
  $class: 'org.acme.address@1.0.0.PostalAddress',
  streetAddress: '1 Maine Street'
};

const resource = serializer.fromJSON(validAddress);
console.log('Valid instance:', resource.getFullyQualifiedType());

// 4. Test an invalid JSON instance with an undeclared property
const invalidAddress = {
  $class: 'org.acme.address@1.0.0.PostalAddress',
  missing: '1 Maine Street'
};

try {
  serializer.fromJSON(invalidAddress);
} catch (err) {
  console.error('Validation failed:', err.message);
}
```

### 2. Run the Script in the Terminal

1. In VS Code, open the integrated terminal (`Ctrl + ~` on Windows/Linux or `Cmd + ~` on macOS), or open Command Prompt / PowerShell inside the `concerto-validation-demo` folder.
2. Execute the script with Node.js:

```bash
node validate.js
```

### 3. Expected Output

The valid instance passes `serializer.fromJSON()`, while the invalid instance throws a validation error for the undeclared `missing` property:

```text
Valid instance: org.acme.address@1.0.0.PostalAddress
Validation failed: Unexpected properties for type org.acme.address@1.0.0.PostalAddress: missing
```

## Runtime Introspection of the Model

You can use `Introspector` to inspect declared types, properties, and metadata at runtime:

```js
const { Introspector } = require('@accordproject/concerto-core');

const introspector = new Introspector(modelManager);
const typeDeclaration = introspector.getClassDeclaration('org.acme.address@1.0.0.PostalAddress');
const fqn = typeDeclaration.getFullyQualifiedName();
console.log(fqn); // 'org.acme.address@1.0.0.PostalAddress'
```
