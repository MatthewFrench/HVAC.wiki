**Methods & Constructors**  
Methods and constructors should be commented like the following:

    /*  
    Description of what the method does  

    @param name: Description of the parameter (If there are any)  
    @return value: Description of the return value (If there is one)  
    */  
    function(tmp) {  
        // Some Code  
    }  

**Inside Methods Commentary**  
Commenting on operations within a method should be like the following:  

    function(tmp) {  
        //Describe what is going on below  
        for (var i = 0; i < 5; i++) {  
            tmp += i;  
        }  
    } 