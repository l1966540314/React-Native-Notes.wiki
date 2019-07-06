### 设计首页布局

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-06-26%20at%2011.43.44.png?raw=true)

```js
export default class App extends Component<Props> {
  render() {
    return (
      <View style={Ecommerce.container}>
        <View style={Ecommerce.seachBar}></View>
        <View style={Ecommerce.advertisement}></View>
        <View style={Ecommerce.products}></View>
      </View>
    );
  }
}

Ecommerce = StyleSheet.create({
  container:{
    flex:1,
    backgroundColor:'#e0e0e0',
  },
  seachBar:{
    marginTop:30,
    backgroundColor:'red',
    alignItems:'center',
    justifyContent:'center',
    height:40,
  },
  advertisement:{
    backgroundColor:'green',
    height:180,
    justifyContent:'center',
    alignItems:'center',
  },
  products:{
    flex:1,
    backgroundColor:'blue',
    justifyContent:'center',
    alignItems:'center',
  },
});
```
### 实现搜索栏

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-06-26%20at%2012.33.13.png?raw=true)

```js
import {Platform, StyleSheet, Text, View, Button,TextInput} from 'react-native';
export default class App extends Component<Props> {
  render() {
    return (
      <View style={Ecommerce.container}>
        <View style={Ecommerce.seachBar}>
          <TextInput style={Ecommerce.input} placeholder='搜索商品'></TextInput>
          <Button style={Ecommerce.button} title='搜索'></Button>
        </View>
        <View style={Ecommerce.advertisement}></View>
        <View style={Ecommerce.products}></View>
      </View>
    );
  }
}

Ecommerce = StyleSheet.create({
  container:{
    flex:1,
    backgroundColor:'#e0e0e0',
  },
  seachBar:{
    marginTop:  Platform.OS == 'ios' ? 30 : 0,
    backgroundColor:'red',
    alignItems:'center',
    justifyContent:'center',
    height:40,
    flexDirection:'row',
  },
  advertisement:{
    backgroundColor:'green',
    height:180,
    justifyContent:'center',
    alignItems:'center',
  },
  products:{
    flex:1,
    backgroundColor:'blue',
    justifyContent:'center',
    alignItems:'center',
  },
  input:{
    borderColor:'gray',
    borderWidth:2,
    flex:1,
  },
  button:{
    flex:1,
  },
});
```
### 设计轮播模块
![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/SimulatorScreenShot%20-%20iPhone%20X%20-%202019-07-02%20at%2017.45.45.png?raw=true)
```js
type Props = {};
export default class App extends Component<Props> {
  render() {
    return (
      <View style={Ecommerce.container}>
        <View style={Ecommerce.seachBar}>
          <TextInput style={Ecommerce.input} placeholder='搜索商品'></TextInput>
          <Button style={Ecommerce.button} title='搜索'></Button>
        </View>

        <View style={Ecommerce.advertisement}>
          <ScrollView ref="scrollView"
          horizontal={true}
          showsHorizontalScrollIndicator={false}
          pagingEnable={true}
          >
            <Text style={{
              width:100,
              height:180,
              backgroundColor:'gray'
            }}>广告1</Text>

            <Text style={
              {
                width:100,
                height:180,
                backgroundColor:'orange'
              }
            }>广告2</Text>
            <Text style={{
              width:100,
              height:180,
              backgroundColor:'yellow'
            }}>广告3</Text>
          </ScrollView>
          
        </View>

        <View style={Ecommerce.products}></View>
      </View>
    );
  }
}

Ecommerce = StyleSheet.create({
  container:{
    flex:1,
    backgroundColor:'#e0e0e0',
  },
  seachBar:{
    marginTop:  Platform.OS == 'ios' ? 30 : 0,
    backgroundColor:'red',
    alignItems:'center',
    justifyContent:'center',
    height:40,
    flexDirection:'row',
  },
  advertisement:{
    // backgroundColor:'green',
    height:180,
    // justifyContent:'center',
    // alignItems:'center',
  },
  products:{
    flex:1,
    backgroundColor:'blue',
    justifyContent:'center',
    alignItems:'center',
  },
  input:{
    borderColor:'gray',
    borderWidth:2,
    flex:1,
  },
  button:{
    flex:1,
  },
});
```
### 轮播动起来
![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-07-04%20at%2016.25.29.png?raw=true)

```js
const instructions = Platform.select({
  ios: 'Press Cmd+R to reload,\n' + 'Cmd+D or shake for dev menu',
  android:
    'Double tap R on your keyboard to reload,\n' +
    'Shake or press menu button for dev menu',
});

type Props = {};
export default class App extends Component<Props> {
  constructor(props){
    super(props);
    this.state = {
      currentPage: 0
    };
  }
  render() {
    return (
      <View style={Ecommerce.container}>
        <View style={Ecommerce.seachBar}>
          <TextInput style={Ecommerce.input} placeholder='搜索商品'></TextInput>
          <Button style={Ecommerce.button} title='搜索'></Button>
        </View>

        <View style={Ecommerce.advertisement}>
          <ScrollView ref="scrollView"
          horizontal={true}
          showsHorizontalScrollIndicator={false}
          pagingEnable={true}
          >
            <Text style={{
              width:Dimensions.get('window').width,
              height:180,
              backgroundColor:'gray'
            }}>广告1</Text>

            <Text style={
              {
                width:Dimensions.get('window').width,
                height:180,
                backgroundColor:'orange'
              }
            }>广告2</Text>

            <Text style={{
              width:Dimensions.get('window').width,
              height:180,
              backgroundColor:'yellow'
            }}>广告3</Text>
          </ScrollView>
          
        </View>

        <View style={Ecommerce.products}></View>
      </View>
    );
  }

  componentDidMount(){
    this._startTimer();
  }

  componentWillUnmount(){
    clearInterval(this.interval);
  };

  _startTimer(){
    this.interval = setInterval(() => {
      
      nextPage = this.state.currentPage + 1;
      if(nextPage >= 3){
        nextPage = 0;
      }

      this.setState({currentPage: nextPage});
      const offSetX = nextPage*Dimensions.get('window').width;
      this.refs.scrollView.scrollResponderScrollTo({x:offSetX, y: 0, animated:true});
    }, 2000);
  }
}
```
### 组件生命周期
![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-07-04%20%E4%B8%8B%E5%8D%884.32.35.png?raw=true)

### 列表显示

![](https://github.com/l1966540314/React-Native-Notes/blob/master/Img/Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-07-06%20at%2016.51.16.png?raw=true)

```js
/**
 * Sample React Native App
 * https://github.com/facebook/react-native
 *
 * @format
 * @flow
 */

import React, {Component} from 'react';
import {Platform, StyleSheet, Text, View, Button,TextInput,ScrollView,Dimensions,ListView,Alert,TouchableHighlight,StatusBar} from 'react-native';
import { white, gray, red, green, yellow, blue } from 'ansi-colors';
import { placeholder } from '@babel/types';

const instructions = Platform.select({
  ios: 'Press Cmd+R to reload,\n' + 'Cmd+D or shake for dev menu',
  android:
    'Double tap R on your keyboard to reload,\n' +
    'Shake or press menu button for dev menu',
});

const ds = new ListView.DataSource({
  rowHasChanged: (r1,r2) => r1 !== r2
});

type Props = {};
export default class App extends Component<Props> {
  constructor(props){
    super(props);
    this.state = {
      currentPage: 0,
      dataSource: ds.cloneWithRows([
        '商品1',
        '商品2',
        '商品3',
        '商品4',
        '商品5',
        '商品6',
        '商品7',
        '商品8',
        '商品9',
        '商品10'
      ])
    };
  }
  render() {
    return (
      <View style={Ecommerce.container}>
        <StatusBar backgroundColor={'blue'}
        barStyle={'default'}
        networkActivityIndicatorVisible={true}
        ></StatusBar>
        <View style={Ecommerce.seachBar}>
          <TextInput style={Ecommerce.input} placeholder='搜索商品'></TextInput>
          <Button style={Ecommerce.button} title='搜索' onPress={()=> Alert.alert('你点击了搜索按钮',null,null,null)}></Button>
        </View>

        <View style={Ecommerce.advertisement}>
          <ScrollView ref="scrollView"
          horizontal={true}
          showsHorizontalScrollIndicator={false}
          pagingEnable={true}
          >
            <TouchableHighlight onPress={()=>Alert.alert('你单击了轮播图',null,null)}>
              <Text style={{
                width:Dimensions.get('window').width,
                height:180,
                backgroundColor:'gray'
              }}>广告1</Text>
            </TouchableHighlight>

            <Text style={
                {
                  width:Dimensions.get('window').width,
                  height:180,
                  backgroundColor:'orange'
                }
              }>广告2</Text>

              <Text style={{
                width:Dimensions.get('window').width,
                height:180,
                backgroundColor:'yellow'
              }}>广告3</Text>

          </ScrollView>
          
        </View>

        <View style={Ecommerce.products}>
          <ListView dataSource={this.state.dataSource} renderRow={this._renderRow}/>
        </View>
      </View>

      
    );
  }

  componentDidMount(){
    this._startTimer();
  }

  componentWillUnmount(){
    clearInterval(this.interval);
  };

  _startTimer(){
    this.interval = setInterval(() => {
      
      nextPage = this.state.currentPage + 1;
      if(nextPage >= 3){
        nextPage = 0;
      }

      this.setState({currentPage: nextPage});
      const offSetX = nextPage*Dimensions.get('window').width;
      this.refs.scrollView.scrollResponderScrollTo({x:offSetX, y: 0, animated:true});
    }, 2000);
  }

  _renderRow = (rowData, sectionID, rowID) => {
    return(
      <View style={Ecommerce.row}>
        <Text>{rowData}</Text>
      </View>
    );
  }
}

Ecommerce = StyleSheet.create({
  container:{
    flex:1,
    backgroundColor:'#e0e0e0',
  },
  seachBar:{
    marginTop:  Platform.OS == 'ios' ? 30 : 0,
    backgroundColor:'red',
    alignItems:'center',
    justifyContent:'center',
    height:40,
    flexDirection:'row',
  },
  advertisement:{
    // backgroundColor:'green',
    height:180,
    // justifyContent:'center',
    // alignItems:'center',
  },
  products:{
    flex:1,
    // backgroundColor:'blue',
    // justifyContent:'center',
    // alignItems:'center',
  },
  input:{
    borderColor:'gray',
    borderWidth:2,
    flex:1,
  },
  button:{
    flex:1,
  },
  row:{
    height: 60,
    justifyContent: 'center',
    alignItems: 'center'
  }
});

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

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
  },
  welcome: {
    fontSize: 20,
    textAlign: 'center',
    margin: 10,
  },
  instructions: {
    textAlign: 'center',
    color: '#333333',
    marginBottom: 5,
  },
});

```