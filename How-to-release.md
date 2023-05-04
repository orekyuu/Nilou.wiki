## リリース方法(SNAPSHOT)
1. [New release](https://github.com/orekyuu/Nilou/releases/new) から `x.y.z-SNAPSHOT` の形式でタグを作成
  1. ex: 0.0.1-SNAPSHOT
1. Release titleにタグと同名の文字列を入れる

## リリース方法(prod)
1. [New release](https://github.com/orekyuu/Nilou/releases/new) から `x.y.z` の形式でタグを作成
  1. ex: 0.0.1
1. Release titleにタグと同名の文字列を入れる
1. [Nexus Repository Manager](https://s01.oss.sonatype.org/#stagingRepositories) にアクセス
1. リポジトリを選択してClose
1. 検証が通ればReleaseが押せるようになるので押す