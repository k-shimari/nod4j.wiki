### 使い方
1. Jarファイルの作成（メインクラス：logvis/Main.java)
    1. Eclipseでインポートした場合：Export->実行可能ファイル作成からJarを作成可能
1. ターゲットディレクトリを作成 e.g., target_project
    1. ターゲットディレクトリの下の階層にsrc, output, selogger の3つのディレクトリを作成
1. seloggerをターゲットプログラムに対して動かしログ(methods.txt, recentdata.txt)を取得し，それを target_project/selogger に置く
    1. seloggerのgithub-url ： https://github.com/takashi-ishio/selogger/tree/develop 
    1. 本プロジェクト用に少し改造をしたseloggerを本プロジェクトのトップにおいたのでそれを使えば行ける
    1. seloggerをターゲットプログラムに対して動かす（コマンド：java -jar -javaagent:/path/to/selogger-0.0.1-SNAPSHOT-shaded.jar=output=/path/to/target_project/selogger,format=latesttime,size=32,keepobj=true,weave=ALL）
1. ターゲットプログラムの.javaファイルでHTMLファイルを生成したいものを target_project/srcに置く
1. LOGVIS.jarを実行する
    1. 実行時引数は "target_project"  "target files in target_project/src" (コマンド例： java -jar LOGVIS.jar /path/to/target_project a.java b.java....) 
1. target_project/outputでhtmlファイルが出てくるのでそれを確認できる（）


