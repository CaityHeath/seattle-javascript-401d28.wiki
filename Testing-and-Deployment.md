# Testing and Deployment

### Shallow Rendering API 
Useful as it allows you to test a component as a unit. Shallow calls methods such as componentDidMount and componentDidUpdate. 

To see a list of methods available to the shallow wrapper reference this API: https://airbnb.io/enzyme/docs/api/shallow.html

### Mount
In order to test the rendering of DOM elements means that you must run the tests in an environment that simulates the browser. A mount depends on the jsdom library and is a headless browser implemented in javascript. 
These elements are fully rendered which brings them up to a global scoping. It may be necessary to use `.unmount()` as cleanup to ensure that tests don't affect each other. 

### Snapshot 
A type of testing that is useful for checking whether or not a UI has changed unexpectedly. The snapshot tests literally takes a snap shot of a component, writes it to a file and compares code against the reference it created.
Run this command to update a snapshot `jest --updateSnapshot`
