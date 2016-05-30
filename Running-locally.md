# Developer installation
## Windows
Run all installations / commands as administrator

### Prerequisites
- [node.js]
- Install node packet manager
```bash
> npm install npm -g
```
- [angular-cli], [gulp] and [typescript] globally
```sh
> npm install -g angular-cli
> npm install -g gulp
> npm install -g typescript
```
- [chocolatey]
- install git
```sh
> choco install git
```
- clone this repo using GitBash
```sh
> git clone https://github.com/jvanderbiest/lunch-catalog
```
- install npm packages from solution (workingdir = solutiondir)
```sh
> npm install
```

Install [VSCode] and open the cloned repo. Configure git in VSCode using
```sh
> git config --global user.name "your name"
> git config --global user.email youremail@address.com
```

Run the frontend
```sh
> ng serve
```

Run the backend
```sh
> gulp backend
```

   [node.js]: <https://nodejs.org/en/download/>
   [angular-cli]: <https://www.npmjs.com/package/angular-cli>
   [gulp]: <https://www.npmjs.com/package/gulp>
   [chocolatey]: <https://chocolatey.org/install>
   [VSCode]: <https://code.visualstudio.com/Download>
   [typescript]: <http://www.typescriptlang.org>

