# React Forms

**Forms**
* basic medium for users to interact with your app
* logging in the user, searching and filtering the product list, booking a product, and building a cart, etc
* form’s structure is similar to those of the usual HTML forms
* each input element gets a component of its own
* Called dumb components
* using a callback function to handle form events and then using the container’s state to store the form data
* callback function is triggered on events
* Another technique  uncontrolled components
* input form data is stored inside the DOM and not within the component
* maintain their own state, which they update when the input values change
* query the DOM for the value of an input field using a ref