# How to set-up dotfiles

## Linux
At the moment this folder simply contains the .bashrc file. Simply put it in $HOME/.bashrc. Adds a couple of useful aliases, the bin folder in $HOME to $PATH and changes the terminal promt. 

## I3 
Place entire folder in $HOME/.config/i3. Adds a lot of different functionality.

Changes that have to be done based on workstation:
The two lines under # Setting screen resolution and background image. First line resolution of screen have to be changed to fit monitor. Second line path to desired wallpaper much be chosen. 

Line under # Start polybar, change the path to valid polybar launch script.

## POLYBAR

Add all files to .config/polybar. Rename files according to config file. Inn addition a NerdFont have to be present on the computer for symbols to appear correctly. 

Add the spotify scripts to you polybar installation folder. 

## VIM

Move .vimrc to $HOME/.vimrc. In order to make plugins work clone: https://github.com/VundleVim/Vundle.vim, then type :PluginInstall in vim. You will have to compile YCM in order to get auto-completion in python. Follow instructions: https://github.com/ycm-core/YouCompleteMe. 

Add: `let g:ycm_global_ycm_extra_conf = /PATH/TO/.ycm_extra_conf.py` in order to remove the question of which config file to use very time you start vim. 

## NVIM

Place init.vim in $HOME/.config/nvim/init.vim. In order to make plugins work follow instructions in: https://github.com/junegunn/vim-plug, then type :PlugInstall in nvim. 

Set opp coc-server for c++ auto-completion:

## Terminator

Place in .config/terminator. Changes the default terminator colorscheme to the Nord theme. 
