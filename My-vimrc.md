
```
" Make the Tab to be 4 space
set ts=4
set expandtab
" set autoindent

" set termguicolors
set t_co=256
set number

nnoremap <C-J> <C-W><C-J>
nnoremap <C-K> <C-W><C-K>
nnoremap <C-L> <C-W><C-L>
nnoremap <C-H> <C-W><C-H>

set cursorline " highlight current line
set cursorcolumn

set fenc=utf-8

set statusline=%F%m%r%h%w\[POS=%l,%v][%p%%]\%{strftime(\"%d/%m/%y\ -\ %H:%M\")}
set laststatus=2

filetype plugin indent on
set nowrapscan " do not restart search when it's over the whole doc
set incsearch
set hlsearch " highlight search text
syntax enable

set backspace=indent,eol,start

" PlugInstall
" PlugClean
" PlugStatus
" PlugUpdate
call plug#begin('~/.vim/plugged')
Plug 'junegunn/vim-easy-align'
Plug 'W0rp/ale'
Plug 'Yggdroot/indentLine', {'for': 'python'}
Plug 'morhetz/gruvbox'
Plug 'scrooloose/nerdtree'
Plug 'jistr/vim-nerdtree-tabs'
Plug 'davidhalter/jedi-vim'
Plug 'RRethy/vim-illuminate'
Plug 'jiangmiao/auto-pairs'
Plug 'vim-scripts/taglist.vim'
call plug#end()

" jedi-vim
" do to definition: <leader>d
" view DOC: K
" show usage of a name: <leader>n
" auto completion: <Ctrl-Space>

" ale
let g:ale_fix_on_save = 1 
let g:ale_completion_enabled = 1 
let g:ale_sign_column_always = 1 
let g:airline#extensions#ale#enabled = 1 
let g:ale_sign_error = 'x'
let g:ale_sign_warning = '!'
let g:ale_linters = {'python': ['pylint']}

" taglist
nnoremap <silent> <F8> :TlistToggle<cr>

" gruvbox
autocmd vimenter * colorscheme gruvbox
set background=dark

" NERDtree
let NERDTreeIgnore=['\.pyc$', '\~$'] "ignore files in NERDTree
nmap <C-n> :NERDTreeToggle<CR>
" Switch between NERDtree and file window: ctrl + ww (double w)
" https://realpython.com/vim-and-python-a-match-made-in-heaven/#vundle

" Indenline
let g:indentLine_char='|' " :IndentLinesToggle to turn on or off the indent line
let g:indentLine_enabled = 1

```