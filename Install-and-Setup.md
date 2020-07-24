# Install

A few crucial components are needed to work on and launch the website. 

## Node Package Manager (npm)

The first component to install is the node package manager as well as Node.js. Node.js can be downloaded [here](https://nodejs.org/en/download/) and should be installed first. Once node is installed, verify that it is working by typing `node -v` into the command line. Npm should be included with the Node.js installation, and check with `npm -v`.

## Vue

Once npm has been installed, all future packages will be installed through npm using the `npm install` command, including vue. Install using `npm install vue` as well as `npm install -g @vue/cli`. You can verify this install using the command `vue ui` which should launch a page in the browser. If this works you can close the page and the server by typing `ctrl + c` beneath the "Ready on http://localhost..." output. Then type `y` to confirm the termination of the batch job.

# Setup 

Once all the necessary software have been installed, the repo can be cloned and worked on.

## Clone

The repo can be cloned either through the GitHub desktop app or the command line. Use the command `git clone https://github.com/CPP-SAE-Supermileage/CPP-SAE-Supermileage.git` or find the repo in desktop app under "Clone a repository". Once the repo has been cloned, open the folder in the command line (NOTE: this can be done by typing `cmd` into the address bar, shown below in red)

[[images/FileExplorer.png]]

## Npm Setup

In terminal set up the website by running `npm install`, this may take a while as it downloads the necessary packages into a node_modules folder. To start the dev server, run `npm run serve`, and open either of the links of printed out in console. They should be something like [http://localhost:8080/](http://localhost:8080/), though the ports at the end may be different. This link will display a live dev version of the website that updates as soon as the website's code is saved. 

If performing the changes on Chrome, the following two extensions may be useful. The first, [Vue devTools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en), will allow for advanced debugging of the website. The second [QR Code Extension](https://chrome.google.com/webstore/detail/the-qr-code-extension/oijdcdmnjjgnnhgljmhkjlablaejfeeb) will generate a QR code to view the website on a mobile device (NOTE: This only works if you use the network app, hosted on something like [http://192.168.0.109:8080/](http://192.168.0.109:8080/)).