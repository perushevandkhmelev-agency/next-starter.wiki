## Install dependencies
`yarn add react-transition-group`

## Add code
**components/Mount.js**
```javascript
import React, { Component } from 'react'
import { findDOMNode } from 'react-dom'
import styled, { css } from 'styled-components'
import { TransitionGroup, CSSTransition } from 'react-transition-group'
import { get, uniqueId, pick, omit, without, findLast, dropRightWhile } from 'lodash'
import { media, zIndex, maxHeight, hidden } from 'utils/styles'

const TRANSITION_KEYS = ['classNames', 'appear', 'enter', 'exit', 'timeout']

const DEFAULT_TRANSITION = {
  enter: true,
  exit: true,
  classNames: {
    enter: 'modal-enter',
    enterActive: 'modal-enter-active',
    exit: 'modal-exit',
    exitActive: 'modal-exit-active'
  },
  timeout: {
    enter: 250,
    exit: 250
  }
}

export const MountContext = React.createContext({})

export default class Mount extends Component {
  static defaultProps = {
    onMountChange: () => {}
  }

  state = {
    stack: [],
    mounted: {},
    transitionOptions: DEFAULT_TRANSITION
  }

  componentDidUpdate = (prevProps, prevState) => {
    if (this.state.stack !== prevState.stack) {
      this.props.onMountChange(this.state.stack)
    }
  }

  render() {
    const isMounted = this.state.mounted[get(this.state, 'stack[0].key', null)] || false
    return (
      <MountContext.Provider value={{ push: this.push, pop: this.pop }}>
        <MobileRef ref="mobile" />
        <Content mounted={isMounted}>{this.props.children}</Content>
        <TransitionGroup style={{ height: isMounted ? '100%' : 'auto' }}>
          {this.state.stack.map(this._renderStackItem)}
        </TransitionGroup>
      </MountContext.Provider>
    )
  }

  _renderStackItem = (item, index) => {
    const itemIndex = this.state.stack.indexOf(item)
    const isMounted = this.state.mounted[get(this.state, `stack[${itemIndex + 1}].key`, null)] || false
    return (
      <CSSTransition key={item.key} {...this.state.transitionOptions}>
        <Layer mounted={isMounted}>{item.component}</Layer>
      </CSSTransition>
    )
  }

  push = (component, options = {}) => {
    return new Promise((resolve, reject) => {
      const componentNode = React.createElement(component, options.props)
      const transitionOptions = { ...DEFAULT_TRANSITION, ...pick(options, TRANSITION_KEYS) }

      const stack = this.state.stack.concat({
        autoclose: true,
        ...options,
        resolve,
        reject,
        scrollTop: window.pageYOffset || document.documentElement.scrollTop || document.body.scrollTop || 0,
        component: componentNode,
        key: uniqueId('mount-component-')
      })

      this.setState({ transitionOptions }, () => {
        this.setState({ stack })

        if (transitionOptions.timeout && transitionOptions.timeout.enter) {
          this._mountTimeout = setTimeout(this._didMount, transitionOptions.timeout.enter)
        } else {
          this._didMount(stack)
        }
      })
    })
  }

  autoclose = () => {
    if (this.state.stack.length === 0) {
      return
    }

    let nextStack = dropRightWhile(this.state.stack, 'autoclose', true)
    if (nextStack.length === this.state.stack.length) {
      return
    }

    const resolvedItems = without(this.state.stack, nextStack)
    const nextMounted = omit(
      this.state.mounted,
      resolvedItems.map((item) => item.key)
    )
    const lastStackItem = this.state.stack[this.state.stack.length - 1]
    const leftResolvedItem = resolvedItems[0]

    const transitionOptions = { ...DEFAULT_TRANSITION, ...pick(lastStackItem, TRANSITION_KEYS) }

    this.setState({ stack: nextStack, mounted: nextMounted, transitionOptions }, () => {
      window.scrollTo(0, leftResolvedItem.scrollTop)

      resolvedItems.map((item) => item.resolve())
    })
  }

  pop = () => {
    return new Promise((resolve) => {
      if (this.state.stack.length === 0) {
        resolve()
        return
      }
      clearTimeout(this._mountTimeout)

      const lastStackItem = this.state.stack[this.state.stack.length - 1]
      const mounted = omit(this.state.mounted, lastStackItem.key)
      const transitionOptions = { ...DEFAULT_TRANSITION, ...pick(lastStackItem, TRANSITION_KEYS) }

      const stack = this.state.stack.slice(0, -1)
      this.setState({ stack, transitionOptions, mounted }, () => {
        window.scrollTo(0, lastStackItem.scrollTop)
        lastStackItem.resolve()
        resolve()
      })
    })
  }

  next = () => {
    if (this.state.stack.length > 0) {
      const lastStackWithNext = findLast(this.state.stack, (item) => 'next' in item)
      if (lastStackWithNext) {
        return lastStackWithNext.next
      }
    }
  }

  _didMount = (stack = this.state.stack) => {
    const lastStackItem = stack[stack.length - 1]
    const mounted = { ...this.state.mounted, [lastStackItem.key]: true }

    this.setState({ mounted }, () => {
      const style = window.getComputedStyle(findDOMNode(this.refs.mobile), null)
      if (style['display'] !== 'none') {
        window.scrollTo(0, 0)
      }
    })
  }
}

const MobileRef = styled.div`
  ${hidden('desktop', true)};
`

const MountedMobile = css`
  ${media.mobile`
    position: absolute;
    z-index: -1;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    visibility: hidden;
    overflow: hidden;
  `};
`

const Content = styled.div`
  ${(props) => props.mounted && MountedMobile};

  ${maxHeight};
`

const Layer = styled.div`
  z-index: ${zIndex.modal};

  ${media.mobile`
    height: 100%;
  `};

  ${media.desktop`
    position: relative;
  `};

  ${(props) => props.mounted && MountedMobile};
`
```

**utils/getScrollbarWidth.js**
```javascript
function getScrollbarWidth() {
  return window.innerWidth - document.documentElement.clientWidth
}

export default getScrollbarWidth
```

**utils/overflowManager.js**
```javascript
import getScrollbarWidth from './getScrollbarWidth'

let overflowCount = 0
let overflow = false

export function incrementOverflowCount(shouldScroll = true) {
  overflowCount++

  if (overflowCount > 0 && !overflow) {
    overflow = true
    document.body.style.paddingRight = `${getScrollbarWidth()}px`
    document.body.style.overflow = 'hidden'

    const style = window.getComputedStyle(document.body)
    const overflowStyle = style.getPropertyValue('overflow')
    const paddingRightStyle = style.getPropertyValue('padding-right')
  }
}

export function decrementOverflowCount() {
  overflowCount--

  if (overflowCount <= 0 && overflow) {
    overflow = false
    document.body.style.removeProperty('overflow')
    document.body.style.removeProperty('padding-right')
  }
}
```

**components/Modal.js**
```javascript
import { memo, useContext, useEffect } from 'react'
import styled, { css, keyframes } from 'styled-components'
import { MountContext } from 'components/Mount'
import { incrementOverflowCount, decrementOverflowCount } from 'utils/overflowManager'
import { media, zIndex, maxHeight, dimensions } from 'utils/styles'

function Modal({ children }) {
  const mount = useContext(MountContext)

  useEffect(() => {
    incrementOverflowCount()
    window.addEventListener('keydown', handleKeydown, true)

    return () => {
      decrementOverflowCount()
      window.removeEventListener('keydown', handleKeydown, true)
    }
  })

  const handleClose = () => {
    mount.pop()
  }

  const handleContentClick = (event) => {
    event.stopPropagation()
  }

  const handleKeydown = (event) => {
    if (event.key === 'Escape' || event.keyCode === 27) {
      handleClose()
    }
  }

  return (
    <Root>
      <Layout>
        <Content onClick={handleContentClick}>
          <div onClick={handleClose}>close</div>
          {children}
        </Content>
      </Layout>
    </Root>
  )
}

export default memo(Modal)

const ModalFixed = css`
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  overflow: hidden;
  overflow-y: auto;
`

export const ModalAnimation = () => (
  <style global jsx>{`
    .modal-exit {
      z-index: ${zIndex.modal};
      opacity: 1;
    }

    .modal-exit-active {
      opacity: 0.01;
      transition: opacity 0.25s;
    }

    @media (max-width: ${dimensions.desktop - 1}px) {
      .modal-enter {
        position: fixed;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        overflow: hidden;
        overflow-y: auto;
        opacity: 0;
        transform: translate(0, 50px);
      }

      .modal-enter-active {
        opacity: 1;
        transform: translate(0, 0);
        transition: transform 0.25s ease-out, opacity 0.25s;
      }

      .modal-exit {
        position: fixed;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        overflow: hidden;
        overflow-y: auto;
      }
    }
  `}</style>
)

const Root = styled.div`
  ${media.desktop`
    ${ModalFixed};
    overflow-y: scroll;
    z-index: ${zIndex.modal};
    -webkit-overflow-scrolling: touch;
  `};

  ${maxHeight};
`

const modalFadeIn = keyframes`
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
`

const Backdrop = styled.div`
  ${media.desktop`
    position: fixed;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    animation: ${modalFadeIn} 0.3s;
    background-color: rgba(0, 0, 0, 0.5);
  `};
`

const modalEnter = keyframes`
  0% {
    transform: translate(0, 50px);
    opacity: 0;
  }
  80% {
    opacity: 1;
  }
  100% {
    transform: translate(0, 0px);
  }
`

const Layout = styled.div`
  ${media.desktop`
    width: 100%;
    height: 100%;
    animation: ${modalEnter} 0.5s cubic-bezier(0.1, 0.9, 0.2, 1);
  `};

  ${maxHeight};
`

const Content = styled.div`
  position: relative;
  overflow: hidden;
  z-index: 1;
  padding: 68px 30px 30px;
  text-align: left;
  background-color: white;

  ${media.mobile`
    min-height: 100%;
  `};

  ${media.desktop`
    width: 900px;
    margin: 70px auto;
    padding-right: 80px;
    padding-left: 80px;
    padding-bottom: 40px;
  `};
`
```

## Modify code
**pages/_app.js**
```diff
  ...
  import { IconFont } from 'components/Icon'
+ import Mount from 'components/Mount'
+ import { ModalAnimation } from 'components/Modal'

  ...

  function App({ Component, pageProps }) {
    const apolloClient = useApollo(pageProps.initialApolloState)

    return (
      <>
        <GlobalMeta />
        <GlobalStyles />
        <IconFont />
+.      <ModalAnimation />
        <ApolloProvider client={apolloClient}>
+         <Mount>
            <Component {...pageProps} />
+         </Mount>
        </ApolloProvider>
      </>
    )
  }

  ...

  export default App
```

**utils/globalStyles.js**
```diff
  ...

  body {
    height: 100%;
    font-family: ${fonts.main};
    -webkit-font-smoothing: antialiased;
  }

+ @media (max-width: ${dimensions.desktop - 1}px) {
+   body {
+     overflow: visible !important;
+   }
+ }

  ...
```

## Example
**modals/test.js**
```javascript
import Modal from 'components/Modal'

function TestModal({ name }) {
  return (
    <Modal>Hello {name}!</Modal>
  )
}

export default TestModal
```

**pages/withModal.js**
```javascript
import { useContext } from 'react'
import { MountContext } from 'components/Mount'
import TestModal from 'modals/test'

function WithModalPage() {
  const mount = useContext(MountContext)
  const handleClick = () => mount.push(TestModal, { props: { name: 'Max' } })

  return (
    <>
      <div>
        With modal page.
      </div>
      <button onClick={handleClick}>open modal</button>
    </>
  )
}

export default WithModalPage
```