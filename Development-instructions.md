### Content
* [Development requirements](#Development-requirements)
* [Install peer dependencies](#Install-peer-dependencies)
* [Authenticate](#Authenticate)
* [Install the project](#Install-the-project)
* [Start Storybook for the React widgets](#Start-Storybook-for-the-React-widgets)
* [Start Storybook for plain JavaScript widgets](#Start-Storybook-for-plain-JavaScript-widgets)
* [Test package locally](#Test-package-locally)
  * [Build the React package locally for testing](#Build-the-React-package-locally-for-testing)
  * [Link the React widgets locally for testing](#Link-the-React-widgets-locally-for-testing)
* [Testing the JavaScript package in a consumer project locally](#Testing-the-JavaScript-package-in-a-consumer-project-locally)

Please follow the steps for local development:

#### Development requirements
- Node 20.19.1
- NPM 10.8.2
- ElasticUI ^97.3.1



#### Authenticate

TS4NFDI GitHub packages are required for development, so authentication is required. Add the following two lines to your local npm configuration file `.npmrc` in the project root. Replace `TOKEN` with your personal access token. To download and install packages from a repository, your personal access token must have the `read:packages` [scope](https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages#about-scopes-and-permissions-for-package-registries), and your user account must have read permission.
```
@ts4nfdi:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=TOKEN
```

### Setup

#### Install the root project

`npm install`

#### Install peer dependencies in sub-project
```
cd packages/react
npm install @elastic/eui@115.0.0 @emotion/react@11.13.5 react@18.3.0 react-dom@18.3.0 react-query@3.39.2 axios@1.1.2 moment@2.30.1 @elastic/datemath@5.0.3 @emotion/css@11.13.5 @elastic/eui-theme-borealis@7.0.0
```
#### Install sub-projects and run Storybook
```
cd packages/react
npm install
npm run storybook

cd packages/js
npm install
npm run storybook
```

#### Troubleshooting


If you had already installed the project dependencies and the project suddenly stopped working correctly, first delete the `node_modules` folder and the `package-lock.json` file from both the project root directory (`terminology-service-suite`) and the React package directory (`packages/react`).

Then, run the installation command from the ```cd packages/react``` directory: 

``` 
npm install @elastic/eui@115.0.0 @emotion/react@11.13.5 react@18.2.0 react-dom@18.2.0 react-query@3.39.2 axios@1.1.2 moment@2.30.1 @elastic/datemath@5.0.3 @emotion/css@11.13.5 @elastic/eui-theme-borealis@7.0.0 
``` 


then try ```npm install ```


At the end, if you still get errors such as:

``` The inferred type of 'WidgetsNames' cannot be named without a reference to .././../../../js/node_modules/@types/react. This is likely not portable. A type annotation is necessary. ```

delete the node_modules folder inside packages/js and do not install anything else there.




#### Test package locally

When developing a new version of widgets, it can be helpful to include the current locally developed version in another consumer project. Changes to the widgets can be tested before a new version is released. Two methods are described below.

##### First approach: Build the React package locally for testing
Build the package locally in the widgets project and install it in the consumer project for testing:

To prevent unexpected behaviour remove the `package-lock.json` file in the widgets project before using

```npm install```

```npm run build```

```npm pack```

A `.tgz` folder will be created with the bundled module.
Add `"@ts4nfdi/terminology-service-suite": "file:../path/to/ts4nfdi-terminology-service-suite-1.17.4.tgz",` to your package.json of the consumer project (adapt path and file name) and run `npm install`.

If the changes are not visible, delete node_modules and run `npm install` again.

-------------------------------------- 



##### Second approach: Link the React widgets locally for testing

Link the widgets project to the consumer project for testing/development:

Run the following commands in the widgets project:

```npm run build --if-present```

Link the peer dependencies from the consumer project: 

```npm link path/to/consumer/node_modules/react path/to/consumer/node_modules/react-query path/to/consumer/node_modules/@emotion/react path/to/consumer/node_modules/axios```

Run the following command in the consumer project: ```npm link path/to/widgets-project-root```

Start the consumer project.

#### Testing the JavaScript package in a consumer project locally (old project setup)
If the environment features npm, a local module can be created from the output file. To do this, build the plain JS widgets and place all the files from `dist_plainjs/` in `local_modules/terminology-service-suite/` in your consumer project. Now add `"terminology-service-suite": "file:local_modules/terminology-service-suite"` as a dependency in `package.json` and run `npm install`.



### Old setup - deprecated

#### Install the project

`npm install`

#### Start Storybook for the React widgets

To test the changes run

`npm run storybook:react`

The interactive documentation is available via `http://localhost:6006`. 
For more information, please visit https://storybook.js.org/docs/react/get-started/install/

#### Start Storybook for plain JavaScript widgets

The project also features a Storybook for HTML versions of the components. To start this Storybook, you have to install
the HTML widgets as a local module in the project.

`npm run build:plainJS` 

builds the widgets for non-React projects. The output can be found
in `dist_plainjs/`. This process uses a forked and adapted version of the community
plugin [esbuild-dynamic-import](https://github.com/ts4nfdi/esbuild-dynamic-import).

After that, start the Storybook with 

`npm run storybook:html`

The interactive documentation is available at `http://localhost:6007`.

The React and HTML components can be combined in one Storybook using 

`npm run storybook`

Notice that, for this to work,the React Storybook has to be running at `http://localhost:6006` and the HTML Storybook at `http://localhost:6007`.
