### ES概述

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-ES%E6%A6%82%E8%BF%B0.png?raw=true)

### ES6特性

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-ES6%E7%89%B9%E6%80%A7.png?raw=true)

### 例子

```ES
class Animal{
 	constructor(name,color){
		this.name = name;
		this.color = color;
	}
	toString(){
		console.log('name:' + this.name + ',color:' + this.color);
	}
}

var animal = new Animal('dog','white');
animal.toString();

console.log(animal.hasOwnProperty('name'));
console.log(animal.hasOwnProperty('toString'));
console.log(animal.__proto__.hasOwnProperty('toString'));

class Cat extends Animal{
	constructor(action){
		super('cat','white');
		this.action = action;
	}
	toString(){
		console.log(super.toString());
	}
}

var cat = new Cat('catch')
cat.toString();

console.log(cat instanceof Cat);
console.log(cat instanceof Animal);
```

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-code1.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-code2.png?raw=true)