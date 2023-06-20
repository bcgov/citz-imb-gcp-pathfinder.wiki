# Frontend Framework Solution

* Status: proposed
* Deciders: Jayna Bettesworth
* Date: 2023-06-20

## Context and Problem Statement

The GCP Pathfinder application needs a front end framework for users to interact with the service. We need to choose the best framework to use in this context that best fits the use case.  

## Considered Options

* React
* Angular
* Vue


## Decision Outcome

Chosen option: ***React***, because it offers reusable components and is consistent and seamless. It is the best option for this project since it contains reusable components, open-source library and a variety of tools, and is good for smaller applications like this one. There is an extensive developer community that is available to ask questions too and troubleshoot problems. 

## Pros and Cons of the Options 

### React

React is a JavaScript based development library. It is a very popular front end development tool that can be used for building UI components as well as web, mobile, and desktop applications. 

#### Pros
- Build reusable components in more than one UI instance
- Easy to learn and use
- Can create dynamic web apps easier
- Virtual DOM improves performance by computing minimal operation when re-rendering the UI
- Built in dev tools in chrome that works with react applications that make testing easier
- Large community of developers to network with and solve problems by asking questions


#### Cons
- Because of the fast pace development, everything changes fast, in which changes may be hard to adopt.
- Poor official documentation is available.
- JSX can be hard to comprehend. 
- Based on 3rd party libraries so you need to download and keep 3rd party libraries up to date



### Angular

Angular is a TypeScript open-source web application framework. It is best for single page applications and offers fast and responsiveness and maintainability.

#### Pros
- Single Page applications meaning new pages can be reloaded without requesting the server. 
- Has state, reactivity, routing, and services baked into the application
- Automatic code splitting to users only load code required to render requested view
- Complexity is suited for large and complex system. 
- Actively maintained and developed by google and has large community
- Dependency injection framework built in to increase efficiency and modularization


#### Cons
- Steep learning curve to understand the application
- Complex and verbose ecosystem, so not suited for small apps
- Limited Search engine optimization capabilities

### Vue

Vue is an open source frontend JavaScript framework that is used for UI and single page applications. 

#### Pros
- Extensive and detailed documentation
- Simple and easy to use with a small learning curve
- Lightweight due to it's small size and has fast performance
- Simple to integrate components into existing applications. 
- Very flexible and offers freedom of choices

#### Cons 
- There is not a very big developer community. The dev community is primarily based in china so there can be a language barrier between developers
- Flexibility can lead to code inconsistency
- Not very many components and plugins available 


## Links

* [React](https://react.dev/)
* [Angular](https://angular.io/)
* [Vue](https://vuejs.org/)