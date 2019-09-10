## NPM
### Def
- npm typescript: compiler convert ts to js
- npm ts-node: compiler convert ts to js and run it in node
- npm parcel-bundler: convert all reference of ts in html to js and run it in localhost:1234
### Command
```
npm i -g typescript ts-node
npm i -g parcel-bundler
```

## Parcel
```
parcel /directory/to/html/file
Ex.
parcel index.html
```
## Typescripe Declaration/Definition file

- Using typescript is about making sure everything in your code type-detected (variables, function arguments, function return,...)
- With third-party code or modules, typescript also want them type-detected. So Declaration file (or definition file).
- Declaration files are used to declare type of all thing inside a module
- Declaration files have extension of `.d.ts` 
- Declaration is made by author of module or other devs in community. So sometimes a modules install with corresponding Declaration files, sometimes not. If not we have to install it manually.
- Usually way is to access https://www.npmjs.com/ and search for `@types/library_name`
![ts-def-file](https://raw.githubusercontent.com/wiki/trungtm-bitvn/reactlearning/images/ts-def-file.png)