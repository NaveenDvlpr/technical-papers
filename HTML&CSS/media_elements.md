# Media elements

### image
Using the **img** tag we can add images to a webpage. The img tag is a self closing tag. Screen readers reads the alternative text. We can convert images to links by closing them in an anchor tag.

```HTML
<img src="" width="" height="" alt="alternative text">
```

### Video
We use video element to add videos to an webpage. The src attribute of the video element specifies the path of the video file. We provide the **controls** attribute in the opening tag to provide media controls to the user.

##### Attributes
* src --> absolute path or URL
* controls --> Adds controls
* autoplay --> plays the audio automatically
* loop --> loops the audio
* muted --> mutes the audio
* poster --> adds a thumbnail
* width and height

```HTML
<video src="" height=225px controls></video>
```

### Audio
We audio element to add audio files to the website. We should specigy controls in the opening tag like video element.

##### Attributes
* src
* controls
* autoplay
* muted
* loop
* preload('auto', 'none', 'meta')

### SVG
Scalable Vector Graphics. The svg element is a container used to define scalable vector graphics. These elements are used to create images of vector type. We can have SVG files and use image element to show the SVGs.

```HTML
    <svg width="200" height="200" viewBox = "0 0 200 200">
        <circle cx="100" cy="100" r="80" fill="cornflowerblue" stroke="navy" stroke-width="4" />
    </svg> 
```


### iFrames
iFrame element is used to embed another website in our websites.

```HTML
    <iframe src="url of the website" height="" width=""></iframe>
```

### References
[HTML Media elements video](https://www.youtube.com/watch?v=XZwBNDGuWGU&pp=ygUKaHRtbCBtZWRpYQ%3D%3D)
