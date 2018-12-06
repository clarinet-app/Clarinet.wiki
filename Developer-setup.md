**In order to make changes to Clarinet's code base please follow these one-time steps:**

1. Install Matlab R2018b, Signal Processing and Curve Fitting Toolboxes
1. Clone Clarinet's github repository on your local drive, there are many tools you can use (commandline git, Github desktop, GitKraken), when correctly cloned you should be able to see the entire history of the repository: ![gitkraken](https://clarinet-app.github.io/Clarinet/images_wiki/gitkraken-clarinet.png)
1. Start Matlab and include Clarinet's local folder and all subfolders in your Matlab's path

![matlab-path](https://clarinet-app.github.io/Clarinet/images_wiki/matlab-path.png)

**From now on, every time you want to modify Clarinet's code base:**

1. Start Matlab, then type "appdesigner" in Matlab's command line
1. Click "Open" and select "Clarinet.mlapp" from Clarinet's main folder
1. Modify the source or the GUI using appdesigner
1. Click "Run" to run Clarinet within matlab's debugger environment

![appdesigner](https://clarinet-app.github.io/Clarinet/images_wiki/appdesigner-main.png)

**In order to package Clarinet into a Matlab app:**

1. Start Matlab, then type "appdesiger" and open "Clarinet.mlapp"
1. Click "Share" and select the first option "Matlab app"
1. Allow a few seconds for the dependecy inspector to check all files to include
1. Click "Package" to create a single Clarinet.mlappinstall file to deploy to users

![delpoy](https://clarinet-app.github.io/Clarinet/images_wiki/appdesigner-deploy.png)