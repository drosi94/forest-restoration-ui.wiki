This section outlines the structure of the Forest Restoration project.

The repository is structured as a Monorepo, i.e., it contains multiple projects that are combined in a single code repository. In order to facilitate it, we rely on specific external packages: [Lerna](https://github.com/lerna/lerna) and [Yarn Workspaces](https://classic.yarnpkg.com/en/docs/workspaces/)

Following, we briefly discuss the configuration files of this Monorepo project.

### _lerna.json_

This file contains the configurations for the Lerna tool. Note that, the `npmClient` is defined as “yarn” in order to enable the use of Yarn Workspaces.

### _package.json_

This is the root package.json that contains the project dependencies, scripts, and configurations that apply for every other package. Also, we define the workspaces (same as packages in lerna.json) as

`  "workspaces": [
    "packages/*"
  ],
`

## _packages/_

This folder contains every different project that is part of the Monorepo. The root package.json dependencies will be included in every different package and each package must contain its own package.json

## _packages/firebase_

This folder contains firebase-related files. Firebase is our backend service. The authentication, database (Cloud Firestore) rules, etc. are located here.

## _packages/pwa_

The main web application that it is deployed in (https://forestrestore.app, https://forestrestoration.gr, https://αποκατάστασηδασών.ελ)

It uses [Next.JS](https://nextjs.org/), [TailwindCSS](https://tailwindcss.com/) and it is deployed using Vercel ang Github Actions


## _packages/shared_

This package includes everything that can be shared to other packages. A very good example is the UI library that should be used by other packages too.

You can find the code of this UI Library in _packages/shared/ui_

It utilizes the React.jS, [TailwindCSS](https://tailwindcss.com/), [HeadlessUI](https://headlessui.dev/) technologies

## _packages/ui_

This package includes the documentation of the UI library using [Storybook](https://storybook.js.org/). It is located in (https://ui.forestrestore.app/)

It is deployed using Vercel ang Github Actions