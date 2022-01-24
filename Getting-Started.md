Divine Voxel Engine has only two dependencies.
They are:
- Babylon.Js
- TypeScript

To start a new project with Divine Voxel Engine download the repo and copy the out folder to a new folder. 
Run:
```console
npm init
npm i --save-dev typescript babylonjs
``` 

Create a new folder for your TypeScript code and cd into it. 

Then run:
```
tsc --init
```

This will create a default config file for TypeScript. Set up the config file to output to the desired directory. 


From there you can serve it through an Electron app or some other way to test on the browser. You can check out the repo itself for the development setup. 

In the future I will work to provide the package on NPM.


