* `\\share\fonts\` にフォントを配置しているとする

1. 作業PCに`Cica-Regular.ttf`をインストールする
2. GPOを新規作成（GPO名例 : `Install Cica`）
3. `[コンピューターの構成] > [基本設定] > [Windowsの設定] > [ファイル]` に追加
  * アクション : `更新`
  * ソースファイル : `\\share\fonts\Cica-Regular.ttf`
  * ターゲットファイル : `C:\Windows\Fonts\Cica-Regular.ttf`
4. `[コンピューターの構成] > [基本設定] > [Windowsの設定] > [レジストリ]` で新規作成
  * `[レジストリ ウィザード]`
    1. `[ローカルコンピューター]`
    2. `[HKEY_LOCAL_MACHINE] > [SOFTWARE] > [Microsoft] > [WindowsNT] > [CurrentVersion] > [Fonts]` を開く
    3. `Cica Regular` にチェックを入れ、**[完了]**