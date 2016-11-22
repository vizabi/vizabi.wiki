*Note*: This guide explains how you set up your environment to *develop* Vizabi. If you just want to use Vizabi, skip this chapter and [move on](http://vizabi.org/docs/)


####Cloning
In order to run vizabi locally, clone it:

```sh
git clone https://github.com/vizabi/vizabi
cd vizabi
```

You can alternatively install GitHub client [for Windows](https://windows.github.com/) or [for Mac](https://mac.github.com/). Then return to [Vizabi page on Github](https://github.com/vizabi/vizabi) and press `Clone in desktop` button to the left. The installed GitHub client should ask you where to put the files and then automatically proceed with cloning:  

<img src="http://angieskazka.github.io/quickstart-images/11.png" alt="" height="100"/>
<img src="http://angieskazka.github.io/quickstart-images/12.PNG" alt="" height="100"/>

####System requirements:
* All dependencies together take around 500 MB of disk space plus Vizabi itself is ~200 MB.
* Windows/Mac/Linux

####Dependencies
Vizabi depends on [node.js + npm](http://nodejs.org/) 


**Node** is a platform for building network applications. [Install it](https://nodejs.org/en/download/) first. When done you will be able to use the included Node Package Manager (npm) to install dependencies. You can verify the installation by opening command prompt (in any folder) and checking the version, like this:
  
<img src="http://angieskazka.github.io/quickstart-images/21.PNG" alt=""/>

####Setting up
Now that you have all the dependencies in place, you can set up Vizabi.
Go to Vizabi directory, where you have cloned it earlier, and run the following commands in the terminal:

```sh
npm install
```

*Note:* You may need admin rights (restart command prompt as an administrator).  

####Running and Developing
We use webpack to build Vizabi. You can run Vizabi for Development ```npm start``` or Production ```npm run build:prod```.

In order to run the project in development mode, go to Vizabi folder in your command prompt and type the following:
```sh
npm start
```
Open the example pages in your browser at [http://localhost:8080/preview/](http://localhost:8080/preview/), and you should be able to see the list of vizabi examples.

In order to build the project, type the following:
```sh
npm run build:prod
```

You can find the build output under ```build/```.