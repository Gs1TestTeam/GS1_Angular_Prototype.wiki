## GS1UiShowNavigation:

Display GS1 Canada menu (navigation) bar on the top of its website.

## Class Diagram:

![eps01](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/class-diagram-show-nav.jpg)

## Definition of Attributes

|Attributes|type|Description|
|----------|----|-----------|
|displayNames|Array<string>|Define function names in GS1 Canada's menu bar (e.g: ['Analysis View1', 'Analysis View2', 'Analysis View3'])|
|gUrls       |Array<string>|Define function path, which are used in Angular Routing (e.g: ['list1', 'list2', 'list3'])|

## Examples:

**Source Code:**

```ts

import { MenuItem } from './MenuItem';

export const MenuList: MenuItem[] = [
    { name: 'Analysis View #1', link: 'list1' },
    { name: 'Analysis View #2', link: 'list2' },
    { name: 'Analysis View #3', link: 'list3' },
  
];
```

**Output:**

![eps011](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/ex-show-header1.jpg)

**Source Code:**

```html
<app-gs1-ui-show-navigation
    [displayN]  = "['Analysis View1', 'Analysis View2']" <-- remove 'Analysis View3'
    [gUrl]      = "['list1', 'list2']" <-- remove 'list3'
>
</app-gs1-ui-show-navigation>
```

**Output:**

![eps012](https://github.com/Gs1TestTeam/GS1_Angular_Prototype/blob/master/src/assets/image/ex-show-header2.jpg)

