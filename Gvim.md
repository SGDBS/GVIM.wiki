set mouse=a                           "支持鼠标定位
set enc=utf-8                         "设置编码格式
set fileencodings=utf-8,chinese,latin-1
if has("win32")
    set fileencoding=chinese
else
    set fileencoding=utf-8
endif
"解决console输出乱码
language messages zh_CN.utf-8
"指定菜单语言
set langmenu=zh_CN.utf-8
source $VIMRUNTIME/delmenu.vim
source $VIMRUNTIME/menu.vim
set nu                                "左侧行号
set tabstop=4                         "tab 长度设置为 4
set nobackup                          "覆盖文件时不备份
set ruler                             "在右下角显示光标位置的状态行
set autoindent                        "自动缩进
set nocompatible                      "关闭vi兼容  
set history=500                       "历史命令  
syntax on                             "语法高亮  
set smartindent                       "智能缩进  
set showmatch                         "括号匹配  
set incsearch                         "设置快速搜索  
set foldenable                        "开启代码折叠  
filetype plugin on                    "文件关联
filetype indent on                    "根据文件类型缩进
set backspace=indent,eol,start		
"indent: 如果用了:set indent,:set ai 等自动缩进，想用退格键将字段缩进的删掉，必须设置这个选项。否则不响应。
"eol:如果插入模式下在行开头，想通过退格键合并两行，需要设置eol。
"start：要想删除此次插入前的输入，需设置这个。
set guifont=Consolas:h16
"去掉临时文件
set noundofile
set nobackup
set noswapfile
colorscheme desert                    "主题
"不显示工具/菜单栏 
set guioptions-=T
set guioptions-=m
set guioptions-=L
set guioptions-=r
set guioptions-=b
!
