[集成地址](https://blog.csdn.net/pangjiaming99/article/details/84557813)

[React Native中文网](https://reactnative.cn/docs/next/getting-started/)

[expo CLI快速入门](https://facebook.github.io/react-native/docs/getting-started.html)

安装expo:

`npm install -g expo-cli`

初始化工程：

`expo init AwesomeProject`

官方给出的一个解决办法是给npm的global安装位置换个地方，因为默认的安装位置是/usr/local/lib所在的文件夹，这是系统的文件夹所在地，所以可能会出现一些读写问题。将module的安装根目录设置在一般的文件夹下则没有这么多问题，下面是官方方法：
```objc
# 第一步：在你的用户文件下新建一个文件夹，这个.npm-global 名字可以用你自己喜欢的名字替换，推荐直接使用这个名字。
mkdir ~/.npm-global
#第二步：更改node的安装连接
npm config set prefix '~/.npm-global'
#第三步：在用户的profile下增加path，为的是系统能够找到可执行文件的目录
export PATH=~/.npm-global/bin:$PATH
#第四步：update profile。使其生效
source ~/.profile
```
刷新：`command + r`

打开开发者菜单：`command + d`

开发错误会直接在模拟器上显示，React Native程序运行时出现的Warnings也会被直接显示在屏幕上，以黄色的背景显示。可以通过`console.warn()`来手动触发Warning。也可以通过`console.disableYellowBox = true`禁止显示，或者通过`console.ignoredYellowBox = ['Warning: ...']`;来忽略warning

#### 开发工具介绍

![](https://raw.githubusercontent.com/l1966540314/React-Native-Notes/master/Img/%E5%BC%80%E5%8F%91%E5%B7%A5%E5%85%B7%E4%BB%8B%E7%BB%8D.png)

#### iOS真机调试

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E7%9C%9F%E6%9C%BA%E8%B0%83%E8%AF%95.png?raw=true)

![改为电脑IP地址](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E7%9C%9F%E6%9C%BA%E8%B0%83%E8%AF%952.png?raw=true)
改为本机IP地址

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E5%AE%89%E5%8D%93%E7%9C%9F%E6%9C%BA%E8%B0%83%E8%AF%95.png?raw=true)

#### 工具介绍

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E5%B7%A5%E5%85%B7%E4%BB%8B%E7%BB%8D.png?raw=true)

#### 执行控工具

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E6%89%A7%E8%A1%8C%E6%8E%A7%E5%B7%A5%E5%85%B7.png?raw=true)

#### 管理断点

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E7%AE%A1%E7%90%86%E6%96%AD%E7%82%B9.png?raw=true)

#### 编辑断点

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E7%BC%96%E8%BE%91%E6%96%AD%E7%82%B9.png?raw=true)