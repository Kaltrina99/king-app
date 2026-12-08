# King Coin Allocation

A small Nuxt 2 app for distributing nine randomly valued coins among three kings and reviewing each king's total.

## Requirements

- Node.js
- Yarn Classic (the repository uses a Yarn v1 lockfile)

## Run locally

```bash
yarn install --frozen-lockfile
yarn dev
```

Open [http://localhost:3000](http://localhost:3000). For a production build, run `yarn build` followed by `yarn start`. To generate a static site, run `yarn generate`.

## Use the app

Select a king to enable coin assignment. Assign each coin using the controls in that king's section; select an assigned coin to return it to the available coins. Once all nine coins have been assigned, choose **Review donations** to see each king's coin count and total value.
