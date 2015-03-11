```bash
hook generate:template user_signup
...
Template created at 'hook-ext/templates/user_signup.html'.
```

# Helpers

## String helpers

| Helper | Template | Output |
|--------|----------|--------|
| str_plural | `{{ str_plural "hook" }}` | `hooks` |
| str_singular | `{{ str_singular "hooks" }}` | `hook` |
| uppercase | `{{ uppercase "hook" }}` | `HOOK` |
| lowercase | `{{ lowercase "HOOK-Platform" }}` | `hook-platform` |
| camel_case | `{{ camel_case "hook_platform" }}` | `hookPlatform` |
| snake_case | `{{ snake_case "HookPlatform" }}` | `hook_platform` |

## Miscelaneous

### config

Get a definition from `hook-ext/config.yaml`

```hbs
{{ config 'site_url' }}
```

### count

Count number of items in array.

```hbs
{{ count items }}
```

## URL helpers

### link_to

Generate a HTML link to the given URL.

```hbs
{{ link_to "about" "About page" class="featured" }}
```