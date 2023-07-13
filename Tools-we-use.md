The following is a list of the various tools, libraries, and frameworks that we use in the development of Clearviction. This list may not be entirely exhaustive, though we welcome any contributions to further documentation.

# Next.js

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

### Routes

Next.js uses a file-system based router where folders are used to define routes.

Each folder represents a [route segment](https://nextjs.org/docs/app/building-your-application/routing#route-segments) that maps to a URL segment. To create a [nested route](https://nextjs.org/docs/app/building-your-application/routing#nested-routes), you can nest folders inside each other.

### Build

```bash
 npm run build
```

The underlying command, `next build` generates an optimized version of your application for production. This standard output includes:

- HTML files for pages using getStaticProps or Automatic Static Optimization
- CSS files for global styles or for individually scoped styles
- JavaScript for pre-rendering dynamic content from the Next.js server
- JavaScript for interactivity on the client-side through React

This output is generated inside the `.next` folder.

### Links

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


