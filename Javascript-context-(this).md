The default window object  is the context of this.

Root level console.log(this === window);
 
The above console log will evaluate to true

The this context reference the object that it sits on.

var obj = {
	foo: function () {
		console.log(this);
		console.log(this === window); will evaluate to false
		console.log(this === obj);  will know evaluate to true
	}
}

obj.foo(); 

The above code context will be the object it sits in which is the obj.

There are three methods that can change context, those are: call, apply, and bind

obj.foo.call(window); will change context to the window

Apply and Call are the similar but apply only takes two arguments 
