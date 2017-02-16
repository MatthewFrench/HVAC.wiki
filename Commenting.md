**Classes**  
At the beginning of each class, there should be a multi-line comment block describing what the overall class is for:  

    /**  
    * This class...  
    */  

**Methods & Constructors**  
Methods and constructors should be commented like the following:

    /**  
    * Description of what the method does  
    *
    * @param name: Description of the parameter (If there are any)  
    * @return value: Description of the return value (If there is one)  
    */  
    function(tmp) {  
        // Some Code  
    }  

**Inside Method Operations**  
Operations within a method should be commented like the following:  

    function(tmp) {  
        //Describe what is going on below  
        for (var i = 0; i < 5; i++) {  
            tmp += i;  
        }  
    } 

**Initializing Variables & Enumerations**  
Variables should be commented like the following:  

    var temp = null; //Variable description  

Enumerations should be commented like the following:  

    //Enumeration Description    
    var tempEnum = {  
        one: 1,  
        two: 2,  
        three: 3  
    };  