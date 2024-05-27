## About the source codes

### Runtime agnostic

With some exception, most source codes in `./src/` are runtime agnostic. Meaning it can be run on Deno as well. This makes it convenient to directly test codes by using `deno run` or `deno test`.

- `main.ts` needs to access the web page DOM. It detects if `document` is available, otherwise it will do nothing.
- `settings.ts` will access DOM and local storage unless you don't use methods marked as browser-only.

If adding `Deno.test`, please use `if (typeof Deno !== "undefined")` so the code can be run on browser. Also use [dynamic import `import(...)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) instead of static import to avoid being included in the bundle.

### UCSUR included

Some parts of the code make use of sitelen pona UCSUR characters. To display properly, install an UCSUR font and change the font settings on your editor. [UCSUR Installation guides](https://github.com/neroist/sitelen-pona-ucsur-guide/).

Oftentimes, you don't need to be able to type UCSUR in the source codes. We reduce UCSUR used in code and prefer to use latin letters instead.

Also, take note that UCSUR characters are two characters wide in JavaScript string. Be careful with string and regex manipulation. If you're using regex, use the [`u` flag](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode).

## About the branches

ilo Token has two main branches: "master" and "release". "master" is for development and "release" is for public releases.
