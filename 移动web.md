# 1.视口标签作用
实现设备和网页宽度大小一致，没有则默认980px
# 2.flex布局/弹性布局
## 2.1 justify-content主轴对齐方式
flex-start 默认值，起点开始排序  
flex-end 终点开始排序  
center 居中  
space-between 间距在子级盒子之间
space-evenly 所有地方间距相等
space-around 间距加在子级的两侧，子级之间的距离是父级两头距离的2倍  
## 2.2 align-items侧轴对齐方式
align-self控制一个盒子
flex-start 默认值，起点开始排序  
flex-end 终点开始排序  
center 居中  
stretch 默认值，拉伸
## 2.3 flex属性
占用父级剩余尺寸的份数
## 2.4 flex-direction改变主轴(元素排列)方向
row 行，水平默认值  
column 列，垂直  
row-reverse 从右向左  
column-reverse 从上向下
## 2.5 flex-wrap弹性盒子多行排列
nowrap 不换行，默认值  
wrap 换行  
调整行的对齐方式align-content，取值基本与justify-content相同
## 2.6 img图标相似大小
height:跟其它图标高度一样;  
width:auto;
## 2.7 省略号
父级 {  
    /* 因为弹性盒子的尺寸可以被内容撑开, 不换行的文字可以撑开这个盒子的尺寸 */  
    flex: 1;  
    width: 0;  
    或者(width直接设值)
}  
子级 {  
    text-overflow: ellipsis;  
    white-space: nowrap;  
    overflow: hidden;
}
# 3.移动适配

