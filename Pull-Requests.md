创建拉取请求的基本步骤已在 [CONTRIBUTING.md](https://github.com/junit-team/junit4/blob/HEAD/CONTRIBUTING.md) 中进行了解释。本页将帮助您处理拉取请求的更复杂部分。

## 从主分支合并

如果拉取请求保持打开状态一段时间，通常其他人会提交更改以影响相同的文件，因此您需要合并这些更改。

```shell
git checkout master
git fetch upstream
git merge upstream/master master
git push
git checkout your-branch
git merge master
git push --set-upstream origin your-branch
```

## 合并提交

有时您会添加进一步的提交到您的拉取请求中，以应用代码审查的建议。要做到这一点：

1. （可选）从主分支合并（参见**从主分支合并**上面的步骤）
1. 在您的本地仓库中合并提交
1. 将更改推送到您的 GitHub 远程仓库

步骤二和三的详细信息如下。

### 在本地合并提交

如果**尚未从主分支合并**，您可以简单地使用 `git rebase` 来合并提交：

```shell
git checkout your-branch
git rebase -i master
```

有关如何使用 `git rebase -i` 的更多详细信息，请参阅[这篇博客文章](https://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/)。

如果**已经从主分支合并**（或者您不确定是否已经从主分支合并），在一个新分支上重新应用这些更改会更安全：

```shell
git checkout your-branch
git merge master
git branch -m your-branch your-branch-orig
git checkout -b your-branch master
git read-tree -u -m your-branch-orig
git commit
```

为总体提交提供一个好的提交消息。

### 更新您的 GitHub 远程仓库

在本地合并提交后，您的 git 图表现在与 GitHub 上的远程仓库不兼容。因此，您必须使用 `force` 标志进行推送。

```shell
git push --force --set-upstream origin your-branch
```