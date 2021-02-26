Installing your own version can be useful if you work on a super-secret project, not accessible from the web, or if you need to run a lot of tests per day.

## Method 1: Manual installation

_Recommended if you want to create your own server, or if you want to run YLT on your computer (can be useful for testing a page on localhost). Please note that this installation can be a bit difficult because of some dependencies, especially on Windows._

#### Requirements

- You need these 2 tools: [Git](http://git-scm.com/downloads) and [NodeJS](http://nodejs.org/download/) (the best node version for YLT seems to be v6.14, higher versions seem to fail on Linux).
- Now make sure you have the requirements listed here: https://github.com/nodejs/node-gyp#installation
- On Debian, you also need libjpeg and fontconfig: `sudo apt-get install libjpeg-dev libfontconfig`.
- On CentOS/RHEL, you also need libjpeg-turbo and fontconfig: `sudo yum install libjpeg-turbo-devel fontconfig`

#### Install steps

1) Clone this repository somewhere on your computer:
```shell
git clone https://github.com/YellowLabTools/YellowLabTools.git
```

2) Get inside the newly created folder and install the dependencies:
```shell
cd YellowLabTools
npm install
```
If `npm install` fails, try these two commands `npm install -g node-gyp` then `npm config set unsafe-perm true` and retry `npm install` after.

If it still fails (mostly on MacOS), downgrade your NodeJS version to 4, delete the `/node_modules/` directory and retry `npm install` again.

3) Launch the server
```shell
node bin/server.js
```

3bis) If you want a minified version of YLT, you can build with grunt and use the production flag
```shell
npm install -g grunt-cli
grunt build
NODE_ENV=production node bin/server.js
```

4) Open your browser to [http://localhost:8383](http://localhost:8383). The default port 8383 can be changed in `server_config/settings.json`. For advanced users, the `baseUrl` can be changed too, if you plan to access your server on a path that's not the root path (`/`).


## Method 2: In a virtual machine with Docker

[@jguyomard](https://github.com/jguyomard) maintains [a Docker image for YellowLabTools](https://github.com/jguyomard/docker-yellowlabtools). Many thanks!


## Method 3: In a virtual machine with Vagrant

You need VirtualBox & Vagrant.

1) Clone this repository somewhere on your computer:
```shell
git clone https://github.com/gmetais/YellowLabTools.git
```

2) Get inside the newly created folder and build the virtual machine:
```shell
cd YellowLabTools
vagrant up
```

3) Open your browser to [http://10.10.10.10](http://10.10.10.10) and have fun.

## Debugging

See the page [How do I debug Yellow Lab Tools?](https://github.com/YellowLabTools/YellowLabTools/wiki/How-do-I-debug-YellowLabTools%3F)  