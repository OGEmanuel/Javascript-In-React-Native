# How JavaScript Works in React Native

React Native lets developers build mobile apps using JavaScript while still rendering real native components on iOS and Android. To understand how this works, it helps to look at three key ideas: the JavaScript engine, how JavaScript is prepared for execution, and how JavaScript communicates with native code.

## JavaScript engines in React Native

Unlike web apps that run JavaScript inside a browser, React Native apps include their own JavaScript engine. This engine is embedded directly in the mobile app and is responsible for running all JavaScript code.

There are two main engines used in React Native:

* **Hermes** – A lightweight engine optimized specifically for React Native. It improves app startup time and performance.
* **JavaScriptCore (JSC)** – An older engine commonly used on iOS when Hermes is not enabled.

React Native also uses multiple threads to keep apps responsive. The most important ones are:

* The JavaScript thread, where your app logic runs
* The UI/native thread, where native views are rendered

Separating these threads helps prevent the interface from freezing while JavaScript is running.

## How JavaScript is prepared and executed

JavaScript is often described as an interpreted language, while native languages like Swift and Kotlin are compiled. In React Native, JavaScript goes through a preparation step before it runs on a device.

During development and build time:

* The Metro bundler collects and bundles your JavaScript files
* Tools like Babel transform modern JavaScript into compatible code

At runtime, the JavaScript engine (Hermes or JSC) executes the bundled code, often converting it into optimized bytecode internally. This process allows JavaScript to run efficiently inside a native mobile app.

## The old Bridge architecture

Originally, React Native used a system called the Bridge to let JavaScript talk to native code.

The Bridge acts as a middleman between the JavaScript and native worlds. When JavaScript needs to update the UI or access a device feature, it sends a message across the Bridge. This message is serialized (converted into a simple data format), sent to the native side, executed there, and the result is sent back.

This communication is asynchronous and happens in a continuous back-and-forth loop. While this design works well, it can introduce latency if many large messages are sent frequently. Serialization and deserialization also add performance overhead, especially for animations or complex interactions.

## The new JSI architecture

To improve performance, React Native introduced a new system called the JavaScript Interface (JSI).

JSI replaces the traditional Bridge with a more direct connection between JavaScript and native code. Instead of sending serialized messages, JavaScript can call native functions through C++ bindings. This allows for faster communication and, in some cases, synchronous calls.

The result is:

* Better performance and responsiveness
* Reduced communication overhead
* More powerful integration with native modules

JSI is part of React Native's modern architecture and plays a major role in making apps feel smooth and native.

## Why React Native feels native

Even though developers write their logic in JavaScript, React Native ultimately renders real native UI components, not web views. JavaScript acts as the controller that tells the native platform what to display and how to behave.

By combining a fast JavaScript engine, efficient communication with native code, and true native rendering, React Native delivers apps that look and perform like traditional native applications—while still allowing developers to work primarily in JavaScript.

Understanding these core concepts helps explain how React Native bridges the gap between JavaScript and native mobile development, giving developers both flexibility and performance in a single framework.
