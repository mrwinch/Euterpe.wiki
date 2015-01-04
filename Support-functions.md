Euterpe requires some support functions to generates itself: here you will find a description of this functions.

##PixelTxtToNumber
This function convert a string with a value number in an integer value: for example string like "18" or "18px" are converted in an integer value 18.
    
     function PixelTxtToNumber(Value)
Value: the string to convert  
Return: the integer value  

##ParsePageParam  
This function split params passed to an HTML page into parameter and its value: returned value is a parametric array where any element is composed by a "Param" and "Value".  

      function ParsePageParam(Src)   
Src: is the link or the page you want to split  
Return: an array as described above  
<b>Example</b>  

    function ParsePageParam("https://www.google.it/webhp?client=ms-opera-mobile&gws_rd=cr,ssl&ei=Ru-oVNiB")
Return value: 


