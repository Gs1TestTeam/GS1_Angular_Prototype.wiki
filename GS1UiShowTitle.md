## GS1UiShowTitle:

Displays the title of each page and can be easily formatted from one location, using the component's css file. 

Component contains variable that receives the title from a title variable in the parent component
```ts
@Input() pageTitle:string;
```
then displays it on the page
```html
<p>
  {{pageTitle}}
</p>
```