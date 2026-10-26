# Breadcrumbs

## When to use breadcrumbs?

When we have a page with breadcrumbs.

 

## How to

- Use the `<nav>` element to help screen readers recognize the section as a navigation area.

- Use a short, descriptive aria-label:

  `<nav aria-label="Breadcrumb"> … </nav>`
  - Remember to translate your text to the current language. An appropriate Swedish translation would be: “Länkstig”.

- Since breadcrumbs follow a set order, the links should be placed inside an ordered list (`<ol>`).

- Breadcrumbs often include separators (like “\>”) for looks.
  Make sure these are not read aloud by screen readers (use `aria-hidden="true"` on the separator) if it's a part of the link.

- If a breadcrumb item is a link and it's **visually indicated** as the current page, use the `aria-current="page"` so screen reader users get the same information.

## Why important

The breadcrumb landmark should be easy to identify and locate with assistive technologies.

 

## WCAG

[1.3.1 Info and Relationships](https://www.w3.org/TR/WCAG22/#info-and-relationships)
[2.4.1 Bypass Blocks](https://www.w3.org/TR/WCAG22/#bypass-blocks)
[4.1.2 Name, Role, Value](https://www.w3.org/TR/WCAG22/#name-role-value)

 

## Resources

<https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/examples/breadcrumb/> 