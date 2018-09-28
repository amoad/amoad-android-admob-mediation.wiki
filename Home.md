<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd AdMob Mediation for Android

## 対応バージョン
Android 4.1 ( API Level 16 ) 以降

## 対応広告種類一覧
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

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89) を参考に amoad-android-sdk を導入してください。

### STEP2: Google Mobile Ads SDKの導入

- [Google Mobile Ads SDK > Get Started](https://developers.google.com/admob/android/quick-start) を参考に Google Mobile Ads SDK を導入してください。

### STEP3: AMoAdAdMobAdapterの導入

- app/src/source/java/以下に、com.google.ads.mediationのpackageを作成し  
amoad-android-admob-mediation > Modules フォルダ以下のファイルをすべて導入してください。

### STEP4: AdMob管理画面での各種設定

- 詳しくは [AdMob管理画面ガイド]( AdMob-管理画面ガイド ) を参考にしてください。

#### その他、関連ドキュメント

- [AdMob　メディエーションに関して](https://support.google.com/admob/answer/3063564?hl=ja&ref_topic=7383089)
- [Google Mobile Ads SDK for Android](https://developers.google.com/admob/android/quick-start)

## 実装ガイド

### メディエーションの基本仕様について

1. Activityにおいて Google Mobile Ads SDK を利用して広告枠を作成する。  
2. 作成した広告枠をload -> CustomEventClass がcallされる。  
3. CustomEventClassにおいて AMoAd SDK を利用してAMoAd広告枠が作成される。  
上記のような流れになっております。  

- 詳しくは [Google Mobile Ads SDK for Android](https://developers.google.com/admob/android/custom-events) ・
 [AMoAd SDK for Android Wiki](https://github.com/amoad/amoad-android-sdk/wiki) を参考にしてください。

- 実装に関しては、amoad-android-admob-mediation > AMoAdAdMobDemoを参考に実装してください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。  
広告枠に対するプロパティの割り当てなど、必要に応じて編集し使用してください。

### CustomEventClass一覧

| 広告種類        | Class名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdAdMobAdapterBanner|
| インターステイシャル広告 | AMoAdAdMobAdapterInterstitial |
| インフィード AfiO広告 | AMoAdAdMobAdapterInfeedAfio |
| インタースティシャル AfiO広告 | AMoAdAdMobAdapterInterstitialAfio |

### 初期設定

- 初期設定については [Google Mobile Ads SDK for Android > 
 Get Started](https://developers.google.com/admob/android/quick-start) を参考に実装してください。  

- アプリIDの指定

AndroidManifest.xmlにおいて、AdMob管理画面で登録したアプリIDを指定します。

```
[AndroidManifest.xml]

<!-- Sample AdMob App ID: ca-app-pub-3940256099942544~3347511713 -->
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="REPLACE_WITH_YOUR_ADMOB_APP_ID"/>
```

MainActivity > onCreate等で、AdMob管理画面で登録したアプリIDを指定します。

```
[kotlin]

MobileAds.initialize(this, "AppId")
```

- テスト時のdeviceIDの指定

テスト時の実機debugに関しては、各device毎のIDを指定する必要があります。  

```
[kotlin]

val request = AdRequest.Builder()
.addTestDevice("deviceID")
.build()
```

### バナー広告について

- [Google Mobile Ads SDK for Android > Banner Ads](https://developers.google.com/admob/android/banner) を参考に実装してください。  

- AMoAd 管理画面の枠の設定で、「自動更新間隔(秒)」を 0 に設定してください。  
（AdMob管理画面 > 広告ユニット > 詳細設定 > 自動更新で設定した値でのローテーション間隔となります。）

### インターステイシャル広告に関して

- [Google Mobile Ads SDK for Android > Interstitial Ads](https://developers.google.com/admob/android/interstitial) を参考に実装してください。  

- 画面回転に対応しているアプリの場合、InterstitialActivity > onDestroy() に下記のコードを追加してください。

```
[kotlin]

override fun onDestroy() {
    AMoAdAdMobAdapterInterstitial.readSid()?.let {
        AMoAdAdMobAdapterInterstitial.closeInterstitial(it)
    }
    super.onDestroy()
}
```

### インフィードAfio広告に関して

- [Google Mobile Ads SDK for Android > Banner Ads](https://developers.google.com/admob/android/banner) を参考に実装してください。  

- AdView、CustomEventBannerを利用した、バナー広告としての配信となります。
- AdMob管理画面 > 広告ユニット > 詳細設定 > 自動更新で設定した値でのローテーション間隔となります。
- Activityから、xmlファイルのリソースIDを AMoAdAdMobAdapterInfeedAfio Class に渡す仕様となっています。  

```
[例: kotlin]

val extras = Bundle()

// keyにはAMoAdAdMobAdapterInfeedAfio.extrasKeyを指定してください。
extras.putInt(AMoAdAdMobAdapterInfeedAfio.extrasKey, R.layout.item_afio)

// request時 addCustomEventExtrasBundleに作成したBundleを引数で渡す
val request = AdRequest.Builder().addCustomEventExtrasBundle(AMoAdAdMobAdapterInfeedAfio::class.java, extras).build()
```

### インターステイシャルAfio広告に関して

- [Google Mobile Ads SDK for Android > Interstitial Ads](https://developers.google.com/admob/android/interstitial) を参考に実装してください。  
