## Images 

### Decorative Images 
- https://www.w3.org/WAI/tutorials/images/decorative/
- https://www.oomphinc.com/notes/2019/01/images-alt-tags-out-loud-experience-oomph-inc/

```html 
# empty alt and aria-hidden is best (see oomphinc link). 
<img src="topinfo_bg.png" alt="" aria-hidden="true" />

# role="presentation" is not as widely supported as using a 
# null alt attribute.
<img src="topinfo_bg.png" role="presentation">
```

## Colors 

#### Contrast 

Text elements must have sufficient color contrast against the background. To test colors: 
[https://dequeuniversity.com/rules/axe/2.2/color-contrast?application=lighthouse](https://dequeuniversity.com/rules/axe/2.2/color-contrast?application=lighthouse)