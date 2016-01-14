## Object creation
1. Factory Pattern
`function createPerson(name, age){
	var o = Object();
	o.name = name;
	o.age = age;
	o.sayName = function(){
		alert(this.name);
	}
	return o;
}` 
## Inheritance