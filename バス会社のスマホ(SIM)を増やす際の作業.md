今回は、相互バスの勇舞空港線の増便に伴い、ちーなび用SIMを追加発注して相互バスに渡すことになりました。
その際にツヨシオカで行った作業は以下のとおり。

1. SIMをIIjに発注<br />
2. 上記SIMを以下のファイルに記入。その際、SIM番号、スマホ端末番号、DB内で使うcode の対応を記入する。<br />
https://docs.google.com/spreadsheets/d/1o8Mm-Oomr7DzqlDU1FZMwFWfr8otV58PFUPRn6r476Q/edit#gid=1710641938<br />
3. DBのdeviceテーブルに上記ファイルに記入した code を insertするSQLを作成。<br />
4. ローカル環境/仮環境/本番環境それぞれで、運転手用交番選択画面にて、3のSQL反映後、ページが正しく表示されることを確認。<br />

