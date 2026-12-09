# Transform
The transform property lets us to translate, rotate, skew, and scale the elements in a webpage.

### Translate
* `translateX` use it to translate the element along the x-axis. A positive value moves the element to the right direction. A negative value moves the element to the left direction.
* `translate-Y` is `translateX` for the y-axis.
* `translate` combination of both `translateX` and `translateY`

### Rotation
* `rotateX` is used to rotate the element along the x-axis. We `deg` unit to specify the amount of degree to rotate.
* `rotateY` is used to rotate the element along the y-axis.
* `rotateZ` is used to rotate the element along the z-axis.

### Scale
We use scale property to increase the size of the element.
* `scaleX` is used to the scale the element along with x-axis. It accepts real numbers as an argument. **1** means 100%.
* `scaleY` is used to the scale the element along with y-axis. 
* `scale` combination of both `scaleX` and `scaleY`.

### Skew
* `skewX` skews the element along x-axis for a specified degree.
* `skewY` skews the element along y-axis for a specified degree.
* `skew` combination of both `skewX` and `skewY`.

We can combine the transform properties.


### Animations
We can create an animation by using the keyframe rules.

```CSS
#item {
    animation-name: slideLeft;
    animation-duration: 1s;
    animation-iteration-count: infinite;
    animation-direction: normal;
    animation-play-state: paused/running;
    animation-timing-function: ease-in-out;
}

@keyframes slideLeft {
    from(transform: translateX(100px))
}

@keyframes slideRight {
    to(transform: translateX(300%))
}

@keyframes slideUp {
    from(transform: translateY(300%))
}

@keyframes slideDown {
    to(transform: translateY(300%))
}

@keyframes rotate {
    100%(transform: rotateX(360deg))
}
```

We can achieve cool effects in the website by declaring animations in the pseudo classes.

### References
[CSS transformations](https://www.youtube.com/watch?v=qdeIy9_fbxE)
[CSS animations video](https://www.youtube.com/watch?v=u_GIT5MJAtc)
