# MintMe API for JavaScript and TypeScript

[MintMe](https://www.mintme.com) is where anyone creates a coin or token for free, without writing code, launches it on
several blockchains and trades it with a community from day one. This library puts the whole exchange in your code:
live prices, order books, trades and candles without an account, and trading, balances and withdrawals with a free API
key. You can also create a token and run it from code: posts, shop, bounties, airdrops, votes, rewards and webhooks. Every request and answer is typed, there are no dependencies, and it runs in Node.js 20 or newer and in the browser.

```sh
npm install @mintme/api
```

## First price in five lines, no key needed

```js
import { MintMeApi } from '@mintme/api';

const mintme = new MintMeApi();
const { MINTME_USDT } = await mintme.getTicker();
console.log(`1 MINTME = ${MINTME_USDT.lastPrice} USDT`);
```

Also without a key: `getOrderBook`, `getTrades`, `getCandles`, `getSummary`, `getAssets`, `getMarketRules`, `searchTokens`. They work directly in a web page.

## Trade with an API key

Generate your keys in the [MintMe settings](https://www.mintme.com/settings) and use them in Node.js.

```js
import { Configuration, MintMeApi } from '@mintme/api';

const { MINTME_API_ID = '', MINTME_API_KEY = '' } = process.env;
const mintme = new MintMeApi(new Configuration({
    apiKey: (name) => (name === 'X-API-ID' ? MINTME_API_ID : MINTME_API_KEY),
}));

const { MINTME } = await mintme.getBalances();
console.log(`${MINTME.available} MINTME ready to trade`);

// Sell 1000 MINTME for 0.001 USDT each
const order = await mintme.placeOrder({
    orderRequest: {
        base: 'MINTME', quote: 'USDT', action: 'sell', amountInput: '1000', priceInput: '0.001',
        donationAmount: '', marketPrice: false,
    },
});
console.log(order.result === 1 ? `Order ${order.orderId} placed` : order.message);
```

## Create your own token, free of charge

```js
const token = await mintme.createToken({
    createTokenRequest: { name: 'Moon Cats', description: 'The token of the Moon Cats community and its games.' },
});
console.log(`Your token is ready: ${token.url}`);
```

Prices and amounts are strings, so no digit is ever lost. The [API documentation](https://www.mintme.com/dev/documentation/v2)
describes every method, and your editor shows the same descriptions.

## Generate the library again

[OpenAPI Generator](https://openapi-generator.tech) writes everything in `src` from `openapi.json`, the description of the
API that MintMe publishes at https://www.mintme.com/dev/documentation/v2.json. Update that file, then run:

```sh
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD:/local" openapitools/openapi-generator-cli:v7.29.0 generate -c /local/openapi-generator.yaml
```

Then raise the version in `package.json` and `openapi-generator.yaml`, and create a GitHub release with the same version, for example `v1.0.1`. It publishes the
library to npm by itself.

## Licence

[MIT](LICENSE)
