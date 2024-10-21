## Deployment

- Only `production` and `development` (preview) branches are deployed. Set with `vercel.deploy.sh`.
- `urlState` fn needs the origin url (`NEXT_PUBLIC_APP_URL`) which needs to match the domain it's used in. Couldn't figure out how to get the origin (= protocol & domain) server side so the env variable was created. `NEXT_PUBLIC_APP_URL` is set in `next.config.mjs` to set working origins for each type of deployment in Vercel. **Branch up-to-date urls don't set this properly by design, instead, view the unique URLs**.

## Various notes

- There are slight details applied for iPhone mobile safari. Especially to make the site look better when the "Tab Bar" is used in the iOS Safari settings (I think it's default).
- During loading (`is-loading` class and effect in `App.tsx`) prevents user from scrolling when Splash screen is visible. Class `is-loading` also prevents possible overflow jumps caused by initial scrollbar.
- Using scroll offsets with locomotive-scroll seems to be almost impossible because the elements sometimes jump (e.g. Figure) depending on the vieport height and the elements height. I guess this happens because the elements are not in locomotives "in view" and don't know how to calculate the scroll position before that. Even if using scroll targets, no luck.
- In development, project pages etc. may take a while because of the image generation. After build everything works fine.
- Exit animations work in in `Template.jsx` because `App.jsx` contains `AnimatePresence`
- `Splash.jsx` has CSS animation as starting animation so that it triggers faster. This is especially visible with slow connections. Critical CSS makes this possible.
- If using repeating useInView (`const inView = useInView(ref, 0, false)`) then `animate` prop should be triggered like so `animate={inView ? 'animate' : ''}`. It doesn't work e.g. with `animate={inView ? 'animate' : false}` or `animate={inView && 'animate'}`
- Usage of `var(--vh)` ("viewport height" which contains window height) exists to prevent possible layout jumps in mobile. Jumps could happen `100vh` is used instead. Should consider the new viewport units at some point.
- https://github.com/locomotivemtl/locomotive-scroll/issues/353
- In `Hero.tsx` files there are multiple units (vw, %, rem) used to position elements to proper locations. I'm mentioning this because it might look confusing at first why some elements use percentages and other viewport units.
  - Viewport units (almost always `vw`) are used when the elements position/dimensions should change based on the viewport
  - Percentages (`%`) are used when the element's position should be relative to the Hero's or parent element's dimensions
  - Rems (`rem`) are used to keep the element in somewhat (note that the root font size scales) static position 

## Template transition and AnimatePresence

Template transitions have been tested like in [this article](https://maxschmitt.me/posts/nextjs-page-transitions-framer-motion) with `mode="popLayout"`: see the stripped example below. It worked, however, it created issues with the locomotive-scroll resetting the scroll position (removing the transform from `<div className="Template-inner" data-s-section />`) for the exiting page which is why the current implementation still exists. If the popLayout needs to be added for some reason, the scroll position probably needs to be forced e.g. w/ [WebKitCSSMatrix](https://stackoverflow.com/questions/42267189/how-to-get-value-translatex-by-javascript).

```jsx
// App.jsx
<AnimatePresence mode="popLayout">
  <Component {...pageProps} key={asPath} />
</AnimatePresence>;

// Template.jsx
export const Template = forwardRef((props, forwadedRef) => (
  <m.div ref={forwadedRef} />
));

// some-page.jsx
const Page = forwardRef((props, ref) => <Template ref={ref} />);
export default Page;
```