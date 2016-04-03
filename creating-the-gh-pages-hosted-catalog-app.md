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

## Detailed instructions

### Introduction

As indicated [above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-deploy-from-sample-folder-of-the-bridge) the [Aurelia KendoUI Catalog](http://aurelia-ui-toolkits.github.io/demo-kendo) application is created from the [sample folder](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/tree/master/sample) of the [aurelia-kendoui-bridge](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge) repository instantiated as a standalone Aurelia application hosted on GitHub via gh-pages. In order to preserve the complete infrastructure needed to run such **standalone** application, it is maintained in it's own repository named [demo-kendo](https://github.com/aurelia-ui-toolkits/demo-kendo).

### [Step 1](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-run)
**Part A** Create a clone of the [demo-kendo](https://github.com/aurelia-ui-toolkits/demo-kendo) repository on your development computer

**Part B** Go through the steps 1., 2., 3. and 4. described [above](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-run). The last step `gulp watch` is used to verify that the Catalog app as cloned from the repository works correctly:

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/13409156/98e89938-deff-11e5-8f32-acbed76cebbc.png"></img>
 <br><br>
</p>

***

### [Step 2](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-bridge/wiki/Creating-the-gh-hosted-Catalog-app#how-to-deploy-from-sample-folder-of-the-bridge)

(The single instruction at [pre-deploy checklist](https://github.com/aurelia-ui-toolkits/demo-kendo#pre-deploy-checklist)
is folded into this section)

**Part A** The task at hand is to update the Catalog app from the source code of the released bridge - best described by the image below

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/13409813/9913b4da-df02-11e5-8350-6c08b9433db5.png"></img>
 <br><br>
</p>

When all three folders in the Catalog app are replaced, make sure to set the release number [here](https://github.com/aurelia-ui-toolkits/demo-kendo/blob/master/src/about/about.html#L8) and run 'gulp watch' again, to ensure that everything is ready for actual deployment to GitHub `gh-pages`

#### Very important notes

1. Ensure that your editor uses the same lint (same level of being strict) as the [deploy step](https://github.com/aurelia-ui-toolkits/demo-kendo/blob/master/build/tasks/deploy.js) does. I fell a victim of one redundant `;` character in my code, that my editor (and `gulp watch` by the way) did not catch, resulting with the `gulp deploy` step failing after most of the code was already "pushed" to the master repository. Recovering from that is not for people with faint heart :-)

2. Ensure that your [`git config username`](https://help.github.com/articles/setting-your-username-in-git/) is correctly set (it has to be the username defined at the time of establishing your GitHub account; failing to have that name set in local git `config` file is another sure way to make `gulp deploy` command crash as shown below:

```
C:\work\aurelia-ui-toolkits\KendoUI\demo-kendo (master)
λ gulp deploy
[19:03:38] Using gulpfile C:\work\aurelia-ui-toolkits\KendoUI\demo-kendo\gulpfile.js
[19:03:38] Starting 'deploy'...
[19:03:38] Starting 'clean'...
[19:03:38] Finished 'deploy' after 12 ms
[19:03:38] Finished 'clean' after 18 ms
[19:03:38] Starting 'unbundle'...
[19:03:38] Finished 'unbundle' after 54 ms
[19:03:38] Starting 'bundle'...
```

after a minute - I got this:

```
[19:03:38] Finished 'unbundle' after 54 ms
[19:03:38] Starting 'bundle'...
[19:04:48] Finished 'bundle' after 1.17 min
[19:04:48] Starting 'delete-kendo-src'...
[19:04:50] Finished 'delete-kendo-src' after 1.52 s
[19:04:50] Starting 'deploy-gh-pages'...
[19:04:50] 'deploy-gh-pages' errored after 518 ms
[19:04:50] Error in plugin 'gulp-gh-pages'
Message:
    ENOENT: no such file or directory, open 'C:\work\aurelia-ui-toolkits\KendoUI\demo-kendo\.publish\.git\HEAD'
Details:
    errno: -4058
    code: ENOENT
    syscall: open
    path: C:\work\aurelia-ui-toolkits\KendoUI\demo-kendo\.publish\.git\HEAD
[19:04:50] Error in plugin 'run-sequence'
Message:
    An error occured in task 'deploy-gh-pages'.

C:\work\aurelia-ui-toolkits\KendoUI\demo-kendo (master)
```


**Part B** - run `gulp deploy` command

___This section will be added after the next deployment of the KendoUI Catalog app___


