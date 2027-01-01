---
id: tutorial-library
title: Template Library
---

This tutorial explains how to get access, and contribute, to all of the public templates available as part of the the [Accord Project Template Library](https://templates.accordproject.org).

## Setting up

### Prerequisites

Accord Project uses [GitHub](https://github.com/) to maintain its open source template library. For this tutorial, you must first install the following:

* [Git](https://git-scm.com): a distributed version-control system for
  tracking changes in source code during software development.
* An [LTS version of Node.js](https://nodejs.org), 22 or later, which includes `npm`.
* The [Cicero command line](started-installation).

### Clone the template library

Once you have `git` installed on your machine, you can run `git clone` to create a version of all the templates:

```bash
git clone https://github.com/accordproject/cicero-template-library
```

Alternatively, you can download the library directly by visiting the [GitHub Repository for the Template Library](https://github.com/accordproject/cicero-template-library) and use the "Download" button as shown on this snapshot:

![Basic-Library-1](./assets/basic/library1.png)

### Install the Library

Once cloned, install the dependencies of all the templates by running the following command inside your template library directory:

```bash
npm install
```

### Running all the template tests

To check that the installation was successful, you can run all the tests for all the Accord Project templates by running:

```bash
npm test
```

## Structure of the Repository

You can see the source code for all public Accord Project templates by looking inside the `./src` directory:

```sh
bash-3.2$ ls src
acceptance-of-delivery
bill-of-lading
car-rental-tr
certificate-of-incorporation
company-information
contact-information
copyright-license
demandforecast
docusign-connect
docusign-po-failure
eat-apples
empty
empty-contract
fixed-interests
...
```

Each of those templates directories have the same structure, as described in the [Templates Deep Dive](tutorial-templates) Section. For instance for the `acceptance-of-delivery` template:
```
$ cd src/acceptance-of-delivery
$ bash-3.2$ ls -laR
./README.md
./package.json

./text:
  ./grammar.tem.md
  ./sample.md

./logic:
  ./logic.ts
  ./logic.test.ts
  ./generated

./model:
  ./model.cto

./request.json
./sample.json
```

## Use a Template

The `sample.json` file contains sample data for the template. To create the contract text from that data for the `helloworld` template, run:

```bash
cicero draft --template ./src/helloworld --data ./src/helloworld/sample.json
```

You should see a response as follows:

```text
Name of the person to greet: Fred Blogs.
Thank you!
```

To run the logic of a template, use the [template engine](https://github.com/accordproject/template-engine), which is installed with the library. For instance, to send the sample request in `request.json` to the `helloworld` template, create a file called `trigger.mjs` in your template library directory:

```js
import { Template } from '@accordproject/cicero-core';
import { TemplateArchiveProcessor } from '@accordproject/template-engine';

const template = await Template.fromDirectory('./src/helloworld');
const metadata = template.getMetadata();

const processor = new TemplateArchiveProcessor(template);
const response = await processor.trigger(metadata.getSampleData(), metadata.getRequest());
console.log(response.result);
```

Then run it:

```bash
node trigger.mjs
```

You should see a response as follows:

```js
{
  output: 'Hello Fred Blogs Accord Project',
  '$timestamp': 2027-01-01T09:00:00.000Z,
  '$class': 'org.accordproject.helloworld@0.1.0.MyResponse'
}
```

## Contribute a New Template

To contribute a change to the Accord Project library, please [fork](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) the repository and then create a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).

Note that templates should have unit tests. See `src/helloworld/logic/logic.test.ts` in the library for an example.

