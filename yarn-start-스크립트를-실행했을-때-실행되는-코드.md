> Next.js 프로젝트를 세팅한 뒤 yarn start 스크립트를 실행했을 때 실행되는 코드를 nextjs github 레포지토리에서 찾은 뒤, 해당 파일에 대한 간단한 설명을 첨부해주세요.
## [링크](https://jineecode.tistory.com/286)
---
# localhost:3000
## HTML 
<details>
<summary>HTML</summary>
<div markdown="1">

```html 
<div id="__next">
  <div class="Home_container__bCOhY">
    <main class="Home_main__nLjiQ">
      <h1 class="Home_title__T09hD">
        Welcome to <a href="https://nextjs.org">Next.js!</a>
      </h1>
      <p class="Home_description__41Owk">
        Get started by editing<!-- -->
        <code class="Home_code__suPER">pages/index.tsx</code>
      </p>
      <div class="Home_grid__GxQ85">
        <a href="https://nextjs.org/docs" class="Home_card___LpL1"
          ><h2>Documentation →</h2>
          <p>Find in-depth information about Next.js features and API.</p></a
        ><a href="https://nextjs.org/learn" class="Home_card___LpL1"
          ><h2>Learn →</h2>
          <p>Learn about Next.js in an interactive course with quizzes!</p></a
        ><a
          href="https://github.com/vercel/next.js/tree/canary/examples"
          class="Home_card___LpL1"
          ><h2>Examples →</h2>
          <p>Discover and deploy boilerplate example Next.js projects.</p></a
        ><a
          href="https://vercel.com/new?utm_source=create-next-app&amp;utm_medium=default-template&amp;utm_campaign=create-next-app"
          class="Home_card___LpL1"
          ><h2>Deploy →</h2>
          <p>
            Instantly deploy your Next.js site to a public URL with Vercel.
          </p></a
        >
      </div>
    </main>
    <footer class="Home_footer____T7K">
      <a
        href="https://vercel.com?utm_source=create-next-app&amp;utm_medium=default-template&amp;utm_campaign=create-next-app"
        target="_blank"
        rel="noopener noreferrer"
        >Powered by<!-- -->
        <span class="Home_logo__27_tb"
          ><span
            style="
              box-sizing: border-box;
              display: inline-block;
              overflow: hidden;
              width: initial;
              height: initial;
              background: none;
              opacity: 1;
              border: 0;
              margin: 0;
              padding: 0;
              position: relative;
              max-width: 100%;
            "
            ><span
              style="
                box-sizing: border-box;
                display: block;
                width: initial;
                height: initial;
                background: none;
                opacity: 1;
                border: 0;
                margin: 0;
                padding: 0;
                max-width: 100%;
              "
              ><img
                style="
                  display: block;
                  max-width: 100%;
                  width: initial;
                  height: initial;
                  background: none;
                  opacity: 1;
                  border: 0;
                  margin: 0;
                  padding: 0;
                "
                alt=""
                aria-hidden="true"
                src="data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%2772%27%20height=%2716%27/%3e" /></span
            ><img
              alt="Vercel Logo"
              src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7"
              decoding="async"
              data-nimg="intrinsic"
              style="
                position: absolute;
                top: 0;
                left: 0;
                bottom: 0;
                right: 0;
                box-sizing: border-box;
                padding: 0;
                border: none;
                margin: auto;
                display: block;
                width: 0;
                height: 0;
                min-width: 100%;
                max-width: 100%;
                min-height: 100%;
                max-height: 100%;
              " /><noscript
              ><img
                alt="Vercel Logo"
                srcset="/vercel.svg 1x, /vercel.svg 2x"
                src="/vercel.svg"
                decoding="async"
                data-nimg="intrinsic"
                style="
                  position: absolute;
                  top: 0;
                  left: 0;
                  bottom: 0;
                  right: 0;
                  box-sizing: border-box;
                  padding: 0;
                  border: none;
                  margin: auto;
                  display: block;
                  width: 0;
                  height: 0;
                  min-width: 100%;
                  max-width: 100%;
                  min-height: 100%;
                  max-height: 100%;
                "
                loading="lazy" /></noscript></span></span
      ></a>
    </footer>
  </div>
</div>

```
</div>
</details>

## index.tsx 코드
[pages/index.tsx](https://github.com/uhj1993/wanted-pre-onboarding-challenge-fe-3/commit/f0d650496f27609649ba65c4770bb244fa0a04b7#diff-aa98fd0757d0e1741503c50cfafb7726939d19819638bbe8e030a27adfec34a3)

# NextJs Github Repo
## 레포지토리
[next.js/packages/next](https://github.com/vercel/next.js/tree/canary/packages/next)

## 코드 분석
### [server](https://github.com/vercel/next.js/tree/canary/packages/next/server)
- [render.tsx](https://github.com/vercel/next.js/blob/canary/packages/next/server/render.tsx) 
```ts 
export async function renderToHTML() {
// ...
  const AppContainer = ({ children }: { children: JSX.Element }) => (...)

  const AppContainerWithIsomorphicFiberStructure: React.FC<{...}> = ({children}) => {return(...)}

  const Body = ({ children }: { children: JSX.Element }) => {
    return inAmpMode ? children : <div id="__next">{children}</div>;
  };

  const renderDocument = async () => {
    async function loadDocumentInitialProps(
      renderShell?: (
        _App: AppType,
        _Component: NextComponentType
      ) => Promise<ReactReadableStream>
    ) {
      const renderPage: RenderPage = (
        options: ComponentsEnhancer = {}
      ): RenderPageResult | Promise<RenderPageResult> => {
      
// ...

        const html = ReactDOMServer.renderToString(
          <Body>
            <AppContainerWithIsomorphicFiberStructure>
              {renderPageTree(EnhancedApp, EnhancedComponent, {
                ...props,
                router,
              })}
            </AppContainerWithIsomorphicFiberStructure>
          </Body>
        );

// ...
  }

  const documentResult = await renderDocument();

  const htmlProps: HtmlProps = {...};

  const document = (
    <AmpStateContext.Provider value={ampState}>
      <HtmlContext.Provider value={htmlProps}>
        {documentResult.documentElement(htmlProps)}
      </HtmlContext.Provider>
    </AmpStateContext.Provider>
  );

  const documentHTML = ReactDOMServer.renderToStaticMarkup(document);

  const [renderTargetPrefix, renderTargetSuffix] = documentHTML.split(
    "<next-js-internal-body-render-target></next-js-internal-body-render-target>"
  );

}
```



### [client](https://github.com/vercel/next.js/tree/canary/packages/next/client)
- [next.js](https://github.com/vercel/next.js/blob/canary/packages/next/client/next.js) 

```js 
import { initialize, hydrate, version, router, emitter } from './'

window.next = {
  version,
  // router is initialized later so it has to be live-binded
  get router() {
    return router
  },
  emitter,
}

initialize({})
  .then(() => hydrate())
  .catch(console.error)

```

- [index.tsx](https://github.com/vercel/next.js/blob/canary/packages/next/client/index.tsx) 
```ts 
export async function initialize(opts: { webpackHMR?: any } = {}): Promise<{...}> {
// ...

  initialData = JSON.parse(
    document.getElementById("__NEXT_DATA__")!.textContent!
  );
  window.__NEXT_DATA__ = initialData;

// ...

  appElement = document.getElementById("__next");
  return { assetPrefix: prefix };
}

function renderApp(App: AppComponent, appProps: AppProps){...}

function AppContainer(...)

function renderReactElement(
  domEl: HTMLElement,
  fn: (cb: () => void) => JSX.Element
){

// ...

  if (process.env.__NEXT_REACT_ROOT) {
    if (!reactRoot) {
      // Unlike with createRoot, you don't need a separate root.render() call here
      reactRoot = ReactDOM.hydrateRoot(domEl, reactEl);
      // TODO: Remove shouldHydrate variable when React 18 is stable as it can depend on `reactRoot` existing
      shouldHydrate = false;
    } else {
      const startTransition = (React as any).startTransition;
      startTransition(() => {
        reactRoot.render(reactEl);
      });
    }
  } else {
    // The check for `.hydrate` is there to support React alternatives like preact
    if (shouldHydrate) {
      ReactDOM.hydrate(reactEl, domEl);
      shouldHydrate = false;
    } else {
      ReactDOM.render(reactEl, domEl);
    }
  }
}

function Root(...)

function doRender(input: RenderRouteInfo): Promise<any> {...}

async function render(renderingProps: RenderRouteInfo): Promise<void> {...}

export async function hydrate(opts?: { beforeRender?: () => Promise<void> }) {...}

function _hydrate() {}
```