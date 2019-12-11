1. Must Know:   
`array.forEach(function(currentValue, index, arr), thisValue) `    return undefined;           
Array.prototype.map(callback, [thisValue]): creates a new array with the results of calling a function for every array element.       
`array.map(function(currentValue, index, arr), thisValue) `        
Array.prototype.filter(callback, [thisValue]): The filter() method creates an array filled with all array elements that pass a test (provided as a function). The output array contains only those input elements for which callback returns true.             
`array.filter(function(currentValue, index, arr), thisValue)`       
reduce((acc, cur), initialValue); The reduce() method reduces the array to a single value.    
`array.reduce(function(total, currentValue, currentIndex, arr), initialValue)`       
1. 排序：
Sort numbers in an array in ascending order:       
`var points = [40, 100, 1, 5, 25, 10];`    
`points.sort(function(a, b){return b-a});`    
1. 是否存在 includes ：   
`var fruits = ["Banana", "Orange", "Apple", "Mango"];`
`var n = fruits.includes("Mango");`    
1. n*n matrix    
Array(n).fill().map(()=> Array(n));     
1. array.splice(index, howmany to be removed, item1 to add, ....., itemX to add); 
The splice() method returns an array with the deleted items: 
```
var fruits = ["Banana", "Orange", "Apple", "Mango"];
var removed = fruits.splice(2, 2, "Lemon", "Kiwi"); //removed = ["Banana", "Orange", "Lemon", "Kiwi"];
```