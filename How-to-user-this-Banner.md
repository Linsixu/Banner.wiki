#### Banner Attribute
|AttributeName|Attribute-Function|Value|IsMustUse|
| ------ | ------ | ------ | ------ |
innerPaddingLeft|paddingLeft Of Decoration In Banner|Int|No
innerPaddingRight|paddingRight Of Decoration In Banner|Int|No
innerPaddingTop|paddingTop Of Decoration In Banner|Int|No
innerPaddingBottom|paddingBottom Of Decoration In Banner|Int|No
aspectRadioWidth|width Of Decoration In Banner|enum|No
aspectRadioHeight|height Of Decoration In Banner|enum|No
textOfBannerBackground|background Of Decoration In Banner|drawable or color|No
flipTime|viewPager auto flipTime|Int|No
indicatorType|you select what is Decoration|emun|No

#### Banner Shape Attribute
|AttributeName|Attribute-Function|Value|IsMustUse|
| ------ | ------ | ------ | ------ |
isNeedAllcorner|change Banner Shape|boolean|No
cornerAllRadius|Fillet Of Banner|Int|No
cornerTopRadius|Fillet Of Top Banner|Int|No
cornerButtomRadius|Fillet Of Bottom Banner|Int|No

if you want to change all corners of Banner，you must use set isNeedAllcorner and cornerAllRadius

#### PointBannerIndicator Attribute
|AttributeName|Attribute-Function|Value|IsMustUse|
| ------ | ------ | ------ | ------ |
radius|circle Size|Int|Yes
offset|spacing between the two|Int|Yes
selectColorId|circlePoint is selected color|Color|Yes
unSelectColorId|circlePoint is unSelected color|Color|Yes
circlePointGravity|circlePoint postion|enum|No

If you want to draw circlePoint Decoration

#### TextAndPointIndicator Attribute
|AttributeName|Attribute-Function|Value|IsMustUse|
| ------ | ------ | ------ | ------ |
textSizeOfBanner|text size|Int|Yes
textColorOfBanner|text color|Color|Yes

If you want to draw circlePoint and Text Decoration

#### Show image test in demo
##### no use any Decoration
I only want to viewpager

![no_any_decoration](http://kan.027cgb.com/621947/Screenshot_2019-06-14-12-32-58-112_cn-magic-myself-banner.png)

##### circlePoint Decoration
I only use circlePoint Decoration

![circlePoint_demo](http://kan.027cgb.com/621947/Screenshot_2019-06-14-12-22-30-377_cn-magic-myself-banner.png)

##### circlePoint and text Decoration
I want to show circlePoint and text in banner

![circlePoint_text_demo](http://kan.027cgb.com/621947/Screenshot_2019-06-14-12-31-40-880_cn-magic-myself-banner.png)

