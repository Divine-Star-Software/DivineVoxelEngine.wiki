## Starting With The Repo
The easiest way to get started is to download the repo and check out the Election folder. There you will find all the examples and a working app you can play around with. 

Since the repo does not include the node modules just make sure to do this:
```console
cd tests/electron
npm i -D
npm run start
```

This will just install the needed dependencies. 

## Starting Your Own Project

Divine Voxel Engine has only two dependencies.
They are:
- Babylon.Js
- TypeScript (You can use it in normal JS but I recommended using it.)

This project was built mostly using the Election API to produce a desktop application. Though it can be used for a browser game you will need to set the correct response headers in order to use Shared Array Buffers.

Please see this MDN doc on Shared Array Buffers to learn more: [MDN : SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)

So, all you need to do is copy the `dist` folder from the repo and add it to your project. If you are using TypeScript and VS Code you will have access to auto-complete and helpful comments. 





