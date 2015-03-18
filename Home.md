# Canvas

This is a draft of some ideas about Canvas. The name itself is a working title, it might change.

Canvas is a UI platform for the web. Its aim is to give the Julia user complete mastery over the Web UI without the need for any boiler plate, even HTML/CSS or JavaScript. It comes with a reactive web server that takes care of communication implicitly over a websocket connection. It can also hot-load code as you edit it. You will be surprised by what you can build with Canvas in minutes.

## Overview

Canvas does one job, and one job well: it provides a pleasant abstraction over the Web platform.

- **Functional**:
UIs are represented as immutable values. A unit of UI is called a `Tile` in Canvas, canvas comes with a library of functions to declaratively create, add features to, and combine Tiles with layouts.
- **Reactive**: Canvas has a web server can serve a UI which is a time-varying object (called a Signal, see Reactive.Signal). It uses a Julia port of the Signal library from Elm (called Reactive) for this.
- **Uses Virtual DOM**:
A Virtual DOM is a mock representation of the actual DOM: a big mutable data structure that browsers use to maintain the state of a page and to orchestrate events. The [Patchwork](https://github.com/shashi/Patchwork) package is used for this. In Canvas, values of the abstract type `Tile` can be rendered into a Virtual DOM representation on the server side, this Virtual DOM is then sent to the browser where it gets actually converted into real DOM of the browser. Any updates to the Inputs to the UI will trigger a series of events that result in a new server-side Virtual DOM object to be created. This new object is then compared with the previous one to calculate a sequence of patches that are needed to update the UI. These patches are sent over to the browser where it gets applied on the actual DOM.
- **Built with Web Components** - Web Components specification allows us to use custom-made HTML elements in through our Virtual DOM. This is the secret to the power of Canvas's library is Polymer.
- **Sets up communication implicitly**: There is a two way connection between the web browser and the server via a web socket. The server sends patches to the UI as it updates, while widgets on the page update signals on the server side that have been subscribed to.
- ** A rich library** of functions and types to create complex UIs from smaller parts.