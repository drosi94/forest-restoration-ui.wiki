Here we will try to describe the structure of the project in high-level

The repository is structured as Monorepo, meaning that it will contain multiple projects in one code repository. This would be difficult to manage without depending on external packages. This is why we use [Lerna](https://github.com/lerna/lerna) and [Yarn Workspaces](https://classic.yarnpkg.com/en/docs/workspaces/)

Let's discuss a bit about the configuration files of the monorepo

### _lerna.json_

Here we define the configuration for the Lerna tool. We have defined the `npmClient` as yarn because we use the Yarn Workspaces

### _package.json_

This is the root package.json and here we define the dependencies, scripts, configurations that will apply to every package.

Also, we define the workspaces (same as packages in lerna.json) as

`  "workspaces": [
    "packages/*"
  ],
`

## _packages/_

In this folder, we include every different project. The root _package.json_ dependencies will be included in every package and each package should define its own _package.json_

## _packages/firebase_

In this folder, we include everything related to the firebase. Firebase is our backend service. The authentication, database (Cloud Firestore) rules, etc. are located here.

## _packages/pwa_

The main web application that it is deployed in (https://forestrestore.app, https://forestrestoration.gr, https://αποκατάστασηδασών.ελ)

It uses [Next.JS](https://nextjs.org/), [TailwindCSS](https://tailwindcss.com/) and it is deployed using Vercel ang Github Actions


## _packages/shared_

In this package we include everything that can be shared to other packages. A very good example is the UI library that we will try to use in other packages.

You can find the code of this UI Library in _packages/shared/ui_

It uses React.jS, [TailwindCSS](https://tailwindcss.com/), [HeadlessUI](https://headlessui.dev/)

## _packages/ui_

In this package we include the documentation of the UI library using [Storybook](https://storybook.js.org/). Is is deployed here (https://ui.forestrestore.app/)

It is deployed using Vercel ang Github Actions