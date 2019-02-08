# Dymanic Forms 

Forms are the most common way for a user to ask for information over the internet. 

#### Controlled Components
The forms structure isn't unlike that of the usual HTML forms. The difference is that each input has its own component. The input components are called dumb components. And they are inside of a container component that handles the state of the input. Call back functions are triggered on events. ie submit and changing form values.

#### Uncontrolled Components
Components are responsible for storing and updating their state. They are more straight forward.

#### Modern Web Form Design 
Lecture by Luke Wroblewski

#### Types of forms and what consumers like 
* Inline multi-step (accordion forms)
    * Fastest checkout experience for users.
    * Didn't enhance overall UX but didn't negatively impact experience either...which is remarkable for a new model that users aren't familiar with. The impact is usually negative to a new pattern. 
--- 

Dynamic inline forms allow you to make things faster
Multi-section things can all go on one page without risking adverse UX

---
### Keep in mind 
* Any questions asked on a form require the customer to 
- think about it
- formulate a response
- input their answer

SO be intentional about every question asked on a form
* Does it need to BE THERE? -> can it be asked later
* Can it be inferred?
---

### Other thoughts
* People want to click on pictures so be careful with how you use icons. 
* Lots of red text is a usability problem!

### Structuring a Form with Redux
Create a form container it contains all of the things that you would want to retrieve from a form in state. The form component has event handlers for form events. Each input then has its own component

#### Resources 
[Modern Web Form Design](https://channel9.msdn.com/Events/MIX/MIX10/EX03) <br>
[Redux Forms](https://redux-form.com/8.1.0/)


#### Lecture Notes
[click here](https://www.evernote.com/shard/s633/client/snv?noteGuid=5d06353c-ba05-46b4-870b-dae1e24dcdeb&noteKey=6ef1dde0d7d94c24&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs633%2Fsh%2F5d06353c-ba05-46b4-870b-dae1e24dcdeb%2F6ef1dde0d7d94c24&title=Redux)