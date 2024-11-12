Welcome to the RealTimeGijimemo wiki!

20241112記述
以下のアプリをダウンロードする必要がある。
pip install flask
pip install sounddevice
pip install scipy
pip install openai-whisper
pip install numpy

動作について
1.app.pyでアプリ起動
2.IPアドレスが表示されるので指定のアドレスをブラウザで表示(html)
3.録画開始ボタンで、録音(現在の設定では5sごとに録画する)、文字起こし開始する
4.録画終了ボタンで、録音停止、文字起こしはステータスが完了になるまで動作します
※11/11時点では動いていた。

※注意
・録画した動画ファイルは手動で削除してください。
・現在の設定では、CPUで処理しています。
・whisperのモデルは「small」