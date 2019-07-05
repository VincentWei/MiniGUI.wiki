# FAQ - Chinese

[toc]
## 1 控件问题 

### 1.1 目前支持的控件类型有哪些     
  * [MiniGUI 支持的控件(PDF)](http://www.minigui.com/docs/MINIGUI-DATASHEET-3.2.pdf)
  * mGNCS 支持的控件:
    - Static Control
    - Button Control
    - List Box Control
    - Edit Box Control
    - Combo Box Control
    - Menu Button Control
    - Progress Bar Control
    - Track Bar Control
    - Toolbar Control
    - Property Sheet Control
    - Scroll Window Control
    - Scroll View Control
    - Tree View Control
    - List View Control
    - Month Calendar Control
    - Spin Box Control
    - Cool Bar Control
    - Animation Control
    - GridView Control
    - IconView Control
    - Independent Scrollbar Control
  * [mGNCS4Touch 支持的控件](http://www.minigui.com/doc-api-ref-mgncs4touch-1.2.2/html/modules.html) 

### 1.2 是否支持双击事件
  * 支持： **MSG_LBUTTONDBLCLK**， **MSG_RBUTTONDBLCLK**

### 1.3 是否支持移动事件，指针滑动触发，用于拖动、划屏等操作
  * 支持，有MOUSEMOVE相关消息; 触屏操作请参看mgncs4touch。

### 1.4 是否支持聚焦、失焦事件，用于判断选中。
  * 支持

### 1.5 是否区分按下状态、弹起状态、使能状态、失能状态等并且分别配置效果
  * 某些控件支持，如按钮控件

### 1.6 是否支持渐变色填充FillBox
  * mgeff 支持

### 1.7 是否支持动态的图标
  * 动画控件及mgeff支持

### 1.8 没有滑轮控件，只能通过加减的方式来实现 （左为设想，右为实现）
  * mGNCS4Touch 支持

### 1.9 ListView控件中，不能加载图片 （右为期望的效果图）
  * 标准listview控件支持subitem为图片或图标

### 1.10 ListView控件，选中的行数是什么函数？有没有相关控件的获取控件行列信息的文档说明？
  * 标准控件，发送消息：LVM_GETSELECTEDITEM获取当前选择的行

### 1.11 MessageBox怎么改字体和文字大小？（弹框文字都非常小）
  * 可能过配置文件来修改系统字体大小，建议根据自己需要自定义，可参考mg-samples/mg-demos相关示例

### 1.12 在mstudio中设置了MENUBUTTON的font（中文），但是下拉框文字是乱码
  * 可能是字符集设置错误引起，建议字符集设为utf8。mstudio目前定位用于做原型，正式产品不建议使用。


## 2 显示问题	

### 2.1 长字符串的显示
  * 需要自己开发，mgutils有个示例：mywins

### 2.2 动态调节显示比例
  *  这个需要应用自己处理，比如可以根据不同分辨率定义控件配置数据，在不同分辨率下使用不同的配置

### 2.3 鼠标如何配置显示或隐藏
  * 使用函数: **ShowCursor**

### 2.4 如何在未连接任何显示设备的情况下，启动MINIGUI
  * 修改MiniGUI.cfg文件，选择使用dummy设备。

### 2.5 两个显示设备（分辨率不一致），如何做动态的切换方案
  *  这个需要应用自己处理，比如可以根据不同分辨率定义控件配置数据，在不同分辨率下使用不同的配置

### 2.6 主界面画的圆弧边缘有锯齿(如图所示)
  * 使用mgplus绘制，如果有性能问题换成png带alpha通道的图片


## 3 输入设备

### 3.1 能否直接支持游戏手柄
  * 7月份发布MiniGUI 4.0 支持

### 3.2 多输入设备的支持
  * 7月份发布MiniGUI 4.0 支持

### 3.3 如何在应用层支持多点触控
  * 7月份发布MiniGUI 4.0 支持

## 4 系统功能

### 4.1 是否支持系统按键音
  * 与MiniGUI无关，可以在收到按键事件时自己播放；

### 4.2 蓝牙、WiFi功能的对接
  * ./mg-demos/cbplusui 有界面示例，具体功能需要自己对接

### 4.3 丰富字库的支持，包括多国语言的配置及裁剪
  * 支持多种字库及编码 现在多语言支持用的Unicode。MiniGUI 4.0 支持完整Unicode 12.0规范。字体推荐truetype字体, 如果truetype字体太大，MiniGUI自带有转换工具可以转换为点阵字体，但是要注意字体版权问题。

### 4.4 是否支持文档阅读器，包括常见的PDF、DOC、TXT
  * txt可直接加载，doc, pdf等可以找第三方提供支持，比如红樱枫等

### 4.5 进程间通信有没有标准
  * 依赖于操作系统平台，如Linux可以使用linux进程通讯相关函数；

### 4.6 是否支持直接应用截图保存
  * 支持，调用指定函数，把显示保存到位图中；

### 4.7 支持中英文输入法
  * 支持，建议参考示例mg-demos/softkbd，可以直接用(里面的码表比较老, 字比较少)。 如果想要更好的质量，可以去找一些商业机构或者自己移植一些开源的比如小企鹅输入法。



## 5. 页面刷新

### 5.1 刷新非当前页面的方法
  * 将目标窗口的句柄作为参数调用 InvalidateRect

### 5.2 页面存在较多按钮控件时 刷新页面时会有短暂白屏？
  * 所在窗口背景绘制过于耗时或按钮本身绘制过于耗时会出现白屏现象。在MiniGUI 3.0 可以打开  WS_EX_AUTOSECONDARYDC (双缓冲) 可以解决白屏闪烁问题，但是会比较耗内存或者编程时注意只刷新必要的区域。

### 5.3 主界面刷新的时候，有时候有闪烁状态
  * 所在窗口背景绘制过于耗时或按钮本身绘制过于耗时会出现白屏现象。在MiniGUI 3.0 可以打开  WS_EX_AUTOSECONDARYDC (双缓冲) 可以解决白屏闪烁问题，但是会比较耗内存或者编程时注意只刷新必要的区域。

## 6. 文档

### 6.1 希望有中文文档
  * 以前有中英文两种版本，后来考虑工作量问题，就只维护了英文文档; 为什么选英文？因为现有的翻译工具(比如Google)能将英文文档比较准确的翻译成中文文档，反之则不然，所以最终我们选择维护英文文档。

## 7. 其它
  **欢迎致信 sales@minigui.com 购买我们的VIP支持服务，解决您在开发 MiniGUI 应用过程中的所有疑难问题。**
