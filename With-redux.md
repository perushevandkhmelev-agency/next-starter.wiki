## Install dependencies
Basic: `yarn add react-redux redux redux-devtools-extension redux-thunk next-redux-wrapper`

With api: `yarn add redux-api-middleware redux-object query-string json-api-normalizer`

All: `yarn add react-redux redux redux-api-middleware redux-devtools-extension redux-object redux-thunk query-string next-redux-wrapper json-api-normalizer`

## Add code
**utils/redux.js**
```javascript
import { createWrapper, HYDRATE } from 'next-redux-wrapper'
import { createStore, applyMiddleware, combineReducers, compose } from 'redux'
import thunkMiddleware from 'redux-thunk'
import { apiMiddleware } from 'redux-api-middleware'
import * as reducers from 'reducers'

const isDev = process.env.NODE_ENV !== 'production'

const bindMiddleware = (middleware) => {
  if (isDev) {
    const { composeWithDevTools } = require('redux-devtools-extension')
    return composeWithDevTools(applyMiddleware(...middleware))
  }
  return compose(applyMiddleware(...middleware))
}

const combinedReducer = combineReducers(reducers)

const reducer = (state, action) =>
  action.type === HYDRATE ? { ...state, ...action.payload } : combinedReducer(state, action)

const makeStore = () => {
  const middlewares = [thunkMiddleware, apiMiddleware]
  return createStore(reducer, bindMiddleware(middlewares))
}

export const wrapper = createWrapper(makeStore)
```

## Modify code
**pages/_app.js**
```diff
  ...
  import { IconFont } from 'components/Icon'
+ import { wrapper } from 'utils/redux'

...

- export default App
+ export default wrapper.withRedux(App)
```

## Example
**actions/api.js**
```javascript
import { RSAA } from 'redux-api-middleware'
import queryString from 'query-string'
import * as ApiConstants from 'constants/Api'

const API_URL = 'http://jsonplaceholder.typicode.com'

const headers = (extraHeaders) => ({
  'content-type': 'application/json',
  ...extraHeaders
})

const endpoint = (pathname, query) => {
  return `${API_URL}${pathname}${query ? `${~pathname.indexOf('?') ? '&' : '?'}${queryString.stringify(query)}` : ''}`
}

export const getPosts = () => {
  return {
    [RSAA]: {
      method: 'GET',
      endpoint: endpoint('/posts'),
      headers: headers(),
      types: [ApiConstants.GET_POSTS_PENDING, ApiConstants.GET_POSTS_SUCCESS, ApiConstants.GET_POSTS_REJECT],
      bailout: ({ example }) => example?.length > 0
    }
  }
}
```

**constants/Api.js**
```javascript
export const GET_POSTS_PENDING = 'GET_POSTS_PENDING'
export const GET_POSTS_SUCCESS = 'GET_POSTS_SUCCESS'
export const GET_POSTS_REJECT = 'GET_POSTS_REJECT'
```

**reducers/index.js**
```javascript
export { default as example } from './example'
```

**reducers/example.js**
```javascript
import * as ApiConstants from 'constants/Api'

export default function exampleReducer(state = {}, action) {
  switch (action.type) {
    case ApiConstants.GET_POSTS_SUCCESS:
      return action.payload

    default:
      return state
  }
}
```

**pages/withRedux.js**
```javascript
import { useSelector } from 'react-redux'
import { getPosts } from 'actions/api'

function WithReduxPage() {
  const exampleData = useSelector((state) => state.example)

  return (
    <ul>
      {exampleData.map((item, index) => (
        <li key={index}>{item.title}</li>
      ))}
    </ul>
  )
}

WithReduxPage.getInitialProps = async ({ store }) => {
  await store.dispatch(getPosts())
}

export default WithReduxPage
```