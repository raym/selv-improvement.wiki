# Welcome to the selv improvement wiki!

## absolute beginners

For learning Vim basics with minimum effort, I recommend going through the tutorial on [OpenVim](http://www.openvim.com/tutorial.html) twice a day -- once in the morning and once before sleep. It should take less than 20 minutes to go through the entire tutorial. This will help you install Vim commands into your memory without doing much work. After a few days, you should be proficient enough to actually start using vim to edit some files.

## resources
 - [How to Switch to Vim](http://naildrivin5.com/blog/2013/04/24/how-to-switch-to-vim.html#fnref:1)
 - [Learn Vim Progressively](http://yannesposito.com/Scratch/en/blog/Learn-Vim-Progressively/)
 - ["Speak" Vim](http://yanpritzker.com/2011/12/16/learn-to-speak-vim-verbs-nouns-and-modifiers/)
 - [YouTube vid: Learning Vim in a Week](https://www.youtube.com/watch?v=_NUO4JEtkDw)
 - [Use Vim Correctly](http://antjanus.com/blog/thoughts-and-opinions/use-vim/)
 - [Someone else's resources list](http://www.labnol.org/internet/learning-vim-for-beginners/28820/)
 - [Why use Vim](http://www.viemu.com/a-why-vi-vim.html)
 - [Level Up With VimCasts.org](http://vimcasts.org/episodes/archive/)
 - [Somone's vim plugins list](http://mirnazim.org/writings/vim-plugins-i-use/)
 - [Vim on VPS](https://www.digitalocean.com/community/tutorials/how-to-use-vundle-to-manage-vim-plugins-on-a-linux-vps)
 - [.vim directory structure](http://www.panozzaj.com/blog/2011/09/09/vim-directory-structure/)
 - [Ubuntu docs vim howto](https://help.ubuntu.com/community/VimHowto)
 - [vim cheat sheet](http://vimsheet.com/)
 - [vim documentation](http://vimdoc.sourceforge.net/)
 - [vim spells](http://stackoverflow.com/questions/726894/what-are-the-dark-corners-of-vim-your-mom-never-told-you-about)

## .vimrc
To get into configuration, try [vim's .vimrc example](https://github.com/vim/vim/blob/master/runtime/vimrc_example.vim).

also checkout some plugins:
- [NerdTree](http://www.vim.org/scripts/script.php?script_id=1658)
  - i don't use this but i know people who do and say it's awesome.
  - although some say don't bother: https://shapeshed.com/vim-netrw/
- i'll add more later

## what i do (right now)

### opening files
1. start in bash at the root of your project
1. `vim .`
1. `j` and `k` and `Enter` to find your way through the file system
### multiple files
1. once you are in a file, use `:E` to get back into the file system and go to a different file
1. use `:ls` to list the files you have open
1. use `:b#` which stands for _buffer number_, where # is the number that at the beginning of the line for the file in your `:ls` list
1. you also have `:bn` and `:bp` which stand for _buffer next_ and _buffer previous_ which just cycles through the files in your buffer list
1. you also have `:bd#` which stands for _buffer drop number_ in which you can drop a file from your `:ls` buffer list
### split screen
1. use `:vsp` to split a buffer vertically
1. use `:sp` to split a buffer horizontally
1. use `Ctrl`+`w` then hit `j`,`k`,`h`,`l` to switch to a buffer in one of the four directions
1. use `Ctrl`+`=` to equalize the size of the buffers