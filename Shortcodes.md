Shortcodes are Hugo template fragments that let you embed reusable content or rendered widgets inside a Markdown page. The templates live in `layouts/shortcodes/`.

This page documents every shortcode in the site and how to call it.

## How to call a shortcode

Three call forms exist:

- **Bare** — `{{< name arg="value" >}}` — for shortcodes that have no inner content.
- **Paired** — `{{< name >}}content{{< /name >}}` — for shortcodes that wrap content.
- **Self-closing** — `{{< name arg="value" />}}` — explicit empty form. Hugo requires this whenever the template references `.Inner` but you pass no inner content.

Use the bare form for attribute-only shortcodes; use the paired form only when the shortcode wraps content (`note`, `opendetails`, `tabs`).

## How to add a new shortcode

1. Create `layouts/shortcodes/<name>.html`.
2. Read parameters with `{{ .Get "name" }}` for named arguments, `{{ .Get 0 }}` for positional arguments, or `{{ .Inner }}` for wrapped content.
3. Create `layouts/shortcodes/<name>.md`, which renders the shortcode in the agent-facing Markdown copy of each page (`index.md`). Emit plain Markdown, or nothing for a decorative shortcode such as `icon`. Without this file, Hugo falls back to the `.html` template, and its HTML lands in the Markdown copy.
4. Call the shortcode from any file in `content/`.

If your template uses `.Inner`, callers must close the tag (paired or self-closing). If it does not, the bare form works.

## Table of contents

- [Callouts and notes](#callouts-and-notes) — `alert`, `note`, `beta`
- [Media and embeds](#media-and-embeds) — `audio`, `rumble`, `openapi`
- [Layout and interactivity](#layout-and-interactivity) — `tabs`, `tab`, `opendetails`, `icon`
- [Reusable blurbs](#reusable-blurbs) — `athena`, `attestation`, `brew-upgrade-chainctl`, `chainctl-auth`, `checks-workspaces-help`, `cuda`, `cvss`, `deep-learning`, `distroless`, `free-tier-message`, `hidden-chainctl-commands`, `images`, `images-advanced`, `install_syft`, `jfrog-token`, `libraries-update-hashes-permissions`, `libraries-verify-permissions`, `multistage`, `noproxy`, `sbom`, `spdx`, `technology-preview`, `why_ca`, `wolfi`
- [Package and image mappings](#package-and-image-mappings) — three `package-mappings/*` tables

---

## Callouts and notes

### alert

Renders a Bootstrap-styled callout with an icon. Use it for inline warnings, error messages, success confirmations, or info notes.

**Parameters**

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `context` | no | `info` | One of `info`, `success`, `warning`, `danger`. Controls color and icon. |
| `text` | no | — | Alert text (supports Markdown). Use this *or* inner content. |
| (inner) | no | — | Markdown content if `text` is not set. |

**Example**

```
{{< alert context="danger" text="Error: failed to build layer image: initializing apk: failed to fixate apk world." />}}
```

---

### note

Renders a `Note:` blockquote with Markdown support.

**Parameters**

| Name | Required | Description |
| --- | --- | --- |
| (inner) | yes | Note content. Supports Markdown. |

**Example**

```
{{< note >}}
This presentation was recorded in November 2022. Some commands and configurations have changed since.
{{< /note >}}
```

---

### beta

Marks a feature as in beta. Use this on any page describing a beta-status Chainguard feature.

**Parameters**

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `feature` | no | `This feature` | Name of the feature in beta. |
| `enroll` | no | — | Set to `"true"` to append: "Contact your Chainguard account team to enable it for your organization." |
| `access` | no | — | Free-text scope description. Appends: "Available to `<value>`." |
| `feedback` | no | — | Set to `"true"` to append: "Share feedback with your account team." |

**Examples**

```
{{< beta feature="The Guardener" >}}
{{< beta feature="Policy gates" enroll="true" >}}
{{< beta feature="Private APK Repositories" access="all Chainguard Containers customers" >}}
{{< beta feature="The Requests section" feedback="true" >}}
```

**Notes**

Use `beta` for product status callouts only — not for third-party "beta" mentions, version strings, or descriptions of beta *behavior* (rate limits, page tokens). For features that are nominally GA but still evolving, keep the word "beta" in the callout (legal carries the implication forward) and use the `access` parameter to clarify who can use it.

---

## Media and embeds

### audio

Embeds an HTML5 audio player with a caption.

**Parameters**

| Name | Required | Description |
| --- | --- | --- |
| `src` | yes | URL or path to the audio file. |
| `caption` | no | Caption displayed below the player. |

**Example**

```
{{< audio src="tts-example.wav" caption="Output from the TTS script" >}}
```

---

### rumble

Embeds an interactive image-comparison widget that contrasts two container images side by side.

**Parameters**

| Name | Required | Description |
| --- | --- | --- |
| `title` | no | Title shown above the iframe. |
| `description` | no | Description shown above the iframe. |
| `left` | yes | Image identifier for the left side. |
| `right` | yes | Image identifier for the right side. |

**Example**

```
{{< rumble title="Nginx" description="Comparing the latest official Nginx image with cgr.dev/chainguard/nginx" left="nginx:latest" right="cgr.dev/chainguard/nginx:latest" >}}
```

The widget loads from `/rumble/bar/` and requires the `js/rumble/base.js` module.

---

### openapi

Embeds an OpenAPI specification viewer (Scalar UI) styled to fit Chainguard Docs.

**Parameters**

| Name | Required | Description |
| --- | --- | --- |
| `spec-url` | yes | Path to the OpenAPI/Swagger JSON file. |

**Example**

```
{{< openapi spec-url="/api-v2beta1.json" >}}
```

---

## Layout and interactivity

### tabs

Container for one or more `tab` shortcodes. Renders a horizontal tab strip with a single panel visible at a time. Use it for parallel *alternatives* — several ways to accomplish the same thing — rather than for sequential steps.

**Parameters**

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `label` | no | — | Accessible name for the tab strip, applied as `aria-label` on the `role="tablist"` element. Without it, a screen reader announces the strip with no indication of what the tabs select between. Set it on every group, and especially when one page has more than one. |
| (inner) | yes | — | One or more nested `tab` calls. |

**Example**

````
{{< tabs label="Ways to add a package with Custom Assembly" >}}

{{< tab title="Console" >}}

1. Click **Customize image**, then select the packages to add.
2. Click **Apply changes**.

{{< /tab >}}

{{< tab title="chainctl, interactively" >}}

```shell
chainctl images repos build edit --repo $CONTAINER
```

{{< /tab >}}

{{< /tabs >}}
````

**Three things to know before using tabs**

* **Call `tab` as a container, with the `{{<` and `>}}` delimiters.** The `tab` shortcode renders its inner content as Markdown itself, so numbered lists and fenced code blocks work inside a panel. Don't use the `{{%` and `%}}` delimiters: Hugo renders a percent-form shortcode nested in another shortcode to HTML before its template runs, so the page's agent-facing Markdown copy gets HTML instead of fenced code. Omitting the closing `{{< /tab >}}` fails the build with `shortcode "tab" must be closed or self-closed`. Self-closing it (`{{< tab title="X" />}}`) builds, but produces an empty panel.
* **Tab state is not addressable.** Panel IDs are generated in JavaScript at page load, and nothing reads the URL fragment, so there is no way to link to an individual tab. Avoid tabs in a section that support macros, Kapa answers, or other pages link into. Converting `###` subheadings into tabs also deletes their anchors, so grep `content/` and `layouts/` for inbound links to those slugs first.
* **Tabs shorten the table of contents.** Tab titles are not headings, so they do not appear in the page contents. That is usually the point, but the reader loses the at-a-glance list of options unless something else on the page — a lead-in sentence or a comparison table — provides one.

**Verifying a tab group**

Switching is JavaScript, so a clean build does not prove a group works. Load the page and confirm that exactly one panel is visible, that clicking each tab moves the `hidden` attribute to the other panels, and that the left and right arrow keys move between tabs.

---

### tab

A single tab panel. Only valid as a child of `tabs`. Always call it as a container using the `{{<` and `>}}` delimiters. The shortcode renders its content as Markdown.

**Parameters**

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `title` | yes | — | Display text for the tab button. Rendered as plain text, so Markdown in the title appears literally: write `chainctl, interactively`, not the same string wrapped in backticks. |
| (inner) | yes | — | The panel's Markdown content. |

The first `tab` in a group is the one shown on load. There is no parameter to choose a different one.

See `tabs` above for the full example.

---

### opendetails

Renders a `<details>` element that starts in the expanded state.

**Parameters**

| Name | Position | Required | Description |
| --- | --- | --- | --- |
| Summary | 0 | yes | Clickable header text. |
| Attributes | 1 | no | Extra HTML attributes for the `<details>` element. |
| (inner) | — | yes | Body content. Supports Markdown. |

**Example**

```
{{< opendetails "What is Wolfi?" >}}
Wolfi is a community Linux undistro designed for containers, with first-class supply-chain security.
{{< /opendetails >}}
```

---

### icon

Renders a single Bootstrap Icon inline.

**Parameters**

| Position | Required | Description |
| --- | --- | --- |
| 0 | yes | Bootstrap Icon name. Becomes `bi-<name>`. |

**Example**

```
See the {{< icon "play-circle-fill" >}} video walkthrough.
```

Icons are decorative by default (`aria-hidden="true"`). Do not rely on an icon alone to convey meaning. See [Adding icons to a page](./Adding-icons-to-a-page) for the full guide.

---

## Reusable blurbs

Blurbs are static or lightly parameterized snippets stored in `layouts/shortcodes/blurb/`. Call them with the subdirectory path:

```
{{< blurb/sbom >}}
```

Most blurbs take no parameters and exist to keep recurring explanations consistent across pages.

### blurb/athena

Two paragraphs on how Chainguard Libraries delivers fixed packages through the [Athena](https://www.chainguard.dev/athena) coalition: to Athena members first, and to Chainguard customers after public disclosure. It contains Markdown links, so call it with `{{% %}}`. No parameters.

### blurb/attestation

Explains cryptographic attestations and their role in associating SBOMs and SLSA provenance with container images. No parameters.

### blurb/brew-upgrade-chainctl

Note for readers who installed `chainctl` with Homebrew before November 24, 2026. Their formula stays at version 0.2.407, and `brew upgrade chainctl` fails, so the note links to the steps that move a formula installation to the cask. Place it after any sentence that tells readers to run `brew upgrade chainctl`. Markdown source, so call it with `{{% %}}`. No parameters.

**Example**

```
{{% blurb/brew-upgrade-chainctl %}}
```

### blurb/chainctl-auth

Note that `chainctl auth login` supports other login flows, such as device-code login and assumable identities for CI, with a link to Authentication options.

| Name | Required | Description |
| --- | --- | --- |
| `console` | no | Set to `true` to add a sentence saying the task can also be done in the Chainguard Console. |

**Example**

```
{{< blurb/chainctl-auth console="true" >}}
```

### blurb/checks-workspaces-help

Sentence pointing readers to a channel in the Chainguard community Slack for questions and support, with the invite link. Markdown source.

| Name | Required | Description |
| --- | --- | --- |
| `channel` | yes | Slack channel name without the `#`, such as `checks-questions`. |

**Example**

```
{{% blurb/checks-workspaces-help channel="checks-questions" %}}
```

### blurb/cuda

Explains CUDA setup requirements and links to cloud GPU options (Google Cloud Deep Learning VMs, AWS ML AMIs). No parameters.

### blurb/cvss

Explains CVSS severity bands (Critical, High, Medium, Low) and links to the CVSS v4.0 user guide. No parameters.

### blurb/deep-learning

Explains deep learning, neural networks, and applications such as speech-to-text and generative AI. No parameters.

### blurb/distroless

One-sentence definition of distroless container images. No parameters.

### blurb/free-tier-message

Blockquote announcing the November 2024 free-tier changes for Chainguard Containers. No parameters.

### blurb/hidden-chainctl-commands

Explains that `chainctl` 0.2.390 and earlier don't list `chainctl checks` and `chainctl develop` in `chainctl --help`, although both commands still run. Markdown source. No parameters.

### blurb/images

One-sentence definition of Chainguard Containers (distroless, Wolfi-based, daily rebuilds). No parameters.

### blurb/images-advanced

Section explaining how to extend Chainguard images. Promotes Custom Assembly over ad-hoc `apk add`.

| Name | Required | Description |
| --- | --- | --- |
| `image` | yes | Image name (e.g., `Python`, `Go`, `nginx`) used to build documentation links. |

**Example**

```
{{< blurb/images-advanced image="Python" >}}
```

### blurb/install_syft

Multi-method install guide for Syft (shell script, Homebrew, container). Markdown source. No parameters.

### blurb/jfrog-token

Step-by-step instructions for generating a JFrog Artifactory access token and configuring `docker login`. No parameters.

### blurb/libraries-update-hashes-permissions

Note on the roles `chainctl libraries update-hashes` needs, because it creates a pull token, and how to run it with only a pull role. Markdown source.

| Name | Required | Description |
| --- | --- | --- |
| `ecosystem` | yes | Libraries ecosystem, such as `python` or `javascript`. Used in the role names and in the link to that ecosystem's authentication section. |

**Example**

```
{{% blurb/libraries-update-hashes-permissions ecosystem="python" %}}
```

### blurb/libraries-verify-permissions

Note on the roles `chainctl libraries verify` needs, because it creates a pull token, and how to verify with only a pull role. Markdown source.

| Name | Required | Description |
| --- | --- | --- |
| `ecosystem` | no | Libraries ecosystem, such as `java`. Omit it on pages that cover every ecosystem, and the note names the roles generically. |

**Example**

```
{{% blurb/libraries-verify-permissions ecosystem="java" %}}
```

### blurb/multistage

Explains multi-stage Docker builds and the security benefits of `-dev` vs. production variants. No parameters.

### blurb/noproxy

Troubleshooting steps for enabling HTTP/2 in Zscaler decrypting proxy for use with `chainctl`. No parameters.

### blurb/sbom

Short definition of SBOMs with a link to the longer write-up at `/open-source/sbom/what-is-an-sbom/`. No parameters.

### blurb/spdx

Short definition of the SPDX file format. Markdown source. No parameters.

### blurb/technology-preview

Legal statement that a product is a Technology Preview under the Master Service and License Agreement: not recommended for production, or for personal or regulated data, unless Chainguard authorizes it. Markdown source.

| Name | Required | Description |
| --- | --- | --- |
| `product` | yes | Product name, such as `Chainguard Workspaces`. |

**Example**

```
{{% blurb/technology-preview product="Chainguard Workspaces" %}}
```

### blurb/why_ca

Promotes Custom Assembly over inline `apk add` for extending base images. No parameters.

### blurb/wolfi

One-sentence definition of Wolfi. No parameters.

---

## Package and image mappings

These shortcodes render collapsible tables sourced from `site.Data["package-mappings"]`. They take no parameters.

### package-mappings/debian-packages

Collapsible table mapping Debian package names to Chainguard/Wolfi equivalents.

```
{{< package-mappings/debian-packages >}}
```

### package-mappings/fedora-packages

Collapsible table mapping Fedora package names to Chainguard/Wolfi equivalents.

```
{{< package-mappings/fedora-packages >}}
```

### package-mappings/image-mappings

Collapsible table mapping upstream container image names to Chainguard equivalents.

```
{{< package-mappings/image-mappings >}}
```

To update any of these tables, edit the corresponding YAML or JSON file under `data/package-mappings/`. The shortcode picks up changes on the next build.
