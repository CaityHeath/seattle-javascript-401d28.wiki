# Props and State

## State

React components often have state and use it to render UI based on state. React relies on `setState` method to set the state of a component. It is the only legit way to update state after the initial state declaration. React uses what is called reconciliation as a process of updating the dom by making changes to the componenet based on the change in state. When `setState` is called: 

"React creates a new tree containing the reactive elements in the component (along with the updated state). This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree. React knows which changes to implement and will only update the parts of the DOM where necessary. This is why React is fast. "

*** The most important bit to remember is that you would never mutate state directly, instead always rely on `setState()`

Things to keep in mind per CSS tricks:
* Update to a component state should be done using `setState()`
* You can pass an object or a function to setState()
* Pass a function when you can to update state multiple times
* Do not depend on this.state immediately after calling `setState()` and make use of the updater function instead. 

Reference: https://css-tricks.com/understanding-react-setstate/

