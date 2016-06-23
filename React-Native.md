#启动react-native
1. 工程目录下，npm start
2. 工程目录下，react-naive run-android

#封装Toast
1. 继承ReactContextBaseJavaModule
`package com.module;`  

`import android.widget.Toast;`  
`import com.facebook.react.bridge.NativeModule;`  
`import com.facebook.react.bridge.ReactApplicationContext;`  
`import com.facebook.react.bridge.ReactContext;`  
`import com.facebook.react.bridge.ReactContextBaseJavaModule;`  
`import com.facebook.react.bridge.ReactMethod;`  

`import java.util.Map;`  
`import java.util.HashMap;`  
  
`public class ToastModule extends ReactContextBaseJavaModule{`  
	`private static final String DURATION_SHORT_KEY="SHORT";`  
	`private static final String DURATION_LONG_KEY="LONG";`  

	`public ToastModule(ReactApplicationContext reactContext){`  
		`super(reactContext);`   
	`}`  

	`@Override`  
	`public String getName(){`  
		`return "AToastAndroid";`  
	`}`  

	`@Override`  
	`public Map<String, Object> getConstants(){`  
		`final Map<String,Object> constants= new HashMap<>();`  
		`constants.put(DURATION_SHORT_KEY,Toast.LENGTH_SHORT);`  
		`constants.put(DURATION_LONG_KEY,Toast.LENGTH_LONG);`  
		`return constants;`  
	`}`  

	`@ReactMethod`  
	`public void show(String message, int duration){`  
		`Toast.makeText(getReactApplicationContext(),message,duration).show();`  
	`}`  
`}`  
2.Register the Module  
`package com.packagema;`  
`import com.facebook.react.bridge.ReactApplicationContext;`  
`import com.facebook.react.ReactPackage;`  

`import com.facebook.react.bridge.JavaScriptModule;`  
`import com.facebook.react.bridge.NativeModule;`  
`import com.module.ToastModule;`  
`import com.facebook.react.shell.MainReactPackage;`  
`import android.view.ViewManager;`  
`import java.util.List;`  
`import java.util.ArrayList;`  
`import java.util.Collections;`  
`public class ExampleReactPackage extends MainReactPackage {`  
	`@Override`  
	`public List<NativeModule> createNativeModules(ReactApplicationContext reactContext){`  
		`List<NativeModule> modules = new ArrayList<NativeModule>();`  
		`modules.add(new ToastModule(reactContext));`  
  		`return modules;`  
	`}`  
`} `  
3. 在activity中加入package  
`  @Override`   
    `protected List<ReactPackage> getPackages() {`   
      `return Arrays.<ReactPackage>asList(`   
        `new MainReactPackage(),`  
        `new ExampleReactPackage());`  
    `}`  
# Navigator
1. push 传参：  
push()和pop()之间来回掉数据,大概格式
`onPress={this.navigator.push({`  
`location:''`  
`extramParams:{`  
`param1,`  
`callBack:()=>this.setState({...});`  
`}`  
`});`  
`}`  

`另一个页面`  
`onPress={`  
`()=>{`  
`if(this.props.extraParams  && this.props.extraParams.callBack){`  
`this.props.extraParams.callBack({...});`  
`}`  
`this.props.navigator.pop();`  
`}`  
`}`  
2. NavigationBar，LeftButton显示数据根据state的变化更新：  
`  NavigationBarRouteMapper.LeftButton=NavigationBarRouteMapper.LeftButton.bind(this);`  
通过bind(this),使得LeftButton中可以访问到state或者props
# Navigator转场动画卡顿问题  
1. http://reactnative.cn/docs/0.22/performance.html#content  
2. 为了避免这种情况，一种简单粗暴的办法就是在转场动画中不要让js来干别的事情  
`InteractionManager.runAfterInteractions(() => {  
      alert('哈哈 转场动画结束了！'); 
    });`  
例如：把拉去服务器数据的工作放到InteractionManager.runAfterInteractions中做，在获取数据完成之前先渲染一个简单的占位界面（部分界面），动画完成后改变state，再渲染完整页面，这样就不会导致丢帧卡顿。  


# 椭圆  
` <View style={{backgroundColor:'red',width:25,height:25,borderRadius:50,transform:  [{scaleX:2}],justifyContent:'center',alignItems:'center'}}>  
                        <Text>1</Text>  
                    </View>`  

