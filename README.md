# ![React DevTools](./assets/hero.png)

[Browser development tools](https://git.generalassemb.ly/modular-curriculum-all-courses/working-with-dev-tools/blob/main/README.md) are an excellent way to debug HTML, CSS, and JavaScript code. 

The default browser tools **can** display the HTML markup rendered by React, but crucially they will not give you insight into React specifics like component hierarchy, props, or state. 

<img src="./assets/originals/rendered-html.png" alt="rendered HTML" >
A React app, viewed through the regular Chrome Developer Tools.

Fortunately, React has its own suite of Developer Tools which can be used to inspect React components, edit props and state, and generally debug with greater visibility. 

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

<img src="./assets/originals/component-hierarchy.png" alt="component hierarchy">

When you select a component, you'll also be able to see the hooks and props in each component.

<img src="./assets/originals/props-hooks.png" alt="props and hooks">

When examining a component, you can click on the eye icon in the top right to quickly view the matching rendered DOM element: 

[tktk Hunter add highlight border for icon]
<img src="./assets/originals/matching-dom.png" alt="matching dom icon">

For additional information, you can also log the component data to the console by clicking the bug icon: 

[tktk Hunter add highlight border for icon]
<img src="./assets/originals/bug-icon.png" alt="bug icon">

Select the console tab to view the component data: 

[tktk Hunter add highlight border for icon]
<img src="./assets/originals/bug-console.png" alt="logged component data">

Finally, you can easily view the source code for the component by selecting the bracket icon: 

<img src="./assets/originals/bracket-icon.png" alt="bracket icon">


### Profiler

The Profiler tab helps you analyze the runtime performance of your applications as well as find and identify performance issues in your App. 

You can learn more about how to profile components [here](https://legacy.reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html)


## Using React Dev Tools

When debugging React, both props and state often serve as clues (the React docs call them breadcrumbs) that help us trace the source of a problem. 

From the [React Documentation](https://legacy.reactjs.org/docs/design-principles.html#developer-experience) outlining the teams design principles, they have this to say about how the DevTools were designed: 

> "If you see something wrong on the screen, you can open React DevTools, find the component responsible for rendering, and then see if the props and state are correct. If they are, you know that the problem is in the component’s `render()` function, or some function that is called by `render()`. The problem is isolated.
>
> If the state is wrong, you know that the problem is caused by one of the `setState()` calls in this file. This, too, is relatively simple to locate and fix because usually there are only a few `setState()` calls in a single file.
>
> If the props are wrong, you can traverse the tree up in the inspector, looking for the component that first “poisoned the well” by passing bad props down.
>
> This ability to trace any UI to the data that produced it in the form of current props and state is very important to React. It is an explicit design goal that state is not “trapped” in closures and combinators, and is available to React directly."

As you build and debug React apps, you'll most frequently turn to the React Dev Tools to preform the following actions: 

- Check what props a component is receiving.
- Check which components re-render when changes happen.
- Visualize and explore the rendered component tree.