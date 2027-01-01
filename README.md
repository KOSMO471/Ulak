# Ulak — P2P Görüntülü Görüşme ve Paylaşım / P2P Video Call & Sharing
Web Sitesi/Web Site: https://kosmo471.github.io/Ulak/

[Türkçe](#türkçe) | [English](#english)

## Türkçe

**Ulak**, tarayıcı üzerinden **WebRTC** teknolojisiyle doğrudan eşler arası (**P2P**) görüntülü ve sesli görüşme, ekran paylaşımı ile link ve dosya aktarımı yapmayı sağlayan bir web uygulamasıdır. İçerik depolayan bir arka uç sunucusu bulunmaz; bağlantı kurma aşamasında STUN sunucusu (`stun:stun.l.google.com:19302`) kullanılır ve görüşme ile veri kanalı (`p2p-share`) eşler arasında doğrudan ilerler.

### Proje Yapısı

* `index.html`: Ulak'ı tanıtan, eşleşme adımlarını ve paylaşım özelliklerini anlatan, Türkçe/İngilizce dil desteği ve gizlilik/yasal uyarılar sunan ana sayfa.
* `Ulak.html`: Görüşme ekranı, medya/ekran kontrolleri, SDP sinyal kodları ve 32 KB parçalı dosya/link paylaşım arayüzünü barındıran uygulama sayfası.
* `ulak-logo.png` *(opsiyonel)*: Marka görseli; dosya bulunmadığında dahili vektör logo otomatik devreye girer.

### Özellikler

* **Görüntülü ve Sesli Görüşme:** Kamera ve mikrofon erişimi ile doğrudan P2P medya akışı.
* **Kamera, Mikrofon ve Ekran Paylaşımı Kontrolü:** Görüşme sırasında kamerayı açıp kapatma, mikrofonu susturma/açma ve ekran paylaşımını başlatıp durdurma.
* **SDP Kod Tabanlı Eşleştirme:** Teklif kodu oluşturma, cevap kodu üretme, gelen cevabı bağlama ve tek tıkla kopyalama.
* **Link, Belge ve Medya Paylaşımı:** `RTCDataChannel` üzerinden **32 KB** (`32768` bayt) parçalar halinde dosya aktarımı; görsel, ses, video ve indirmeye uygun dosyaların akışta görüntülenmesi.
* **Türkçe / İngilizce Dil Desteği:** Hem ana sayfada (`index.html`) hem de görüşme ekranında (`Ulak.html`) dil değiştirme seçeneği.
* **Başlangıç Rehberi:** Her açılışta gösterilen ve üst çubuktan yeniden açılabilen kullanım rehberi.

### Kullanım Adımları

1. `index.html` veya `Ulak.html` dosyasını bir web tarayıcısında açın *(kamera, mikrofon ve ekran paylaşımı için tarayıcıların güvenlik gereği `https://` veya `localhost` ortamı isteyebileceğini unutmayın)*.
2. `index.html` üzerinden **Ulak'ı Aç** seçeneğiyle görüşme ekranına geçin.
3. **Görüntülü Başlat** veya **Sadece Sesli** butonuna tıklayarak kamera ve mikrofon izinlerini verin.
4. **Görüşmeyi başlatan taraf:** **Teklif Kodu Oluştur** butonuna basar, kodu kopyalar ve karşı tarafa gönderir.
5. **Karşı taraf:** Gelen kodu **Gelen Kod** alanına yapıştırır, **Cevap Kodu Üret** butonuna basar ve oluşan kodu geri gönderir.
6. **İlk kişi:** Gelen cevap kodunu **Gelen Kod** alanına yapıştırıp **Cevabı Bağla** butonuna basar. Bağlantı açıldığında görüşme başlar ve paylaşım alanı aktif olur.

### Gizlilik ve Yasal Uyarılar

* **İçerik Depolama Yoktur:** Ulak, paylaşılan dosyaları veya görüşme içeriklerini depolayan merkezi bir sunucu kullanmaz; aktarım eşler arasında doğrudan gerçekleşir.
* **Ağ ve STUN Bilgisi:** Bağlantı kurarken STUN sunucusu kullanılması nedeniyle ağ seviyesinde IP ve bağlantı meta verileri görülebilir.
* **Kullanıcı Sorumluluğu:** Paylaşılan linklerin, dosyaların ve görüşme içeriklerinin hukuka uygunluğu ve güvenliği kullanıcıya aittir. Yazılım "olduğu gibi" sunulur.

---

## English

**Ulak** is a browser-based communication web app built on **WebRTC** that supports direct peer-to-peer (**P2P**) video and audio calls, screen sharing, and link/file transfers. It has no content-storing backend server; it uses a STUN server (`stun:stun.l.google.com:19302`) during connection setup, while media and the `p2p-share` data channel run directly between peers.

### Project Structure

* `index.html`: Landing page introducing Ulak, pairing steps, sharing capabilities, Turkish/English language switching, and privacy/legal notices.
* `Ulak.html`: Call and sharing interface with media/screen controls, SDP signaling codes, and 32 KB chunked file/link sharing.
* `ulak-logo.png` *(optional)*: Brand image; if missing in the same folder, the built-in vector mark is used automatically.

### Features

* **Video & Audio Calls:** Direct P2P media streaming with camera and microphone permissions.
* **Media & Screen Controls:** Toggle camera, mute/unmute microphone, and start/stop screen sharing during a call.
* **SDP Code Signaling:** Generate an offer code, generate an answer code, connect an incoming answer, and copy codes easily.
* **Link, Document & Media Sharing:** **32 KB** (`32768`-byte) chunked file transfer over `RTCDataChannel` with in-feed previews for images, audio, and video, plus download links for files.
* **Turkish / English Language Toggle:** Switch interface labels between Turkish and English on both `index.html` and `Ulak.html`.
* **Onboarding Guide:** Step-by-step usage guide shown on launch and accessible anytime from the top bar.

### How to Use

1. Open `index.html` or `Ulak.html` in a web browser *(note that browsers typically require `https://` or `localhost` for camera, microphone, and screen sharing access)*.
2. From `index.html`, click **Open Ulak** to launch the call screen.
3. Click **Start Video** or **Audio Only** and grant camera and microphone permissions.
4. **Caller:** Click **Create Offer**, copy the generated code, and send it to the other peer.
5. **Callee:** Paste the code into **Incoming Code**, click **Generate Answer**, and send the answer code back.
6. **Caller:** Paste the answer code into **Incoming Code** and click **Connect Answer**. Once connected, the call starts and sharing controls become active.

### Privacy & Legal Notices

* **No Content Storage:** Ulak does not use a central server to store shared files or call contents; transfers occur directly between peers.
* **Network & STUN Notice:** Because a STUN server is used during connection setup, IP and connection metadata may be visible at the network level.
* **User Responsibility:** Users are responsible for the lawfulness and safety of shared links, files, and call contents. The software is provided "as-is".
