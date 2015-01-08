#Basic concepts
##Euterpe system
Euterpe is a javascript framework: goals of Euterpe are an easy learning of the system and easy implementation of new system capabilities.
To obtain these purposes, Euterpe is developed as objects inherited from a basic object (Euterpe\_Core\_Obj): this "prototype" object. This means you'll never
directly use in your web page but all the Euterpe object you will use or create are descendants of this.  
Creation of an Euterpe object cause the creation of an element node in document DOM: during object life, the connection between Euterpe object and DOM element
is always maintained. 
  
##Working with Euterpe
Of course, first step is add alla js file used by objects showed: script Euterpe\_Core.js must be always included because it contains Euterpe core system.  
Next step, is create an Euterpe\_Page object: you <b>have to do</b> this because all other Euterpe objects require a page to be showed or an ancestor placed 
in an Euterpe\_Page. This operation can be easily done using operator new in a function  
```  
<script src="Euterpe_Core.js"></script>  
<script>  
	function PageLoad(){  
		var Page=new Euterpe_Page(20);  
	}  
</script>    
    
```  
After this step you can add all the object you want to the page object and manage page as you want. As you described above, creation of the page should be the 
first step of your document so the script should be executed as soon as possible: my suggestion is to load at page loading  
```  
<body onload="PageLoad()"> 
```  

##Event managing  
Euterpe objects can manage both system event (onload, onmouseover, onmouseout,...)