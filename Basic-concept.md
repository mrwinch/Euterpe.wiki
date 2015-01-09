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
```javascript  
<script src="Euterpe_Core.js"></script>  
<script>  
	function PageLoad(){  
		var Page=new Euterpe_Page(20);  
	}  
</script>    
    
```  
After this step you can add all the object you want to the page object and manage page as you want. As you described above, creation of the page should be the 
first step of your document so the script should be executed as soon as possible: my suggestion is to load at page loading  
```html  
<body onload="PageLoad()"> 
```  

##Event managing  
Euterpe objects can manage both system event (onload, onmouseover, onmouseout,...) and user defined events: first of all, you must understand difference between
user defined events and system events. System events are generated from DOM element during execution of the page: for example "onload" of an image element or
the "onmousemove" of a span area. User defined events are generated from Euterpe during loading of execution of them: for example, "Euterpe\_Resize" or "Euterpe\_Create"
are events generated when you change size of an object ("Euterpe\_Resize") or when you create it ("Euterpe_Create"). Euterpe system use some predefined event
during objects operation: you can take a look at them in [[Core events|Core events]] page.    
Both system and user events are managed inside objects with function EventMgr: this is a local function that shouldn't be directly invoked in your script. This 
function receive as input, data about the event and search in event managed list for the event happened: if found, connected function will be executed with parameter
passed to function EventMgr.  
After this explanation, we can speak about event managing: to manage an event you can use AddEventMgr or AddCustomEventMgr function: first for system events and second
function for user defined events. You can write something like this  
```javascript  
<script>
	function FunctionForSystemEvent(){
		...
	}
	function FunctionForUserDefinedEvent(){
		...
	}
	function PageLoad(){
		var Page=new Euterpe_Page(20);
		var Obj=new Euterpe_Panel(Page);
		Obj.AddEventMgr("mouseover",FunctionForSystemEvent);
		Obj.AddCustomEventMgr("Euterpe_Move",FunctionForUserDefinedEvent);	
	} 
</script>
```   
  
##Visual theme  
Euterpe has a built-in system for manage visual themes in your page: to understand this mechanism, you may need to read also page about [[Objects appearance|Objects appearance]].
Theme is managed by Euterpe_Page with function SetTheme and GetTheme: in particular, using SetTheme you will set the theme used for the actual page. This means
that all object will be rendered following theme name and theme type applied to the object: following appearance convention, class applied to the object is composed
by theme name, character underscore and theme type name. Let's make an example to understand this mechanism: suppose you have this
css file 
```css
...  
.Midori_Button_Simple{
	background-color:#141414;
	border-bottom: 1px solid #919191;
}
.Midori_Button_Enhanced{
	background-color: #dbdbdb;
	background-image: -ms-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -moz-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -o-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -webkit-gradient(radial, center bottom, 0, center bottom, 480, color-stop(0, #FFFFFF), color-stop(1, #CBCBCB));
	background-image: -webkit-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: radial-gradient(circle closest-corner at center bottom, #FFFFFF 0%, #CBCBCB 100%);
	border-bottom: 1px solid #919191;
}
.Julius_Button_Simple{
	background-color:#141414;
	border-bottom: 1px solid #262626;
}
.Julius_Button_Enhanced{
	background-color: #dbdbdb;
	background-image: -ms-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -moz-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -o-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: -webkit-gradient(radial, center bottom, 0, center bottom, 480, color-stop(0, #FFFFFF), color-stop(1, #CBCBCB));
	background-image: -webkit-radial-gradient(center bottom, circle closest-corner, #FFFFFF 0%, #CBCBCB 100%);
	background-image: radial-gradient(circle closest-corner at center bottom, #FFFFFF 0%, #CBCBCB 100%);
	border-bottom: 1px solid #262626;
}
...
```  
now consider javascript part  
```javascript  
<script>
	function Creation(){
		var Page=new Euterpe_Page(20);
		Page.SetTheme("Midori");
		var Btn=new Euterpe_Button(Page);
		Btn.Place(100,100,50,50);
		Btn.SetThemeType("Button_Simple");
		Btn=new Euterpe_Button(Page);
		Btn.Place(100,100,200,50);
		Btn.SetThemeType("Button_Enhanced");
	}
</script>
```  
With this piece of script, you will create two button with different appeareance: function will automatically apply the correct class (_Midori\_Button\_Simple_ for 
first button and _Midori\_Button\_Enhanced_ for the second one) so objects are rendered following css properties. Now suppose you want to change theme and use theme 
"Julius": very easy operation...
```javascript  
<script>
	...
		Page.SetTheme("Julius");
	...
</script>
```   
In this way all the class object will be change to the correct one: in particular, now button will be rendered with a different border color (from #919191 to #262626).