```js
const xjs = require('extrajs-dom')
const jsdom = require('jsdom')

let my_template = jsdom.JSDOM.fragment(`
<template>
  <a href="{{ url }}" class="my_link">{{ text }}</a>
</template>
`).querySelector('template')

let my_component = new xjs.HTMLTemplateElement(my_template)
  .setRenderer(function (frag, data) {
    frag.querySelector('a').href = data.url
    frag.querySelector('a').textContent = data.text
  })

let my_data = {
  url: 'https://github.com/chharvey',
  text: '@chharvey',
}

let output_fragment = my_component.render(my_data)

new xjs.DocumentFragment(output_fragment).innerHTML()
// <a href="https://github.com/chharvey" class="my_link">@chharvey</a>
```

