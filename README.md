ecmarkup
========

> **This is a fork, kept as a reference implementation.** It added site
> widgets (version bar, version compare, engine implementation links) and two
> `menu.js` performance changes (search on a Web Worker, cheaper ToC scroll
> tracking) directly to ecmarkup. That work now lives in
> [yebis0942/ecma262-site-tools](https://github.com/yebis0942/ecma262-site-tools),
> which wraps the unmodified npm `ecmarkup` instead of forking it and is what
> builds <https://yebis0942.github.io/ecma262-plus/>. This fork is not
> published to npm, is not kept in sync with upstream, and has known defects
> that are fixed only in site-tools. Use
> [tc39/ecmarkup](https://github.com/tc39/ecmarkup) for ecmarkup itself.

A web component-based source format for ECMAScript and related specifications. See [the project page](https://tc39.es/ecmarkup/) for details.


### Installing & Using

Requires node 8 or above.

```
npm install ecmarkup
ecmarkup in.html out.html
```

### Formatter

There is also an auto-formatter:

```
emu-format --write spec.html
```

See its `--help` for more details.
