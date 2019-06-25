I read Chapther 20 of the Eloquent_ JavaScript.pdf. One interesting thing that was discussed in this article was delineation of powers amongst files. I found this interesting because before now we where running all the operations on one file. Now, with this new approach we can parse out operations in separate files.

For an example below main.js, which is the place where all the heavy lifting is done is pulling in reverse.js file to run a reserving operation on strings... see code below:

const {reverse} = require("./reverse");
// Index 2 holds the first actual command line argument
let argument = process.argv[2];
console.log(reverse(argument));

The file reverse.js defines a library for reversing strings, which can be used
both by this command line tool and by other scripts that need direct access to
a string-reversing function.

exports.reverse = function(string) {
return Array.from(string).reverse().join("");
};

Remember that adding properties to exports adds them to the interface of
the module. Since Node.js treats files as CommonJS modules, main.js can take
the exported reverse function from reverse.js.
We can now call our tool like this:
$ node main.js JavaScript
tpircSavaJ