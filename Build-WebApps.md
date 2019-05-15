Since version 3, RNA is able to accept a HTML file as build input, collecting all referenced assets, building scripts and CSS, generating a webmanifest and all required icons.

```sh
$ rna build src/index.html --output public/index.html
```

In a [WebApp project](./Setup-a-WebApp), RNA can automatically detect the file to build using the `lib` field in the package.json, and it will generate outputs to the `directories.public` path.

## Links

Collect all `<link href="...">` and

* if the referenced file is a style, it will perform a [CSS build](./Build-css-modules). Examples:
  * `<link rel="stylesheet" href="index.scss">`
  * `<link href="index.css">`
  * `<link rel="preload" href="index.scss" as="style">`
* if the referenced file is a script, it will perform a [JS build](./Build-js-modules). Examples:
  * `<link rel="preload" href="index.js" as="script">`
* if the referenced file is a generic asset, it will be copy along the HTML distribution path.

## Styles

## Scripts

## Sources

## Webmanifest

## Icons

## Service Worker