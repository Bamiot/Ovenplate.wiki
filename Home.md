# VSCode Snippets

## twc - Tailwind Classname

```tsx
<div className={cn()}></div>
```

# localPath lib

```js
import { usePathname } from "next/navigation";
import { getPathnameWithoutLocale, getLocale } from "@/lib/localPath";

// e.g. with /fr/page
const locale = getLocale(usePathname()); // fr
const pathnameWithoutLocale = getPathnameWithoutLocale(usePathname()); // /page
```
