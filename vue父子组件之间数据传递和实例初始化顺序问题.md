# 场景
>  需要给v-datepicker设置默认时间，默认时间timeRange是从后端接口拿到并从v-datepicker的父组件的computed里获取然后传入v-datepicker。于是我在v-datepicker里面watch从父组件传过来 的timeRange属性，预期效果是——当timeRange从无值到有值时会触发watch，在watch里面将timeRange的值赋给v-model双向绑定的value属性，这样默认时间就能在时间塞选框里显示了。

## 问题1
&emsp;&emsp; 预期效果并没有达到，在切换tab的时候——页面刷新，重新发送请求，获取了timeRange的值，但是并没有触发watch。
### 猜想
&emsp;&emsp;首次进入页面的时候，store已经获取timeRange的值，computed计算的值不变，因此watch没有生效。也就是说切换tab虽然重新发送了请求但是store里的值仍旧是上次get请求得到的值，computed计算的值并没有改变。
### 测试
&emsp;&emsp;在mounted或者created里手动将timeRange的值赋给v-model双向绑定的value属性——问题解决（由于后端接口不稳定，浪费了很多时间做其他的猜想，但最后还是正面最开始的猜想是正确的）
&emsp;&emsp;通过猜想和实践分析了一下vue的生命周期
![](http://note.youdao.com/yws/public/resource/76df4e3b01b0c5ff54e7ed4ebdd6232a/xmlnote/2C4C4817DE2B496395BD995A1FD68E48/20078)

&emsp;&emsp;可以发现create是在mounted之前，mounted之后才能实时监听data数据变化。
## 问题2
&emsp;&emsp; 在create里面将timeRange的值赋给v-model双向绑定的value属性——value改变并没有触发对应的change事件，因此就不能将value的值$emit出去，导致filterData不会相应改变。
### 猜想
&emsp;&emsp;数据获取和组件实例初始化是异步的，v-datepicker的子组件x-date-picker，不知道什么时候能获取数据。根据实际情况猜想，如果在父组件里在create的时候就将value传入在x-date-picker，此时x-date-picker的组件实例还没有初始化完成，因此无法watch到value的改变，从而不会触发@change事件。
### 测试
&emsp;&emsp;在mounted里将timeRange的值赋给value属性。通过在父组件和子组件的mounted里打印值，发现，父组件的mounted是在子组件mounted执行之后执行的。
### 解决
&emsp;&emsp;因此在mounted里将timeRange的值赋给value属性，此时x-date-picker的组件实例化基本完成，可以watch到value的变化，从而可以触发change事件。



