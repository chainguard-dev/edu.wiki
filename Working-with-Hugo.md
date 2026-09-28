## Hugo front matter

Chainguard Academy runs as a static Hugo site. As such, each page of content on the site must begin with what's called [Hugo front matter](https://gohugo.io/content-management/front-matter/). Front matter allows you to add special metadata about a given page. 

A typical front matter section looks like this:

````
---
title: "How to port a sample application to Chainguard Containers"
linktitle: "Porting an application"
type: "article"
description: "A primer on how to migrate to Chainguard Containers"
lead: "A primer on how to migrate to Chainguard Containers"
date: 2022-09-01T08:49:31+00:00
lastmod: 2024-03-29T19:42:31+00:00
draft: false
tags: ["Chainguard Containers", "Procedural", "Migration"]
images: []
menu:
  docs:
	parent: "getting-started"
weight: 20
toc: true
---
````

The following should be in every page's front matter:

* `title`: The title of the given doc. The value should be in quotes and written in sentence case — capitalize the first word and any proper nouns, and nothing else. See [Titles, LinkTitles, and Identifiers](https://github.com/chainguard-dev/edu/wiki/Titles,-LinkTitles,-and-Identifiers).
* `linktitle`: The "short title" of a given doc that appears in the left-hand navigation menu, also in sentence case. If no linktitle is given, Hugo will default to using the full title in places where the linktitle would appear.
* `type`: We only have one "[content type](https://gohugo.io/getting-started/glossary/#content-type)" defined for Chainguard Academy. This field should always be set to `article`.
* `description`: A brief, one- or two-sentence description of the resource.
* `date`: A timestamp showing the date of initial publication.
* `lastmod`: A timestamp of the most recent edit to the page.

> **Note**: You should only update the `lastmod` field of a resource's front matter when it has been fully reviewed and tech tested. Otherwise, it can mess with our automated maintenance reporting.

* `draft`: If sent to `true`, the resource will be hidden from view when published to Academy. This should generally be set to `false`.
* `tags`: The tags with which to associate the given resource. Use four or five at most, and choose them from the approved taxonomy in [TAG_GUIDELINES.md](https://github.com/chainguard-dev/edu/blob/main/TAG_GUIDELINES.md). Write tags in Title Case, keeping acronyms uppercase and version numbers as they are: `tags: ["Chainguard Containers", "FAQ", "PCI DSS 4.0"]`. A pre-commit check warns about tags outside the approved list, more than five tags, and all-caps tags that are not acronyms.
* `menu`: If set, Hugo adds the page to the given menu or menus.
* `weight`: This is the "weight" of content pages in the lefthand nav, higher weights appear lower in lists. Write it as a plain decimal, never with a leading zero. See [Page weights](#page-weights).
* `toc`: This should almost always be set to `true` - this will allow a table of contents to appear at the right side of the resource.


## Organizing resources in Hugo

Chainguard Academy resources are organized based on their location within the Hugo filesystem in the `content/` directory. Each piece of content should reside in what we refer to as "buckets"

You can organize resources within the same bucket by assigning them a `weight` value in the Hugo front matter. Docs with higher weights will appear lower in, say, the left-hand navigation menu.

It often makes sense to organize docs in Alphabetical order (as in the case of our [Compatibility guides](https://edu.chainguard.dev/chainguard/containers/migration/compatibility/)) but other times we may want to sort docs for different purposes. For example, docs in the [Using and deploying](https://edu.chainguard.dev/chainguard/containers/using-and-deploying/) bucket are sorted by what we think readers will want to know first.

### Page weights

Write a weight as a plain decimal, never with a leading zero:

```
weight: 30
```

A leading zero changes the value Hugo sorts on. YAML reads `010` as octal, so that page sorts as 8 rather than 10. A leading-zero weight containing an 8 or a 9 is not valid octal at all, so YAML reads it as a string, Hugo treats the page as unweighted, and the page drops to the bottom of its section. A pre-commit check rejects leading zeros, so a commit that introduces one fails before it lands.

Weights across the site step by tens, which leaves room to insert a page between two neighbors. To place a new page, read the weights of the pages around it and pick a value between them. Two pages can share a weight; the more recent one sorts first.

A page's weight positions it among its siblings only. The weight in a section's `_index.md` positions that whole section within its parent, so a section and the pages inside it are numbered independently.