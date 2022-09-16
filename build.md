# build
```
wanted-pre-onboarding-challenge-fe-3 % yarn build
yarn run v1.22.17
warning ../../../package.json: No license field
$ next build
info  - Linting and checking validity of types  
info  - Creating an optimized production build  
info  - Compiled successfully
info  - Collecting page data  
info  - Generating static pages (3/3)
info  - Finalizing page optimization  

Route (pages)                              Size     First Load JS
┌ ○ /                                      5.34 kB        83.3 kB
├   └ css/ae0e3e027412e072.css             707 B
├   /_app                                  0 B              78 kB
├ ○ /404                                   182 B          78.2 kB
└ λ /api/hello                             0 B              78 kB
+ First Load JS shared by all              78.3 kB
  ├ chunks/framework-09a2284fdc01dc36.js   45.5 kB
  ├ chunks/main-017a64f48d901a37.js        31.2 kB
  ├ chunks/pages/_app-fcb935ebbac35914.js  497 B
  ├ chunks/webpack-cc9c69bc14c8e1bc.js     750 B
  └ css/ab44ce7add5c3d11.css               247 B

λ  (Server)  server-side renders at runtime (uses getInitialProps or getServerSideProps)
○  (Static)  automatically rendered as static HTML (uses no initial props)

✨  Done in 10.29s.
```