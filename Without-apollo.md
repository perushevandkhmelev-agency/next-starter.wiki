1. `yarn remove @apollo/client babel-plugin-graphql-tag graphql`
2. Delete `schemas` folder
3. Delete `utils/apolloClient.js` file
4. Delete `components/ApolloCinemaListExample.js` file
5. Edit `.babelrc`
```diff
  "env": {
    "development": {
      "plugins": [
        ["styled-components", { "displayName": true, "ssr": true }]
      ]
    },
    "production": {
      "plugins": [
-       ["babel-plugin-graphql-tag"],
        ["styled-components", { "displayName": false, "ssr": true }]
      ]
    }
  }
```
6. Edit `pages/_app.js`
```diff
  import 'normalize.css'
  import NProgress from 'nprogress'
  import Router from 'next/router'
  import { GlobalMeta } from 'utils/meta'
- import { ApolloProvider } from '@apollo/client'
- import { initializeApollo, useApollo } from 'utils/apolloClient'
  import GlobalStyles from 'utils/globalStyles'
  import { IconFont } from 'components/Icon'

  ...

  function App({ Component, pageProps }) {
-   const apolloClient = useApollo(pageProps.initialApolloState)
  
    return (
      <>
        <GlobalMeta />
        <GlobalStyles />
        <IconFont />
-       <ApolloProvider client={apolloClient}>
          <Component {...pageProps} />
-       </ApolloProvider>
      </>
    )
  }

  App.getInitialProps = async ({ Component, ctx }) => {
    let pageProps = {}

    if (Component.getInitialProps) {
-     const apolloClient = initializeApollo()
-     Object.assign(pageProps, await Component.getInitialProps({ ...ctx, apolloClient }))
+     Object.assign(pageProps, await Component.getInitialProps({ ...ctx }))
    }

    return { pageProps }
  }

  export default App
```
7. Remove any mentions and imports `@apollo/client`