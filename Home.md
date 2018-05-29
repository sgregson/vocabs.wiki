## TODO List

Things I'd like to do to make vocabs easier to create / iterate:


- [ ] move to `mkdocs` - man do i love working with mkdocs build system
- [ ] improve the translations json storage process
    - one `translations.json` file with a language key for each entry
    - script to convert current format => single-file format
    - validate that every key has the same language shape with a build process linter step
- [ ] add css custom properties example and nomenclature

```css
:root {
  --some-prop: value;
}

.example {
  background: var(--some-prop);
}
```