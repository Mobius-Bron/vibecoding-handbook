# Model–View–Controller

<!-- id: design-mvc | tags: design-pattern, project, ui -->

[简体中文](mvc.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when interaction and business data changes should be handled by separate parts.

## Example

In a course search, the controller parses filters, the model supplies course data and rules, and the view renders the results.

## Trade-offs

Frameworks assign responsibilities differently. Define the boundary for request and presentation logic so controllers do not accumulate business rules.

Related patterns include [Model–View–ViewModel](mvvm.en.md).

Reference [Martin Fowler, Model–View–Controller](https://martinfowler.com/eaaCatalog/modelViewController.html).
