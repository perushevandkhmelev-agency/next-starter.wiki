## Install dependencies
1. `yarn add @formatjs/intl-relativetimeformat accepts intl intl-locales-supported react-intl next-transpile-modules babel-plugin-react-intl-auto`
2. `yarn add extract-react-intl-messages --dev`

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
  require('dotenv').config()
+ const withTM = require('next-transpile-modules')([
+  '@formatjs/intl-relativetimeformat',
+  '@formatjs/intl-utils',
+  'react-intl',
+  'intl-format-cache',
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

**routes.js**
```diff
- // routes.add('example', '/example/:slug')
+    routes
+      .add('index', '/:locale?')
+ //   .add('example', '/:locale?/example/:slug')
```

**server.js**
```diff
  require('dotenv').config()
  require('isomorphic-unfetch')

+ const areIntlLocalesSupported = require('intl-locales-supported').default
+
+ const supportedLanguages = ['ru', 'en']
+
+ // Polyfill Node with `Intl` that has data for all locales.
+ // See: https://formatjs.io/guides/runtime-environments/#server
+ if (global.Intl) {
+   // Determine if the built-in `Intl` has the locale data we need.
+   if (!areIntlLocalesSupported(supportedLanguages)) {
+     // `Intl` exists, but it doesn't have the data we need, so load the
+     // polyfill and patch the constructors we need with the polyfills.
+     const IntlPolyfill = require('intl')
+     Intl.NumberFormat = IntlPolyfill.NumberFormat
+     Intl.DateTimeFormat = IntlPolyfill.DateTimeFormat
+     Intl.__disableRegExpRestore = IntlPolyfill.__disableRegExpRestore
+   }
+ } else {
+   // No `Intl`, so use and load the polyfill.
+   global.Intl = require('intl')
+ }
+
+ // Fix: https://github.com/vercel/next.js/issues/11777
+ // See related issue: https://github.com/andyearnshaw/Intl.js/issues/308
+ if (Intl.__disableRegExpRestore) {
+   Intl.__disableRegExpRestore()
+ }
+
  const { createServer } = require('http')
  const next = require('next')
  const routes = require('./routes')
+ const accepts = require('accepts')
+ const { getMessages, getLocaleDataScript } = require('./utils/intl')

  const port = parseInt(process.env.PORT, 10) || 3000
  const dev = process.env.NODE_ENV !== 'production'
  const app = next({ dev })
+ const appHandler = app.getRequestHandler()
+
- const handler = routes.getRequestHandler(app)
+ const routesHandler = routes.getRequestHandler(app, ({ req, res, route, query }) => {
+   if (~supportedLanguages.indexOf(query.locale)) {
+     const locale = query.locale
+     req.locale = locale
+     req.localeDataScript = getLocaleDataScript(locale)
+     req.messages = getMessages(locale)
+     app.render(req, res, route.page, query)
+   } else {
+     appHandler(req, res)
+   }
+ })

  app.prepare().then(() => {
    createServer((req, res) => {
+     // Redirect to user's locale or ru for development
+     if (req.url === '/') {
+       const accept = accepts(req)
+       const locale = accept.language(dev ? ['ru'] : supportedLanguages)
+       res.setHeader(
+         'Cache-Control',
+         'no-cache, private, no-store, must-revalidate, max-stale=0, post-check=0, pre-check=0'
+       )
+       res.writeHead(302, { Location: `/${locale}` })
+       res.end()
+       return
+     }

-     handler(req, res)
+     routesHandler(req, res)
    }).listen(port, (err) => {
      if (err) throw err
      console.log(`> Ready on http://localhost:${port}`)
    })
  })
```

**pages/_document.js**
```diff
...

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
+       req: { locale, localeDataScript, messages }
+     } = ctx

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
+       locale,
+       localeDataScript,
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
+         <script dangerouslySetInnerHTML={{ __html: this.props.localeDataScript }} />
+         <script dangerouslySetInnerHTML={{ __html: `window.__intl__ = ${JSON.stringify(this.props.messages)}` }} />
          <NextScript />
        </body>
      </Html>
    )
  }
}
```

**pages/_app.js**
```diff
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

    return (
-     <>
+     <RawIntlProvider value={intl}>
-       <GlobalMeta />
+       <GlobalMeta />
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
+     query: { locale }
+   } = ctx
+   if (req) {
+     messagesCache = getMessages(locale)
+   }

    if (Component.getInitialProps) {
      const apolloClient = initializeApollo()
      Object.assign(pageProps, await Component.getInitialProps({ ...ctx, apolloClient }))
    }

-   return { pageProps }
+   return { pageProps, locale }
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

## Add code
**utils/intl.js**
```javascript
const localeDataCache = new Map()

module.exports = {
  // We need to load and expose the translations on the request for the user's
  // locale. These will only be used in production, in dev the `defaultMessage` in
  // each message description in the source code will be used.
  getMessages(locale) {
    const { readFileSync, existsSync } = require('fs')
    const localeFilePath = `./intl/translations/${locale}.json`
    if (existsSync(localeFilePath)) {
      const localeFile = readFileSync(localeFilePath, 'utf8')
      return JSON.parse(localeFile)
    }
    return {}
  },
  // We need to expose React Intl's locale data on the request for the user's
  // locale. This function will also cache the scripts by lang in memory.
  getLocaleDataScript(locale) {
    const { readFileSync } = require('fs')
    const lang = locale.split('-')[0]
    if (!localeDataCache.has(lang)) {
      const localeDataFile = require.resolve(`@formatjs/intl-relativetimeformat/locale-data/${lang}`)
      const localeDataScript = readFileSync(localeDataFile, 'utf8')
      localeDataCache.set(lang, localeDataScript)
    }
    return localeDataCache.get(lang)
  }
}
```

**intl/index.js**
```javascript
const extractReactIntlMessages = require('extract-react-intl-messages')

const locales = ['en']
const input = '!(node_modules)/**/*.js'
const translationsDirectory = 'intl/translations'
const defaultLocale = 'ru'

extractReactIntlMessages(locales, input, translationsDirectory, { defaultLocale }).then(() => {
  console.log(`translations in ${translationsDirectory} folder`)
})
```

**intl/translations/en.json**
```json
{}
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
+     const apolloClient = initializeApollo({}, locale)
      Object.assign(pageProps, await Component.getInitialProps({ ...ctx, apolloClient }))
    }

    ...
  }

  export default App
```

## Example
```javascript
import styled from 'styled-components'
import Icon from 'components/Icon'
import CinemaList from 'components/CinemaList'
import { defineMessages, useIntl } from 'react-intl'

const messages = defineMessages({
  hello: 'Добро пожаловать в Next.js!'
})

function Main() {
  const { locale, formatMessage } = useIntl()
  console.log(locale)
  return (
    <>
      <div>
        {formatMessage(messages.hello)} <Heart name="heart" />
      </div>
      <CinemaList />
    </>
  )
}

export default Main

const Heart = styled(Icon)`
  color: red;
`
```

## Generating translation files
`yarn intl`