---
id: tutorial-nodejs
title: With Node.js
---

## Cicero Node.js API

You can work with Accord Project templates directly in JavaScript using Node.js.

Documentation for the API can be found in [Cicero API](ref-cicero-api).

## Working with Templates

### Import the Template and Processor classes

To work with Accord Project templates in Node.js, import `Template` from `cicero-core` and `TemplateArchiveProcessor` from `template-engine`:

```js
const fs = require("fs");
const path = require("path");
const { Template } = require("@accordproject/cicero-core");
const { TemplateArchiveProcessor } = require("@accordproject/template-engine");
```

### Load a Template

To create a `Template` instance in memory, call `fromDirectory`, `fromArchive`, or `fromUrl`:

```js
const template = await Template.fromDirectory(
  "./test/data/latedeliveryandpenalty"
);
```

These methods are asynchronous and return a `Promise`, so you should use `await` to wait for the promise to be resolved.

> Note that you'll need to wrap this `await` inside an `async` function or use a [top-level await inside a module](https://v8.dev/features/top-level-await).

### Create a TemplateArchiveProcessor

Create a `TemplateArchiveProcessor` instance with the loaded template:

```js
const processor = new TemplateArchiveProcessor(template);
```

### Draft Contract Text from Data

You can merge template data (JSON) with the template grammar to draft formatted contract text (such as `markdown` or `html`):

```js
const data = JSON.parse(
  fs.readFileSync(path.resolve(__dirname, "data.json"), "utf8")
);

const draftedMarkdown = await processor.draft(data, "markdown", {});
console.log(draftedMarkdown);
```

> For lower-level control over TemplateMark validation and AgreementMark generation without a full `Template` archive, use `TemplateMarkInterpreter` from `@accordproject/template-engine`.

## Executing Template Logic

Once you have a `TemplateArchiveProcessor` and your contract `data`, you can initialize state and trigger the template's TypeScript logic.

### Initialize state

For stateful templates, call `init(data)` to create the initial contract state:

```js
const { state } = await processor.init(data);
```

### Send a request to the contract

Call `trigger(data, request, priorState)` on the processor, passing the template data, request payload, and current state:

```js
const request = {
  $class:
    "org.accordproject.latedeliveryandpenalty.LateDeliveryAndPenaltyRequest",
  forceMajeure: false,
  agreedDelivery: "2017-10-07T16:38:01.412Z",
  goodsValue: 200,
};

const response = await processor.trigger(data, request, state);
console.log(response.result); // response transaction
console.log(response.state);  // updated contract state
console.log(response.events); // emitted events/obligations
```
