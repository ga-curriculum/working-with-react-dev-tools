# Working with React DevTools

[Browser development tools](https://git.generalassemb.ly/modular-curriculum-all-courses/working-with-dev-tools/blob/main/README.md) are an excellent way to debug HTML, CSS, and JavaScript code. 

The default browser tools **can** display the HTML markup rendered by React, but crucially they will not give you insight into React specifics like component hierarchy, props, or state. 

Fortunately, React has its own suite of Developer Tools can be used to inspect React components, edit props and state, and generally debug with greater visibility. 

## Installing React DevTools

React Developer Tools 

- [Chrome Browser Extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)
- [Firefox Browser Extension](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
- [Edge Browser Extension](https://microsoftedge.microsoft.com/addons/detail/react-developer-tools/gpphkfbcpidddadnkolkpfckpihlkkil)
- [Safari and other Browsers](https://react.dev/learn/react-developer-tools#safari-and-other-browsers)


Note: This guide will work with Google Chrome's DevTools. 

## Accessing DevTools

Right-click anywhere on a React webpage: Choose "Inspect" from the menu that pops up to open the DevTools panel. You should see two additional tabs - Components and Profiler. 

<img src="./assets/originals/dropdown.png" alt="react devtools dropdown">

### Components

The components tab displays a tree view of the components in your application. 

When you select a component, you'll be able to see the hooks and props in each component.

You can also edit props and state, which will be reflected in real-time in the UI. 



### Profiler

The Profiler tab allows you to analyze the runtime performance of your applications and identify costly re-renders or performance bottlenecks. From there, you can import and export recorded performance sections and see how long a component renders or why it re-renders.


## Using React Dev Tools

The following

[tktk rewrite]
- Check what props a component is receiving
- Change prop values to check variants of components
- Check which components re-render when stuff happens
- Visualize and explore the rendered component tree 