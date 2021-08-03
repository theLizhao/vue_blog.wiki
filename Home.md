# VUE 父组件 子组件 双向绑定数据
此方法主要针对于修改props 中的属性，应用于组件的显示和隐藏及数据双向传递

-------

###方案一：

> 父组件通过v-model 传递props参数，如`:value = 'visible'` 此方式需父组件应用时添加一个方法，不够优雅。

子组件 componentA：
  
```  
<script>
    export default {
      name: 'componentA',
      props: {
          value: {
            type: Boolean,
            default:false
          }
        },
      data () {
        return {
          visible: false
        }
      },
      watch:{
        value(val) {
          this.visible = val;
        },
    　　visible(val) { 
    　　      this.$emit("visibleChange",val); } 
    　　},
      methods:{
        cancel(){
          this.visible = !this.visible;
        }
      },
      mounted() {
        if (this.value) {
          this.visible = true;
        }
      }
    }
</script>
```

父组件：

```<template>
  <div id="app">
    <componentA :value = 'visible' @visibleChange="visibleChange" />
  </div>
</template>
<script>
import componentA from './components/componentA'

export default {
  name: 'App',
  components: {
    componentA
  },
  data () {
    return {
      visible: true
    }
  },
  methods:{
    visibleChange(val){
      this.visible = val;
    }
  }
}
</script>
```
---
###方案二：v-model方式

>v-model实质上同方案一，只是利用了语法糖而已。

>     <componentA v-model = 'visible'>

> 等同于
>     
>     <componentA :value = 'visible'  @input = 'visible = $event.target.value'>
> 
> 子组件在修改value值的时候触发input事件

实现如下：
将方案一的
```
visible(val) { 
    this.$emit("visibleChange",val); } 
},
```
替换成

```    　　
visible(val) { 
    this.$emit("input",val);
},
```
父组件在使用中:
    
```
<componentA  :visible='selectShowTerminal' /> 
```
---
###方案三:  .sync修饰符

父组件

```
<searchItemView  :visibleSync.sync='selectShowTerminal' /> 
```
子组件在修改`visibleSync`的时候通过

```
changeVisibleSync(val){
	 this.$emit('update:visibleSync', val)
}
```

> 实质上也只是把
> 
>     this.$emit("input",val);
> 替换成
> 
>     this.$emit('update:visibleSync', val)

以上三种双向数据绑定方案