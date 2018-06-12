# Scene.js

CSS 애니메이션이면 로딩, 버튼의 색깔, 이동만을 의미할 것인가? CSS로 역동적인 장면을 만들어 보고 싶지 않는가? 그러면 우리 라이브러리를 사용하자. 
**Scene.js***는 CSS 애니메이션에 특화된 라이브러리고 당신의 홈페이지를 멋진 애니메이션으로 만들 수 있다.

## CSS
```css
@keyframes keyframe {
    0% {opacity: 0;}
    100% {opacity: 1;}
}
.target {
    animation-name: keyframe;
    animation-duration: 4s;
}
```

## Scene.js
```js
new Scene.SceneItem({
    0: {opacity: 0},
    4: {opacity: 1},
}).setSelector(".target").play();
```


