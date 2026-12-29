<!--meta-description
Approaches you can use to testing your Mithril.js-based apps, including technology and usability suggestions
-->

# Testing

- [Setup](#setup)
- [Best practices](#best-practices)
- [Unit testing](#unit-testing)

---

### Setup

Testing Mithril.js applications is relatively easy. The easiest way to get started is with [ospec](https://github.com/MithrilJS/ospec), [mithril-query](https://github.com/MithrilJS/mithril-query), and [JSDOM](https://github.com/jsdom/jsdom). These examples use CommonJS modules and require a Node.js version supported by the JSDOM release you install. For a new project, first run `npm init -y`. Then install Mithril.js and the test dependencies:

```bash
npm install --save mithril
npm install --save-dev ospec mithril-query jsdom
```

And getting them set up is also relatively easy and requires a few short steps:

1. Add a test script to your existing `package.json` file that preloads the setup file. This will end up looking something like this, maybe with a few extra fields relevant to your project:

```json
{
	"name": "my-project",
	"scripts": {
		"test": "ospec --preload ./test-setup.js"
	}
}
```

2. Create a setup file, `test-setup.js`, that looks like this:

```javascript
var o = require("ospec")
var jsdom = require("jsdom")
var dom = new jsdom.JSDOM("", {
	// So we can get `requestAnimationFrame`
	pretendToBeVisual: true,
})

// Fill in the globals Mithril.js needs to operate. Also, the first two are often
// useful to have just in tests.
global.window = dom.window
global.document = dom.window.document
global.requestAnimationFrame = dom.window.requestAnimationFrame

// Require Mithril.js to make sure it loads properly.
require("mithril")

// And now, make sure JSDOM ends when the tests end.
o.after(function() {
	dom.window.close()
})
```

3. Create a component, say `src/my-component.js`, that looks like this:

```javascript
var m = require("mithril")

function MyComponent() {
	return {
		view: function (vnode) {
			return m("div", vnode.attrs.text)
		}
	}
}

module.exports = MyComponent
```

4. And finally, create a test file, say `src/tests/my-component.js`, that looks like this:

```javascript
var mq = require("mithril-query")
var o = require("ospec")

var MyComponent = require("../my-component.js")

o.spec("MyComponent", function() {
	o("things are working", function() {
		var out = mq(MyComponent, {text: "What a wonderful day to be alive!"})
		o(out.contains("day")).equals(true)
	})
})
```

Once you've got all that set up, in that same terminal you installed everything to, run this command.

```bash
npm test
```

Provided you have everything set up properly, you should end up with output that looks something like this:

```
––––––
The 1 assertion passed
```

---

### Best practices

Testing is relatively straightforward in most cases. Each test usually consists of three parts: set up state, run code, check results. But there are things you do need to keep in mind while you test, to ensure you get the best bang for your buck and to help save you a *lot* of time.

1. First and foremost, you want to write your tests as early in the process as possible. You don't need to write your tests immediately, but you want to at the very least write your tests as you write your code. That way, if things aren't working as you thought they were, you're spending 5 minutes now, knowing exactly what's going on, instead of 5 days straight 6 months later when you're trying to release that amazing app idea that's now spectacularly broken. You don't want to be stuck in *that* rut.

1. Test the API, test the behavior, but don't test the implementation. If you need to test that an event is being fired if a particular action happens, that's all fine and dandy, and feel free to do that. But don't test the entire DOM structure in your test. You don't want to be stuck having to rewrite part of 5 different tests just because you added a simple style-related class. You also don't want to rewrite all your tests simply because you added a new instance method to an object.

1. Don't be afraid to repeat yourself, and only abstract when you're literally doing the same thing tens to hundreds of times in the same file or when you're explicitly generating tests. Normally, in code, it's a good idea to draw a line when you're repeating the same logic more than 2-3 times and abstract it into a function, but when you're testing, even though there's a lot of duplicate logic, that redundancy helps give you context when troubleshooting tests. Remember: tests are specifications, not normal code.

---

### Unit testing

Unit testing isolates parts of your application, usually a single module but sometimes even a single function, and tests them as a single "unit". It checks that given a particular input and initial state, it produces the desired output and side effects. This all seems complicated, but I promise, it's not. Here's a couple unit tests for JavaScript's `+` operator, applied to numbers. With the setup above, save them as `src/tests/addition.js`:

```javascript
var o = require("ospec")

o.spec("addition", function() {
	o("works with integers", function() {
		o(1 + 2).equals(3)
	})

	o("works with floats", function() {
		// Yep, thanks IEEE-754 floating point for being weird.
		o(0.1 + 0.2).equals(0.30000000000000004)
	})
})
```

Just like you can unit test simple stuff like that, you can unit test Mithril.js components, too. Suppose you have this component:

```javascript
// src/GreetingComponent.js
var m = require("mithril")

function GreetingComponent() {
	return {
		view: function(vnode) {
			return m("div", [
				vnode.attrs.type === "goodbye"
					? "Goodbye, world!"
					: "Hello, world!"
			])
		}
	}
}

module.exports = GreetingComponent
```

You could easily create a few unit tests for that in `src/tests/unit-component.js`.

```javascript
var mq = require("mithril-query")
var o = require("ospec")
var GreetingComponent = require("../GreetingComponent")

o.spec("GreetingComponent", function() {
	o("says 'Hello, world!' when `type` is `hello`", function() {
		var out = mq(GreetingComponent, {type: "hello"})
		o(out.contains("Hello, world!")).equals(true)
	})

	o("says 'Goodbye, world!' when `type` is `goodbye`", function() {
		var out = mq(GreetingComponent, {type: "goodbye"})
		o(out.contains("Goodbye, world!")).equals(true)
	})

	o("says 'Hello, world!' when no `type` is given", function() {
		var out = mq(GreetingComponent)
		o(out.contains("Hello, world!")).equals(true)
	})
})
```

As mentioned before, tests are specifications. You can see from the tests how the component is supposed to work, and the component does it very effectively.
