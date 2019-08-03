Here are some code examples for you to try:

## Echo bot

This will make the bot echo back the text you send it:

```js
exports.endpoint = createEndpoint(async request => {
    return request.body.text
})
```

## Inspection

Want to know what else is available in `request.body`? Send it back:

```js
exports.endpoint = createEndpoint(async request => {
    return request.body
})
```

## Dice

This makes the bot give you a random number between 1 and 6:

```js
exports.endpoint = createEndpoint(async request => {
    return Math.floor(Math.random() * 6) + 1
})
```

## Maidreamin

This makes the bot send you a random menu from [Maidreamin API](https://ex-maid-blog.now.sh/):

```js
exports.endpoint = createEndpoint(async request => {
    const menu = await fetch('https://maidreamin.now.sh/menu')
        .then(r => r.json())
        .then(d => [].concat(...Object.values(d.data).map(Object.values)))
    return menu[Math.floor(menu.length * Math.random())]
})
```

## Counter

This will make the bot keep track of how many messages you sent it:

```js
exports.endpoint = createEndpoint(async (request, response) => {
    const count = (+request.cookies.count || 0) + 1
    response.cookie('count', count)
    if (count === 1) {
        return "You’ve sent me 1 message! Send more!"
    } else {
        return "You’ve sent me " + count + " messages!"
    }
})
```

## Have more examples to share?

Edit this page!