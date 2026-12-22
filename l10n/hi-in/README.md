![Stumpless लोगो](../../assets/logo-and-name.svg)

**उच्च प्रदर्शन और समृद्ध सुविधाओं के लिए बनाई गई C लॉगिंग लाइब्रेरी।**

[![Linux Builds](https://github.com/goatshriek/stumpless/actions/workflows/linux.yml/badge.svg)](https://github.com/goatshriek/stumpless/actions/workflows/linux.yml)
[![Windows Builds](https://github.com/goatshriek/stumpless/actions/workflows/windows.yml/badge.svg)](https://github.com/goatshriek/stumpless/actions/workflows/windows.yml)
[![Mac Builds](https://github.com/goatshriek/stumpless/actions/workflows/mac.yml/badge.svg)](https://github.com/goatshriek/stumpless/actions/workflows/mac.yml)
[![Coverage Report](https://codecov.io/gh/goatshriek/stumpless/branch/latest/graph/badge.svg)](https://codecov.io/gh/goatshriek/stumpless)
[![SonarCloud Status](https://sonarcloud.io/api/project_badges/measure?project=stumpless&metric=alert_status)](https://sonarcloud.io/dashboard?id=stumpless)
[![Gitter](https://badges.gitter.im/stumpless/community.svg)](https://gitter.im/stumpless/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)
[![Apache 2.0 License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.1-ff69b4.svg)](https://github.com/goatshriek/stumpless/blob/latest/docs/CODE_OF_CONDUCT.md)


[English](../../README.md) | [Français](../fr-fr/README.md) | [हिन्दी](./README.md) | [한국어](../ko-kr/README.md) | [简体中文](../zh-cn/自述.md)


[मुख्य विशेषताएँ](#key-features) |
[तेज़ बिल्ड और इंस्टॉल](#quick-build-and-install) |
[बुनियादी उपयोग](#basic-usage) |
[योगदान करें](#contributing)


<a id="key-features"></a>
## मुख्य विशेषताएँ
Stumpless में कई ऐसी सुविधाएँ हैं जो C में लॉगिंग को तेज़ और आसान बना देती हैं:

 * [कई तरह की जगहों](#what-can-it-log-to) पर लॉग करें, जैसे Splunk, rsyslog,
   journald, Windows Event Log, sqlite और भी बहुत कुछ!
 * ज़रूरत के अनुसार संरचित (structured) और असंरचित (unstructured) दोनों तरह की लॉगिंग
 * Linux, Windows, Mac, FreeBSD, MinGW, MSYS2, Cygwin, DOS और अन्य पर बिल्ड हो जाती है
 * थ्रेड-सेफ़ (thread safe)
 * कंपाइल के समय इसे बदला या पूरी तरह हटाया जा सकता है, ताकि रनटाइम पर कोई अतिरिक्त लागत न आए
 * कई भाषाओं में स्थानीयकृत 🇦🇱 🇧🇷 🇧🇬 🇨🇳 🇨🇿 🇩🇪 🇩🇰 🇪🇸 🇫🇷 🇬🇷 🇭🇺 🇮🇳 🇮🇱 🇮🇹
   🇯🇵 🇰🇪 🇰🇷 🇵🇱 🇸🇰 🇱🇰 🇸🇪 🇹🇷 🇺🇸 🇻🇳 🇪🇬🇷🇴
   ([अपनी भाषा जोड़ें!](https://github.com/goatshriek/stumpless/blob/latest/docs/localization.md))
 * आसानी से मिलने वाला
   [दस्तावेज़](https://goatshriek.github.io/stumpless/docs/c/latest/),
   [उदाहरण](https://github.com/goatshriek/stumpless/tree/latest/docs/examples),
   और [सहायता](https://gitter.im/stumpless/community)।


<a id="what-can-it-log-to"></a>
### यह किन-किन जगहों पर लॉग कर सकती है?
इस लाइब्रेरी का एक मुख्य लक्ष्य कई तरह के लॉग टारगेट के लिए एक जैसा लॉगिंग इंटरफ़ेस
देना है। इसका मतलब है कि आप सिर्फ़ यह तय करने पर ध्यान दे सकते हैं कि कौन-सी घटनाएँ (events)
दर्ज करनी हैं और उन्हें कहाँ भेजना है, बिना अलग SDK ढूँढे या उन्हें सही जगह पहुँचाने के लिए
डेमन और प्लगइन जोड़े। Stumpless इन जगहों पर लॉग लिख सकती है:

 * साधारण कैरेक्टर बफ़र
 * फ़ाइलें और स्ट्रीम
 * Unix सॉकेट (जैसे लोकल syslog डेमन)
 * नेटवर्क सर्वर (IPv4 या IPv6, TCP या UDP)
 * Systemd Journald सेवा
 * Sqlite3 डेटाबेस
 * Windows Event Log
 * कस्टम फ़ंक्शन, किसी भी और ज़रूरत के लिए

जो चाहिए वह नहीं दिख रहा? अपने अनुरोध के साथ एक
[issue](https://github.com/goatshriek/stumpless/issues/new?template=feature_request.md)
बनाइए और हम उसे अपने
[रोडमैप](https://github.com/goatshriek/stumpless/blob/latest/docs/roadmap.md) में जोड़ लेंगे!


<a id="quick-build-and-install"></a>
## तेज़ बिल्ड और इंस्टॉल
Stumpless को बिल्ड करने के लिए सिर्फ़ cmake और cmake के साथ चलने वाला कोई बिल्ड टूलचेन
(जैसे GCC या Visual Studio) चाहिए।

```sh
# सोर्स ट्री का सबसे नया वर्शन क्लोन करें
git clone git@github.com:goatshriek/stumpless.git

# नई बिल्ड डायरेक्टरी बनाएँ
mkdir build
cd build

# नया बिल्ड कॉन्फ़िगर करें
cmake ../stumpless

# stumpless बिल्ड करें (4 थ्रेड के साथ - ज़रूरत के हिसाब से बदलें)
cmake --build . --parallel 4

# लाइब्रेरी इंस्टॉल करें (इसके लिए शायद sudo की ज़रूरत पड़ेगी)
sudo cmake --install .
```

अलग-अलग माहौल में या दूसरे टूलचेन के साथ stumpless को बिल्ड और इंस्टॉल करने के बारे में
ज़्यादा जानकारी के लिए
[इंस्टॉलेशन निर्देश](https://github.com/goatshriek/stumpless/blob/latest/INSTALL.md) देखें।


<a id="basic-usage"></a>
## बुनियादी उपयोग
शुरू करने का सबसे आसान तरीका है `stumplog` फ़ंक्शन का इस्तेमाल करना, जो स्टैंडर्ड लाइब्रेरी के
`syslog` फ़ंक्शन की सीधी जगह ले लेता है:

```c
// अगर आप अब तक यह करते आए हैं:
syslog( LOG_INFO | LOG_USER, "My message #%d", count );

// तो आप इसे बदलकर शुरू कर सकते हैं:
stumplog( LOG_INFO | LOG_USER, "My message #%d", count );
```

अगर आपने कोई टारगेट नहीं खोला है, तो संदेश उस प्लेटफ़ॉर्म के डिफ़ॉल्ट टारगेट पर लॉग होंगे:
Linux पर यह `/dev/log` है, Mac सिस्टम पर `/var/run/syslog`, और Windows मशीन पर Windows
Event Log। अगर आप `stumplog` को कॉल करने से पहले एक या कई टारगेट खोल लेते हैं, तो लॉग सबसे
हाल ही में खोले गए टारगेट पर भेजे जाएँगे।

अगर आप और भी छोटा फ़ंक्शन कॉल चाहते हैं, तो मौजूदा टारगेट पर संदेश भेजने के लिए `stump`
फ़ंक्शन इस्तेमाल कर सकते हैं। आप `printf` की तरह ही फ़ॉर्मेट स्पेसिफ़ायर भी इस्तेमाल कर सकते हैं:

```c
stump( "Login attempt failure #%d for user %s", count, username );
```

अगर आपको फ़ॉर्मेट स्पेसिफ़ायर की ज़रूरत नहीं है, तो `_str` वाले वर्शन इस्तेमाल करें:
ये तेज़ भी हैं और ज़्यादा सुरक्षित भी!

```c
stump_str( "Login failure! See structured data for info." );
```

अगर आप डिफ़ॉल्ट की जगह कोई ख़ास टारगेट खोलना चाहते हैं, तो जिसकी ज़रूरत है उसे खोलिए और संदेश
भेजना शुरू कर दीजिए। उदाहरण के लिए, `example.log` नाम की फ़ाइल में लॉग करने के लिए:

```c
target = stumpless_open_file_target( "example.log" );

// डिफ़ॉल्ट रूप से आख़िरी खोला गया टारगेट इस्तेमाल होता है
stump( "Login attempt failure #%d for user %s", count, username );
```

Splunk या rsyslog जैसी किसी चीज़ को नेटवर्क पर संदेश भेजना भी उतना ही आसान है:

```c
target = stumpless_open_udp4_target( "send-to-splunk-example",
                                     "mylogserver.com" ); // या कोई IP इस्तेमाल करें
stump( "Login attempt failure #%d for user %s", count, username );
```

अगर आपके पास कई टारगेट हैं, तो आप अपने चुने हुए टारगेट पर इस तरह संदेश भेज सकते हैं:

```c
stumpless_add_message( target,
                       "Login attempt failure #%d for user %s",
                       count,
                       username );
```


### गंभीरता (Severity) के शॉर्टहैंड
लॉगिंग कॉल में सीधे गंभीरता का स्तर (severity level) बताना आम बात है, इसलिए stumpless
कुछ मैक्रो फ़ंक्शन देता है जिनसे यह कम शब्दों में और ज़्यादा कुशलता से हो जाता है। उदाहरण के लिए,
INFO गंभीरता वाले संदेश लॉग करने के लिए आप यह कर सकते हैं:

```c
stump_i( "this gets logged as an info message" );
```

और अगर आप हर संदेश में सोर्स फ़ाइल, लाइन नंबर और फ़ंक्शन का नाम भी देखना चाहते हैं, तो
`_t` इस्तेमाल करें (यहाँ 't' का मतलब trace है):

```c
stump_t( "this includes source info" );
```

इन फ़ंक्शन का एक और फ़ायदा यह है कि `STUMPLESS_ENABLE_UPTO` या `STUMPLESS_DISABLE_DOWNTO`
सिंबल डिफ़ाइन करके इन्हें कंपाइल के समय हटाया जा सकता है। इससे अलग-अलग बिल्ड के बीच लॉगिंग
स्तर बदलना आसान हो जाता है, जैसे प्रोडक्शन और डीबग वर्शन बनाना, वह भी सोर्स कोड में बिना किसी
अंतर के।

```c
// इसे stumpless.h इन्क्लूड होने से पहले ज़रूर डिफ़ाइन करें
#define STUMPLESS_ENABLE_UPTO_INFO

// ...

// यह लॉग बिना किसी दिक्कत के चला जाएगा
stump_i( "I'm doing that thing you asked" );

// यह डीबग संदेश पूरी तरह हटा दिया जाता है: रनटाइम पर कोई असर नहीं
stump_d( "DEBUG info: %d, %d, %s", thing_1, thing_2, stringy_thingy );
```

गंभीरता वाले सभी शॉर्टहैंड फ़ंक्शन की पूरी सूची देखने के लिए
[stumpless/level](https://github.com/goatshriek/stumpless/tree/latest/include/stumpless/level)
में मौजूद हेडर देखें, या एक पूरा प्रोग्राम चलता हुआ देखने के लिए
[severity level उदाहरण](https://github.com/goatshriek/stumpless/tree/latest/docs/examples/severity_level)
देखें।


### और भी उदाहरण
ऊपर के परिदृश्यों के ज़्यादा विस्तृत उदाहरणों, ख़ास टारगेट प्रकारों के इस्तेमाल, ज़्यादा जटिल
संदेश संरचनाओं को संभालने और बहुत कुछ के लिए
[उदाहरण](https://github.com/goatshriek/stumpless/blob/latest/docs/examples) देखें।
इनमें टिप्पणियों वाली कोड फ़ाइलें हैं जिन्हें आप कंपाइल करके चला सकते हैं और शुरुआत करने के लिए
बदलकर देख सकते हैं।


<a id="contributing"></a>
## योगदान करें
कोई समस्या दिखी या किसी नई सुविधा का सुझाव है? बस किसी एक टेम्पलेट का इस्तेमाल करके एक
issue बना दीजिए, हम जितनी जल्दी हो सके जवाब देंगे। ओपन सोर्स समुदाय को कुछ लौटाने के अलग-अलग
तरीकों की ज़्यादा जानकारी के लिए आप प्रोजेक्ट के
[योगदान दिशानिर्देश](https://github.com/goatshriek/stumpless/blob/latest/docs/CONTRIBUTING.md)
भी देख सकते हैं।

अगर आप ख़ुद कोड लिखना या कोई बदलाव करना चाहते हैं, तो विस्तृत जानकारी के लिए
[डेवलपमेंट गाइड](https://github.com/goatshriek/stumpless/blob/latest/docs/development.md)
देखें। आपके अनुभव और योगदान देने की आपकी जानकारी के हिसाब से कई विकल्प हैं।

पहला विकल्प उन issue की सूची देखना है जिन पर
[good first issue](https://github.com/goatshriek/stumpless/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
का लेबल लगा है। इन्हें इस तरह चुना जाता है कि काम छोटा हो लेकिन सार्थक, और इनमें पूरा करने के
सामान्य तरीके की जानकारी भी दी जाती है। अगर आप इस प्रोजेक्ट या सामान्य रूप से ओपन सोर्स में
योगदान को परखना चाहते हैं, तो यहाँ से शुरुआत करना बढ़िया रहता है।

ज़्यादा अनुभवी डेवलपर प्रोजेक्ट के सभी issue की पूरी सूची और
[रोडमैप](https://github.com/goatshriek/stumpless/blob/latest/docs/roadmap.md)
देखना पसंद कर सकते हैं। अगर कोई चीज़ आपको पसंद आए, तो मौजूदा issue में टिप्पणी करें, या अगर वह
मौजूद नहीं है तो नया issue खोलें, और उस पर काम करने का अपना इरादा बताएँ ताकि दूसरों को पता चले कि
उस पर काम चल रहा है।


## दस्तावेज़ और समुदाय
अगर आप जानना चाहते हैं कि stumpless में कोई ऐसी चीज़ कैसे काम करती है जिसे यहाँ नहीं समझाया गया,
तो आप
[docs फ़ोल्डर](https://github.com/goatshriek/stumpless/blob/latest/docs/)
में रखे दस्तावेज़ का संबंधित हिस्सा देख सकते हैं। रिपॉज़िटरी के फ़ोल्डरों की अपनी README फ़ाइलें
हैं, जिनमें बताया गया है कि उनमें क्या है और कौन-सी और ज़रूरी जानकारी है। हर फ़ंक्शन का दस्तावेज़
[प्रोजेक्ट वेबसाइट](https://goatshriek.github.io/stumpless/) पर भी उपलब्ध है, C लाइब्रेरी के लिए भी
और C++ जैसी दूसरी भाषाओं की बाइंडिंग के लिए भी।

Stumpless के लोकल इंस्टॉलेशन में `man` पेज के रूप में भी दस्तावेज़ शामिल होता है। लाइब्रेरी
इंस्टॉल करने के बाद, आप किसी भी हेडर फ़ाइल (और उसमें मौजूद फ़ंक्शन) का दस्तावेज़ देखने के लिए
`man` को हेडर के नाम के साथ चलाएँ, जिसमें डायरेक्टरी के अलग करने वाले चिह्न की जगह अंडरस्कोर हो।
उदाहरण के लिए, सरल स्ट्रिंग संदेश लॉग करने वाले फ़ंक्शन का दस्तावेज़ देखने के लिए
`man stumpless_log.h`।

प्रोजेक्ट टीम और व्यापक समुदाय से सहायता पाने के भी कई तरीके हैं।

 * किसी ख़ास सवाल या सुझाव पर जवाब पाने के लिए GitHub पर
   [issues](https://github.com/goatshriek/stumpless/issues) और
   [discussions](https://github.com/goatshriek/stumpless/discussions) अच्छे तरीके हैं।
 * [gitter](https://gitter.im/stumpless/community) पर एक स्थायी चैट है, जहाँ आपको घोषणाएँ मिलेंगी
   और आप सवाल पूछ सकते हैं।
 * प्रोजेक्ट की ख़बरें आमतौर पर Twitter पर
   [goatshriek](https://twitter.com/goatshriek) की ओर से
   [#StumplessLib](https://twitter.com/search?q=%23StumplessLib) के साथ भी घोषित होती हैं।
 * अगर आप निजी तौर पर बात करना चाहते हैं, तो मुख्य मेंटेनर से
   [ईमेल](mailto:joel@goatshriek.com) पर संपर्क कर सकते हैं। प्रोजेक्ट की सुरक्षा
   समस्याओं की [सूचना](https://github.com/goatshriek/stumpless/blob/latest/docs/SECURITY.md#reporting-a-vulnerability)
   देने का यही पसंदीदा तरीका है, ताकि हम उन्हें जल्द से जल्द ठीक कर सकें और दुरुपयोग का जोखिम घटा सकें।