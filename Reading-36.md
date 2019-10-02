Creating a Redux Store
If the <App /> won’t manage it’s state, then we have to create a Redux Store to manage our application state.

For a Bank Vault, a couple mechanical engineers were probably hired to create a secure money-keeping facility.

To create a manageable state-keeping facility for our application, we don’t need mechanical engineers. We’ll do so programmatically using some of the APIs Redux avails to us.

Here’s what the code to create a Redux store looks like:

`import { createStore } from "redux"; //an import from the redux library
const store = createStore();  // an incomplete solution - for now.`


First we import the createStore factory function from Redux. Then we invoke the function, createStore() to create the store.

Now, the createStore function takes in a few arguments. The first is a reducer.

So, a more complete store creation would be represented like this: createStore(reducer)

Now, let me explain why we’ve got a reducer in there.

The Store and Reducer Relationship