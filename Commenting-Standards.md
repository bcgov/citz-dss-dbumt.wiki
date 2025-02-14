
# Overview

DBUMT uses the [TSDoc](https://tsdoc.org/) commenting standard block comments and function documentation.

For any questions, for insight into how TSDoc is structured, please refer to the [TSDoc](https://tsdoc.org/) documentation.

## In-Line Comments

For comments within functions or classes that add additional details, in-line comments are acceptable. If any line can not be parsed easily it should have a preceding in-line comment.

### Single-line Comment

If the information can fit on a single line use the following format:

```ts
// This comment describes why we're doing the following
```

### Multi-Line Comment

If the information requires multiple lines the following format should be used:

```ts
/* * This is a comment that is long enough to warrant being stretched over
* the span of multiple lines. You'll notice this follows basically 
* the same format as the JSDoc wrapping and comment block style. 
*/
```

## Documentation Block

A documentation block should be used for any component, function, hook, interfaces, or API call. If additional information is required it can be included between `@summary` and `@param` information. If an element does not use params and does not return a value the documentation block should still be used. In this case the summary will provide information on why these elements are not used. 

**Required Fields**
* **@summary** - A brief description of why the component exists and what it does
* **@param?** - One @param tag for the prop interface for the given component, and one @param tag for each prop. Can be omitted if it takes no props
* **@return?** - Return value type and description. Can be omitted if there is no return value. 

Example:

``` Typescript

/**
 * @summary Brief overview of what the function is used to accomplish.
 * 
 * @param {<type>} <varName>      Description
 * @param {type}   [var]          Optional variable.
 * @param {type}   [var=default]  Optional variable with default variable.
 * @param {Object} objectVar      Object Description.
 * @param {type}   objectVar.key  Description of a key in the objectVar parameter.
 *
 * @return {type} 
*/

```

