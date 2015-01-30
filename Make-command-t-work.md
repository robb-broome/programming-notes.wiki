Insure vim is compiled with ruby 


use a valid ruby for your system ruby


update vim -
             brew update
             brew install vim
             in .zshrc, alias to this new vim 
             alias vim='/usr/local/Cellar/vim/7.4.488/bin/vim'

reinstall command-t
             https://github.com/wincent/Command-T


diversion: install node
             visit node.js
             click install
             sudo npm install -g coffee-script
             coffee -v 
                CoffeeScript version 1.9.0

        Edit .vimrc, add
             Plugin 'kchmck/vim-coffee-script'
                   



