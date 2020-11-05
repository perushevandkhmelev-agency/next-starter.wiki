## Install dependencies
1. `yarn add accepts intl react-intl next-transpile-modules babel-plugin-react-intl-auto @formatjs/intl-pluralrules @formatjs/intl-numberformat @formatjs/intl-datetimeformat @formatjs/intl-relativetimeformat`
2. `yarn add extract-react-intl-messages --dev`

## Warning
To get the language, it will use the standard routing from [next.js](https://nextjs.org/docs/routing/introduction).

**Please transfer `/pages/index.js` to `/pages/[lang]/index.js`**

## Add code
**supportedLanguages.js**
```javascript
module.exports = ['ru', 'en']
```

**utils/intl.js**
```javascript
// We need to load and expose the translations on the request for the user's
// locale. These will only be used in production, in dev the `defaultMessage` in
// each message description in the source code will be used.
export function getMessages(locale) {
  const { readFileSync, existsSync } = require('fs')
  const localeFilePath = `./intl/translations/${locale}.json`
  if (existsSync(localeFilePath)) {
    const localeFile = readFileSync(localeFilePath, 'utf8')
    return JSON.parse(localeFile)
  }
  return {}
}
```

**intl/index.js**
```javascript
const extractReactIntlMessages = require('extract-react-intl-messages')
const supportedLanguages = require('../supportedLanguages')
const remove = require('lodash/remove')

const input = '!(node_modules)/**/*.js'
const translationsDirectory = 'intl/translations'
const defaultLocale = 'ru'

extractReactIntlMessages(
  remove(supportedLanguages, function (item) {
    return item !== defaultLocale
  }),
  input,
  translationsDirectory,
  {
    defaultLocale
  }
).then(() => {
  console.log(`translations in ${translationsDirectory} folder`)
})

```

**intl/translations/en.json**
```json
{}
```

**pages/index.js**
```javascript
import supportedLanguages from 'supportedLanguages'

const dev = process.env.NODE_ENV !== 'production'

function LangPage() {
  return null
}

LangPage.getInitialProps = ({ req, res }) => {
  const accepts = require('accepts')
  const accept = accepts(req)
  const locale = accept.language(dev ? ['ru'] : supportedLanguages)
  res.setHeader('Cache-Control', 'no-cache, private, no-store, must-revalidate, max-stale=0, post-check=0, pre-check=0')
  res.writeHead(302, { Location: `/${locale}` })
  res.end()
}

export default LangPage
```

## Modify code
**package.json**
```diff
"scripts": {
  "dev": "node server.js",
  "build": "next build",
  "start": "NODE_ENV=production node server.js",
  "deploy": "./node_modules/.bin/pm2 deploy ecosystem.json production",
  "deploy:setup": "./node_modules/.bin/pm2 deploy ecosystem.json production setup",
  "icons:edit": "gulp icons-edit",
- "icons:save": "gulp icons-save"
+ "icons:save": "gulp icons-save",
+ "intl": "node intl"
},
```

**.babelrc**
```diff
"plugins": [
  ["@babel/plugin-proposal-decorators", { "legacy": true }],
  ["@babel/plugin-proposal-class-properties", { "loose" : true }],
  ["babel-plugin-module-resolver", { "root": ["./"] }],
- ["babel-plugin-lodash"]
+ ["babel-plugin-lodash"],
+ ["babel-plugin-react-intl-auto", { "filebase": true }]
],
```

**next.config.js**
```diff
+ const withTM = require('next-transpile-modules')([
+  '@formatjs/intl-pluralrules',
+  '@formatjs/intl-numberformat',
+  '@formatjs/intl-datetimeformat',
+  '@formatjs/intl-relativetimeformat',
+  'react-intl',
+  'intl-messageformat-parser',
+  'intl-messageformat'
+ ])

  const withPlugins = require('next-compose-plugins')
  const withFonts = require('next-fonts')
  const withImages = require('next-images')

- module.exports = withPlugins([withImages, withFonts], {
+ module.exports = withPlugins([withImages, withFonts, withTM], {
  ...
```

**pages/_document.js**
```diff
...
+ import { getMessages } from 'utils/intl'

export default class MyDocument extends Document {
  static async getInitialProps(ctx) {
    const sheet = new ServerStyleSheet()
    const originalRenderPage = ctx.renderPage

    try {
      ctx.renderPage = () =>
        originalRenderPage({
          enhanceApp: (App) => (props) => sheet.collectStyles(<App {...props} />)
        })

      const initialProps = await Document.getInitialProps(ctx)

+     const {
+       query: { lang }
+     } = ctx
+     const messages = getMessages(lang)

      return {
        ...initialProps,
        helmet: Helmet.renderStatic(),
        styles: (
          <>
            {initialProps.styles}
            {sheet.getStyleElement()}
          </>
-       )
+       ),
+       locale: lang,
+       messages
      }
    } finally {
      sheet.seal()
    }
  }

  ...

  render() {
    return (
      <Html {...this.helmetHtmlAttrComponents}>
        <Head>{this.helmetHeadComponents}</Head>
        <body {...this.helmetBodyAttrComponents}>
          <Main />
+         <script dangerouslySetInnerHTML={{ __html: `window.__intl__ = ${JSON.stringify(this.props.messages)}` }} />
          <NextScript />
+         <script src={`https://cdn.polyfill.io/v2/polyfill.min.js?features=Intl.~locale.${this.props.locale}`} />
        </body>
      </Html>
    )
  }
}
```

**pages/_app.js**
```diff
+ import(/* webpackChunkName: "intl-pluralrules" */ '@formatjs/intl-pluralrules/polyfill')
+ import(/* webpackChunkName: "intl-pluralrules" */ '@formatjs/intl-pluralrules/locale-data/ru')
+ import(/* webpackChunkName: "intl-pluralrules" */ '@formatjs/intl-pluralrules/locale-data/en')

+ import(/* webpackChunkName: "intl-numberformat" */ '@formatjs/intl-numberformat/polyfill')
+ import(/* webpackChunkName: "intl-numberformat" */ '@formatjs/intl-numberformat/locale-data/ru')
+ import(/* webpackChunkName: "intl-numberformat" */ '@formatjs/intl-numberformat/locale-data/en')

+ import(/* webpackChunkName: "intl-datetimeformat" */ '@formatjs/intl-datetimeformat/polyfill')
+ import(/* webpackChunkName: "intl-datetimeformat" */ '@formatjs/intl-datetimeformat/add-all-tz')
+ import(/* webpackChunkName: "intl-datetimeformat" */ '@formatjs/intl-datetimeformat/locale-data/ru')
+ import(/* webpackChunkName: "intl-datetimeformat" */ '@formatjs/intl-datetimeformat/locale-data/en')

+ import(/* webpackChunkName: "intl-relativetimeformat" */ '@formatjs/intl-relativetimeformat/polyfill')
+ import(/* webpackChunkName: "intl-relativetimeformat" */ '@formatjs/intl-relativetimeformat/locale-data/ru')
+ import(/* webpackChunkName: "intl-relativetimeformat" */ '@formatjs/intl-relativetimeformat/locale-data/en')

  import 'normalize.css'
  import NProgress from 'nprogress'
  import Router from 'next/router'
+ import { createIntl, createIntlCache, RawIntlProvider } from 'react-intl'
+ import { getMessages } from 'utils/intl'
  import { GlobalMeta } from 'utils/meta'
  import { ApolloProvider } from '@apollo/client'
  import { initializeApollo, useApollo } from 'utils/apolloClient'
  import GlobalStyles from 'utils/globalStyles'
  import { IconFont } from 'components/Icon'
+ import Error from 'next/error'
+ import supportedLanguages from 'supportedLanguages'

  Router.events.on('routeChangeStart', () => NProgress.start())
  Router.events.on('routeChangeComplete', () => NProgress.done())
  Router.events.on('routeChangeError', () => NProgress.done())

+ // This is optional but highly recommended
+ // since it prevents memory leak
+ const cache = createIntlCache()
+
+ let messagesCache
+ if (typeof window !== 'undefined') {
+   messagesCache = window.__intl__
+ }

- function App({ Component, pageProps }) {
+ function App({ Component, pageProps, locale }) {
    const apolloClient = useApollo(pageProps.initialApolloState)
+   const intl = createIntl(
+     {
+       defaultLocale: 'ru',
+       locale,
+       messages: messagesCache,
+       onError: error => {
+         if (error.code === 'MISSING_TRANSLATION') {
+           // console.warn('Missing translation', error.message)
+           return
+         }
+         if (error.code === 'INVALID_CONFIG') {
+           // console.warn('Invalid config', error.message)
+           return
+         }
+         throw error
+       }
+     },
+     cache
+   )
+
+   if (pageProps.statusCode === 404) {
+     return <Error statusCode={404} />
+   }

    return (
-     <>
+     <RawIntlProvider value={intl}>
        <GlobalMeta />
        <GlobalStyles />
        <IconFont />
        <ApolloProvider client={apolloClient}>
          <Component {...pageProps} />
        </ApolloProvider>
-     </>
+     </RawIntlProvider>
    )
  }

  App.getInitialProps = async ({ Component, ctx }) => {
    let pageProps = {}

+   const {
+     req,
+     query: { lang }
+   } = ctx
+
+   if (req) {
+     messagesCache = getMessages(locale)
+   }

+   if (!supportedLanguages.includes(lang)) {
+     Object.assign(pageProps, { statusCode: 404 })
+   }

    if (Component.getInitialProps) {
      const apolloClient = initializeApollo()
      Object.assign(pageProps, await Component.getInitialProps({ ...ctx, apolloClient }))
    }

-   return { pageProps }
+   return { pageProps, locale: lang }
  }

  export default App
```

**utils/meta.js**
```diff
  import Helmet from 'react-helmet'
+ import { defineMessages, useIntl } from 'react-intl'
  import { colors } from 'utils/styles'
  import config from 'config'

  ...

  export function GlobalMeta() {
+   const { locale } = useIntl()
    return (
      <Helmet
-       htmlAttributes={{ lang: 'ru' }}
+       htmlAttributes={{ lang: locale }}
        defaultTitle={defaultTitle}
```

## Apollo Accept-Language header
**utils/apolloClient.js**
```diff
...

- function createApolloClient() {
+ function createApolloClient(locale) {
    ...

    const authLink = setContext((_, { headers }) => {
      let customHeaders = {
        ...headers,
        authorization: config.authorization
      }
+     if (locale) {
+       customHeaders['Accept-Language'] = locale
+     }
      return {
        headers: customHeaders
      }
    })

    ...
  }

- export function initializeApollo(initialState = null) {
+ export function initializeApollo(initialState = null, locale) {
-   const _apolloClient = apolloClient ?? createApolloClient()
+   const _apolloClient = setLocale => apolloClient ?? createApolloClient(setLocale)

    // If your page has Next.js data fetching methods that use Apollo Client, the initial state
    // gets hydrated here
    if (initialState) {
      // Get existing cache, loaded during client side data fetching
-     const existingCache = _apolloClient.extract()
+     const existingCache = _apolloClient().extract()
      // Restore the cache using the data passed from getStaticProps/getServerSideProps
      // combined with the existing cached data
-     _apolloClient.cache.restore({ ...existingCache, ...initialState })
+     _apolloClient().cache.restore({ ...existingCache, ...initialState })
    }
    // For SSG and SSR always create a new Apollo Client
-   if (typeof window === 'undefined') return _apolloClient
+   if (typeof window === 'undefined') return _apolloClient(locale)
    // Create the Apollo Client once in the client
-   if (!apolloClient) apolloClient = _apolloClient
+   if (!apolloClient) apolloClient = _apolloClient(locale)

-   return _apolloClient
+   return _apolloClient(locale)
  }

- export function useApollo(initialState) {
+ export function useApollo(initialState, locale) {
-   const store = useMemo(() => initializeApollo(initialState), [initialState])
+   const store = useMemo(() => initializeApollo(initialState, locale), [initialState])
    return store
  }
```

**pages/_app.js**
```diff
  ...

  function App({ Component, pageProps, locale }) {
-   const apolloClient = useApollo(pageProps.initialApolloState)
+   const apolloClient = useApollo(pageProps.initialApolloState, locale)
    ...
  }

  App.getInitialProps = async ({ Component, ctx }) => {
    ...

    if (Component.getInitialProps) {
-     const apolloClient = initializeApollo()
+     const apolloClient = initializeApollo({}, lang)
      Object.assign(pageProps, await Component.getInitialProps({ ...ctx, apolloClient }))
    }

    ...
  }

  export default App
```

## Example
```javascript
import styled from 'styled-components'
import { defineMessages, useIntl } from 'react-intl'

const messages = defineMessages({
  hello: 'Добро пожаловать в Next.js!'
})

function IntlExample() {
  const { locale, formatMessage } = useIntl()
  console.log(locale)
  return (
    <div>
      {formatMessage(messages.hello)}
    </div>
  )
}

export default IntlExample
```

## Generating translation files
`yarn intl`