execute pathogen#infect()
syntax on
filetype plugin indent on

"Basic configuration #########
  set nocompatible
  set encoding=utf-8
  set fileencoding=utf-8
  set fileencodings=utf-8
  set bomb
  set binary
  set ttyfast
  set number	                      "Show line numbers
  set nowrap                        "Wrap lines
  let &colorcolumn="120,".join(range(120,999),",")
  set showmatch	                    "Highlight matching brace
  set visualbell	                  "Use visual bell (no beeping)
  set hlsearch	                    "Highlight all search results
  set smartcase	                    "Enable smart-case search
  set ignorecase	                  "Always case-insensitive
  set incsearch	                    "Searches for strings incrementally
  set autoindent	                  "Auto-indent new lines
  set expandtab	                    "Use spaces instead of tabs
  set shiftwidth=2	                "Number of auto-indent spaces
  set smartindent	                  "Enable smart-indent
  set smarttab	                    "Enable smart-tabs
  set softtabstop=2	                "Number of spaces per Tab
  set ruler	                        "Show row and column ruler information
  set undolevels=1000	              "Number of undo levels
  set backspace=indent,eol,start    "Backspace behaviour
  set history=1000                  "Store lots of :cmdline history
  set hidden
  set mouse=nvr
  set mousemodel=popup
  set showcmd                       "Show incomplete cmds down the bottom
  set showmode                      "Show current mode down the bottom
  set gcr=a:blinkon0                "Disable cursor blink
  set autoread                      "Reload files changed outside vim
  set noswapfile
  set nobackup
  set nowb
  set tabstop=2
  set t_Co=256
  set foldmethod=manual
  set clipboard+=unnamed
"#############################
"
"NERDTree configuration #####
  map <C-n> :NERDTreeTabsToggle<CR>
  autocmd StdinReadPre * let s:std_in=1
  autocmd VimEnter * if argc() == 0 && !exists("s:std_in") | NERDTree | endif
"###########################