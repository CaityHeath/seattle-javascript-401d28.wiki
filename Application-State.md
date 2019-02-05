## Redux Simplified
Bank withdraw example. 
What is the intention or action? -Money withdraw
When you know you can make your action request known. -Ask the banker for a cash withdraw.
The cashier performs the action of getting money from the vault - The cashier is to the bank as the reducer is to redux
You get your money from the vault - the vault is the** Redux store**

The only way to change the state is to dispatch an action to the reducer. 


Principles of Redux<br>
**The store keeps state intact in one place!**<br>
**State is read-only**<br>
**"To specify how the state tree is transformed by action, you write pure reducers"**

Big React players => store, reducer and an action
