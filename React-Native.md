#启动react-native
1. 工程目录下，npm start
2. 工程目录下，react-naive run-android

#封装Toast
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