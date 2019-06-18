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