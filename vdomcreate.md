# Virtual Dom <!-- omit in toc -->
For some extra challenge i've made a virtual dom with diffing using these tutorials:
* [Building a simple virtual dom from scratch](https://dev.to/ycmjason/building-a-simple-virtual-dom-from-scratch-3d05)
* [Create your own virtual dom to understand it(part 1)](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-1-47b9b6fc6dfb)
* [Create your own virtual dom to understand it(part 2)](https://medium.com/@aibolkussain/create-your-own-virtual-dom-to-understand-it-part-2-c85c4ffd15f0)


# Contents <!-- omit in toc -->
- [Elements](#elements)
	- [Virtual Elements](#virtual-elements)
	- [Rendering virtual elements to HTML elements](#rendering-virtual-elements-to-html-elements)
- [Components](#components)
	- [Virtual Components](#virtual-components)
	- [Rendering components](#rendering-components)
- [App](#app)


# Elements
## Virtual Elements
You can represent HTML elements as JS objects. This is the first step and basis for the virtual dom.

To make an element we can use a function: 

**src/modules/vdom.mjs**
```js
function createVirtualElement(tagName, { attributes = {}, children = []} = {}) {
	const virtualElement = Object.create(null); // this makes the virtualElement pure, by not having a prototype

	Object.assign(virtualElement, {
		tagName,
		attributes,
		children,
	});

	return virtualElement;
}
```

Now we are able to create a object, representing an HTML element ( our virtual object)
```js
const app = createVirtualElement('div'), { 
	attributes: { class: 'app'},
	children: ['Hello World']
}

console.log(app)
// -> 
// {
//	tagname: 'div',
//	attributes: { class: 'app' },
//  children: ['Hello World']
// }

```

## Rendering virtual elements to HTML elements
Now we can write a function to create real HTML elements based on the virtual Elements. 

> * A variable with an `$` prefix means its an HTML element. (for example: `<p>Hello World</p>`)


**src/modules/vdom.mjs**
```js 
function renderHTMLElement(virtualElement) {

	// The virtual element is a string: return a text node
	if (typeof virtualElement === 'string')	return document.createTextNode(virtualElement);

	let {tagName, attributes, children} = virtualElement;
	let $element;

	if (typeof tagName === 'string') {
		// The tagname is a 'valid' HTML tagname so using it to render and element
		$element = document.createElement(tagName);
		
		// Set the elements attributes
		for (const [key, value] of Object.entries(attributes)) {
			$element.setAttribute(key, value);
		}
	
	// Recursively render all the virtual children and append it
	(children || []).forEach(child =>$element.appendChild(renderVirtualElement(child)));

	return $element; // the virtual element wil now be a valid HTML element

}
```

# Components
I've added an extra step with components. A component is a collection of elements (either virtual or real ) that logically belong together. As an example: A header component can consist of a header element with a heading.

```js
<header>
<h1>Virtual Dom</h1>
</header>
```

Let's add a class which can be used as a base component. All other components derive from this component: 

**src/modules/component.mjs**
```js

export default class Component {
	constructor(props) {
		this.props = props;
		this.state = {};
	}
}
```

Let's create the header component:

**src/components/header.mjs**
```js
import Component from '../modules/components.mjs'

export default class Header extends Component {
	constructor(props) {
		super(props)
	}
}
```

## Virtual Components
The header class needs a method(function), which will create a virtual component. A virtual component is a virtual element with children that are also virtual elements. (example: the `header` with a `h1`);

```js
import Component from '../modules/components.mjs'

export default class Header extends Component {
	constructor(props) {
		this.props = props;
		this.state = {};
	}

	createVirtualComponent(props, state) {
		return createVirtualElement('header', {
			children: [
				createVirtualElement('h1', {children: ['Virtual Dom']})
			]
		});
	}
}
```

The method  ```createVirtualComponent()``` will now return a JavaScript object representing the DOM structure of the element:

```js
{
	tagname: 'header',
	attributes: {},
 	children: [
		 {
			 tagname: 'h1',
			{
				attrs: {},
				children: [ 'Virtual Dom' ]
			} 
		}
	 ]
}
```

## Rendering components
When rendering a virtual element as HTML element we use the function `renderHTMLElement`. We can adjust it a bit to also handle the classes.

When we use `createVirtualElement(Header)`. we put the Header class into a virtual elements tagname. This allows us to check if tagname is either a string or a function(class). 

```js
function renderHTMLElement(virtualElement) {
	
	if (typeof virtualElement === 'string')	return document.createTextNode(virtualElement);
	
	let {tagName, attributes, children} = virtualElement;
	let $element;

	if (typeof tagName === 'string') {
		$element = document.createElement(tagName);
		
		for (const [key, value] of Object.entries(attributes)) {
			$element.setAttribute(key, value);
		} 
	} else if(typeof tagName === 'function') {
		// Here we can handle class since it is a function. 
		const component = new tagName(); // create a instance of the class 
		const virtualComponent = component.createVirtualComponent(component.props, component.state); // We call the components method to get the component as js object
		$element = renderHTMLElement(virtualComponent); // recursively call render to get the HTML element back
		
		component.base = $element; // we save a reference to the HTML element into the component
		component.vNode = renderedComponent; // we also save the virtualComponent so we can compare with any new virtualComponents later
	}

	(children || []).forEach(child =>$element.appendChild(renderVirtualElement(child)));

	return $element;
}
```

# App
So now we have a header component. Let's create our app and mount it to the body:

First thing we wil do is create a component called App:
```js
import { createVirtualElement } from './modules/vdom.mjs';
import Header from './components/header.mjs';
import Component from './modules/component.mjs';

class App extends Component {
	render(){
		return createVirtualElement('div', {
			attributes: { class: 'app' },
			children: [
				createVirtualElement(Header),
			]
		});
	}
}
```

Since the app is a component just like the header, we can get the html elements just like header. Then mount it the body with `appendChild`

```js
const body = document.body;
const $app = createVirtualElement(App);

body.appendChild($App);
```

