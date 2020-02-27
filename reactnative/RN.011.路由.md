# React Navigation

## 安装依赖包

```
yarn add @react-navigation/native
yarn add react-native-reanimated react-native-gesture-handler react-native-screens react-native-safe-area-context @react-native-community/masked-view
cd ios
pod install
cd ..
```

> 安卓 注意，需要配置 react-native-screens
> 在 android/app/build.gradle 的 dependencies 下 添加如下两行代码

```
implementation 'androidx.appcompat:appcompat:1.1.0-rc01'
implementation 'androidx.swiperefreshlayout:swiperefreshlayout:1.1.0-alpha02'
```

## 使用

- 引入库

```
import 'react-native-gesture-handler';
import { NavigationContainer } from '@react-navigation/native';
```

- 使用标签

```
 <NavigationContainer>{/* Rest of your app code */}</NavigationContainer>
```

## StackNavigator

```
yarn add @react-navigation/stack
```

### 将页面加入导航器

```
<Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} options={{ title: '首页' }/>
</Stack.Navigator>
```

### 跳转页面

1. navigation.navigate()

```
    <Button
          title="Go to Home"
          onPress={() => this.props.navigation.navigate('Home')}
    />
```

2. navigation.push()

```
        <Button
          title="Go to Home... again"
          onPress={() => this.props.navigation.push('Home')}
        />
```

### 后退的几种方法

1. navigation.navigate(key, params)

```
        <Button
          title="Go to Login"
          onPress={() => this.props.navigation.navigate('Login')}
        />

```

2. navigation.goBack()

```
<Button
          title="Go back"
          onPress={() => this.props.navigation.goBack()}
        />

```

3. navigation.popToTop()

```
        <Button
          title="Go back to first screen in stack"
          onPress={() => this.props.navigation.popToTop()}
        />

```

## SwitchNavigator
