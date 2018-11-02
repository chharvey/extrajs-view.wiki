```js
const {Processor} = require('template-processor')
const xjs = require('extrajs-dom') // v5.0.0+
const jsdom = require('jsdom')

let my_template = jsdom.JSDOM.fragment(`
<template>
  <a href="{{ url }}" class="my_link">{{ text }}</a>
</template>
`).querySelector('template')

let my_processor = new Processor(my_template, function (frag, data, opts) {
    new xjs.HTMLAnchorElement(frag.querySelector('a'))
      .href(data.url)
      .textContent(data.text)
})

let my_data = {
  url: 'https://github.com/chharvey',
  text: '@chharvey',
}

let output_fragment = my_processor.process(my_data)

new xjs.DocumentFragment(output_fragment).innerHTML()
// <a href="https://github.com/chharvey" class="my_link">@chharvey</a>
```

