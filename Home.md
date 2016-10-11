
- [Highlight variable under cursor in Vim like in NetBeans](http://stackoverflow.com/questions/1551231/highlight-variable-under-cursor-in-vim-like-in-netbeans)
- [vim有没有高亮显示相同单词的功能？](http://forum.ubuntu.org.cn/viewtopic.php?f=68&t=399368)
- [vim 单词高亮](http://blog.csdn.net/jibing57/article/details/7847834)
- [Mark : Highlight several words in different colors simultaneously. (#1238 continued) ](http://www.vim.org/scripts/script.php?script_id=2666)
- [Mark : a little script to highlight several words in different colors simultaneously](http://www.vim.org/scripts/script.php?script_id=1238)

```viml
autocmd CursorMoved * silent! exe printf('match Underlined /\<%s\>/', expand('<cword>'))
autocmd CursorHold * silent! exe printf('match Underlined /\<%s\>/', expand('<cword>'))
```

- [Cursor_(user_interface)](https://en.wikipedia.org/wiki/Cursor_(user_interface)) caret