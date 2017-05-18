# react-carousel
## Components
### Image
#### Example
```jsx
// simple image
<Image src="some.jpg" />

// simple image supplying our own loader instead of the default text "loading..."
<Image 
    src="some.jpg" 
    renderLoader={() => <span className="spinner" />}
/>

// simple image, adding in our own onLoad callback 
<Image
    src="some.jpg"
    onLoad={() => (alert('Loaded!'))
/>
```


