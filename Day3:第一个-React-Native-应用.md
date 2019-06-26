首先，使用 React Native命令行工具来初始化一个新的项日：
`react-native init ch02 `
其中目录和文件的详细说明如表 1.1 示。

### React Native 目录和文件的说明

`__tests__` React Native工程单元测试文件夹

`android` 原生Android工程文件夹

`ios` 原生iOS工程文件夹

`node_modules` React Native工程依赖的第三方库

`index.android.is` React Native工程Android App入口文件

`index.ios.js` React Native工程iOS App入口文件

`package.json React Native`工程配置文件，描述了工程的所有信息以及第三方库的依赖关系，例如了刚才初始化的ch02 工程依赖的React Native版本为 .39.2

首先，通过如下命令查看可用的 iOS 设备。

`xcrun simctl list devices`

接着，通过指定设备名称就可以运行 iOS App

`react-native run-ios --simulator "iPhone 7"`

### flexDirection 设置组件的排列

```js
export default class App extends Component<Props> {
  render() {
    return (
      <View style={LHStyles.container}>
        <View style={LHStyles.view1}></View>
        <View style={LHStyles.view2}></View>
      </View>
    );
  }
}

const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
//column默认纵向
//row横向排列
      flexDirection: 'row',
    },
    view1:{
      height: 150,
      width: 150,
      backgroundColor:'red'
    },
    view2:{
      height:150,
      width:150,
      backgroundColor:'green'
    }
  }
);
```
### flexWrap 设置是否换行

```js
const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
      flexDirection: 'row',
//一行排不下，是否换行显示
      flexWrap:'wrap'
    },
    view1:{
      height: 200,
      width: 300,
      backgroundColor:'red'
    },
    view2:{
      height:200,
      width:200,
      backgroundColor:'green'
    }
  }
);
```
### justifyContent 设置横向排列位置
```js
const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
      flexDirection: 'row',
//子视图水平居中效果
      justifyContent: 'center'
    },
    view1:{
      height: 150,
      width: 150,
      backgroundColor:'red'
    },
    view2:{
      height:150,
      width:150,
      backgroundColor:'green'
    }
  }
);
```
### alignltems 设置纵向排列位置
```js
const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
      flexDirection: 'row',
      alignItems: 'center',
//实现子组件垂直居中
      justifyContent: 'center'
    },
    view1:{
      height: 150,
      width: 150,
      backgroundColor:'red'
    },
    view2:{
      height:150,
      width:150,
      backgroundColor:'green'
    }
  }
);
```
### alignSelf 设置特定组件的排列
```js
const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
    },
    view1:{
      height: 150,
      width: 150,
      backgroundColor:'red'
    },
    view2:{
      height:150,
      width:150,
      backgroundColor:'green',
//特定组件的排列情况
      alignSelf: 'center'
    }
  }
);
```
### flex 设置组件所占空间
```js
const LHStyles = StyleSheet.create(
  {
    container:{
      flex: 1,
      backgroundColor:'gray',
    },
    view1:{
      flex: 1,
      backgroundColor:'red'
    },
    view2:{
//所占父视图空间比例
      flex: 1,
      backgroundColor:'green',
    }
  }
);
```
### 课后题
![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A72019-06-26%E4%B8%8A%E5%8D%8811.00.37.png?raw=true)
```js
export default class App extends Component<Props> {
  render() {
    return (
      <View style={threeViews.container}>
        <View style={threeViews.topView}></View>
        <View style={threeViews.middleView}></View>
        <View style={threeViews.bottomView}></View>
      </View>
    );
  }
}

threeViews = StyleSheet.create({
  container:{
    flex: 1,
    backgroundColor:'#e0e0e0',
    flexDirection:'column',
    justifyContent:'center',
  },
  topView:{
    width:200,
    height:150,
    backgroundColor:'red',
    margin:20,
    alignSelf:'center'
  },
  middleView:{
    width:200,
    height:150,
    backgroundColor:'green',
    marginBottom:20,
  },
  bottomView:{
    width:200,
    height:150,
    backgroundColor:'yellow',
    alignSelf:'center',
  },
});
```