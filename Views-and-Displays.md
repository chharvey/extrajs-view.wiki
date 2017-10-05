# Terminology
**View** — A set of functions rendering a data type as a string representing an HTML snippet (part of the DOM).
Most views are instance methods and belong to a class, but some views can be static on a global utility class if they have no class.

**Display** — A specific function with a specific set of parameters, returning a specific HTML output.

# Code Templates

**UPDATE:** I wrote a [`View` class] (link to repo, pending) to make this process much easier than previous methodologies. Everything below has been updated accordingly.

## Instance Method View

### Code
```js
/**
 * A person.
 */
class Person {
  /**
   * Construct a new Person object.
   * @param {string} name the name of the person
   */
  constructor(name) {
    this.name = name
  }
  /**
   * @summary Render this person in HTML. // [#1]
   * @see Person.VIEW
   * @type {View}
   */
  get view() {
    /**
     * @summary This view object is a set of functions returning HTML output. // [#1]
     * @description Available displays:
     * - `Person#view.default()` - default display
     * - `Person#view.cap()` - display the name with a capitalization option
     * @namespace Person.VIEW
     * @type {View}
     */
    /**
     * Default display. Takes no arguments. // [#2]
     * Return a `<span>` element with this name.
     * @summary Call `Person#view()` to render this display.
     * @function Person.VIEW.default
     * @version STABLE
     * @returns {string} HTML output
     */
    return new View(function () {
      return `<span>${this.name}</span>` // [#3]
    }, this) // [#3]
      /**
       * Return an `<h1>` element with this person’s name, optionally capitalized. // [#2]
       * @summary Call `Person#view.cap()` to render this display.
       * @function Person.VIEW.cap
       * @version STABLE
       * @param   {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      .addDisplay(function cap(capitalize) { // [#4]
          return `<h1>${(capitalized) ? this.name.toUpperCase() : this.name}</h1>` // [#3]
          // better:
          // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${this.name}</h1>`
      })
  }
}
```

### Test
```js
let chris = new Person('Chris')
chris.view() // '<span>Chris</span>' // you need the parens () to call the View function
chris.view.cap(true) // '<h1>CHRIS</h1>'
chris.view.cap(false) // '<h1>Chris</h1>'
```

### Discussion
`Person#view` is a getter, meaning that to “call” it you’ll type `chris.view` in your code. ([Read more about getter functions on MDN.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get))
The getter returns a View object (that is, an instance of `View`). This object is basically a function with “own properties,” which are each functions themselves. These functions are called “displays,” and each must return a single string. For non-static views (views for instantiable classes), there *must* be one default display, which takes zero parameters and is passed to the `new View()` constructor. When you call the view as a function, the default display is returned. When you call the view’s own properties, those return the other displays. All non-default displays can take any number and type of parameters, which should be documented thoroughly. Views for static classes need not—*and should not*—have a default display; we cover this in the next section.

[Read the API docs for `class View` here.] (link to docs, pending)

### Footnotes
1. The description of the `#view` getter should be short and indicate the returned type: `View`. Also provide a link to the virtual namespace called `Person.VIEW` (which serves solely to group the displays in the docs). In addition to documenting `Person#view`, you should also document the return value (the View object) as the `Person.VIEW` namespace. In this documentation, list each display with a short description for quick reference. Like a table of contents.
2. Document each display thoroughly. The `@summary` should tell users how to call the display, and the `@description` should describe the markup returned. Also use the JSDoc tag `@function` to tell JSDoc it’s a function and that it’s a member of `Person.VIEW`.
3. In the Person class, we pass `this` as the 2nd parameter to the new view. It uses this person as its data object. Inside each display function, `this` refers to the person (not the view itself). It’s all taken care of inside the [`View` class] (link to source, pending).
4. When adding a display, you must provide a *named function*. This allows you to access the display later.

## Static Method View

### Code
```js
/**
 * Utility class. Cannot be instantiated.
 * @namespace
 */
class Util {
  /** @private */ constructor() {}
  /**
   * @summary Render any data in HTML. // [#3]
   * @see Util.VIEW
   * @param   {*} data any data to render
   * @returns {View}
   */
  static view(data) { // [#1]
    /**
     * @summary This view object is a set of functions returning HTML output. // #[3]
     * @description Available displays:
     * - `Util.view(data).cap()` - display a person’s name with a capitalization option
     * @namespace Util.VIEW
     * @type {View}
     */
    return new View(null, data) // [#2]
      /**
       * Return a `<span>` element with a person’s name. // #[4]
       * @summary Call `Util.view(data).person()` to render this display.
       * @function Util.VIEW.person
       * @version STABLE
       * @returns {string} HTML output
       */
      .addDisplay(function person() {
        return `<span>${this.name}</span>` // [#5]
      })
      /**
       * Return an `<h1>` element with a person’s name, optionally capitalized. // #[4]
       * @summary Call `Util.view(data).cap()` to render this display.
       * @function Util.VIEW.cap
       * @version STABLE
       * @param   {boolean} capitalize `true` if you want the output capitalized
       * @returns {string} HTML output
       */
      .addDisplay(function cap(capitalize) {
        return `<h1>${(capitalized) ? this.name.toUpperCase() : this.name}</h1>` // [#5]
        // better:
        // return `<h1 style="text-transform: ${(capitalize) ? 'uppercase' : 'normal'}">${this.name}</h1>`
      })
  }
}
```

### Test
```js
let chris = { name: 'Chris' }
Util.view(chris) // View { [Function: ...], _DATA: ... }
Util.view(chris)() // ReferenceError!
Util.view(chris).person() // '<span>Chris</span>'
Util.view(chris).cap(true) // '<h1>CHRIS</h1>'
Util.view(chris).cap(false) // '<h1>Chris</h1>'
```

### Discussion
In the examples above, `Person` is too small to be its own class. So instead of creating a whole class `Person` and constructing an instance `new Person('Chris')`, we just use a generic object `{name: 'Chris'}`. Now since the `Object` class doesn’t have a `Object#view` instance method (and `Object#toString` is not good enough), we use a static utility class and create a static method on it that takes our data as a parameter.

Instead of an instantiable class, `Util` is a static class (a.k.a “namespace”), used for globally-accessible fields and methods. `Util.view` is a static method containing displays that don’t belong in a data type. Like `Person#view`, `Util.view` returns a simple object literal with function values. But unlike `Person#view`, `Util.view` is not a getter (it takes data as a parameter), and it does not have a default display.

### Footnotes
1. Note the change in function signature. This is a static method, and not a getter. It takes exactly one argument, of any type.
2. In the view constructor, we pass `null` instead of a function, because static views should not have a default display.
3. Document the param type and return type of the `Util.view` method. Then as in `Person#view`, describe the returned view object as a virtual namespace with a list of available displays.
4. As in `Person#view`, document each display thoroughly, using `@summary` to tell users how to call it, and `@function` to tell JSDoc what it is and where it belongs.
5. Inside each display function, `this` refers to the data provided at construction.
