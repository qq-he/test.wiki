* git add 如果添加了错误的文件的话
* git reset HEAD 如果后面什么都不跟的话 就是上一次add 里面的全部撤销了
* git reset HEAD XXX/XXX/XXX.c 就是对某个文件进行撤销了

# 第二点
* git remote -v  //查看远程库信息 
* git remote rm origin //删除关联的origin的远程库 
* git remote add origin git@github.com:(github名)/(git项目名).git  
* 如果上述添加origin远程库，还是报错的话，error: Could not remove config section 'remote.origin'. 我们需要修改gitconfig文件的内容

