I really enjoyed learning how async await works at a higher level.
I learned that Javascript is a single treaded programming language, in more simpler terms Javascript can only handle one execution at a time. Therefore, the Javascript run-time will read the commands from the top of your js file and pop them on to the stack to be executed. This is done synchronously which has it limitations. Meaning blocking can happen when trying run time intensive code. The run-time cannot continue to execute the rest of the of the js file when it waiting for a previous execution to run. Async await helps with preventing blocking in your stack by allowing code that are time intensive to run in the background through an asynchronous callback, while the Javascript run-time continues to execute the rest of the js file in the forefront.

Below is a copy of code for my understanding.

Code snippet from MDN website: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function 



function resolveAfter2Seconds() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('resolved');
    }, 2000);
  });
}

async function asyncCall() {
  console.log('calling');
  var result = await resolveAfter2Seconds();
  console.log(result);
  // expected output: 'resolved'
}

asyncCall();