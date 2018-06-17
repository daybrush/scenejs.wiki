# Scene.js
Will CSS animations only be used for "loading", "button coloring", and "moving"? Don't you want to create a dynamic scene(homepage) with CSS? Then use our library(**Scene.js**).

**Scene.js** is a CSS animation-specific library and you can make your homepage a nice animation.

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
}, {selector: ".target"}).play();
```

CSS Animation과 Scene의 차이점은 CSS는 keyframe을 %로 관리하는 방면에 scene은 초(s)단위로 관리한다. 
이번엔 다중 애니메이션 적용의 예를 보자.

## CSS
```css
@keyframes keyframe {
    0% {opacity: 0;}
    100% {opacity: 1;}
}
@keyframes keyframe2 {
    0% {left: 10px;}
    100% {left: 50px;}
}
@-webkit-keyframes keyframe {/* ... */}
@-webkit-keyframes keyframe2 {/* ... */}
.target {
    animation-name: keyframe;
    animation-duration: 4s;
    -webkit-animation-name: keyframe;
    -webkit-animation-duration: 4s;
}
.target2 {
    animation-name: keyframe2;
    animation-duration: 4s;
    -webkit-animation-name: keyframe2;
    -webkit-animation-duration: 4s;
}
```
## Scene.js
```js
new Scene({
    ".target": {
        0: {opacity: 0},
        4: {opacity: 1},
    },
    ".target2": {
        0: {left: "0px"},
        4: {left: "50px"},
    },
}, {selector: true}).play();
```
규모가 커지면 커질수록 CSS는 관리하기 힘들어질 것이다. 또한 크로스브라우징의 비용도 엄청난 영향을 끼칠 것이다. 하지만 Scene.js는 규모가 큰 CSS 애니메이션을 관리하기 쉽고 크로스브라우징 코드를 짤 필요도 없고 불필요한 코드를 줄일 수 있고 애니메이션 동시 제어가 가능하다.


## 2가지 플레이 방법
### Play Javascript
* JS Animation의 장점인 미세한 시간 조절을 할 수 있다는 점이다.
```js
item.play();
```
### Play CSS
* CSS Animation의 장점인 UI Thread와 별개로 작동된다는 점이다.
```js
item.playCSS();
```
### Pause / Stop
```js
// pause
item.pause(); 

// stop
item.stop();

// replay
item.play(); //playCSS();
```


## How to set properties
The property can be set in three types. You can enter values in a convenient way through normal, object or text type.
* normal type
```js
const item = new Scene.SceneItem();

item.set(0, "opacity", 1);
item.set(0, "left", "40px");

item.set(0, "transform", "translate", "10px, 10px");
item.set(0, "transform", "translate(10px, 10px)");
```
* object type
```js
const item = new Scene.SceneItem();
item.set(0, {
    opacity: 1,
    left: "40px",
    transform: {translate: "10px, 10px"},
});
item.set({
    0: {
        opacity: 1,
        left: "40px",
        transform: {translate: "10px, 10px"},
    },
});
```
* text type
```js
const item = new Scene.SceneItem();
item.set(0, "opacity: 1; left: 40px; transform: translate(10px, 10px)");
item.set({
    0: "opacity: 1; left: 40px; transform: translate(10px, 10px)",
});
item.set({
    0: {
        opacity: 1,
        left: "40px",
        transform: "translate(10px, 10px)",
    },
});
```