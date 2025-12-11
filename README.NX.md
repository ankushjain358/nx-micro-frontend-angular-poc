## Step by Step

1. Run following command. Refer this [doc](https://nx.dev/docs/getting-started/start-new-project#option-2-create-a-new-workspace-with-presets)
    ```
    npx create-nx-workspace@latest travel-commerce
    ```
    Console output
    ```
    NX   Let's create a new workspace [https://nx.dev/getting-started/intro]

    √ Which stack do you want to use? · angular
    √ Integrated monorepo, or standalone project? · integrated
    √ Application name · travel-commerce
    √ Which bundler would you like to use? · webpack
    √ Default stylesheet format · scss
    √ Do you want to enable Server-Side Rendering (SSR) and Static Site Generation (SSG/Prerendering)? · No
    √ Which unit test runner would you like to use? · none
    √ Test runner to use for end to end (E2E) tests · none
    √ Which CI provider would you like to use? · skip
    √ Would you like remote caching to make your build faster? · skip

    NX   Creating your v22.2.1 workspace.
    ```

2. Create Local Libraries. Create a card component insides components directory.
```
npx nx g @nx/angular:library components/card 
npx nx g @nx/angular:library components/button 
```


## Observations
1. There is no package.json at app level, only project.json