git init  创建.git

git status 查看当前文件有哪些文件
	git diff 可以查看被修改的文件具体被修改的内容 
git add 添加到暂存区里面 需要添加文件的完整名字(git.md)

git commit (git commit -m "git笔记01")
-m是解释说明

git config --global user.name "oeogno"告诉git名字

git config --global user.email "oeogno.tech.Hwboeogno@163.com" 告诉git邮箱是多少

git log 查看commit历史

回滚
	git restore git.md(文件全称) 
	git restore . (文件夹内的全部文件)
暂存区回滚
	git restore --staged . (文件名)
	git restore . (文件夹内的全部文件)
