
### 查询当前的所有仓库的信息
git config --list --global


### 设置你的用户名称和e-mail
$ git config --global user.name 'wirelessqa'
$ git config --global user.email 'wirelessqa.me@gmail.com'

### 初始化新建git_learning 仓库
git init git_learning

### 添加文件进git仓库
git add readme


git commit readme

git hash-object -w filepath

### 查看key对应的value
git cat-file -p 4c4c5cdd3f7e76632060ade0602df7ed76deaea7


### 查看key对应的value的类型
git cat-file -t 4c4c5cdd3f7e76632060ade0602df7ed76deaea7

### 查看暂存区
git ls-files -s

### 为test.txt文件的首个版本创建一个暂存区
git update-index --add --cacheinfo 100644 560a3d89bf36ea10794402f6664740c284d4ae3b test.txt

### 生成一个本地库
git write-tree

### 查看哪些还没有暂存
git diff

### 查看暂存区哪些还没有提交
git diff --staged

### 查看整个项目的所有分支情况
gitk --all

gitk --all --log

git log --oneline --decorate --graph --all

