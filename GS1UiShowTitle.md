## GS1UiShowTitle:

Displays the title of each page and can be easily formatted from one location, using the component's css file. 

Component contains variable 
```ts
@Input() pageTitle:string;
```
that receives the title from a title variable in the parent component
```ts
pageTitle: string = "GS1 Google Analytics List";
```
then displays it on the page
```html
<p>
  {{pageTitle}}
</p>
```