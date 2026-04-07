# Adding icons to a page

This site has [Bootstrap Icons](https://icons.getbootstrap.com/) available sitewide. Bootstrap Icons is an open-source icon library with over 2,000 icons covering common UI needs.

## Finding an icon

Browse or search the [Bootstrap Icons library](https://icons.getbootstrap.com/) to find the icon you want. Each icon has a name displayed beneath it — for example, `play-circle-fill`, `shield-check`, or `arrow-down-circle`. This is the value you'll use in your content.

## Adding an icon to a page

Because raw HTML can't be written directly in markdown, the site provides an `icon` shortcode. Use it like this:

```markdown
{{</* icon "play-circle-fill" */>}}
```

Replace `play-circle-fill` with the name of whichever icon you found on the Bootstrap Icons site. The icon renders inline, so it can be placed within a sentence, a heading, a list item, or anywhere else in your content.

## Examples

```markdown
See the {{</* icon "play-circle-fill" */>}} video walkthrough for more details.

### Prerequisites {{</* icon "shield-check" */>}}

- Step one {{</* icon "arrow-right" */>}}
```

## Notes

- Icon names on the Bootstrap Icons site match exactly what you pass to the shortcode — no modifications needed.
- Icons are decorative by default (`aria-hidden="true"`), so screen readers will skip them. Do not use an icon as the sole means of conveying information.
- The site currently uses Bootstrap Icons v1.10.5. If an icon you find on the Bootstrap Icons site isn't rendering, it may have been added in a later version.
