# Documentation

## End-User License Agreement (EULA)

By using this software, you agree to the terms and conditions outlined in the [End-User License Agreement](https://www.xtatix.io/agreements/license).
For details, please read the full EULA document provided in this repository.

---

## What is Xtatix?

![Preview](https://github.com/xtatixone/vscode/raw/HEAD/preview.png)

Xtatix is a constraint-driven CSS build-time kernel designed to be the foundational engine for building custom CSS frameworks. Rather than being a traditional CSS framework loaded with predefined classes, Xtatix provides a powerful structural abstraction that preserves the full flexibility of vanilla CSS while adding native dependency management and modular composition. It works seamlessly across any text-based environment, is framework agnostic, and integrates effortlessly with existing design systems and token libraries.

By focusing on modular style blocks, logical constraint-based syntax, and automatic cascading and dependency resolution, Xtatix empowers teams to build maintainable, predictable, and optimized stylesheets tailored precisely to their project needs.

## Why Use Xtatix?

Xtatix strikes a careful balance between raw flexibility and developer experience without sacrificing either. It:

- Enables fully customizable framework creation with minimal initial setup, reducing context switching between CSS and HTML.
- Resolves style dependencies and cascading order natively at build time, minimizing manual overrides and conflicts.
- Supports reusable modular blocks that grow with your application, eliminating brittle selectors and tangled overrides.
- Delivers production-ready optimized builds with debloated, dependency-aware styles for faster and cleaner deployment.
- Acts as a robust kernel platform, giving you complete control and transparency while providing structural best practices and optimization out of the box.

In short, Xtatix is the essential, extensible core upon which efficient, scalable, and maintainable CSS frameworks can be built—offering the power and performance that modern design systems and large-scale projects demand.

# 0.0 Xtatix Client

The extension connects to language servers in this fallback order:

- Locally installed in the workspace directory
- Globally installed on the system
- Built-in language instance bundled with the extension

In `./xtatix/configure.jsonc` | `environment`, determines the css completion provider in composition blocks.
	
## Status bar Widget

- Hover to find Sandbox-Url.
- Click on widget to see essential links and and Cli commands.
- Displays if focused editor file is being watched and error count.

> Run `Preview` or `Debug`, command from widget palttte before proceeding further.

## Practice Element

Use this code block as your workspace to try out features.

```html
<summon 
demo$button="
	= tx$weight-600 border-none cursor-pointer;
	--button_radius: 0.75em;
	--button_color: #e8e8e8;
	--button_outline_color: #000000;
	font-size: 17px;
	border-radius: var(--button_radius);
	background: var(--button_outline_color);
	& > span {
		= tfx$duration-100 d-flex px-6 py-4 mod$-translate-y-6;
		box-sizing: border-box;
		border: 2px solid var(--button_outline_color);
		border-radius: var(--button_radius);
		background: var(--button_color);
		color: var(--button_outline_color);
	}
	&:hover > span {
		= mod$-translate-y-8;
	}
	&:active > span {
		= mod$translate-y-0;
	}
	&[x-preset-]& {
		&[1] {
			--button_color: #ffe17d;
			--button_outline_color: #491505;
		}
		&[2] {
			--button_color: #b3fff9;
			--button_outline_color: #495f7a;
		}
	}
"
x-preset-1
> 
    <span> Click Me </span>
</summon>

<button class="=demo$button">
</button>

```
Inspiration: https://uiverse.io/Voxybuns/lucky-fireant-71

## Shortcuts

### SandBox: `[ ctrl + alt + x ]`

- Put cursor on a symclass here `demo$buttom` instance and trigger event.
- Change attribute `x-preset-1` to `x-preset-2`, to observe live udpates.
- In the sandbox webview panal few tools are available try out those.

### Formating: `[ alt + shift + x ]`

- The extension formats Xtatix-Composition Blocks in the focused file on first trigger.
- Subsequent triggers toggle the nearest folding range across the entire file, not just composition blocks.

### Source/Target Switch: `[ ctrl + alt + shift + x ]`

- Toggle between files in the source and target directories with a one-to-one mapping.
- This feature will not work for `*.xtatix` files, given the fact compilation doesnot produce source files.

### Template Import: `[ alt + x ]`

- Import available templates for the symclass at the active cursor position, appending them to the current HTML tag.
- In practice: Change `class=""` to `class="=demo$button"`, hover over preferred symclass and trigger the event, the template snippet imports after the current tag scope.
- This is especially useful for complex, highly structured compound components, allowing you to build and iterate from there

### Goto Source: `[ F12 ]` / `[ ctrl + (left-click over symclass) ]`

- Redirects to location of declaration.

## Language support

- Files of extensions `.xtatix` is treated as markdown.
- Support for `@--attach` and `@--assign` directives css files.
- Tooltips with information, on watching attributes, symbolic classes and hashrules.
- Block recognitions, folding range detection, color pallete and syntax highliting for Xtatix Composition blocks.
- Color picker palettes: `rgb`, `rgba`, `hsl`, `hsla`, `lch`, `oklch`, `lab`, `oklab`, `hex`

### Developer Assistance

## Real-time diagnostics.

- Declararion collition of symclasses as errors.
- Invalid use of hashrules as warnings.

## Intellisense and autocomplete.

- Symbolc classes: Across file on valid trigger.
- Hashrules: on `&` or `#`(have a chance to not get triggered in case of collition with other extensions), for tag attributes.
- Variables: Resolved from complete active tag-scope.
- Attributes: Varient attributes derived from tag-scope.
# 1.0 Hash Loaders

> - Use sandbox for preview. Cursor on symclass and trigger. [ `ctrl` + `alt` + `x` ]  
> - Start live compilation using `xtatix preview -w` or `xtatix debug -w`.  
> - Toggle b/w input & ouput using [ `ctrl` + `alt` + `shift` + `x` ] 

---

The Hash Loader operator dynamically imports unique hashes for files, enabling their seamless use as identifiers in HTML attributes, CSS styles, and JavaScript code for efficient tracking and updates.

## Watch Attributes Configuration

Define which HTML attributes should watch for hashes based on file extensions. For example, to watch class and id attributes in HTML files, use this configuration:

```json
"extensions": { "html": [ "class", "id" ] }
```
This setup allows the Hash Loader to recognize and link hashes within those attributes automatically.

## Using Hashes in Watch Attributes

Place hashes directly as values in watched attributes by prefixing them with `#`:

```xml
<section id="#reg-id" class="#reg-class">
```
This links the hash dynamically to the HTML elements for tracking or live updates, enabling reactive styling or scripting tied to these unique identifiers.

### Using Hashes Outside Watch Attributes

When using hashes in other places like JavaScript, CSS, or non-watched attributes, prefix the hash follower with a backslash `\` to escape it, ensuring valid usage without conflicts:

```html
<div onload="func('\#reg-id')">

<style>
  .\#reg-class { ... }  
</style>

<script>
  const id = "\#reg-id";
  const className = "\#reg-class";

  const className = ".\#unreg-class";
  // Note: Unregistered hashes like ".\#unreg-class" will not appear in the rendered output.

  function func(str) {
    // Your function implementation
  }
</script>
```

Using this escaping keeps hashes valid across different contexts whether in HTML, styles, or scripts.

### Additional Tips

- Always escape hashes with `\#` outside watch attribute values.
- Use shortcuts like `Ctrl + Alt + Shift + X` to view the processed output of your source file with hashes applied.

This method ensures consistency and correctness when importing and using unique identifiers across your project files.
# 2.0 Class Loaders

> - Use sandbox for preview. Cursor on symclass and trigger. [ `ctrl` + `alt` + `x` ]  
> - Start live compilation using `xtatix preview -w` or `xtatix debug -w`.  
> - Toggle b/w input + ouput using [ `ctrl` + `alt` + `shift` + `x` ] 

---

> ### Sym-classes include:
> - Classes from your **configured flavor**
> - **Custom classes** you create yourself
> - Classes available in **[Libraries Setup](../xtatix/libraries/index.md)**
> - **Components** declared in target folders

Class Loaders are special operators in Xtatix that signal the use of symbolic classes (sym-classes) within watch attributes. They distinguish sym-classes from conventional CSS classes, enabling their simultaneous use without conflicts or style collisions in complex projects.

Unlike traditional CSS cascading, which applies styles globally, Class Loaders implement localized cascade control rules at the element level. This allows developers to precisely layer and control how sym-classes interact with each other and with existing styles, eliminating global cascade conflicts.

### Core Concept

Class Loaders create scoped cascade layers within an individual HTML element, applied in a strict sequence during compilation:

> Scattered (~) > Ordered (+) > Final (=)

Each variant represents a distinct cascade layer:

- **Scattered (~):** Utility and atomic classes applied first, in a non-deterministic order.
- **Ordered (+):** Classes applied after scattered, with explicit order-based control.
- **Final (=):** Classes applied last, typically for dynamic or externally controlled styles.

### Practical Cascade Flow

```html
<p class="~atomic +component =dynamic-prop">
  <!-- 
    1. `~` classes load first (atomic utilities, no strict cascade)
    2. `+` classes override next based on declared order (component-level styles)
    3. `=` classes apply last and have final precedence (dynamic props or conditional styles)
  -->
</p>
```

### Real-World Use Cases

- `~`: For atomic utilities such as padding and margins where no precise cascade ordering is needed.
- `+`: For component styles that require explicit override control.
- `=`: For state or property-driven styles in frameworks that need last-layer authority.

> Enable `Project theme` option in the sandbox toolbar enables global design tokens from your current design system, so turn it on to see live changes.

## Scattered Class Loader (`~`)

The Scattered Class Loader (`~`) applies utility and atomic classes in a non-deterministic way. It avoids reliable style cascading, especially in complex or deeply nested components, providing low-specificity control without predictable inheritance.

### Key Limitations
- Does not cascade styles reliably in nested components, making inheritance unpredictable.
- Styles may change continuously due to this unpredictable loading behavior.

### Syntax and Usage
- Prefix sym-classes with a backslash when used outside watch attribute values: `\~`.

```html
<summon class-loader$scattered>
    <p class="~tx$size-h1 ~tx$size-h2" onload="func('\~align-center')">Paragraph</p>
</summon>
<p class="~tx$size-h1 ~tx$size-h2" onload="func('\~align-center')">Paragraph</p>
<script>
    const classname = `\~tx$size-h1`;
</script>
```
Escape the tilde in JavaScript template literals or event handlers to maintain functionality.

### When to Use

- Best suited for utilities and atomic classes that do not overlap.
- Avoid using it when stable or nested style propagation is required.

> The append class loader is a special variant of the scattered class loader that uses the & operator. Instead of only applying classes, it also appends the associated staple snippet to the end of the tag, making it especially useful for importing symbols. Which will be explained in [dependacy](./5.0-depedancy.md) in detail.

## Ordered Class Loader (`+`)

The Ordered Class Loader (+) applies classes after scattered classes, allowing explicit control over cascading order within a single element.

### Usage Restrictions

- This operator can only be used inside the values of HTML tag attributes.
- It cannot be used outside tag attributes (e.g., in JavaScript or styles).

### Example

```html
<summon class-loader$ordered>
    <p class="~tx$size-h1 ~tx$size-h2 +tx$size-h3 +tx$size-h2" onload="func('\!align-center')">Paragraph</p>
</summon>
<p class="~tx$size-h1 ~tx$size-h2 +tx$size-h2 +tx$size-h3" onload="func('\!align-center')">Paragraph</p>
<script>
    const classname = `\=tx$size-h1`; // Operator not allowed outside tag attributes
</script>
```

### Cascading Behavior

- The cascade follows the exact order of classes within the attribute's value.
- Classes with `+` are applied after scattered ~ classes, overriding them if necessary.
- In the example, `tx$size-h2` applied with `+` comes last and thus takes precedence.

### When to Use

- Use to control precisely which styles override others within the same element.
- Handy when combining conflicting utility classes or higher order component classes, to make style application predictable.

## Final Class Loader (`=`)

The Final Class Loader operator `=` applies classes after both scattered `~` and ordered `+` classes, but it does not provide explicit control over the cascading order.

### Usage and Syntax

- It is used inside tag attribute values.
- Outside watch attribute values (e.g. JavaScript), escape with a backslash: `\=`.

```html
<summon class-loader$final>
     <p class="~tx$size-h1 ~tx$size-h2 +tx$size-h3 =tx$size-h4 =tx$size-h5"> paragraph </p>
</summon>
<p class="~tx$size-h1 ~tx$size-h2 +tx$size-h3 =tx$size-h4 =tx$size-h5"> paragraph </p>
<script>
    const classname = `\=tx$size-h1`;
</script>
```

### Behavior

- The final classes are applied last and may cause continuous style changes due to their unpredictable cascading.
- The cascade order is less explicit compared to the Ordered Class Loader.

### When to Use

- Ideal for external actions that come from outside the element's usual style scope, such as prop passing in JavaScript frameworks.
- Useful for conditional logic where styles are applied dynamically and may change frequently.
- This loader helps handle dynamic styling situations where final overrides are necessary but strict cascading order control is not required.
# 3.0 Composing components

> <summon> ... </summon> is a special tag to create components in isolation, and keep a base template for smoother workflows.  
> It will be discussed later with other [Custom tags](./4.0-custom-tags.md).

## Symbolic Class Syntax

A symbolic class (sym-class) is structured as:

``` 
{cluster}{scope-op}{identifier}
```
 **cluster**: A collection or group of classes. Use characters `A-Z`, `a-z`, `0-9`, and `-`.
  - Use `-` or `_` only to delegate to an open cluster at declaration; it will be hidden elsewhere.
- **scope-op**: Defines the access scope of the styles.
  - `$` for **Local** scope: styles are available only within the declared file.
  - `$$` for **Global** scope: styles are available across all valid files in target folders.
- **identifier**: Specific name within the cluster, consisting of `A-Z`, `a-z`, `0-9`, and `-`.

## External Grouping for Compositions

When composing styles, you can wrap groups externally using any of these delimiters to avoid conflicts:

- Backticks: `` ` ... ` ``
- Square brackets: `[ ... ]`
- Curly braces: `{ ... }`
- Parentheses: `( ... )`
- Single quotes: `' ... '`
- Double quotes: `" ... "`

**Note:** Avoid using the same type of quotes internally and externally to prevent parsing issues.

## Composing a Sym-Class

### Compose Operators

Xtatix provides two compose operators as replacements for traditional CSS composition directives:

- `=` (equivalent to `@--assign`): Merges and flattens the provided sym-classes.
- `~` (equivalent to `@--attach`): Creates a dependency node to the referenced sym-classes.

Both produce the same final CSS output. They coexist for developer convenience and clarity.

### Example Usage

```html
<!-- 
    cluster    = "demo"
    scope      = "local"
    identifier = "button"
-->
<summon 
demo$$button="
	= tx$weight-600 border-none cursor-pointer px-0 py-0;
	--button_radius: 0.75em;
	--button_color: #e8e8e8;
	--button_outline_color: #000000;
	font-size: 17px;
	border-radius: var(--button_radius);
	background: var(--button_outline_color);
	& > span {
		= tfx$duration-100 d-flex px-6 py-4 mod$-translate-y-6;
		box-sizing: border-box;
		border: 2px solid var(--button_outline_color);
		border-radius: var(--button_radius);
		background: var(--button_color);
		color: var(--button_outline_color);
	}
	&:hover > span {
		= mod$-translate-y-8;
	}
	&:active > span {
		= mod$translate-y-0;
	}
"
> <!-- Template follows -->
    <span> Click Me </span>
</summon>
```

- This defines a sym-class `demo$$button` with global scope.
- Combines animations, typography, utility classes with custom properties and pseudo-class styles.
- Uses both `~` and `=` compose operators for dependencies and merging respectively.

> **Tip:** If the class name is `demo$button`, you can declare it once per file. However, if you use `demo$$button`, it becomes globally scoped and must appear only once across all files—otherwise, it will trigger an error.
# 3.1 Variants in Xtatix

This tutorial shows how to extend variants of an existing symbolic class (sym-class) by leveraging exposed CSS variables, enabling dynamic theming and style variations.

## Take a look in Practice, (Using a Summon Sym-Class as a Preview Container)

```html
<!-- Use a summon symclass as preview container. -->
 
<summon 
demo$varient-preview="= d-flex gap-8;"
> 

	<!-- Cascade conflicts does't affect this because specifity is taken advantage off. -->
	<summon class="&demo$$button"
	demo$button-varients-1="
		&[x-preset-1] {
			--button_color: #ffe17d;
			--button_outline_color: #491505;
		}
		&[x-preset-2] {
			--button_color: #b3fff9;
			--button_outline_color: #495f7a;
		}
	" 
	x-preset-1
	> </summon>
	<button class="&demo$$button ~demo$button-varients-1" x-preset-1> </button>
	<!-- While composing symclass in this manner, all variables are detected, and autosuggests them. -->


	<!-- Xtatix provieds a special operator called `de-nest`, it helps in much better organization of nested strucures. -->
	<summon class="&demo$$button"
	demo$button-varients-2="
		&[x-preset-]& {
			&[1] {
				--button_color: #ffe17d;
				--button_outline_color: #491505;
			}
			&[2] {
				--button_color: #b3fff9;
				--button_outline_color: #495f7a;
			}
		}
	" 
	x-preset-1
	> </summon>
	<button class="&demo$$button ~demo$button-varients-2" x-preset-2> </button>
	<!-- While composing symclass in this manner, all variables are detected, and autosuggests them. -->


	<!-- For runtime dynamic styling update the variable using style attribute. -->
	<button 
	class="&demo$$button"
	style="--button_color: #8cff7d; --button_outline_color: #354905;"
	> </button>

</summon>
```


- The first button extends demo$$button by declaring variant styles using attribute selectors like `[x-preset-1]` and `[x-preset-2]`.
- The second button demonstrates using the de-nest operator for better nested structure organization, generating variants based on nested selectors.

### De-nest Operator, (destructive nesting)

The de-nest operator improves nesting by merging parent and child selectors using the `&` parent reference character.
How it Works

- Child selectors must begin with `&`.
- The parent selector must end with one or more `&` characters (denoted n, where n ≥ 1).
- When merging, exactly n characters are removed from the end of the parent selector and the beginning of the child selector (excluding `&`), then concatenated.

#### Important Limitation

This operator does not support comma-separated multiple nested selectors properly.

```css
/* Input */
[a-]& { 
  &[b], &[c] { ... } 
}

/* Expected output */
[a-b] { ... }
[a-c] { ... }

/* Actual output */
[a-b], &[c] { ... } 
/* Incorrect: second selector fails */
```

The parent reference `&` does not expand correctly in comma-separated lists, so use this operator cautiously with complex multi-selector cases.

This system allows automatic variable detection and autosuggestions when composing variants, making it easier to create flexible, maintainable component themes with clean scoped styles.
# 3.2 Wrapper Attributes

Wrapper attributes provide a way to express conditional and contextual styling directly in your markup by generating wrapper selectors around a class, without manually adding extra wrapper elements. They are an unconventional but highly effective pattern for controlling conditional states and responsive behavior.

## How it works

- Each wrapper-attribute creates an implicit wrapper element/selector around the class, with the selector derived from the attribute content.  
- Wrapper-attributes let you **scope, toggle, or layer** styles based on attribute presence, feature support, or layout constraints.  
- Responsive breakpoints and contextual constraints (like loading state or container size) are declared where the component is used, not scattered across separate CSS files.

## Rule specification

- The wrapper attribute value must **end with an `&` token**, which represents the wrapped class selector.  
- `hashrules` like `#{Load}` are valid and are resolved from your configuration into full selectors.  
- Use `{ ... }` braces for raw string formatting so values containing spaces are not split.  
- Inside `identifier@{ ... }`, shorthand expressions map to CSS constraints:
  - `width>=` => `min-width:`
  - `width<=` => `max-width:`
  - `height>=` => `min-height:`
  - `height<=` => `max-height:`

## Conceptual example

```html
<!-- Assume hashrule #{Load} == "body[data-loading]" -->
<div
  _$class="..."
  &#{Load}&{.parent}&="..."
  {@supports not (backdrop-filter: blur(1px))}&="..."
  container@{(max-width: 320px)}&="..."
>
  {Placeholder}
</div>
```

This compiles conceptually to:

```css
.$class { ... }

/* Global loading wrapper from hashrule */
body[data-loading] .parent .$class { ... }

/* Feature query wrapper */
@supports not (backdrop-filter: blur(1px)) {
  .$class { ... }
}

/* Container query wrapper */
@container (max-width: 320px) {
  .$class { ... }
}

```
## Practical Example

```html
<summon 
demo$wrapper-preview="container-type: inline-size; width: 8rem;"
>
  <p class="=demo$wrapper-child"
  demo$wrapper-child="
    = p-4 radius-4;
    background-color: red;
    color: white;
  "
  #{Cs1}&="background-color: blue;"
  >
    Try Resizing using resize handle 
  </p>
</summon>
```

> Wrapper attributes let you co-locate conditional logic and responsive behavior with component usage while still emitting clean, idiomatic CSS structures.
# 4.0 Reserved Tags

Xtatix reserves a small set of custom tags and placeholders that make it possible to declare, reuse, and inject styles and snippets directly in markup. These tags are transformed away at compile time, so they never reach the browser.

## Declaration Tags (paired tags)

When a symbolic class (sym-class) appears as an attribute on these special tags, the content between the opening and closing tags is bound to that sym-class. During compilation, the tags themselves are collapsed and only the generated CSS and HTML remain.

```html 
<style local$-class>
  /* CSS snippet bound to local$-class */
</style>

<staple local$--class>
  <!-- Raw snippet bound to local$--class -->
</staple>

<summon
  attribute-1="attr-value-1"
  attribute-2="attr-value-2"
  local$class="
    ~ local$-class local$--class;
    = $class-1 $$class-2 $class-3;
    property-1: value-1;
    property-2: value-2;
    property-3: value-3;
  "
>
  Template
</summon>
```

### `<style> ... </style>`

- Uses the standard HTML `<style>` tag, but when a sym-class is present on the tag, its content becomes a dependent CSS snippet of that sym-class.
- Declared with a sym-class where `-` immediately follows the final `$`, for example: `style$-class-name`.
- The snippet is processed as CSS and merged into the compiled stylesheet.

### `<staple> ... </staple>`

- Binds raw snippets to a sym-class without transforming them.
- Content is imported in minified form but left otherwise unprocessed, making it ideal for SVG defs, filters, or other reusable chunks.
- Declared with a sym-class where `--` immediately follows the final `$`, for example: `staple$--class-name`.

### `<summon> ... </summon>`

- Declares component-level styles and generates a corresponding preview template.
- The attribute value for a sym-class defines its composition and rules.
- The inner HTML is used as a live preview template in the sandbox:
  - Style-related attributes are passed to the sandbox body.
  - Other attributes are passed directly to the preview template.


## Replacement Placeholders

Self-closing tags and reserved HTML comments act as insertion points where compiled styles and staple snippets are injected.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta
    name="viewport"
    content="width=device-width, initial-scale=1"
  />
  <!-- style -->
</head>

<body
  data-sveltekit-preload-data="hover"
  class="=bg$pattern-checkerboard =$custom-pattern"
  _$custom-pattern="
    --pattern-checker-bg1: #456734;
    --pattern-checker-bg2: #2bb43d;
    --pattern-checker-size: var(---delta-block-lg);
  "
>
  <staple amorphous$--container>
    <svg xmlns="http://www.w3.org/2000/svg">
      <defs> ... </defs>
    </svg>
  </staple>

  <summon
    data-glass-type="liquid"
    amorphous$$$container="
      ~ amorphous$--container;
      &::after {
        filter: url(#\#glass-distortion);
      }
    "
  >
    Template
  </summon>

  <div
    id="#scoped-id"
    data-glass-type="liquid"
    class="~amorphous$$$container"
  >
    Content
  </div>

  <!-- staple -->
</body>
</html>
```

### `<summon />` / `<!-- summon -->`

- Placeholder used to deploy both the compiled stylesheet and associated staple snippets in one shot.
- Designed for rapid prototyping; for production builds, a more controlled injection strategy is recommended.

### `<style />` / `<!-- style -->`

- Marks where the compiled stylesheet block should be embedded inside targeted files.
- Lets you keep your source clean while still controlling where styles appear in the final HTML.

### `<staple />` / `<!-- staple -->`

- Placeholder for injecting attached staple snippets (for example SVG defs or filters) into the compiled output.
- Ensures shared assets are emitted exactly once in the right place in the document.

---

These reserved tags and placeholders let Xtatix treat HTML as a rich declaration surface for styles, snippets, and components, while compiling everything down to standard HTML and CSS for the browser.
# 5.0 Dependancy Patterns

## While composing libraries

```html
🎑🎑🎑🎑

<summon
  camera$button="
    = tx$weight-600 cursor-pointer d-inline-flex gap-2;
    padding: 0.5rem 0.9rem;
    border-radius: 999px;
    border: 1px solid black;
    transition: background-color 150ms ease-out;
  "
  id="#"
>
<div onclick="XTATIX['\#'].onclick(this)">
  <svg data-speed="300" class="&camera$icon" width="40" height="40" viewBox="0 0 24 24"> </svg>
  <span>Take photo </span> <span id="#counter"> 0 </span>
</div>
</summon>

<staple
  camera$icon="
        ~ camera$--symbol $xtatix-script;
        display: inline-flex;
        width: 1rem;
        height: 1rem;
  ">
  <use
    href="#\#camera"
  ></use>
</staple>

<staple camera$--symbol>
  <svg>
    <symbol id="#camera" xmlns="http://www.w3.org/2000/svg" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-camera-icon lucide-camera"><path d="M13.997 4a2 2 0 0 1 1.76 1.05l.486.9A2 2 0 0 0 18.003 7H20a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h1.997a2 2 0 0 0 1.759-1.048l.489-.904A2 2 0 0 1 10.004 4z"/><circle cx="12" cy="13" r="3"/>
    </symbol>
  </svg>
</staple>

<staple _$xtatix-script>
  <script>
    XTATIX['\#'] = {
      counter: 0,
      onclick: function (host) {
        host.querySelector('#\#counter').textContent = ++this.counter;
      }
    }
  </script>
</staple>


```
