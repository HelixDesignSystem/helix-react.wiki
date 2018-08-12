
## Tech Stack
- ~TypeScript (to distribute centralized type definitions)~
- Deploy to NPM (consume via `import` or `require()`)

## Support
- **Browsers:** IE11, Edge, Firefox, Chrome, Safari
- **Environments:** ES6 (will require bundling in consuming app)
- **React:** v15+

## Standards

### Component Names Should be Without Prefix
Given that the majority of public React component libraries do not prefix their exported components, and the lack of any solid pros/cons of prefixed vs unprefixed (aside from the number of characters to type), it's best to go with the implied industry standard of unprefixed components.

👍 _Do_
```javascript
export class Checkbox extends React.Component { ... }
export class Menu extends React.Component { ... }
```

```javascript
import { Checkbox, Menu } from 'helix-react';
```

👎 _Don't_
```javascript
export class HxCheckbox extends React.Component { ... }
export class HXMenu extends React.Component { ... }
```

```javascript
import { HxCheckbox as Checkbox } from 'helix-react';
import { HXMenu as Menu } from 'helix-react';
```