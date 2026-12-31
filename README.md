# ServerTV (Paper 1.21.x)

दीवार पर item-frame + map वाला टीवी, जिस पर YouTube चलता है। सर्वर पर मौजूद सब प्लेयर्स देख और कंट्रोल कर सकते हैं (सिर्फ़ OP नहीं)।

## 1. सर्वर पर ज़रूरी चीज़ें
- Paper 1.21.x और Java 21
- `ffmpeg` और `yt-dlp` (सर्वर मशीन पर, PATH में)
  - Linux: `sudo apt install ffmpeg` और `sudo pip install -U yt-dlp` (या yt-dlp की GitHub से binary)
  - Windows: दोनों की .exe डाउनलोड करके PATH में डालो, या config.yml में पूरा path लिखो
  - yt-dlp को अपडेट रखो, YouTube बदलता रहता है: `yt-dlp -U`
- Bedrock प्लेयर्स के लिए Geyser + Floodgate

## 2. Build
```
mvn package
```
जार यहाँ बनेगा: `target/ServerTV-1.0.0.jar` → इसे सर्वर के `plugins/` में डालो और रीस्टार्ट करो।
(IntelliJ में प्रोजेक्ट खोलो → Maven → package भी चलेगा।)

## 3. कैसे चलाएँ
1. दीवार की तरफ़ देखो और `/tv spawn` (या `/tv spawn 6 4` साइज़ के लिए)
2. टीवी पर **राइट-क्लिक** → मेन्यू (सर्च / लिंक / pause / stop / हटाओ)
   - **की-बाइंड:** `Shift + F` (swap hands) दबाओ, पास वाले टीवी का मेन्यू खुल जाएगा। यह Minecraft की अपनी key है, इसलिए हर प्लेयर Controls में इसे बदल सकता है। Bedrock पर भी चलता है।
   - `/tv remote` से "TV Remote" आइटम मिलता है, राइट-क्लिक = मेन्यू
3. सर्च: मेन्यू में Search → चैट में नाम लिखो → रिज़ल्ट में से क्लिक करो। या `/tv search <शब्द>`
4. लिंक: मेन्यू में Link → चैट में paste करो। या `/tv play <लिंक>`
5. बाक़ी: `/tv pause`, `/tv stop`, `/tv remove [id]`, `/tv list`

## 4. सीमाएँ
- Minecraft maps पर वीडियो कम FPS (~6) और कम क्वालिटी का होगा।
- आवाज़ नहीं चलती। वीडियो चलने पर चैट में क्लिक-लिंक आता है, जिससे प्लेयर अपने ब्राउज़र/फ़ोन में वही वीडियो खोलकर आवाज़ सुन सकता है।
- बड़ी स्क्रीन / ज़्यादा FPS = ज़्यादा CPU और नेटवर्क। `config.yml` में `fps`, साइज़ और `max-active-streams` से कंट्रोल करो।
- पूरा मेन्यू वाला YouTube (होमपेज, कमेंट आदि) नहीं है। सर्च + कोई भी वीडियो/लाइव लिंक चलता है।

## 5. परमिशन
- `servertv.use` (default: सब), `servertv.spawn` (default: सब), `servertv.admin` (default: OP; किसी का भी टीवी हटा सकता है)
