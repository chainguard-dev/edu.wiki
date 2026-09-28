Tags are used to help users quickly discover resources relevant to their needs. Tags will also be useful for track Academy metrics in the future.

Currently, tags are based on:
* **Content topics** covered in the content, such as tools (Enforce, apko, etc), orgs/standards (OCI, SLSA, etc), and other relevant topics (SBOMs, etc).
* **Content types** represented by the content, such procedural, conceptual, interactive, troubleshooting, etc.

## How to Add Tags

To add tags to a piece of content, add the following line to the file’s front matter:

```
tags: ["Tag1", "Tag2", etc]
```

This line should appear between the draft line and the images line in the front matter.

Write tags in Title Case, keep acronyms uppercase, and leave version numbers as they are. Use four or five tags at most.

For example:

```
...

draft: false
tags: ["Chainguard Containers", "Overview", "Product"]
images: []
menu:
...
```

When applying tags, please make sure they conform to the approved taxonomy so that the tagging logic is consistent. If you’d like to add a new tag or suggest a tag revision, please [create an issue](https://github.com/chainguard-dev/edu/issues/new?template=feature_request.md) describing your justification for the change on this repository.

## Tags Working List

The approved taxonomy lives in the repository, at [TAG_GUIDELINES.md](https://github.com/chainguard-dev/edu/blob/main/TAG_GUIDELINES.md), and a pre-commit check reads from it. Use that list rather than a copy here, which is how this page came to recommend tags the check now warns about.

The check is advisory: it warns and never blocks. It flags a tag outside the approved list, more than five tags on a page, and an all-caps tag that is not a known acronym.

A few tags this page used to list are not in the approved taxonomy, so expect a warning if you use them: FIPS, Policy, policy-controller, Sigstore, TLS, Cheat Sheet, Comic, Interactive, and Workshop Kit, which is now Workshop. "Chainguard Images" is now **Chainguard Containers**.

You can use tags other than the approved ones, but any tag you add should be brief and relevant to more than just one doc.