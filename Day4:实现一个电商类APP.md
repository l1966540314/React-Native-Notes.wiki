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
