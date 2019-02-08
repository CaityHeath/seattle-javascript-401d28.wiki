# Dymanic Forms 

Forms are the most common way for a user to ask for information over the internet. 

#### Controlled Components
The forms structure isn't unlike that of the usual HTML forms. The difference is that each input has its own component. The input components are called dumb components. And they are inside of a container component that handles the state of the input. Call back functions are triggered on events. ie submit and changing form values.

#### Uncontrolled Components
Components are responsible for storing and updating their state. They are more straight forward.


### Structuring a Form 
Create a form container it contains all of the things that you would want to retrieve from a form in state. The form component has event handlers for form events. Each input then has its own component