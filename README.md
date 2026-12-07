# abhi-toast

Tiny toast notifications for **React** and **Angular**, built on one shared framework-agnostic core.

| Package | For | Install |
|---|---|---|
| `abhi-toast-react` | React 18+ | `npm i abhi-toast-react` |
| `abhi-toast-angular` | Angular 17+ (standalone + signals) | `npm i abhi-toast-angular` |
| `abhi-toast-core` | Any JS/TS app | `npm i abhi-toast-core` |

Styles are injected automatically. No CSS import needed.

---

## React

```tsx
// App.tsx
import { Toaster, toast } from "abhi-toast-react";

export default function App() {
  return (
    <>
      <Toaster position="top-right" duration={4000} />
      <button onClick={() => toast.success("Saved!")}>Save</button>
    </>
  );
}
```

`toast` works from anywhere (components, API helpers, plain `.ts` files).

## Angular

```ts
// app.component.ts
import { Component, inject } from "@angular/core";
import { ToasterComponent, ToastService } from "abhi-toast-angular";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [ToasterComponent],
  template: `
    <ez-toaster position="top-right" [duration]="4000" />
    <button (click)="save()">Save</button>
  `,
})
export class AppComponent {
  private toast = inject(ToastService);
  save() {
    this.toast.success("Saved!");
  }
}
```

---

## API

```ts
toast("Plain message");
toast.success("Done");
toast.error("Something went wrong", { title: "Error", duration: 6000 });
toast.warning("Careful");
toast.info("FYI", { position: "bottom-center" });

const id = toast.loading("Uploading...");   // stays until updated/dismissed
toast.dismiss(id);
toast.clear();

// Promise helper: loading -> success / error automatically
toast.promise(fetch("/api/save"), {
  loading: "Saving...",
  success: "Saved!",
  error: (err) => `Failed: ${String(err)}`,
});
```

In Angular, use the same methods on `ToastService` (`this.toast.success(...)`, `this.toast.promise(...)`).

### Options

| Option | Type | Default |
|---|---|---|
| `message` | `string` | required |
| `title` | `string` | none |
| `type` | `success \| error \| warning \| info \| loading` | `info` |
| `duration` | `number` ms (`0` = sticky) | `4000` (`loading` is sticky) |
| `position` | `top-left \| top-center \| top-right \| bottom-left \| bottom-center \| bottom-right` | `top-right` |
| `dismissible` | `boolean` | `true` |
| `id` | `string` (reuse to update a toast) | auto |

Hovering a toast pauses its timer.

### Customising colours

Override the CSS variable on any toast type:

```css
.ez-toast-success { --ez-accent: #0ea5e9; }
```

---

## Develop / publish

```bash
pnpm install
pnpm test          # core unit tests
pnpm build         # builds core, react, angular (dist/ in each package)

# publish (log in first: npm login). Order matters.
cd packages/core  && pnpm publish --access public --no-git-checks
cd ../react       && pnpm publish --access public --no-git-checks

# Angular: after core is on npm, change "abhi-toast-core": "workspace:*"
# to "^0.1.0" in packages/angular/package.json, then:
cd ../angular && pnpm build && cd dist && npm publish --access public
```

Build `core` first because the other two depend on it.

## Structure

```
packages/
  core/      store, timers, promise helper, CSS (no framework)
  react/     <Toaster /> + useToasts() + toast
  angular/   <ez-toaster /> + ToastService (signals)
```

MIT
