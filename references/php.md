# PHP conventions

Apply the spacing, brace, import, and private-naming choices in `SKILL.md`. The examples use the compact style found in most of the inspected source. Use [Comments and organization](comments-and-organization.md) for complete headers and section banners.

## Files, names, and declarations

- Begin new ordinary PHP source files with `<?php declare(strict_types=1);`, then the file header. Preserve an existing entrypoint's required shebang or boot behavior. Pure PHP files do not need a closing `?>`.
- Place the namespace after the file header, then the dependency block, then the documented class. Use explicit `use` declarations and meaningful aliases where necessary.
- Match PascalCase class names to their PSR-4 filenames and namespace directories. Use camelCase for local variables, parameters, and ordinary methods: `$projectCount`, `$currentProject`, `readProjects()`.
- Use `UPPER_SNAKE_CASE` for class constants, such as `DEFAULT_OPTIONS`. New private properties and methods use `_camelCase`, such as `private string $_projectName` and `private function _loadProjects()`. The underscore follows `$` in a property name; ordinary local variables remain camelCase.
- Keep framework methods, inherited signatures, magic methods, serialized keys, database columns, and external field names unchanged. For example, do not rename CrazyPHP's `State()` helper to satisfy a camelCase preference.
- Declare visibility and useful parameter/return types consistent with the supported runtime and interface. Changing a public signature or introducing strict types to an existing file is a behavioral change, not a formatting cleanup.

## Spacing and blocks

Compact source uses forms such as `if($enabled){`, `foreach($items as $item){`, and `}else{`. Named typed methods commonly use `public function read(string $name):array {`: no padding inside parentheses, compact return type, and a space before the body brace after the return type. Constructors without a return type commonly use `__construct(...){`. Classes commonly use `class Project {`.

Keep four spaces per block. Every statement has its own `#` comment directly above it, and the only `return` is the last statement (see "Mandatory rules" in `SKILL.md`). Use a blank line after opening a method body and before its closing brace; separate commented logical steps by one blank line. Avoid turning existing double or whitespace-filled blank lines into a prescribed style.

Use one space after commas and around assignments and binary operators. Keep member access tight: `$item->name`, `ClassName::method()`. Default to double-quoted strings when no existing local convention dictates otherwise; single quotes can keep interpolation literal or avoid unnecessary escapes. Preserve the behavior of existing literals.

## Expanded array literals

Expand every **nonempty PHP array literal** onto multiple lines, including associative arrays, indexed lists, single-entry arrays, nested values, function arguments, parameter defaults, return values and ternary branches. Do this recursively instead of keeping a small inner array inline.

- Keep the opening `[` with its introducing expression (`? [`, `: [`, `=>  [` or a call argument).
- Put one entry per line and indent it four spaces beyond the array's opening-line indentation. Align the closing `]` with that indentation.
- Align sibling `=>` operators within each array: pad the longest key with four spaces before `=>`, align shorter keys to it, and use two spaces after it. Align each nested array independently. For multiline keys, preserve readable indentation without aligning unrelated expressions.
- Keep empty arrays compact as `[]`. Preserve an existing `array()` spelling when formatting legacy code; apply the same multiline layout to its nonempty contents.
- Preserve element order, keys, values, references, unpacking, comments and existing trailing commas. Preserve formatting inside strings, heredocs and templates. Array indexing such as `$router["app"]`, append syntax `$items[]`, destructuring and PHP attributes are not array literals.
- When a task is explicitly formatting-only, restrict edits to whitespace: do not restructure returns, add statement comments or apply unrelated conventions as a side effect.

```php
# Preserve the response envelope for the selected route
$content = $parameter === "app"
    ? [
        "Router"    =>  $router["app"]
    ]
    : [
        "config"    =>  [
            "Router"    =>  $router
        ]
    ]
;
```

The same rule applies to indexed values:

```php
# Select the permitted read operations
$methods = [
    "GET",
    "HEAD"
];
```

## Class example

```php
<?php declare(strict_types=1);
/**
 * Name Space
 *
 * Objectif of the name space
 *
 * PHP version 8.#.#
 *
 * @package    author/package
 * @author     Author <author@mail.com>
 * @copyright  2022-202# Author
 */
namespace App\Library;

/**
 * Dependances
 */

/**
 * Project Labels
 *
 * Build the labels shown in a project collection.
 */
class ProjectLabels {

    /** Public Static Methods
     ******************************************************
     */

    /**
     * Read Labels
     *
     * @param array $projects Project records to inspect
     * @return array
     */
    public static function readLabels(array $projects):array {

        # Prepare result
        $result = [];

        # Read available labels
        foreach($projects as $project){

            # Ignore records without a label
            if(!isset($project["name"])){

                # Continue
                continue;

            }

            # Add the project label
            $result[] = [
                "id"       =>  $project["id"],
                "label"    =>  $project["name"],
            ];

        }

        # Return result
        return $result;

    }

}
```

This example omits the full file metadata for focus; standalone source files use the documented file header.

## Single return at the end

Every method or function that returns a value prepares `$result` at the top and returns it as its last statement. Rewrite early returns and returns inside loops as assignments.

Not allowed:

```php
public function findLabel(array $projects, string $id):string|null {
    if(empty($projects))
        return null;
    foreach($projects as $project)
        if(($project["id"] ?? null) === $id)
            return $project["name"] ?? null;
    return null;
}
```

Required:

```php
public function findLabel(array $projects, string $id):string|null {

    # Prepare result
    $result = null;

    # Iterate projects
    foreach($projects as $project){

        # Check matching project
        if(($project["id"] ?? null) === $id){

            # Set result
            $result = $project["name"] ?? null;

            # Stop iteration
            break;

        }

    }

    # Return result
    return $result;

}
```

The `empty($projects)` guard is gone because the loop already handles an empty array. When a guard protects later work, wrap that work in `if(...){ ... }` or use `if/else`. `break` keeps the first-match behavior of the former early return. Inside nested loops, use `break 2`.

## Wrapping expressions

For a long condition or parameter list, put each logical operand/argument on its own indented line and align the closing delimiter with the start of the statement. Keep logical operators in a consistent position. Do not split a literal value merely to satisfy a column target.

Fluent calls often place one call per line and the terminating semicolon on a separate line aligned with the assignment. Preserve this established layout when extending such a chain. A short call need not become a multiline chain.

Multiline ternaries place `?` and `:` on their continuation lines. Align related branches and preserve parentheses that determine precedence. Do not replace an existing condition with a ternary or short-circuit expression just to make it shorter.

### Calls with many or bulky arguments

Do not compress a long function or method call onto one line, especially when an argument is an associative array. Put each argument on its own line, expand the array with one entry per line, and align the closing `);` with the start of the call statement. Apply this based on readability rather than a fixed argument count; short simple calls may stay on one line. Keep the statement's comment directly above the assignment or call.

```php
# Keep the image beyond the project response lifetime
$stored = $cache->set(
    "asset.image.".$id,
    [
        "bytes" => $bytes,
        "mime"  => $image["mime"]
    ],
    90000
);
```

This call layout is distinct from a multiline fluent chain, whose terminating semicolon goes on its own line after the final chained call.

## PHPUnit tests

- Match the neighboring test files: descriptive file and class headers with package/author/copyright metadata, title-style method summaries such as `Test Set Body Email Template`, and the `Public method | Preparation` / `Public method | Tests` section banners where applicable.
- Put fixture/environment setup and cleanup in PHPUnit lifecycle methods when this keeps the test focused on inputs, execution, and assertions. Preserve isolation for global state and caches; use temporary fixture directories rather than application data.
- Give every statement its own concise `#` action comment and separate statements with blank lines, such as `# Set input`, `# Get result`, and `# Assert rendered content`. Do not copy stale descriptions or misspellings from older tests.
- Narrow DOM query results before using element-only APIs. `DOMNodeList::item()` can return a `DOMNode` or null; check `instanceof DOMElement` and fail the test if needed before accessing `hasAttribute()`, `getAttribute()`, or `childElementCount`. Prefer a real type guard to suppressing Intelephense diagnostics or asserting an unchecked PHPDoc type.
