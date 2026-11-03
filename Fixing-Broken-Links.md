The resources in Chainguard Docs include many links, both external URLs and relative links. These help to provide readers with additional resources and context, as well as improving discoverability of our own documentation.

With so many links, it's bound to happen that some will eventually break. Broken links damage the user experience by sending readers to dead ends instead of the information they need. They erode trust in documentation quality and can make Chainguard appear unmaintained or unreliable. Search engines penalize sites with high rates of broken outbound and internal links, reducing organic discoverability of our content. Catching and fixing them regularly keeps the docs accurate as upstream projects rename pages and reorganize their sites. It also reflects Chainguard's commitment to maintaining high-quality documentation.


## `chainlink`

`chainlink`, our link-checking tool, can be found in the [tools directory](https://github.com/chainguard-dev/edu/tree/main/tools/chainlink) of the `edu` repo.

This tool is configured to run every day and, if it finds any broken links, it reports them in an issue ([example](https://github.com/chainguard-dev/edu/issues/3253)).

Currently, `chainlink` produces a great deal of noise, and not every link it reports is actually broken. For instance, sometimes if a site takes too long to respond the URL is reported in the `chainlink` GitHub issue.

Rather than testing each link it reports manually, you can use a Claude Code skill that tests the reported links. Any links that are actually broken are then replaced or removed.


## Mark's `/check-urls` Claude skill

The following is the Claude skill Mark uses to check URLs. Feel free to use it yourself or develop your own:

````
---
name: check-urls
description: Check a list of URLs for 404s or other broken links. The list is in YAML format with url and files fields, pasted directly into the prompt. Use when the user wants to verify links in documentation.
allowed-tools: Bash(curl *), Bash(git *)
---

Check the URLs pasted into this conversation for broken links.

## Step 1: Detect the base URL for relative links

Remote URL: !`git remote get-url origin 2>/dev/null || echo "unknown"`

Based on the remote URL:
- If the remote is `chainguard-dev/edu` or `chainguard-images/images-private`, the base URL for relative links (those starting with `/`) is `https://www.chainguard.dev/docs`

## Step 2: Parse the URL list

The user has pasted a list in this format:

```yaml
- url: https://example.com/some-page
  files:
    - ../../content/some/file.md
- url: /relative/path
  files:
    - ../../content/another/file.md
```

Extract each `url:` value and its associated `files:` list.

## Step 3: Check each URL

Write and run a bash script that:

1. Takes the extracted URLs as input
2. For relative URLs (starting with `/`), prepends `https://www.chainguard.dev/docs`
3. Checks each URL with curl:
   ```bash
   curl -s -o /dev/null -w "%{http_code}" --max-time 15 -L "URL_HERE"
   ```
4. Considers a URL broken if the status code is 404, 0 (connection failure), or any other 4xx/5xx — except 401, which may indicate a legitimately auth-gated page
5. Tracks which files reference each broken URL

Run checks sequentially to avoid rate limiting.

## Step 4: Report results

**Broken URLs:**
For each broken URL, show:
- The URL and HTTP status code
- The files that reference it

**Summary:**
- Total URLs checked
- Number broken
- Number OK

If no broken URLs are found, say so clearly.
````

### Directions: 

1. Open the automated GitHub issue that reports broken links in the   
  edu repo.
2. Copy the YAML block from the issue — it looks like this:           
    - url: https://example.com/some-page                                  
      files:
        - ../../content/some/file.md                                      
    - url: /relative/path                                               
      files:
        - ../../content/another/file.md                                   
3. Invoke the skill and paste the YAML directly in the same message:
  /check-urls <paste YAML here>                                                   
                                                                        
  The skill resolves relative URLs (starting with /) to                 
  https://www.chainguard.dev/docs, curls each URL sequentially to avoid rate
  limiting, and reports which URLs are broken along with the files that 
  reference them. 401s are treated as OK (auth-gated pages).