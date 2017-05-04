### Type component
Get angular component type

### Usage
Create component that will use DynamicComponentClass and create new DynamicComponent and use component type instead of any
```typescript
// default.component.ts

import { Component, ComponentFactoryResolver } from '@angular/core';

import { component, DynamicComponentClass } from '@ngx-core/common';
import { DynamicComponent } from './dynamic.component'

@Component({
  selector: 'default-component',
  template: '<div #container></div>' // create #container variable
})
export class DefaultComponent extends DynamicComponentClass {
  public model = {};
  public key = 'notdefined';

  constructor(componentFactoryResolver: ComponentFactoryResolver) {
    super(componentFactoryResolver);
  }

  public create(component: component): void { // <--- use component type instead of any
    this._create(component);
  }
}

```