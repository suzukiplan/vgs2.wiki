以降、[Issues](https://github.com/suzukiplan/vgs2/issues)で管理することにします。

### (3)vgs2_getdata関数追加
`完了（2-May-2014）`

API関数にvgs2_getdata関数を入れ忘れていたので追加。（[コミット内容](https://github.com/suzukiplan/vgs2/commit/4ae8e2297dd51f859dcbe0804ab2443792274aed)）

### (2)サンプルの提供
`着手（2-May-2014）`

GameDaddyを用いた簡単なサンプルプログラム（恐らくInvader Block 3）を提供しようと考えています。（ただし、「(1)広告外し」が完了後）

対応状況：
- 2014/05/02: とりあえずWindows/Androidに対応した状態のものを[β0.02](https://github.com/suzukiplan/vgs2/releases/tag/0.02)でリリース

### (1)広告外し
`着手（1-May-2014）`

現状、デフォルトで広告実装を前提としたような実装になっていますが、この部分は外して、広告実装が入っていない状態にするかもしれません。サンプルのプロジェクトをGitHub上で公開してみようと思ったのですが、如何せん、この部分があるとadコードの部分の扱いが面倒であったり、現状の実装のままiOSアプリをAppleの審査に流すと確実にリジェクトされてしまう（どうやら、iAdの使い方に問題があるらしい）といった問題があるので。

対応状況：
- 2014/05/01: Android版の広告削除が完了（[コミット内容](https://github.com/suzukiplan/vgs2/commit/7bb12d1b0b78cd3c0dd0c7498235ce72c85f46e0)）