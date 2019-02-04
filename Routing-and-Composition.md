# Routing and Composition

## The Component Lifecycle
What does that component do when its triggered what makes it go away.
Life stages of a component are as follows:
* Mounting -> render
* Updating -> every time state or props change
* Stays in updating until it gets removed from the dom -> should a update return a false condition that removes the component from the dom
* Unmounting -> remove the component from the dom 

## Higher-Order Components 
"HOCs allow us to do abstract shared logic between components in a single overarching component"
Authorization would be a good implementation of HOC


## React Context
Global state for components. You can assign an objects state to be the same as the wrapper components state which is a way of giving global context to the the child component.  