# Cookie banners

## What is cookie banners?

Cookie banners appear as a modal, i.e. navigation is limited to the area itself and the background (the ancestors and siblings of the modal) is hidden, until it's either dismissed, declined or accepted.

We often use a third party as our cookie consent provider. In those cases, it's up to the providers to make the component accessible. While it's also up to our customers to set requirements for our third parties. That's not to say that the cookie banner shouldn't be tested. The customer may need our help to determine if the third-party component is accessible or not. And we need to do what we can to implement them correctly. 

 

## When to use?

For all sites that presents a cookie banner.

 

## How to

When implementing cookie consent banners, consider the following to at least ensure all users can interact with the banner. 

- The cookie banner should be the first element to receive tab focus.

- If your banner is a _modal dialog_, add `aria-modal="true"` to let assistive technology know that the banner traps tab focus.
  - Use `<dialog>`, `role="alertdialog"` or `role="dialog"` for modals. 

- When closing the cookie banner, by accepting or rejecting, manage focus and place it at top of the page.

## Why important

Cookie banners are often the first element that the user interacts with on the site. Therefore, it's important that the all users can complete the banners options and proceed to the site.

 

## WCAG

[2.4.3 Focus Order](https://www.w3.org/TR/WCAG22/#focus-order)

[2.1.1 Keyboard](https://www.w3.org/TR/WCAG22/#keyboard)

 

## Resources

<https://techservicesillinois.github.io/accessibility/examples/notice/index.html#main>
<https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-modal> 

 

 