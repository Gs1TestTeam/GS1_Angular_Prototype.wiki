## GS1UiShowNavigation:

Display GS1 Canada menu (navigation) bar on the top of its website.

## Class Diagram:

![eps01](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/class-diagram-show-nav.jpg)

## Definition of Attributes

|Attributes|type|Description|
|----------|----|-----------|
|displayNames|Array<string>|Define function names in GS1 Canada's menu bar (e.g: ['Analysis View1', 'Analysis View2', 'Analysis View3'])|
|gUrls       |Array<string>|Define function path, which are used in Angular Routing (e.g: ['list1', 'list2', 'list3'])|

## How it works:
The list of navigation items and their links are stored in an array of menuItem classes. A variable 
navList: MenuItem[];
exists in .ts file, it is initialized by a service that provides the array of menuItem classes. Navigation bar content can be changed by editing the array of menuItem classes.

```html
<div class="navigation">
        <div class="container">
            <nav class="navbar yamm navbar-default" role="navigation">
                <div id="navbar-collapse-example" class="navbar-collapse collapse">
                    <ul class="nav navbar-nav" style="overflow: hidden;">
                        <li class="dropdown yamm-fw" routerLinkActive="active" *ngFor="let menuItem of navList;">
                            <a routerLink="{{menuItem.link}}">{{menuItem.name}}</a>
                        </li>
                    </ul>
                </div>
            </nav>
        </div>
</div>
```
## Examples:

**Source Code:**

```ts
import { MenuItem } from './MenuItem';

export const MenuList: MenuItem[] = [
    { name: 'Analysis View1', link: 'list1' },
    { name: 'Analysis View2', link: 'list2' },
    { name: 'Analysis View3', link: 'list3' },
  
];
```

**Output:**

![eps011](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/ex-show-header1.jpg)

**Source Code:**

```ts
import { MenuItem } from './MenuItem';

export const MenuList: MenuItem[] = [
    { name: 'Analysis View1', link: 'list1' },
    { name: 'Analysis View2', link: 'list2' },/* remove 'Analysis View3'*/
];
```

**Output:**

![eps012](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/ex-show-header2.jpg)

