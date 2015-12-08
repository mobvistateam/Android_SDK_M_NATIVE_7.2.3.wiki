###Mobvista SDK M

###V7.2.2

The "M" version of MobvistaSDK.
    
## SDK功能简介
* 1.native接入形式，即通过sdk的接口获取数据并且由开发者自行选择如何显示广告
* 2.聚合FaceBook广告功能
* 3.应用墙广告展示功能

## 接入前的准备
* 1.导入MVSDK.jar到项目libs中
* 2.配置sdk所需相关权限，如下：
Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
* 3.配置sdk服务service，如下：
And in application tag, add the following service:'
```xml
    <!-- MobvistaSDK *begin* -->
    <service android:name="com.mobvista.msdk.shell.MVService" >
            <intent-filter>
                <action android:name="com.mobvista.msdk.download.action" />
            </intent-filter>
    </service>
    <!-- MobvistaSDK *end* -->
```
* 4.配置sdk activity，如下：
```xml
   <activity
          android:name="com.mobvista.msdk.shell.MVActivity"
          android:configChanges="keyboard|orientation"
          android:screenOrientation="portrait" >
   </activity>
```
* 5.请把需要的插件放入res/raw下，如果为了应用程序第一次启动的时候更快的获取广告，则需要放入必要插件必要的为mvframeworkPlugin,mvcommonplugin,其他样式插件根据开发者集成的样式选择性放入如mvnativeplugin,mvwallplugin等
在init的时候需要将对应文件名如mvcommonplugin_1_0_0.zip传入集合中
## FaceBook聚合功能特殊说明
**FaceBook 需要 安卓API版本在 9 或者 9以上**

## SDK的初始化和销毁
* 1.建议开发者在Application中初始化sdk，即调用
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    List<String> pluginList = new ArrayList<>();
		pluginList.add("mvcommonplugin_x_x_x.zip");
		pluginList.add("mvframeworkplugin_x_x_x.zip");
		pluginList.add("mvnativeplugin_x_x_x.zip");
		pluginList.add("mvwallplugin_x_x_x.zip");
    Map<String,String> map = sdk.getMVConfigurationMap(String appId,String appKey);
    sdk.setInitAsyncListener(new InitAsyncComplete() {

			@Override
			public void onComplete(boolean arg0) {
				Log.i("demo", "init async complete = " + arg0);
			}
		});
    sdk.initAsync(map, this, pluginList);
```
初始化中没有任何网络等操作在后台执行，只是需要初始化sdk必要类
* 2.请提前注册appwall入口的activity，保证在HandlerActivity打开之前被注册
    MobVistaSDKFactory.registerAcvitity(HandlerActivity.class);
* 3.建议开发者在app需要完全退出的时候销毁sdk,MobvistaAd.release()；

## Native数据接口接入方法
###预加载，开发者可以在前一个页面调用预加载，这样在需要用广告的页面可以快速获取广告
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_NATIVE);//广告样式
    preloadMap.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");//fbid
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "12");//unit
    preloadMap.put(MobVistaConstans.PROPERTIES_AD_NUM, 2);//请求条数，不设默认为1
    sdk.preload(preloadMap);
```
###加载
1.确保sdk已经初始化   
2.初始化
```java
     MvNativeHandler nativeHandle = new MvNativeHandler(properties, this);
     //如果需要facebookPlacementId作用于当次请求，可以设置如下参数替换全局facebookPlacementId，如果不设置则用初始化的          facebookPlacementId
     Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
     properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");
     properties.put(MobVistaConstans.PROPERTIES_AD_NUM, 1);//请求广告条数，不设默认为1
     nativeHandle = new MvNativeHandler(properties, this);
```
3.添加回调，通过MvNativeHandler.setAdListener(NativeAdListener)和MvNativeHandler.setTrackingListener(NativeTrackingListener)设置请求回调
4.通过MvNativeHandler的load方法加载数据   
5. 通过registerView(View view)注册广告显示的view到sdk，后续会在这个view点击的时候直接跳转广告展示  
6. 在Activity的ondestroy方法中，通过MvNativeHandler的release()方法释放MvNativeHandler
    
Sample：
```java
 //STEP1: Initialization the SDK
  MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
  Map<String,String> map = sdk.getMVConfigurationMap("19343", "7c22942b749fe6a6e361b675e96b3ee9");
  sdk.setInitAsyncListener(new InitAsyncComplete() {

			@Override
			public void onComplete(boolean arg0) {
				Log.i("demo", "init async complete = " + arg0);
			}
		});
 sdk.initAsync(map, this);
 //STEP2: new nativeController
  Map<String,Object> properties = MvNativeHandler.getNativeProperties("12");
  properties.put(MobVistaConstans.ID_FACE_BOOK_PLACEMENT, "1611993839047594_1614040148842963");
  nativeHandle = new MvNativeHandler(properties, this);
  nativeHandle.setAdListener(new NativeAdListener() {
			
			@Override
			public void onAdLoaded(List<Campaign> campaigns) {
				Log.e("", "onAdLoaded");
			}
			
			@Override
			public void onAdLoadError(String message) {
				Log.e("", "onAdLoadError");
			}
			
			@Override
			public void onAdClick(Campaign campaign) {
				Log.e("", "onAdClick");
			}
		});
  nativeHandle.setTrackingListener(new NativeTrackingListener() {
			
			@Override
			public void onStartRedirection(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onRedirectionFailed(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onFinishRedirection(Campaign campaign, String url) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onDownloadStart(Campaign campaign) {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onDownloadFinish(Campaign campaign) {
				// TODO Auto-generated method stub
				
			}
		});
 //STEP3: Load native ad
 nativeHandle.load();
 //STEP4: when UI is ready, register your view to SDK and Let SDK to handle the tracking.
nativeHandle.registerView(btn2click,campaign);
 //STEP5: release the nativeController
 nativeAd.release();
```

## Appwall墙接入方法
### 预加载,开发者可以在前一个页面调用预加载，这样在需要用广告的页面可以快速获取广告
```java
    MobVistaSDK sdk = MobVistaSDKFactory.getMobVistaSDK();
    Map<String,Object> preloadMap = new HashMap<String,Object>();
    preloadMap.put(MobVistaConstans.PROPERTIES_LAYOUT_TYPE, MobVistaConstans.LAYOUT_APPWALL);
    preloadMap.put(MobVistaConstans.PROPERTIES_UNIT_ID, "24");
    sdk.preload(preloadMap);
```
###加载
1.确保sdk已经初始化   
2.初始化入口图片
2.1完全通过线上下载入口图片方式，开发者需要传入一个viewGroup用来显示入口
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       mvHandler = new MvWallHandler(properties, this, viewGroup);
       mvHandler.load();
```
2.2开发者自己传入入口图片，此方式需要开发者自己传入一个入口的布局，如下:
布局xml
```xml
<RelativeLayout  xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/rlayout"
    android:layout_width="50dp"
    android:layout_height="50dp"
    android:layout_alignParentRight="true" >

    <!-- 入口点击图标 -->

    <ImageView
        android:id="@+id/imageview"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentBottom="true"
        android:layout_alignParentLeft="true"
        android:layout_marginRight="5dp"
        android:scaleType="fitXY"
        android:src="@drawable/entry" />

    <!-- 新广告提示布局 -->

    <RelativeLayout
        android:id="@+id/newtip_area"
        android:layout_width="9dp"
        android:layout_height="9dp"
        android:layout_alignParentRight="true"
        android:gravity="right" >

        <ImageView
            android:id="@+id/newtip_iv"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_alignParentRight="true"
            android:scaleType="fitCenter"
            android:src="@drawable/new_tip" />
    </RelativeLayout>

</RelativeLayout>
```
集成代码
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       mvHandler = new MvWallHandler(properties, this, viewGroup);
       //customer entry layout begin
	View view = getLayoutInflater().inflate(R.layout.customer_entry, null);
	view.findViewById(R.id.imageview).setTag(MobVistaConstans.WALL_ENTRY_ID_IMAGEVIEW_IMAGE);
        view.findViewById(R.id.newtip_area).setTag(MobVistaConstans.WALL_ENTRY_ID_VIEWGROUP_NEWTIP);
	mvHandler.setHandlerCustomerLayout(view);
       //customer entry layout end
       mvHandler.load();
```
###自定义墙内logo、title背景、墙背景颜色、tab栏背景颜色、tab滑动进度条颜色、墙内广告的‘安装Button’背景颜色
```java
       Map<String,Object> properties = MvWallHandler.getWallProperties("24");
       //customer title and logo
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_LOGO_ID, R.drawable.m);
       properties.put(MobVistaConstans.PROPERTIES_WALL_TITLE_BACKGROUND_ID, R.drawable.btnbg);
       
       //wall main background must be color
       properties.put(MobVistaConstans.PROPERTIES_WALL_MAIN_BACKGROUND_ID, R.color.main_background);
       
       //wall tab background must be color
       properties.put(MobVistaConstans.PROPERTIES_WALL_TAB_BACKGROUND_ID, R.color.main_background);

       //wall tab indicater line must be color
       properties.put(MobVistaConstans.PROPERTIES_WALL_TAB_INDICATE_LINE_BACKGROUND_ID, R.color.main_background);

       //wall button color must be drawable
       properties.put(MobVistaConstans.PROPERTIES_WALL_BUTTON_BACKGROUND_ID, R.drawable.btnbg);
       mvHandler = new MvWallHandler(properties, this, nat);
       mvHandler.load();
```
**Entity Detail: Campaign**
```java

    private String id;

    private String appName;       //app name of this Campaign

    private String appDesc;       //app description

    private String iconUrl;       //icon url

    private String imageUrl;      //image url
	
    public String adCall;        //the string to show in the clickbutton


```

## 混淆sdk
建议开发者在混淆代码的时候添加如下代码到混淆规则中： 

```
-keepattributes Signature 
-keepattributes *Annotation*
-keep class com.mobvista.** {*; } 
-keep interface com.mobvista.** {*; } 
-keep class android.support.v4.** { *; }
-keep class android.app.**{*;}
-dontwarn android.app.**
```