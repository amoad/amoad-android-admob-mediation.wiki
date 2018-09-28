## AdMob 管理画面

[AdMob管理画面リンク](https://apps.admob.com/)

## STEP1 Appの登録

- AdMob 管理画面にログインし、 アプリ > アプリを追加 より、 利用されるアプリの登録をしてください。

アプリ登録後、発行されるアプリIDを控えておいてください。  
（メディエーション機能実装時に、ApplicationIDとして利用します。）

## STEP2 広告ユニットの登録

- 広告ユニット > 広告ユニットを追加から、広告ユニットを追加してください。
- 各広告枠に該当する広告フォーマット一覧は、下記を参考にしてください。

・ 広告ユニット対応一覧
広告ユニット作成時に、各広告に対応した広告フォーマットを選択してください。

| 広告種類        | 選択する広告フォーマット |
| ------------- |:-------------:|
| インライン広告      | バナー |
| インターステイシャル広告 | インタースティシャル |
| インフィード AfiO広告 | バナー |
| インタースティシャル AfiO広告 | インタースティシャル |

広告ユニット作成後、表示される広告ユニットIDを控えてください。  
（メディエーション実装時に、adUnitIdとして利用します。）

## STEP3 メディエーションの登録

- メディエーション > メディエーショングループを作成から、メディエーショングループを作成してください。
- フォーマットには、該当する広告ユニットのフォーマットと同じものを指定してください。
- 広告ユニット > 広告ユニットを追加から、作成した広告ユニットを追加してください。
- 広告のソース > カスタムイベントを追加から、カスタムイベントを追加してください。  
（eCPMの指定によって、配信比率が変わります。数値が高いほど広告が出やすくなります）  

### 広告ユニットを設定

| Class Name        | Parameter |
| ------------- |:-------------:|
| packageName.CustomEventClass     | AMoAd広告枠sid |

- Class Nameに、packageName.CustomEventClass名を指定します。  
- Parameterに、AMoAd管理画面で発行される広告枠のsidを指定してください。

### CustomEventClass一覧

| 広告種類        | Class名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdAdMobAdapterBanner|
| インターステイシャル広告 | AMoAdAdMobAdapterInterstitial |
| インフィード AfiO広告 | AMoAdAdMobAdapterInfeedAfio |
| インタースティシャル AfiO広告 | AMoAdAdMobAdapterInterstitialAfio |

AdMob管理画面における変更の反映は、多少時間を有する場合があります。  

その他、詳しくは [Google Mobile Ads SDK for Android](https://developers.google.com/admob/android/custom-events)を参考にしてください。  
