# ऐप बनाने की विधि - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

घर पर Android और Windows एप्लिकेशन बनाने की व्यावहारिक और अनुशासित विधि, Biblioteca Lucas (2026-12-13) के साथ कठिन अनुभव से सीखी गई। विचार: ऐसे ऐप दिए बिना तेज़ी से बिल्ड करना जो खुलते ही नहीं।

## सिद्धांत

1. **देने से पहले चलाएँ।** बिल्ड करना, साइन करना और हैश सत्यापित करना यह साबित नहीं करता कि ऐप खुलता है। हर डिलीवरी एमुलेटर या असली डिवाइस में कम से कम एक बार खोली जाती है और मुख्य स्क्रीन देखी जाती है।
2. **ठीक करने से पहले पुनः उत्पन्न करें।** stacktrace या पुनरुत्पत्ति के बिना, हर सुधार अनुमान है। पहले संस्करण से तकनीकी विवरण वाली त्रुटि स्क्रीन।
3. **अलग थ्रेड।** नेटवर्क, डिस्क और बड़ा पार्सिंग UI थ्रेड से बाहर (`ExecutorService`); इंटरफ़ेस केवल मुख्य थ्रेड पर (`runOnUiThread`)।
4. **मौन विफलताओं से बचाव।** assets, नेटवर्क और JSON में try/catch; सुरक्षित डिफ़ॉल्ट मान; `UncaughtExceptionHandler` जो त्रुटि दिखाता है और साफ़ बंद होता है।
5. **रहस्य रिपॉज़िटरी से बाहर।** साइनिंग कुंजियाँ वातावरण या सुरक्षित भंडार से; `*.jks`, `*.keystore`, `.env` `.gitignore` में; प्रकाशित करने से पहले स्कैन।
6. **सार्वजनिक डेटा आंतरिक से अलग।** सार्वजनिक कैटलॉग रिपॉज़िटरी में; कतारें, चेकपॉइंट और व्यक्तिगत डेटा स्थानीय रूप से बनाए जाते हैं और संस्करणित नहीं होते।
7. **हिस्से के अनुसार भाषा।** CLI, सेवाओं और एकल-फ़ाइल Windows बाइनरी के लिए Go; हल्के APK के लिए Gradle के बिना शुद्ध Java; डेटा तैयार/सत्यापित करने के लिए Python; Rust केवल यदि प्रदर्शन माँगे।

## संरचना और दस्तावेज़

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): वास्तव में की गई गलतियाँ और उन्हें न दोहराने का तरीका।
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): कोई भी ऐप देने से पहले चेकलिस्ट।
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): मैनुअल बिल्ड मार्ग aapt2/javac/d8/zipalign/apksigner।
- [docs/windows-go.md](docs/windows-go.md): Go, GitHub Release और साइनिंग के साथ Windows मार्ग।

## इसका उपयोग कैसे होता है

1. बिल्ड करने से पहले, सिद्धांत और त्रुटियों का दस्तावेज़ पढ़ें: वे पहले से भुगते हुए झटके हैं, सिद्धांत नहीं।
2. हिस्से के अनुसार मार्ग चुनें: Gradle के बिना Android (`docs/android-sin-gradle.md`) या Go के साथ Windows (`docs/windows-go.md`)।
3. बिल्ड करें, एमुलेटर या असली डिवाइस में ऐप खोलें और कुछ भी देने से पहले मुख्य स्क्रीन देखें।
4. पूरी `docs/checklist-entrega-app.md` सूची और सत्यापन के प्रमाण के साथ समाप्त करें, केवल हैश नहीं।

## ऐप रिपॉज़िटरी

- `biblioteca-lucas-mateo`: पुस्तक कैटलॉग + कतार, Android, v2.3 काम कर रहा है।
- `gembridge-companion-go`: Go में MCP companion, Release द्वारा Windows बाइनरी।

## स्थिति और गोपनीयता

विधि 2026-12-13 से लागू है। कोई व्यक्तिगत डेटा, कुंजियाँ या टोकन नहीं। लेखक: Lucas Mateo Tabares Franco। MIT लाइसेंस।

<!-- donaciones-lucas-mateo -->
## इस परियोजना का समर्थन करें

यह परियोजना अपने लाइसेंस के तहत मुफ़्त और ओपन सोर्स है, और ऐसी ही रहेगी। यदि यह आपको उपयोगी लगे और आप Lucas Mateo Tabares Franco के काम का समर्थन करना चाहें, तो आप स्वैच्छिक दान कर सकते हैं। दान करना इसके उपयोग की शर्त नहीं है, इससे सुविधाएँ या सहायता नहीं मिलती, और लाइसेंस नहीं बदलता।

- **Binance Pay ID (Binance UID):** `73300140`

<details>
<summary>क्रिप्टोकरेंसी दान</summary>

- **USDT (BEP20 / BNB Smart Chain नेटवर्क):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (Bitcoin नेटवर्क):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (Tron / TRC20 नेटवर्क; न्यूनतम जमा >0.99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

प्रत्येक संपत्ति के लिए दिखाए गए नेटवर्क का ही उपयोग करें; किसी अन्य नेटवर्क से भेजने पर धन खो सकता है।
</details>
