Welcome to the Crypto-Sanguo wiki!


## 环境说明

- `master`分支，对应线上环境：https://cryptosanguo.pro
- `testig`分支，对应测试环境：https://test.cryptosanguo.pro

## 如何贡献

1. 在[issues](https://github.com/lychees/Crypto-Sanguo/issues)里找想做的事，或者自己创建新issue
1. fork到自己的repo，进行开发
2. 建议使用 [commitlint](http://marionebl.github.io/commitlint) 书写commit messages （遵循 [@commitlint/config-conventional](https://github.com/marionebl/commitlint/tree/master/@commitlint/config-conventional) 规范）
1. 提交Pull request到`testing`分支
1. CI通过后，会有Collaborators来review和merge
1. Merge后，你的代码会在测试环境 https://test.cryptosanguo.pro 立刻生效
1. Collaborators会定期将`testing`分支合并到`master`分支，合并后，线上环境 https://cryptosanguo.pro 立刻生效