nodestack is a full-stack framework for JavaScript developers, allowing you to create high-performance, high-quality programs with minimal code, all with the goal of improving development efficiency.

It is mainly built using node, hapi.js, react, and mongodb, and esbuild is used as a compilation tool.

**advantages:**
1. No configuration required
2. Simple, compact, safe, fast, Ready out of the box
3. Supports automatic code updates. No need to restart the server with tools such as (nodemon) every time you modify the code.
4. Compilation speed is increased by 20-30 times using esbuild.
5. Powerful routing function.
6. Supports ES5\ES6+ at the same time

**not support：**
1. Does not support TypeScript. You can use Joi in javascript for type verification.
2. Does not support HRM hot update. Nodestack uses liveReload for page reload.