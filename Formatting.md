*Anything that uses brackets, keep the open bracket on the same line as the operation.*  

**Functions**   

    function(tmp) {  
        //do something
    }  

**For Loops & While Loops**  

    while(tmp) {  
        for (var i = 0; i < 5; i++) {  
            //do something  
        }  
    }  

**Enumerations**

    var tempEnum = {  
        one: 1,  
        two: 2,  
        three: 3  
    };

*If a closing bracket is followed by anything other than another closing bracket, add a space between the closing bracket and what follows. Otherwise, don't use a space.*  

*For example:*  

    function(tmp) { 
        var count = 0;  
 
        while(tmp) {  
            for (var i = 0; i < 5; i++) {  
                count += i; 
            }  
        }  

        return count;  
    }  