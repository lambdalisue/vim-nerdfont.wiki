## Integrations

- [glyph-palette.vim](https://github.com/lambdalisue/glyph-palette.vim): An universal palette for glyphs to highlight nicely
- [fern-renderer-nerdfont.vim](https://github.com/lambdalisue/fern-renderer-nerdfont.vim): support [fern.vim](https://github.com/lambdalisue/fern.vim)
- [vim-startify-renderer-nerdfont](https://github.com/csch0/vim-startify-renderer-nerdfont): support [vim-startify](https://github.com/mhinz/vim-startify)
- [airline-renderer-nerdfont.vim](https://github.com/Freed-Wu/airline-renderer-nerdfont.vim): support [vim-airline](https://github.com/vim-airline/vim-airline)
- [fuzzbox.vim](https://github.com/vim-fuzzbox/fuzzbox.vim): Fuzzy finder with built-in support for vim-nerdfont

## Tips
### Fix TOFU on Cica
```vimscript
" Fix TOFU on Cica
" https://github.com/miiton/Cica/issues/81
let g:nerdfont#path#extension#customs = {
  \ 'vue': '󿵂',
  \ 'node': '󿢘',
  \ 'rtf': '󿜘',
  \ 'license': '󿜘'
  \ }
```