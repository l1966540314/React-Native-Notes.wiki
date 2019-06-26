### 设计首页布局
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
