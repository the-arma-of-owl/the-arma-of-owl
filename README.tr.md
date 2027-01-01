<p align="center"><img src="assets/banner-tr.png" alt="Efe Çam. Uzay güvenliği, adli bilişim ve çalıştırabileceğiniz araçlar." width="100%"></p>

Fırat Üniversitesi Adli Bilişim Mühendisliği'nde okuyorum. Uzay araçlarının güvenliği üzerine çalışıyor, açık kaynak yazılımlardaki açıkları bildiriyor ve hemen kullanabileceğiniz araçlar yazıyorum.

[efe.im](https://efe.im) · [LinkedIn](https://www.linkedin.com/in/efe-cam) · [ORCID](https://orcid.org/0009-0003-2488-1287) · [PGP](https://efe.im/pgp.asc) · [English](README.md)

<sub>PGP parmak izi: <code>E5AC 8BA1 5CA6 2547 C719 B6B2 CA18 F952 D2BB 2198</code></sub>

### Araştırma

<table>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/lifesat"><img src="assets/logo/lifesat.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/lifesat">LIFESAT</a></b><br>Kimliği doğrulanmış bir uydu komutu güvenli de midir? LIFESAT, komutu gönderilmeden önce dijital ikizde sınıyor. Bildiriyi birinci sınıfta tek başıma yazdım, IAC 2026'da sundum (IAC-26-D5.4.11) ve IAF Young Pioneer Award'ın dört finalistinden biri oldum.</td></tr>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/kazazi-backbite-asymptotic"><img src="assets/logo/backbite.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/kazazi-backbite-asymptotic">Kazazi'nin backbite sanısı</a></b><br>Lean 4'te denetlenmiş asimptotik ispat. Kazazi'nin sonradan yayımladığı tam ispat bu çalışmaya atıf yapıyor (<a href="https://arxiv.org/abs/2612.06842">arXiv:2612.06842</a>).</td></tr>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/davidson-conjecture-4-3-counterexample"><img src="assets/logo/davidson.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/davidson-conjecture-4-3-counterexample">Davidson'ın 4.3 sanısı</a></b><br>Sanının yanlış olduğunu gösteren karşı örnek, kesin sertifikası ve Lean 4 ispatı.</td></tr>
</table>

<sub>İki matematik projesini ben yönettim; ispatları ve hesapları yapay zekâ sistemleri yaptı. Kimin ne yaptığı her repoda yazıyor. İkisi de henüz hakem denetiminden geçmedi.</sub>

### Güvenlik

Özel olarak bildirdiğim, düzeltilmiş ve herkese açıklanmış açıklar.

| Proje | Yıldız | Bildirdiğim açık | Önem | Düzeltilen sürüm | CVE |
|---|---|---|---|---|---|
| [Anchor](https://github.com/ZhFahim/anchor/security/advisories/GHSA-7q8p-2vc7-vq8v) | <img src="https://img.shields.io/github/stars/ZhFahim/anchor?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Giriş yapmış herhangi bir kullanıcı, aynı zamanda web sayfası olan bir profil resmi yükleyebiliyor; içindeki betik, bağlantıyı açan kişinin hesabını ele geçirebiliyordu * | Yüksek, 7.3 | 0.19.0 | – |
| [AudioBookRequest](https://github.com/markbeep/AudioBookRequest/security/advisories/GHSA-7x8v-w9r5-ggm3) | <img src="https://img.shields.io/github/stars/markbeep/AudioBookRequest?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Yeniden başlatmanın ardından sunucuya ilk ulaşan kişi kendi yönetici hesabını oluşturabiliyor ya da girişi herkes için kapatabiliyordu | Yüksek, 8.1 | 2.0.4 | [CVE-2027-26759](https://www.cve.org/CVERecord?id=CVE-2027-26759) |
| [TrailSnap](https://github.com/LC044/TrailSnap/security/advisories/GHSA-v5fw-93x5-46hc) | <img src="https://img.shields.io/github/stars/LC044/TrailSnap?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Giriş yapmadan herkes, tüm kullanıcıların arka plan görevlerini (fotoğraflarının sunucudaki yolları dahil) listeleyip iptal edebiliyor ve silebiliyordu * | Yüksek, 7.3 | 0.23.1 | [CVE-2026-163961](https://www.cve.org/CVERecord?id=CVE-2026-163961) |
| [TrailSnap](https://github.com/LC044/TrailSnap/security/advisories/GHSA-gwvw-5h9m-99pq) | <img src="https://img.shields.io/github/stars/LC044/TrailSnap?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Kullanıcı adını bilen herkes güvenlik sorusunun yanıtını sınırsız deneyip hesabı, yönetici hesabı dahil, ele geçirebiliyordu | Yüksek, 7.4 | 0.23.1 | [CVE-2026-163962](https://www.cve.org/CVERecord?id=CVE-2026-163962) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Yalnız içerik yetkisi olan bir yönetici hesabı bile tam yetkili süper yönetici oturumu elde edebiliyordu | Yüksek, 8.8 | 3.9.2 | [CVE-2026-163642](https://www.cve.org/CVERecord?id=CVE-2026-163642) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Herhangi bir yönetici hesabı, tasarım paketi yükleyerek şablon dizininin dışına, uygulamanın kendi yapılandırma dosyası dahil, dosya yazabiliyordu | Yüksek, 8.1 | 3.9.2 | [CVE-2026-163643](https://www.cve.org/CVERecord?id=CVE-2026-163643) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Giriş yapmadan herkes, kayıtlı her kullanıcının e-posta adresini, telefon numarasını ve diğer hesap bilgilerini okuyabiliyordu | Yüksek, 7.5 | 3.9.2 | [CVE-2026-163644](https://www.cve.org/CVERecord?id=CVE-2026-163644) |
| [Cloud Commander](https://github.com/coderaiser/cloudcmd/releases/tag/v20.0.5) | <img src="https://img.shields.io/github/stars/coderaiser/cloudcmd?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Özel hazırlanmış ada sahip bir dosya, onu düzenleyip düzenleyiciyi kapatan kullanıcının oturumunda kod çalıştırabiliyordu | Yüksek, 7.3 | 20.0.5 | [CVE-2026-163648](https://www.cve.org/CVERecord?id=CVE-2026-163648) |
| [Cloud Commander](https://github.com/coderaiser/cloudcmd/releases/tag/v20.0.5) | <img src="https://img.shields.io/github/stars/coderaiser/cloudcmd?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Özel hazırlanmış ada sahip bir dosya, onu medya görüntüleyicide açan kullanıcının oturumunda kod çalıştırabiliyordu | Yüksek, 7.3 | 20.0.5 | [CVE-2026-163647](https://www.cve.org/CVERecord?id=CVE-2026-163647) |
| [bark-server](https://github.com/Finb/bark-server/commit/a0ee81bd96c271cb344a1b779f30a85444a19937) | <img src="https://img.shields.io/github/stars/Finb/bark-server?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Sunucuya erişebilen herkes tek bir bildirim isteğiyle sunucuyu tüm kullanıcılar için çökertebiliyordu | Yüksek, 7.5 | 2.4.2 | [CVE-2026-163641](https://www.cve.org/CVERecord?id=CVE-2026-163641) |
| [Streama](https://github.com/streamaserver/streama/releases/tag/v1.11.5) | <img src="https://img.shields.io/github/stars/streamaserver/streama?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Giriş yapmış herhangi bir kullanıcı, yönetici dahil başka her hesabın parolasını değiştirip hesabı ele geçirebiliyordu | Yüksek, 8.8 | 1.11.5 | [CVE-2026-162899](https://www.cve.org/CVERecord?id=CVE-2026-162899) |
| [Vigil](https://github.com/valeriansaliou/vigil/releases/tag/v1.29.2) | <img src="https://img.shields.io/github/stars/valeriansaliou/vigil?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Durum sayfasını açabilen herkes, gizli anahtarları içeren yapılandırma dosyası dahil, sunucunun okuyabildiği her dosyayı okuyabiliyordu | Yüksek, 7.5 | 1.29.2 | [CVE-2026-162150](https://www.cve.org/CVERecord?id=CVE-2026-162150) |
| [CodeFever](https://github.com/PGYER/codefever/pull/240) | <img src="https://img.shields.io/github/stars/PGYER/codefever?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Deneme sınırı olmadığı için parola sıfırlama kodu tahmin edilip hesaplar ele geçirilebiliyordu * | Kritik, 9.8 | 21078db | [CVE-2026-160227](https://www.cve.org/CVERecord?id=CVE-2026-160227) |
| [CodeFever](https://github.com/PGYER/codefever/issues/242) | <img src="https://img.shields.io/github/stars/PGYER/codefever?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Varsayılan kurulumlarda parola sıfırlama kodu hesabın e-posta adresinden hesaplanabiliyordu; yönetici dahil her hesap ele geçirilebiliyordu * | Kritik, 9.8 | 21078db | [CVE-2023-54432](https://www.cve.org/CVERecord?id=CVE-2023-54432) |
| [SplitPro](https://github.com/oss-apps/split-pro/security/advisories/GHSA-xxcw-jhr2-v247) | <img src="https://img.shields.io/github/stars/oss-apps/split-pro?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Herhangi bir kullanıcı, başka bir kullanıcının banka bağlantı anahtarını elde edip onun banka hareketlerini okuyabiliyordu * | Orta, 5.9 | 2.2.1 | – |
| [WGDashboard](https://github.com/WGDashboard/WGDashboard/security/advisories/GHSA-6r42-rh28-558x) | <img src="https://img.shields.io/github/stars/WGDashboard/WGDashboard?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Parola sıfırlama kodu tahmin edilerek istemci hesapları ele geçirilebiliyordu * | Kritik | 4.3.5 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-p386-v34x-pg9w) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Her kullanıcı başkasının API anahtarlarını alıp yönetici olabiliyordu | Yüksek, 8.8 | 9.1.2 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-3j6p-82h2-7v87) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Müşteriler birbirinin uyarılarını okuyup değiştirebiliyor ve silebiliyordu * | Yüksek, 8.3 | 9.1.2 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-359x-2985-9wrq) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Parola sıfırlama bağlantıları saldırganın sunucusuna yönlendirilebiliyordu * | Yüksek, 8.1 | 9.1.2 | – |
| [Kener](https://github.com/rajnandan1/kener/security/advisories/GHSA-jwm2-xq95-h22p) | <img src="https://img.shields.io/github/stars/rajnandan1/kener?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Kullanıcı yönetme yetkisi olan biri sahibin parolasını değiştirip sahip olarak giriş yapabiliyordu * | Yüksek, 8.8 | 4.3.2 | [CVE-2026-160206](https://www.cve.org/CVERecord?id=CVE-2026-160206) |
| [AgentDesk](https://github.com/huabeitech/agent-desk/releases/tag/v1.6.4) | <img src="https://img.shields.io/github/stars/huabeitech/agent-desk?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Destek temsilcileri bağlı kanalların kimlik bilgilerini (bot jetonları, SMTP parolası) okuyabiliyordu | – | 1.6.4 | – |
| [2anki](https://github.com/2anki/2anki.net/security/advisories/GHSA-8hwv-4928-cf9f) | <img src="https://img.shields.io/github/stars/2anki/2anki.net?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Paylaşılan destedeki bir SVG resmi, linkini açan kişinin oturumunu ele geçirebiliyordu | Yüksek | a2958da | – |
| [Citadel](https://github.com/everydaythingssoftware/citadel/releases/tag/v0.9.2) | <img src="https://img.shields.io/github/stars/everydaythingssoftware/citadel?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Düzenleme yetkisi olan biri, başka bir kullanıcı düzenlemek için açtığında betik çalıştıran bir kitap açıklaması kaydedebiliyordu | Orta, 5.4 | 0.9.2 | [CVE-2026-161343](https://www.cve.org/CVERecord?id=CVE-2026-161343) |
| [Ganymede](https://github.com/Zibbp/ganymede/security/advisories/GHSA-fqxf-w54c-gp2w) | <img src="https://img.shields.io/github/stars/Zibbp/ganymede?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Editör yetkili bir kullanıcı, başka kanalların arşivleri dahil, uygulamanın yazabildiği herhangi bir klasörü silebiliyordu | Yüksek, 8.1 | 5a6e887 | – |
| [Karakeep](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-qh82-x2c9-f2x7) | <img src="https://img.shields.io/github/stars/karakeep-app/karakeep?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Her kullanıcı bütün dosyaları ve veritabanını silebiliyordu | Yüksek, 8.1 | 0.35.0 | [CVE-2026-158317](https://www.cve.org/CVERecord?id=CVE-2026-158317) |
| [libopenapi-validator](https://github.com/pb33f/libopenapi-validator/security/advisories/GHSA-jqw8-43g9-626f) | <img src="https://img.shields.io/github/stars/pb33f/libopenapi-validator?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | İstekler, ulaştıkları rotanın güvenlik kurallarını atlayabiliyordu | Kritik, 9.1 | 0.16.3 | [CVE-2026-159159](https://www.cve.org/CVERecord?id=CVE-2026-159159), [CVE-2026-159160](https://www.cve.org/CVERecord?id=CVE-2026-159160) |
| [Mealie](https://github.com/mealie-recipes/mealie/security/advisories/GHSA-j9x8-cw6m-x8q8) | <img src="https://img.shields.io/github/stars/mealie-recipes/mealie?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Tarifler, alt tarifler üzerinden başka gruplara sızıyordu | Orta, 6.5 | 3.31.0 | [CVE-2026-158321](https://www.cve.org/CVERecord?id=CVE-2026-158321) |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma/security/advisories/GHSA-86ch-2247-gr56) | <img src="https://img.shields.io/github/stars/louislam/uptime-kuma?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Sahte Host başlığı, önbellekteki RSS akışını zehirleyebiliyordu | Orta, 4.3 | 2.5.9 | [CVE-2026-158808](https://www.cve.org/CVERecord?id=CVE-2026-158808) |
| [Forgejo](https://codeberg.org/forgejo/forgejo/pulls/15534) | <img src="https://img.shields.io/gitea/stars/forgejo/forgejo?gitea_url=https%3A%2F%2Fcodeberg.org&style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Tek repoyla sınırlı erişim anahtarı, diğer gizli repoların bilgilerini okuyabiliyordu | – | 17.0.3 | – |
| [ntfy](https://github.com/binwiederhier/ntfy/releases/tag/v2.35.0) | <img src="https://img.shields.io/github/stars/binwiederhier/ntfy?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anonim kullanıcılar yazmaya kapalı bir konuya mesaj gönderebiliyordu | Orta, 5.3 | 2.35.0 | [CVE-2026-158984](https://www.cve.org/CVERecord?id=CVE-2026-158984) |
| [BookStack](https://github.com/BookStackApp/BookStack/releases/tag/v26.09.3) | <img src="https://img.shields.io/github/stars/BookStackApp/BookStack?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Ek dosya yükleme, gizli sayfaların var olup olmadığını ele veriyordu | Orta, 4.3 | 26.09.3 | [CVE-2026-157274](https://www.cve.org/CVERecord?id=CVE-2026-157274) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Pin açıklamasına gömülen kod, pini görüntüleyen herkesin hesabını ele geçirebiliyordu * | Yüksek, 7.3 | 2.1.17 | [CVE-2026-158960](https://www.cve.org/CVERecord?id=CVE-2026-158960) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Hem resim hem web sayfası olan bir dosya, sitede sayfa olarak çalıştırılabiliyordu * | Yüksek, 7.3 | 2.1.17 | [CVE-2026-158961](https://www.cve.org/CVERecord?id=CVE-2026-158961) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Giriş yapmadan kullanıcıların e-posta adresleri okunabiliyordu * | Orta, 5.3 | 2.1.16 | [CVE-2026-159433](https://www.cve.org/CVERecord?id=CVE-2026-159433) |

<sub>\* Başka araştırmacılar da bildirdi, krediyi paylaşıyoruz. Çizgi, projenin açığı düzeltip adımı andığını ama puan yayımlamadığını gösterir. Bakımcıların hâlâ incelediği bildirimler burada yer almaz.</sub>

### Açık kaynak

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/kiwisdr-hf-tdoa-geolocation"><img src="assets/logo/kiwisdr.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/kiwisdr-hf-tdoa-geolocation">KiwiSDR HF konum bulma</a></b><br>Kısa dalga vericilerinin yerini herkese açık radyo alıcılarıyla buluyor.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/plasma-ai-quota"><img src="assets/logo/aiquota.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/plasma-ai-quota">KDE Plasma için AI Kota</a></b><br>Claude Code, Codex ve Replit limitlerini panelde gösteriyor.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/delete-all-tweets-x-twitter"><img src="assets/logo/tweets.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/delete-all-tweets-x-twitter">Delete All Tweets</a></b><br>X hesabını tarayıcı konsolundan, API anahtarı olmadan temizliyor.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/the-arma-of-efe-hashquine"><img src="assets/logo/hashquine.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/the-arma-of-efe-hashquine">Hashquine</a></b><br>Kendi MD5 özetini gösteren bir PNG.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/kulup-altyapisi"><img src="assets/logo/kulup.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/kulup-altyapisi">Kulüp altyapısı</a></b><br>Öğrenci kulüpleri için site, QR bilet, kapı kontrolü ve sertifika sistemi.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/gakcoding-sahne-kiti"><img src="assets/logo/gakcoding.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/gakcoding-sahne-kiti">GakCoding sahne kiti</a></b><br>Hackathon salonundaki ekranları tek panelden canlı yönetiyor.</td>
</tr>
</table>

### Kapalı kaynak

<table>
<tr>
<td width="50%" valign="top"><a href="https://izleanla.com"><img src="assets/logo/iz.png" width="64" height="64" alt=""></a><br><b><a href="https://izleanla.com">İz</a></b><br>Soruyu adım adım yazıp sesli anlatarak çözen yapay zekâ öğretmeni.</td>
<td width="50%" valign="top"><a href="https://haleria.efe.im"><img src="assets/logo/haleria.png" width="64" height="64" alt=""></a><br><b><a href="https://haleria.efe.im">Haleria</a></b><br>Sağlık kuruluşları için takip, görev ve otomasyon platformu.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/logo/kavis.png" width="64" height="64" alt=""><br><b>Kavis</b><br>İnşaat için teklif hazırlığı ve şantiye yönetimi: metrajdan hakedişe tek kayıt. Geliştirme aşamasında.</td>
<td width="50%" valign="top"><a href="https://www.bytfirat.com"><img src="assets/logo/byt.png" width="64" height="64" alt=""></a><br><b><a href="https://www.bytfirat.com">BYT Fırat</a></b><br>Bilişim ve Yazılım Topluluğu'nun sitesi ve etkinlik sistemi.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://www.abtfirat.com"><img src="assets/logo/abt.png" width="64" height="64" alt=""></a><br><b><a href="https://www.abtfirat.com">Adli Bilişim Topluluğu</a></b><br>Topluluğun sitesi ve etkinlik sistemi.</td>
<td width="50%" valign="top"><img src="assets/logo/manifestos.png" width="64" height="64" alt=""><br><b>manifestOS</b><br>Manifest grubu için hazırlanmış, resmî olmayan Arch Linux hayran sürümü.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/logo/ctf.png" width="64" height="64" alt=""><br><b>CTF çalışma alanı</b><br>Yarışma sorularını ayırıp çözmek için kendi kurduğum ortam.</td>
</tr>
</table>

### Hackathonlar ve önceki işler

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/lunay"><img src="assets/logo/lunay.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/lunay">LunAy</a></b><br>Ay'ı etkileşimli anlatan eğitim uygulaması, TUA Astro Hackathon'da yapıldı.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/matrix"><img src="assets/logo/matrix.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/matrix">MATRIX FI</a></b><br>Emeklilik ve kişisel finans simülasyonu, AgeSA Insurtech Hackathonu'nda yapıldı.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/deneyapai"><img src="assets/logo/deneyapai.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/deneyapai">DeneyapAI</a></b><br>Deneyap atölyeleri için, ders belgelerine dayanarak cevap veren asistan.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/Program-Olusturucu"><img src="assets/logo/program.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/Program-Olusturucu">Program Oluşturucu</a></b><br>Üniversite ve günlük kullanım için basit ders programı hazırlayıcı.</td>
</tr>
</table>

### Okul için

Geliştirme aşamasında.

<table>
<tr>
<td width="25%" align="center" valign="top"><img src="assets/logo/asistan.png" width="56" height="56" alt=""><br><sub>Üniversite asistanı</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/senator.png" width="56" height="56" alt=""><br><sub>Senato belge denetimi</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/izlence.png" width="56" height="56" alt=""><br><sub>Ders izlenceleri</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/form.png" width="56" height="56" alt=""><br><sub>Enstitü formları</sub></td>
</tr>
<tr>
<td width="25%" align="center" valign="top"><img src="assets/logo/mars.png" width="56" height="56" alt=""><br><sub>Mars yüzey haritalama</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/yayilim.png" width="56" height="56" alt=""><br><sub>Atmosferik yayılım</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/eeg.png" width="56" height="56" alt=""><br><sub>EEG bilişsel görevler</sub></td>
</tr>
</table>
