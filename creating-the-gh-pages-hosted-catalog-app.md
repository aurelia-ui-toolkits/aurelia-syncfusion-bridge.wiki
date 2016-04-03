## Executive summary
(copied from [aurelia-syncfusion-bridge demo site](https://github.com/aurelia-ui-toolkits/demo-syncfusion/blob/master/README.md#aurelia-syncfusion-bridge-demo-site))

#### How to run
1. `npm install`
2. `jspm registry create syncfusion jspm-git`
 1. **to be defined**  (___here is the kendo alternative base URL: https://bower.telerik.com___)
 2. Set advanced configurations? **yes**
 3. Would you like to use the default git repository suffix (.git)? **yes**
 4. Disable shallow git clones? **no**
 5. Enable authentication? **yes**
 6. Enter your Syncfusion credentials
3. `jspm install`
4. `gulp watch`

#### pre-deploy checklist
1. update the [about page](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/sample/src/about/about.html#L93-L203) with the current status of control development

#### How to deploy from [sample folder](https://github.com/aurelia-ui-toolkits/aurelia-syncfusion-bridge/tree/master/sample) of the [bridge](https://github.com/aurelia-ui-toolkits/aurelia-syncfusion-bridge)
1. remove the `src`, `styles` and `images` folder from the `demo-kendo` repository
2. copy from the aurelia-syncfusion-bridge/sample folder, the `src`, `styles`, and `images` folder over to `demo-syncfusion`
3. update the plugin: `jspm install aurelia-syncfusion-bridge`
4. run `gulp watch` and verify that everything runs correctly, and that there are no errors in the console
5. `gulp deploy`
6. **push changes to the github repo**

***

