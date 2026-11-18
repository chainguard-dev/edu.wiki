In cases that aren't covered by the [official Chainguard Style guide](https://chainguard.atlassian.net/wiki/spaces/Sales/pages/355041291/Chainguard+Written+Style+Guide), Chainguard's Documentation team follows the [Google developer documentation style guide](https://developers.google.com/style) in our written resources.

There are, however, a number of exceptions where we've elected to deviate from Google's style guide. Most of these cases relate to how we render code blocks in our documentation, and these are outlined in the following sections. The other pages in this wiki highlight other exceptions, as well as specific instructions and policies relating to Chainguard Docs.


## Code snippets in written resources

Our documentation involves many code examples throughout learning resources. While we may need to make some assumptions of readers’ knowledge at times, it is important to explain code relevant to the tasks within a given tutorial as much as possible. We do not want to encourage readers to run code that they do not understand well.

We prefer code that we expect readers to execute to be written in blocks so that it is readable. Code should be introduced before the block, and summarized after. Ideally, executed code will have a corresponding output.

For example, if we were to explain the “Hello, World!” program in Python, we may do so in a way similar to the following:

````
We will be creating a small “Hello, World!” program in Python. Here, we will be using the `print()` function to output a string that we pass onto our screen. We’ll be passing the string `'Hello, World!'`, which we can tell is a string by the single quotes on either side of it. If you prefer, in Python you can use double quotes (`"`) instead.

Type the following in your Python interpreter:

```sh
print('Hello, World!')
```

Once you press `ENTER` to run the program, you’ll receive the following output:

```
Hello, World!
```

At this point, the program was executed and you received the output expected from the `print()` statement. You can continue to practice by passing other strings to the function.
````

In this sample, the `print()` function is briefly explained as well as the concept of the string data type. It presents the full code snippet that the writer expects the reader to run, and also provides the expected output so that the reader can ensure that they executed the code correctly. Finally, there is a concluding sentence that explains what has happened and what the reader may like to do next given their new knowledge of this command.

Note that you should never end a section of a tutorial with a code block. There should be introductory and concluding lines in each section to ensure that the reader knows what to expect and understands whether or not they have achieved relevant goals

Additionally, before publishing or submitting a draft for review, always run through each command within the tutorial in order to ensure that everything works as written


## Code Blocks and Labels

The site uses Hugo's Goldmark markdown parser with custom rendering for code blocks. Code blocks support syntax highlighting and optional labels.

### Basic Syntax

Standard markdown fenced code blocks with language specification:

````
```python
print("This code block's label will render as 'Python' with syntax highlighting for Python.")
```
````

You can also leave code blocks unlabeled:

````
```
This code block will not render with a label.
```
````

### Code Block Attributes

Code blocks support two optional attributes:

Title Attribute - Displays a label above the code block (e.g., filename or descriptor):

````
```python {title="hello.py"}
print("Hello, World!")
```
````

Caption Attribute - Displays explanatory text below the code block:

````
```yaml {caption="Example configuration for production environments"}
apiVersion: v1
kind: Service
```
````

### Language Label Normalization

The site automatically normalizes language labels for consistent display:

- Shell variants (bash, sh, shell) → display as "Shell"
    - This is preferred to labels like `Bash`, as `Shell` is more generic and therefore more broadly applicable.
- YAML variants (yaml, yml) → display as "YAML"
- SQL variants (sql, mysql, postgresql, mariadb, postgres) → display as "SQL"
- Other languages → Capitalized (e.g., python → "Python", json → "JSON")

### Automatic Features

Code blocks automatically include:

- Copy button - Appears in the top-right corner with tooltip
- Language indicator - Shows normalized language name
- Expand/collapse - Automatically added for code blocks exceeding 25 lines
- Syntax highlighting - Uses Dracula theme with Highlight.js

### Accessibility

Code blocks are rendered with semantic HTML including:
- aria-labelledby attributes linking titles to code blocks
- Unique IDs generated from title attributes
- data-language and data-lang attributes for programmatic access

### Supported Languages

Syntax highlighting is available for: JavaScript, JSON, Bash, Shell, TOML, INI, YAML, Markdown, PHP, Python, and Go.


## Creating and editing files

We prefer our documentation to be declarative, meaning that readers can follow a given procedure or instruction by copying and pasting the given commands and keeping interaction with the command line to a minimum.

To maintain this declarative approach when a piece of technical content requires readers to create a new file, we default to using the cat command to write text to a file as in this example:


```
cat > sample-policy.yaml <<EOF
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata:
 name: sample-policy
spec:
 images:
 - glob: "ghcr.io/chainguard-dev/*/*"
 - glob: "ghcr.io/chainguard-dev/*"
 - glob: "index.docker.io/*"
 - glob: "index.docker.io/*/*"
 - glob: "cgr.dev/chainguard/**"
 authorities:
 - keyless:
     url: https://fulcio.sigstore.dev
     identities:
       - issuer: "*"
         subject: "*"
EOF
```

In the first line of this example, the `cat` command redirects all of the remaining lines into a file named `sample-policy.yaml` until the content reaches the string `EOF`. Using this approach instead of manually creating a file with a text editor like `vim` or `nano` can help our readers integrate Chainguard’s products with their existing automation systems.

With that said, if a procedure requires you to use a text editor to change an existing file, we default to using `nano` in examples due to its wide install base and beginner-friendly interface.

````
Edit the `sample-policy.yaml` file with your preferred text editor. This example uses `nano`.

```sh
nano sample-policy.yaml
```

After making your changes, save and close the file. If you used `nano` to edit the file, do so by pressing `CTRL + O` and then `CTRL + X`. 
````

Notice that this example doesn’t tell the reader to use `nano` directly. Instead, it presents the text editor as a valid option. It also provides clear instructions for how to save and close a file after editing it with `nano`, which is crucial information for readers who aren’t already familiar with the tool.


## Placeholder values

A placeholder is a value in a command or code sample that readers replace with their own, such as the name of their organization. Chainguard Docs follows [Google's guidance on placeholders](https://developers.google.com/style/placeholders), except where this section says otherwise.

Write placeholders in uppercase, with underscores between words, and wrap each one in double square brackets. Don't add a dollar sign or angle brackets:

````
```shell
chainctl images ls --parent [[ORGANIZATION]]
```
````

The site removes the brackets and shows the name in italics and a different color, so readers can tell which values to replace. This works in prose, inline code, and code blocks. When readers copy a code block, they get the plain name, such as `ORGANIZATION`. The brackets still show in GitHub and in your editor, which is expected.

The site styles a marker only when the name inside it is uppercase letters, digits, and underscores, with no spaces. It leaves `[[organization]]` or `[[ ORGANIZATION ]]` as typed, so check the preview if a placeholder isn't styled.

Name each placeholder for the value it stands for, such as `[[IDENTITY_ID]]` or `[[PULL_TOKEN]]`. Don't use possessive prefixes like `YOUR_` or `MY_`, and don't use names that carry no meaning, like `foo` or `xxx`. Use the same name for the same value throughout a page.

In text, wrap placeholders in backticks as well as brackets. Don't add italics yourself, because the site styles the placeholder for you.

Explain each placeholder the first time it appears on a page, usually in the sentence that introduces the code sample:

```
Replace `[[ORGANIZATION]]` with the name of your Chainguard organization:
```

Mark only values that readers replace. Don't mark real environment variables, column names in command output, or literal values, even when they're uppercase.

### Placeholders and environment variables

Some pages have readers set an environment variable in one step and use it in later commands, so they can copy and paste those commands as written. In those commands, `$VARIABLE` is a real environment variable, not a placeholder, so keep the dollar sign and don't add brackets. Keep the dollar sign for standard variables such as `$HOME` and `$PATH` too.

In the command that sets the variable, the value is the placeholder. Mark it, and give it a different name from the variable, so readers can tell which part to replace:

````
```shell
export ORGANIZATION=[[ORGANIZATION_NAME]]
chainctl images ls --parent $ORGANIZATION
```
````

## Other important style notes

* Never use H1 headings. The largest heading that should appear on a docs page is an H2.