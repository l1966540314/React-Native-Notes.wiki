[Pdf文件](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/ES6%E3%80%81ES7%E3%80%81ES8%E5%AD%A6%E4%B9%A0%E6%8C%87%E5%8D%97%20-%20%E7%AE%80%E4%B9%A6.pdf)

[ES6、ES7、ES8学习指南](https://www.jianshu.com/p/1ae1dd4cdaa7)

[ES6、ES7、ES8特性一锅炖(ES6、ES7、ES8学习指南)](https://blog.csdn.net/zgrkaka/article/details/82863445)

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

### 模块化

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-%E6%A8%A1%E5%9D%97%E5%8C%96.png?raw=true)

### export

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-export.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-export2.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-export3.png?raw=true)

### import

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-import.png?raw=true)

### Arrow

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-Arrow.png?raw=true)

### 箭头函数结构

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-箭头函数结构.png?raw=true)

### 卸载监听器

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-卸载监听器1.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-卸载监听器2.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-卸载监听器3.png?raw=true)

### 函数参数默认值

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-函数参数默认值1.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-函数参数默认值2.png?raw=true)

### 魔板字符串

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/2-魔板字符串1.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照%202019-06-11%20下午9.38.48.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午9.44.40.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午9.48.53.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午9.51.57.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午9.52.24.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午9.56.42.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.01.32.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.02.59.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.06.58.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.08.33.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.09.00.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.14.39.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.15.33.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.18.47.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.20.15.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.31.21.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.32.16.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.33.20.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.34.01.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.41.02.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.41.47.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.42.11.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.43.30.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.43.56.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.53.17.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.54.24.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.56.57.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.57.43.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午10.58.31.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午11.05.40.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午11.06.38.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午11.07.11.png?raw=true)

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/屏幕快照2019-06-11下午11.07.44.png?raw=true)