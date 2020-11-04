## Install dependencies
`yarn add detect-passive-events`

## Component code
```javascript
import React, { useEffect, useRef } from 'react'
import PropTypes from 'prop-types'
import detectPassiveEvents from 'detect-passive-events'

function InfiniteScroll({ hasMore, loading, children, onNext, preventiveLoadFactor }) {
  const moreEl = useRef(null)

  useEffect(() => {
    handleScroll()
    window.addEventListener('scroll', handleScroll, detectPassiveEvents.hasSupport ? { passive: true } : undefined)

    return () => {
      window.removeEventListener('scroll', handleScroll)
    }
  })

  const handleScroll = () => {
    if (!moreEl.current || loading) {
      return
    }

    if (isBottomEdge(moreEl.current)) {
      onNext()
    }
  }

  const isBottomEdge = (node) => {
    const rect = node.getBoundingClientRect()
    const height = window.innerHeight

    // element factor (default is half) window height down
    return rect.top - height < height * preventiveLoadFactor
  }

  return (
    <div>
      {children}
      {hasMore && !loading && <div ref={moreEl} />}
    </div>
  )
}

InfiniteScroll.propTypes = {
  onNext: PropTypes.func,
  loading: PropTypes.bool,
  preventiveLoadFactor: PropTypes.number,
  hasMore: PropTypes.bool
}

InfiniteScroll.defaultProps = {
  onNext: () => {},
  loading: false,
  hasMore: false,
  preventiveLoadFactor: 0.5
}

export default InfiniteScroll
```

## Example
```javascript
import { useState } from 'react'
import { useQuery } from '@apollo/client'
import { QUERY_NEWS_ITEMS } from 'schemas/news'
import InfiniteScroll from 'components/InfiniteScroll'
import NProgress from 'nprogress'

export const queryVariables = {
  limit: 9,
  start: 0
}

function News({ initialNews }) {
  const [fetchMoreLoading, setFetchMoreLoading] = useState(false)

  const { loading, data, fetchMore } = useQuery(QUERY_NEWS_ITEMS, {
    variables: queryVariables
  })

  const { totalCount } = initialNews.newsitemsConnection.aggregate
  const news = loading ? initialNews.newsitems : data.newsitems

  const fetchMoreData = async () => {
    NProgress.start()
    setFetchMoreLoading(true)
    await fetchMore({
      variables: {
        start: news.length
      },
      updateQuery: (previousResult, { fetchMoreResult }) => {
        if (!fetchMoreResult) {
          return previousResult
        }
        return Object.assign({}, previousResult, {
          newsitems: [...previousResult.newsitems, ...fetchMoreResult.newsitems]
        })
      }
    })
    setFetchMoreLoading(false)
    NProgress.done()
  }

  return (
    <InfiniteScroll loading={fetchMoreLoading} onNext={fetchMoreData} hasMore={totalCount > news.length}>
      {news.map((item, index) => (
        <div key={index}>{item.title}</div>
      ))}
    </InfiniteScroll>
  )
}

News.getInitialProps = async ({ apolloClient }) => {
  const { data } = await apolloClient.query({
    query: QUERY_NEWS_ITEMS,
    variables: queryVariables
  })
  return { initialNews: data }
}

export default News
```