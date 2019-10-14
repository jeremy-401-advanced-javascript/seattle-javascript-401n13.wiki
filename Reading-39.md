Below is a code snippet of the index file, demonstrating how to combine reducers in redux in a react application.

`import { combineReducers } from 'redux'
import todos from './todos'
import counter from './counter'

export default combineReducers({
  todos,
  counter
})
`