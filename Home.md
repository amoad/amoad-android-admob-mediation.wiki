<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd MoPub Mediation for Android

## 対応バージョン
Android 4.1 ( API Level 16 ) 以降

## 対応広告一覧
| 広告種類        | 対応可否 |
| ------------- |:-------------:|
| インライン広告      | ○ |
| インターステイシャル広告 | ○ |
| ネイティブ HTML広告     | |
| インフィード広告 | |
| プリロール広告 | |
| インフィード AfiO広告 | ○ |
| インタースティシャル AfiO広告 | ○ |
| WebView広告 | |
| Playable広告 | |

## 事前準備

### STEP1: AMoAd SDKの導入

- 詳しくは下記のリンク先の、amoad-android-sdk 導入ガイドをご参考にしてください。

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)

### STEP2: Google-Mobile-Ads-SDKの導入

- 詳しくは下記のリンク先の、Google Mobile Ads SDK for Android > Get Started をご参考にしてください。

- [Google-Mobile-Ads-SDK 導入 参考](https://developers.google.com/admob/android/quick-start)

### STEP3: AMoAdAdMobAdapterの導入

- app/src/source/java/以下に、com.google.ads.mediationのpackageを作成し、
Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

### STEP4: AdMob管理画面での各種設定
- [AdMob管理画面ガイド]( AdMob-管理画面ガイド )

## 実装ガイド

- 実装については、amoad-android-admob-mediation内の、AMoAdAdMobDemoを参考にしてください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。

- AMoAd広告に対する各Propertyの割り当てなど、自由にカスタマイズして使用する事が可能となっております。

- 詳しくは下記のリンク先の、amoad-android-sdk概要・実装ガイドをご参考にしてください。

- [AMoAd SDK for Android Wiki](https://github.com/amoad/amoad-android-sdk/wiki)

### Adapterファイル一覧

| 広告種類        | Classファイル名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner.kt |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial.kt |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio.kt |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio.kt |

#### インターステイシャル広告の利用について
- インターステイシャルActivityに下記プロパティを追加してください。
- サンプルkt 
```
companion object {
    var sid: String? = null
}
```
- AMoAdMoPubAdapterInterstitial.kt内の下記のコードを、任意のインターステイシャルActivity名.sidへ変更してください。
- AMoAdMoPubAdapterInterstitial.kt(line:53)
```
_interstitialData?.sid.let {
　　　　InterstitialActivity.sid = it
}
```
- アプリの画面向きを固定せず、rotate可能な実装の場合、AndroidManifest.xml内のインターステイシャル広告用のactivityに対して、configChangesを追加してください。
- サンプルXML
```
<activity android:name=".InterstitialActivity"
            android:configChanges="orientation|keyboardHidden|screenSize" />
```

- また、該当するインターステイシャル広告用のActivityに、override onConfigurationChangedを実装してください。
- サンプルkt
```
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    InterstitialAd.onConfigurationChanged(newConfig)
}
```

#### インフィードAfiO広告の利用について
- 自動更新に対応していないため、インフィードAfiO広告用のActivity内のMoPubViewインスタンスに対し、下記プロパティを割り当ててください。
- サンプルkt
```
moPubView?.autorefreshEnabled = false
```

## その他、関連ドキュメント
- [MoPub Android SDK](https://developers.mopub.com/docs/android/)