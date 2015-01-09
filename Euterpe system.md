###System description
Euterpe is a javascript framework: goals of Euterpe are an easy learning of the system and easy implementation of new system capabilities.
To obtain these purposes, Euterpe is developed as objects inherited from a basic object (Euterpe\_Core\_Obj): this is a "prototype" object. This means you'll never directly use in your web page but all the Euterpe object you will use or create are descendants of this.  
Creation of an Euterpe object cause the creation of an element node in document DOM: during object life, the connection between Euterpe object and DOM element is always maintained. 
All objects work together sharing messages and information using predefined events