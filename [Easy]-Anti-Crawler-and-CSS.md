# Intro

Lots of companies use IP restriction to make their systems crawler-proof. However, as proxies become less and less expensive, this method does not seem to be an impediment of crawler designers. Now, a new method goes viral, which is to use CSS instead plain texts to represent content. Sounds astonishing? That is indeed what I feel when I met it in some Chinese websites. 

# How to make it
The way of implementing this method is to use a graph containing 26 letters and whatever characters you want. Then, use following CSS to cut the graph. Hmmm, you know what I mean.

```css
.characterA {
    overflow: hidden;
    height: 2px;
    width: 3px;
}
```
or

```css
.characterA {
    clip: rect(1px, 3px, 2px, 2px);
}
```
and use it to show character A by

```html
<img src="graph url" class="characterA"/>
```

# How to break it
#### Method 1
1. Download the picture and cut it according to the value presented in css code
2. Use ML (CNN+MNIST) to identify the characters 
3. Done

*Cons*  
May lead to error when met special chars like *&^

#### Method 2
1. Build a mapping between values in css code to character it represent
2. Identify characters by find the mapping
3. Done

*Cons*  
When the website has minor changes in the value in different places, this would not work.

