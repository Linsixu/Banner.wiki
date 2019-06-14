#### Banner的属性
|属性名|属性作用|属性值|是否必须使用|
| ------ | ------ | ------ | ------ |
innerPaddingLeft|提示文案View的左内边距|dp或者sp……|含有默认值（否）
innerPaddingRight|提示文案View的右内边距|dp或者sp……|含有默认值（否）
innerPaddingTop|提示文案View的顶内边距|dp或者sp……|含有默认值（否）
innerPaddingBottom|提示文案View的底内边距|dp或者sp……|含有默认值（否）
aspectRadioWidth|提示文案View的宽度|match_parent或者wrap_content|含有默认值（否）
aspectRadioHeight|提示文案View的高度|match_parent或者wrap_content|含有默认值（否）
textOfBannerBackground|提示文案View的背景|drawable或者color|不含默认值（否）
flipTime|viewPager自动切换时间|Int型|含有默认值（否）
indicatorType|提示文案的类型|圆点提示或者圆点+文字提示|不含默认值（否），不用就什么都没有

#### Banner形状属性
|属性名|属性作用|属性值|是否必须使用|
| ------ | ------ | ------ | ------ |
isNeedAllcorner|Banner4个角是否为圆角|boolean|不含默认值（否）
cornerAllRadius|Banner4个圆角的弯曲值，与isNeedAllCorner一起使用|dp或者sp……|不含默认值（否）
cornerTopRadius|Banner左上和右上两个圆角弯曲值，单独使用|dp或者sp……|不含默认值（否）
cornerButtomRadius|Banner左下和右下两个圆角弯曲值，单独使用|dp或者sp……|不含默认值（否）


#### PointBannerIndicator属性
|属性名|属性作用|属性值|是否必须使用|
| ------ | ------ | ------ | ------ |
radius|圆点半径|Int|不含默认值（是）
offset|圆点之间的距离|Int|不含默认值（是）
selectColorId|圆点被选中的颜色|Color|不含默认值（是）
unSelectColorId|圆点没被选中的颜色|Color|不含默认值（是）
circlePointGravity|圆点显示位置|left、center、right|enum|含默认值（否）

如果你需要显示圆点，就设置并使用上面属性。

#### TextAndPointIndicator属性
|属性名|属性作用|属性值|是否必须使用|
| ------ | ------ | ------ | ------ |
textSizeOfBanner|显示字体的大小|dp或者sp……|不含默认值（是）
textColorOfBanner|显示字体的颜色|Color|不含默认值（是）
