## Object creation
**1 Factory Pattern**  

	function createPerson(name, age){
		var o = Object(); //create an object
		o.name = name;
		o.age = age;
		o.sayName = function(){
			alert(this.name);
		}
		return o;
	}
	var person1 = createPerson("Mike", 20);
	var person2 = createPerson("Lily", 13);

Create similar objects, but their "class" can not be recognized by `instanceof`    
**2 Constructor Pattern**  

	function Person(name, age){
		this.name = name;
		this.age = age;
		this.sayName = function(){
			alert(this.name);
		}
	}

	var person1 = new Person("Mike", 20);
	var person2 = new Person("Lily", 13);

The operator `new` do following things:
* create an object 
* set _scope_ of the _constructor function_ to  the new object, thus _this_ refers to this new object
* execute the constructor function
* return the new object  

In this way, we can create instances of object Person and exam their "class":

	person1.constructor === Person //true`
	person2.constructor === Person //true`
	person1 instanceof Person //true
	person2 instanceof Person //true

**Note:** It will create a _global_ object when calling the _constructor function_ directly.  
The problem of constructor pattern is that whenever an instance of the object is created, all methods of the object are instantiated, thus creating several method instances for a single method. This pattern causes wastes.

**3 Prototype Pattern**

	function Person(){
	}
	Person.prototype.name = "Mike";
	Person.prototype.age = 16;
	Person.prototype.sayName = function(){
		alert(this.name);
	}
	var person1 = new Person(),
		person2 = new Person();
	person1.sayName(); // Mike
	person2.sayName(); // Mike
	person1.sayName === person2.sayName // true, ONLY one method instance

When `person1.sayName()` is called, it finds `sayName` method in the prototype chain.  
A simpler way to create object by prototype:

	function Person(){
		
	}
	Person.prototype = {
		name : "Mike",
		age : 17,
		sayName : function(){
			alert(this.name);
		}
	}
	Person.prototype.constructor === Person //false
	var person = new Person();
	person.constructor === Person //false
	person instanceof Person //true

**Note:** prototype of Person is reset to a new object and its _constructor_ does not point to Person anymore  
The problem of Prototype Pattern is "sharing", which causes trouble when a referenced object is shared. Another shortage is no parameters can be passed during instantiation.

**4 Combination Pattern**(Constructor + Prototype)  //**Recommended**

	function Person(name, age, friends){
		//Non-shared members
		this.name = name;
		this.age = age;
		this.friends = ["A", "B"];
	}
	Person.prototype = {
		//Shared members and methods
		constructor : Person,
		sayName : function(){
			alert(this.name);
		}
	}

	var person1 = new Person("Mike", 17);
	var person2 = new Person("Lily", 20);

	person1.friends.push("C");
	person1.friends //A, B, C
	person2.friends //A, B
	person1.friends === person2.friends //false
	person1.sayName === person2.sayName //true

**5 Durable Pattern**  
Do not use _new_ operator to create instance  
Do not use _this_  

	function Person(name, age){
		var o = new Object();
		var name = name;
		o.sayName = function(){
			alert(name);
		}
		return o;
	}

	var person = Person("Mike", 17);
	

## Inheritance
**1 Prototype Chain**

	function SuperType(){
		this.name = "super";
	}
	SuperType.prototype.getSuperName = function(){
		return this.name;
	}

	function SubType(){
		this.subName = "sub";
	}
	SubType.prototype = new SuperType();
	SubType.prototype.getSubName = function(){
		return this.subName;
	}

	var instance = new SubType();
	instance.getSuperName() // super
	instance.getSubName() // sub

The problem of Prototype Chain Inheritance is that it turns a instance property to a prototype property and this property is shared by all instances of subclass. For example:
	
	function SuperType(){
		this.colors = ["red", "yellow"];
	}
	SuperType.prototype.getColors = function(){
		return this.colors;
	}

	function SubType(){
		
	}
	SubType.prototype = new SuperType();
	
	var instance1 = new SubType(),
		instance2 = new SubType();
	instance1.colors.push("black");
	instance1.getColors();   // red, yellow, black
	instance2.getColors();   // red, yellow, black	

**2 Constructor stealing**

	function SuperType(name){
		this.name = name;	
	}
	function SubType(){
		SuperType.call(this, "sub"); //Inherit SuperType & pass parameter
		
		//extend SubType
 		this.age = 29;    //will not be shared instances
	}

The problem of Constructor Stealing is methods are defined within _constructor function_, thus no actual reuse.  

**3 Combination inheritance** (Prototype Chain + Constructor) **Recommended**

Use _Prototype Chain_ to realize the inheritance of _prototype properties_ and use _Constructor_ to realize the inheritance of _instance properties_.  

	function SuperType(name){
		this.name = name;
		this.colors = ["red", "blue"];
	}

	SuperType.prototype.sayName = function(){
		alert(this.name);
	}

	function SubType(name, age){
		SuperType.call(this, name);   //turn name and color to instance properties
		this.age = age;
	}
	SubType.prototype = new SuperType(); //inherit methods from SuperType
	SubType.prototype.sayAge = function(){
		alert(this.age);
	}

	var instance1 = new SubType("Mike", 21);
	instance1.colors.push("black");
	instance1.colors    // red, blue, black

	var instance2 = new SubType("Lily", 17);
	instance2.colors    // red, blue

The problem is _constructor_ of SuperType is called twice.

**4 Parasitic Combination Inheritance** **(Recommended)**

	function inheritPrototype(subType, superType){
		var prototype = Object(superType.prototype);
		prototype.constructor = subType;
		subType.prototype = prototype;
	}
	function SuperType(name){
		this.name = name;
		this.colors = ["red", "blue"];
	}

	SuperType.prototype.sayName = function(){
		alert(this.name);
	}

	function SubType(name, age){
		SuperType.call(this, name);   //turn name and color to instance properties
		this.age = age;
	}
	inheirtPrototype(SubType, SuperType);
	SubType.prototype.sayAge = function(){
		alert(this.age);
	}

	var instance1 = new SubType("Mike", 21);
	instance1.colors.push("black");
	instance1.colors    // red, blue, black

	var instance2 = new SubType("Lily", 17);
	instance2.colors    // red, blue

