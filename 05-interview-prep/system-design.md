# Frontend System Design Basics

> Essential concepts for frontend system design interviews

[← Back to Roadmap](../learning-roadmap.md)

---

## What is Frontend System Design?

Designing scalable, performant, and maintainable frontend applications.

**Not about**: Algorithms, data structures
**About**: Architecture, performance, scalability, user experience

---

## 📋 Interview Approach

### 1. Clarify Requirements (5-10 mins)
```
Ask questions:
- Who are the users? (scale)
- What features are needed? (core vs nice-to-have)
- What devices? (mobile, desktop, tablet)
- Performance requirements?
- Any constraints? (browser support, offline mode)
```

### 2. High-Level Architecture (10-15 mins)
```
Draw components:
- User interface components
- State management
- API layer
- Data flow
- Third-party integrations
```

### 3. Deep Dive (15-20 mins)
```
Discuss:
- Component structure
- State management approach
- Performance optimizations
- Error handling
- Security considerations
```

### 4. Trade-offs (5-10 mins)
```
Explain choices:
- Why this approach?
- Alternatives considered?
- Scalability concerns?
- Potential issues?
```

---

## 🎯 Key Concepts

### 1. Performance

**Metrics:**
- **FCP** (First Contentful Paint): < 1.8s
- **LCP** (Largest Contentful Paint): < 2.5s
- **TTI** (Time to Interactive): < 3.8s
- **FID** (First Input Delay): < 100ms
- **CLS** (Cumulative Layout Shift): < 0.1

**Optimizations:**
```jsx
// 1. Code Splitting
const LazyComponent = lazy(() => import('./Component'));

<Suspense fallback={<Loading />}>
  <LazyComponent />
</Suspense>

// 2. Image Optimization
<img 
  loading="lazy"
  srcset="small.jpg 480w, large.jpg 1080w"
  sizes="(max-width: 600px) 480px, 1080px"
/>

// 3. Memoization
const MemoComponent = React.memo(Component);
const value = useMemo(() => compute(), [deps]);
const callback = useCallback(() => {}, [deps]);

// 4. Virtual Scrolling (for long lists)
// Use react-window or react-virtualized

// 5. Debouncing/Throttling
const debouncedSearch = debounce(search, 300);

// 6. Bundle Optimization
// - Tree shaking
// - Minification
// - Compression (Gzip/Brotli)
// - CDN for static assets
```

---

### 2. State Management

**Options:**

```
Small App:
└─ useState + Context API

Medium App:
└─ Context API + useReducer
└─ Zustand
└─ Jotai

Large App:
└─ Redux Toolkit
└─ MobX

Server State:
└─ React Query
└─ SWR
└─ Apollo Client (GraphQL)
```

**Example Architecture:**
```
├─ Global State (auth, theme)
│  └─ Context API / Redux
├─ Server State (API data)
│  └─ React Query
└─ Local State (component)
   └─ useState
```

---

### 3. API Design

**REST API Integration:**
```javascript
// API service layer
class API {
  static async get(endpoint) {
    const response = await fetch(`${BASE_URL}${endpoint}`);
    if (!response.ok) throw new Error('Failed');
    return response.json();
  }
  
  static async post(endpoint, data) {
    const response = await fetch(`${BASE_URL}${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    });
    return response.json();
  }
}

// With React Query
function useUsers() {
  return useQuery('users', () => API.get('/users'), {
    staleTime: 5 * 60 * 1000, // 5 minutes
    cacheTime: 10 * 60 * 1000, // 10 minutes
  });
}
```

---

### 4. Caching Strategies

```
1. Memory Cache (React Query, SWR)
   - Fast, lost on refresh
   - Use for API responses

2. localStorage
   - Persistent, 5-10MB limit
   - Use for user preferences, auth tokens

3. IndexedDB
   - Large storage (50MB+)
   - Use for offline data

4. Service Workers
   - Cache assets for offline use
   - PWA functionality

5. CDN Caching
   - Static assets
   - Faster global delivery
```

---

### 5. Security

```javascript
// 1. XSS Prevention
// React escapes by default, but be careful with:
// - dangerouslySetInnerHTML (avoid)
// - Direct DOM manipulation

// 2. CSRF Protection
// - Use CSRF tokens
// - SameSite cookies

// 3. Authentication
// - Store JWT in httpOnly cookies (not localStorage)
// - Implement token refresh
// - Handle token expiration

// 4. Input Validation
// - Client-side (UX)
// - Server-side (security)

// 5. HTTPS Only
// - Always use HTTPS in production

// 6. Content Security Policy
<meta 
  http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self' 'unsafe-inline'"
/>
```

---

### 6. Accessibility (a11y)

```jsx
// 1. Semantic HTML
<button> not <div onClick>

// 2. ARIA labels
<button aria-label="Close modal">×</button>

// 3. Keyboard navigation
<input onKeyPress={(e) => e.key === 'Enter' && submit()} />

// 4. Focus management
const inputRef = useRef();
useEffect(() => {
  inputRef.current?.focus();
}, []);

// 5. Color contrast
// Use tools: WAVE, axe DevTools

// 6. Screen reader testing
// Test with NVDA (Windows) or VoiceOver (Mac)
```

---

## 🏗️ Common Design Patterns

### 1. Component Patterns

```jsx
// Container/Presentational
function UserContainer() {
  const { data, loading } = useFetch('/users');
  return <UserList users={data} loading={loading} />;
}

// Compound Components
<Tabs>
  <Tabs.Tab>Tab 1</Tabs.Tab>
  <Tabs.Tab>Tab 2</Tabs.Tab>
  <Tabs.Panel>Content 1</Tabs.Panel>
  <Tabs.Panel>Content 2</Tabs.Panel>
</Tabs>

// Render Props
<DataFetcher url="/users">
  {({ data, loading }) => (
    loading ? <Loading /> : <UserList users={data} />
  )}
</DataFetcher>

// Higher-Order Component
const withAuth = (Component) => {
  return (props) => {
    const { user } = useAuth();
    if (!user) return <Redirect to="/login" />;
    return <Component {...props} />;
  };
};
```

---

## 📱 Example: Design a News Feed

### Requirements
- Infinite scroll
- Real-time updates
- Image optimization
- Offline support

### Architecture

```
┌─────────────────────────┐
│   UI Components         │
│  ┌──────────────────┐   │
│  │ Feed Container   │   │
│  │  ├─ Post Card    │   │
│  │  ├─ Post Card    │   │
│  │  └─ Loading...   │   │
│  └──────────────────┘   │
└─────────────────────────┘
          ↓
┌─────────────────────────┐
│   State Management      │
│  - React Query (cache)  │
│  - Context (user)       │
└─────────────────────────┘
          ↓
┌─────────────────────────┐
│   API Layer             │
│  - REST endpoints       │
│  - WebSocket (updates)  │
└─────────────────────────┘
          ↓
┌─────────────────────────┐
│   Caching & Storage     │
│  - Memory (React Query) │
│  - IndexedDB (offline)  │
└─────────────────────────┘
```

### Implementation

```jsx
function NewsFeed() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage
  } = useInfiniteQuery('posts', fetchPosts, {
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });
  
  // Infinite scroll
  const observerTarget = useRef(null);
  
  useEffect(() => {
    const observer = new IntersectionObserver(
      entries => {
        if (entries[0].isIntersecting && hasNextPage) {
          fetchNextPage();
        }
      },
      { threshold: 1 }
    );
    
    if (observerTarget.current) {
      observer.observe(observerTarget.current);
    }
    
    return () => observer.disconnect();
  }, [fetchNextPage, hasNextPage]);
  
  return (
    <div>
      {data?.pages.map(page =>
        page.posts.map(post => (
          <PostCard key={post.id} post={post} />
        ))
      )}
      
      <div ref={observerTarget} />
      
      {isFetchingNextPage && <Loading />}
    </div>
  );
}

function PostCard({ post }) {
  return (
    <article>
      <img 
        src={post.image}
        loading="lazy"
        alt={post.title}
      />
      <h3>{post.title}</h3>
      <p>{post.content}</p>
    </article>
  );
}
```

---

## 🎓 Sample Interview Questions

### Q1: Design a Chat Application

**Key Points:**
- Real-time messaging (WebSocket)
- Message history (pagination)
- Online status
- Typing indicators
- File uploads
- Message delivery status

### Q2: Design an E-commerce Product Page

**Key Points:**
- Product images (carousel, zoom)
- Add to cart
- Inventory management
- Related products
- Reviews & ratings
- Performance (image optimization)

### Q3: Design a Video Streaming Platform

**Key Points:**
- Video player
- Quality selection
- Progress tracking
- Recommendations
- Comments
- CDN for video delivery

---

## 💡 Tips for Interviews

1. **Think Out Loud**: Explain your reasoning
2. **Start Simple**: Basic solution first, then optimize
3. **Ask Questions**: Clarify requirements
4. **Draw Diagrams**: Visual architecture
5. **Discuss Trade-offs**: Every choice has pros/cons
6. **Consider Scale**: What if 1M users?
7. **Performance First**: Always consider performance
8. **User Experience**: Think about the end user

---

## 📚 Resources

- [Web.dev](https://web.dev/) - Performance best practices
- [React Patterns](https://reactpatterns.com/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Frontend Interview Handbook](https://www.frontendinterviewhandbook.com/)

---

**Next**: [Portfolio Guide](../06-projects/portfolio-guide.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

