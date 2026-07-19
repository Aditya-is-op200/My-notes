# What is NodeJS and how it works?

JavaScript is a browser language, which is executed inside the browser. We cannot execute it outside the browser. It can only be executed inside a browser via a **JavaScript engine**, which is present inside the browser and is used to execute JavaScript code.

So, executing JavaScript outside the browser **WAS NOT** possible.

For every browser, they have their own engine. For example:

- Chrome has the **V8 Engine**
    
- Firefox uses **SpiderMonkey**
    
- Safari uses **Apple JavaScript Engine (JavaScriptCore)**
    

So basically, they have their own JavaScript engines, and that is the reason they behave slightly differently on each browser.

The most popular one is the **V8 Engine**.

**Ryan Dahl** embedded **C++** with the **V8 Engine** as it was open source and made **NodeJS**.

## NodeJS uses

1. You can run JavaScript outside of the browser.
    
2. JavaScript can talk to the native machine because of C++.
    
3. You can create web servers in the JavaScript language.
    
4. Tasks like file handling can now be done by NodeJS as it can be be done in C++.
    

> ==**NodeJS is a runtime environment for JavaScript.**==

Meaning, an environment where you can execute JavaScript.

Demo by Bhaiya ->

If you run it directly in the Command Prompt, it won't work.

But if you run `node` first, the **Node Interactive Terminal (REPL)** opens. Then, if you run the same JavaScript code, it will execute successfully.

Try it with:

```js
console.log(2 + 8)
```

Earlier, it gives an error, but after entering the Node interactive terminal, it runs successfully.

