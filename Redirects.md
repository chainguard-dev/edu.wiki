## How redirects work

The docs live at www.chainguard.dev/docs, and every redirect is a 301. All of them come from one ordered list of rules, which `layouts/partials/redirect-rules.html` builds from two sources:

- `aliases:` in a page's front matter
- `data/redirects.yaml`, which holds the hand-written rules

The build renders that list twice:

- `public/vercel-config.json` is the routing table for the Vercel project that serves www.chainguard.dev/docs. Previews use the same table, so a preview answers an old URL the same way production does.
- `public/_aliases` is the nginx map for edu.chainguard.dev. That host sends every request to www.chainguard.dev/docs, and it uses the map to send an old path straight to its current page in one hop.

Hugo still writes a meta refresh page for each alias, but the routing rules answer first, so readers and crawlers always get the 301.

Rules are tried in this order, and the first match wins:

1. Exact `path:` rules from `data/redirects.yaml`
2. Aliases, longest first, so a specific alias beats the section above it
3. `regex:` rules from `data/redirects.yaml`, in file order
4. Section landing pages, which send the page's own URL to the section that shows it

Because aliases come before `regex:` rules, a `regex:` rule never runs for a path that an alias already covers.

## Create a redirect

Most moves need only an alias. Say you move the page at `/administration/updates` to `/images/updates`:

1. Move the page's file to the new folder.
2. In the moved page's front matter, add the old path as an alias:

   ```yaml
   aliases:
   - /administration/updates
   ```

Write alias paths without the `/docs` prefix, as existing aliases do.

Add a rule to `data/redirects.yaml` only when no page can carry the alias:

- A removed page or section that has no replacement page in the docs
- A redirect to another host, such as a page on www.chainguard.dev
- A section root that must match only itself, not the pages below it

The header of `data/redirects.yaml` explains the `path` and `regex` rule types. To send one page of a moved section somewhere other than its section, add an alias on the destination page rather than a hand-written rule: the longer alias outranks the section's.

## Check a redirect

- **Preview:** open the old URL on the pull request's Vercel preview. The preview uses production's routing table, so the result you see is the result readers get.
- **CI:** on every pull request, the Nginx Configuration Validation check builds the edu.chainguard.dev image and follows each rule's redirect chain. It fails on a loop, a chain that runs too long, a `Location` with more than one `?`, or a redirect to `http://`. Chains that end in a 404 are listed but don't fail the check.

## Guidelines for using 301 redirects

1. Ask yourself: do we need a redirect? If you're creating an article for the first time, there is likely no reason to include an alias. Only create a redirect if a resource has moved from one URL to another. We all copy front matter, but don't include the alias section by default when creating a new article.
2. For historical reasons, some pages include aliases that name the page's own current location. The build skips these, but they're redundant and not needed.
3. Only use legal URL characters in your aliases. There should not be spaces, semicolons (`;`), or question marks. These characters can break the build or the redirect.
4. Do not redirect from an existing category page. This will cause all articles in that category to be improperly redirected. The only circumstance where a category-level redirect should be created is if a category is deleted or renamed. Aliases on category pages should probably be avoided in general.
5. Bear in mind that moving pages creates a kind of technical debt that we have to carry with us moving forward. Reorganizations will be needed, but we should put effort into the redirect strategy going in. Remember that most pages are accessed from Google or other external links and not from the site navigation.
6. Don't redirect to an irrelevant page. If we delete an article permanently, we should either redirect to an article with a useful connection to the topic or leave the page as a 404. Don't redirect to home.

The important takeaway is that a Hugo alias creates a redirect that Google's crawler and browsers take seriously as a signal that the page has moved. Create redirects sparingly and with consideration.
