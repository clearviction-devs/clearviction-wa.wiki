The following is a list of the various tools, libraries, and frameworks that we use in the development of Clearviction. This list may not be entirely exhaustive, though we welcome any contributions to further documentation.

# Next.js

## Main features

Feature | Description
-- | --
**Routing** | A file-system based router built on top of Server Components that supports layouts, nested routing, loading states, error handling, and more.
**Rendering** | Client-side and Server-side Rendering with Client and Server Components. Further optimized with Static and Dynamic Rendering on the server with Next.js. Streaming on Edge and Node.js runtimes.
**Data Fetching** | Simplified data fetching with `async/await` support in React Components and the `fetch()`s API that aligns with React and the Web Platform.
**Styling** | Support for your preferred styling methods, including CSS Modules, Tailwind CSS, and CSS-in-JS
**Optimizations** | Image, Fonts, and Script Optimizations to improve your application's Core Web Vitals and User Experience.
**TypeScript** | Improved support for TypeScript, with better type checking and more efficient compilation, as well as custom TypeScript Plugin and type checker.
**API Reference** | Updates to the API design throughout Next.js. Please refer to the API Reference Section for new APIs.

## Project structure

**Next.js** |.   
-- | --
`next.config.js` | Configuration file for Next.js
`middleware.ts` | Next.js request middleware
`.env` | Environment variables
`.env.example` | Example environment variables
`.next-env.d.ts` | TypeScript declaration file for Next.js
**Ecosystem** |  
`package.json` | Project dependencies and scripts
`.gitignore` | Git files and folders to ignore
`tsconfig.json` | Configuration file for TypeScript
`.eslintrc.json` | Configuration file for ESLint

Top level folders  |  
-- | --
`app` | App Router
`pages` | Pages Router
`public` | Static assets to be served
`src` | Optional application source folder

Nested Routes  |  
-- | --
`folder` | Route segment
`folder/folder` | Nested route segment

Dynamic Routes  |  
-- | --
`[folder]` | Dynamic route segment
`[...folder] `| Catch-all segments
`[[...folder]]` | Optional catch-all segments

## Routing

Next.js uses a file-system based router where folders are used to define routes.

Each folder represents a [route segment](https://nextjs.org/docs/app/building-your-application/routing#route-segments) that maps to a URL segment. To create a [nested route](https://nextjs.org/docs/app/building-your-application/routing#nested-routes), you can nest folders inside each other.

### `<Link>` Component
`<Link>` is a React component that extends the HTML element to provide prefetching and client-side navigation between routes. It is the primary way to navigate between routes in Next.js.

To use `<Link>`, import it from `next/link`, and pass a `href` prop to the component:

```typescript
app/page.tsx

import Link from 'next/link'
 
export default function Page() {
  return <Link href="/dashboard">Dashboard</Link>
}
```

There are optional props you can pass to `<Link>`. 
See the [API reference](https://nextjs.org/docs/app/api-reference/components/link) for more information.

### Dynamic routes

When you don't know the exact segment names ahead of time and want to create routes from dynamic data, you can use Dynamic Segments that are filled in at request time or [prerendered](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes#generating-static-params) at build time.

#### Convention
A Dynamic Segment can be created by wrapping a folder's name in square brackets: `[folderName]`. For example, `[id]` or `[slug]`.

Dynamic Segments are passed as the `params` prop to [layout](https://nextjs.org/docs/app/api-reference/file-conventions/layout), [page](https://nextjs.org/docs/app/api-reference/file-conventions/page), [route](https://nextjs.org/docs/app/building-your-application/routing/router-handlers), and [generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#generatemetadata-function) functions.

#### Example

Route | Example URL | params
-- | -- | --
`app/blog/[slug]/page.js` | `/blog/a` | `{ slug: 'a' }`
`app/blog/[slug]/page.js` | `/blog/b` | `{ slug: 'b' }`
`app/blog/[slug]/page.js` | `/blog/c` | `{ slug: 'c' }`

For example, a blog could include the following route `app/blog/[slug]/page.js` where `[slug]` is the Dynamic Segment for blog posts.

```typescript
app/blog/[slug]/page.tsx

export default function Page({ params }: { params: { slug: string } }) {
  return <div>My Post: {params.slug}</div>
}
```

### Generating Static Params
The `generateStaticParams` function can be used in combination with dynamic route segments to statically generate routes at build time instead of on-demand at request time.

```typescript
app/blog/[slug]/page.tsx

export async function generateStaticParams() {
  const posts = await fetch('https://.../posts').then((res) => res.json())
 
  return posts.map((post) => ({
    slug: post.slug,
  }))
}
```

The primary benefit of the `generateStaticParams` function is its smart retrieval of data. If content is fetched within the `generateStaticParams` function using a fetch request, the requests are automatically deduplicated. This means a fetch request with the same arguments across multiple `generateStaticParams`, `Layouts`, and `Pages` will only be made once, which decreases build times.

### Typescript

Route | `params` Type Definition
-- | --
`app/blog/[slug]/page.js` | `{ slug: string }`
`app/shop/[...slug]/page.js` | `{ slug: string[] }`
`app/[categoryId]/[itemId]/page.js` | `{ categoryId: string, itemId: string }`

When using TypeScript, you can add types for params depending on your configured route segment.

```typescript
app/blog/[slug]/page.tsx

export default function Page({ params }: { params: { slug: string } }) {
  return <h1>My Page</h1>
}
```
## Data fetching
### Revalidating data

Next.js allows you to update specific static routes without needing to rebuild your entire site. Revalidation (also known as [Incremental Static Regeneration](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration)) allows you to retain the benefits of static while scaling to millions of pages.

There are two types of revalidation in Next.js:

- **Background:** Revalidates the data at a specific time interval.
- **On-demand:** Revalidates the data based on an event such as an update.

> Learn more about how we use ISR with Next & Sanity [in this training video](https://www.youtube.com/watch?v=1xqNwxjqOpM) 🎥

## Optimizing

### `<Image>` Component

The Next.js `Image` component extends the HTML <img> element with features for automatic image optimization:

- **Size Optimization:** Automatically serve correctly sized images for each device, using modern image formats like WebP and AVIF.
- **Visual Stability:** Prevent layout shift automatically when images are loading.
- **Faster Page Loads:** Images are only loaded when they enter the viewport using native browser lazy loading, with optional blur-up placeholders.
- **Asset Flexibility:** On-demand image resizing, even for images stored on remote servers

#### Usage

```typescript
app/page.js

import Image from 'next/image'
import profilePic from './me.png'
 
export default function Page() {
  return (
    <Image
      src={profilePic}
      alt="Picture of the author"
      // width={500} automatically provided
      // height={500} automatically provided
      // blurDataURL="data:..." automatically provided
      // placeholder="blur" // Optional blur-up while loading
    />
  )
}
```

### Image Sizing

One of the ways that images most commonly hurt performance is through layout shift, where the image pushes other elements around on the page as it loads in. This performance problem is so annoying to users that it has its own Core Web Vital, called [Cumulative Layout Shift](https://web.dev/cls/). The way to avoid image-based layout shifts is to [always size your images](https://web.dev/optimize-cls/#images-without-dimensions). This allows the browser to reserve precisely enough space for the image before it loads.

Because `next/image` is designed to guarantee good performance results, it cannot be used in a way that will contribute to layout shift, and must be sized in one of three ways:

- **Automatically,** using a static import
- **Explicitly,** by including a width and height property
- **Implicitly,** by using fill which causes the image to expand to fill its parent element.

### Static assets

Next.js can serve static files, like images, under a folder called `public` in the root directory. Files inside `public` can then be referenced by your code starting from the base URL `(/)`.

For example, if you add `me.png` inside `public`, the following code will access the image:

```typescript
Avatar.js

import Image from 'next/image'
 
export function Avatar() {
  return <Image src="/me.png" alt="me" width="64" height="64" />
}
```

For static metadata files, such as robots.txt, favicon.ico, etc, you should use [special metadata files](https://nextjs.org/docs/app/api-reference/file-conventions/metadata) inside the app folder.

## More info

- [Docs](https://nextjs.org/docs)
- [Code elimination simulator](https://next-code-elimination.vercel.app/)
- [Next + Sanity example](https://github.com/vercel/next.js/tree/canary/examples/cms-sanity)

# MUI

# Formspree

# Cypress

For testing, follow Cypress documentation and [best practices](https://docs.cypress.io/guides/references/best-practices) guidelines. Task related to testing will provide information on e2e user stories that can be followed to write test cases. 

To select elements for testing purposes, follow [best practices docs](https://docs.cypress.io/guides/references/best-practices):  
- To test specific components, utilize _**data-testid=***_ as your selector.

To run cypress tests, use this command: **npm run cypress**
- this will open a launch pad. From here, select e2e testing. 

To add/edit configuration settings, see **_cypress.config.ts_** file in the project 
- For more information or details for configuration, see [cypress docs](https://docs.cypress.io/guides/references/configuration)


