Here are some code examples for you to try:

## Echo bot

This example demonstrates a **basic usage** of the bot. It will echo back the text you send it:

```js
exports.endpoint = createEndpoint(async request => {
    return request.body.text
})
```

## Introspection

This example demonstrates how you can learn about **what data is sent to your HTTP POST endpoint**. It will send back the data it received:

```js
exports.endpoint = createEndpoint(async request => {
    return request
})
```

## Dice

This example demonstrates using basic JavaScript to create some simple functionality. It will give you a random number between 1 and 6:

```js
exports.endpoint = createEndpoint(async request => {
    return Math.floor(Math.random() * 6) + 1
})
```

## Sticker

This example shows you how you can send [**rich messages**](https://developers.line.biz/en/reference/messaging-api/#message-objects). It will send you a random LINE sticker:

```js
exports.endpoint = createEndpoint(async request => {
    const stickerId = Math.floor(Math.random() * 17) + 1
    return [{ type: 'sticker', packageId: 1, stickerId }]
})
```

## Maidreamin API

This example shows you how you can use **external APIs**. This makes the bot send you a random menu from [Maidreamin API](https://ex-maid-blog.now.sh/):

```js
exports.endpoint = createEndpoint(async request => {
    const menu = await fetch('https://maidreamin.now.sh/menu')
        .then(r => r.json())
        .then(d => [].concat(...Object.values(d.data).map(Object.values)))
    return menu[Math.floor(menu.length * Math.random())]
})
```

## Counter

This example shows you how you can use cookies for basic **data persistence**. This will make the bot keep track of how many messages you sent it:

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

## Got more examples to share?

Edit this page!