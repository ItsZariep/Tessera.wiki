These patches are intended to go in custom.css

## Sticky right/left pane:

```
#right-container {
	width: 20%;
	padding: 0 0vw 0;
	margin-left: 0vw;
/* Uncomment this if you want sticky behavior
	position: sticky;
	top: 0;
	align-self: flex-start;
*/
}
```

### Center any element in pane:

```
	.search-box /*or your item name*/
	{
		margin: 0 auto;
	}
```

### Add an scroll to top button
html:
```html
<a href="#main-container" class="scrolltotop"></a>
```