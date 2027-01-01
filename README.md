<p align="center"><img src="assets/banner.png" alt="Efe Çam. Space security, digital forensics and tools you can run." width="100%"></p>

I study Digital Forensics Engineering at Fırat University in Elazığ, Türkiye. I work on spacecraft security, report bugs in open-source software, and build tools you can run today.

[efe.im](https://efe.im) · [LinkedIn](https://www.linkedin.com/in/efe-cam) · [ORCID](https://orcid.org/0009-0003-2488-1287) · [PGP](https://efe.im/pgp.asc) · [Türkçe](README.tr.md)

<sub>PGP fingerprint: <code>E5AC 8BA1 5CA6 2547 C719 B6B2 CA18 F952 D2BB 2198</code></sub>

<img src="https://komarev.com/ghpvc/?username=the-arma-of-owl&label=profile%20views&color=0c0b0a&style=flat-square" alt="Profile view counter">

### Research

<table>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/lifesat"><img src="assets/logo/lifesat.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/lifesat">LIFESAT</a></b><br>Asks whether an authenticated satellite command is also a safe one, and tests it on a digital twin before it is sent. I wrote the paper alone in my first year and presented it at IAC 2026 (IAC-26-D5.4.11), where I was one of four finalists for the IAF Young Pioneer Award.</td></tr>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/kazazi-backbite-asymptotic"><img src="assets/logo/backbite.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/kazazi-backbite-asymptotic">Kazazi's backbite conjecture</a></b><br>An asymptotic proof, checked in Lean 4. Kazazi's later full proof cites this work (<a href="https://arxiv.org/abs/2612.06842">arXiv:2612.06842</a>).</td></tr>
<tr><td width="96" align="center"><a href="https://github.com/the-arma-of-owl/davidson-conjecture-4-3-counterexample"><img src="assets/logo/davidson.png" width="72" height="72" alt=""></a></td><td><b><a href="https://github.com/the-arma-of-owl/davidson-conjecture-4-3-counterexample">Davidson's Conjecture 4.3</a></b><br>A counterexample showing that the conjecture is false, with an exact certificate and a Lean 4 proof.</td></tr>
</table>

<sub>I directed the two mathematics projects; AI systems did the proofs and computations. Each repository says who did what. Neither is peer-reviewed yet.</sub>

### Security

Vulnerabilities I reported privately, now fixed and public.

| Project | Stars | What I reported | Severity | Fixed in | CVE |
|---|---|---|---|---|---|
| [Anchor](https://github.com/ZhFahim/anchor/security/advisories/GHSA-7q8p-2vc7-vq8v) | <img src="https://img.shields.io/github/stars/ZhFahim/anchor?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any signed-in user could upload a profile picture that was also a web page, and its script could take over the account of anyone who opened the link * | High, 7.3 | 0.19.0 | – |
| [AudioBookRequest](https://github.com/markbeep/AudioBookRequest/security/advisories/GHSA-7x8v-w9r5-ggm3) | <img src="https://img.shields.io/github/stars/markbeep/AudioBookRequest?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | After a restart, whoever reached the server first could create their own administrator account or turn off login for everyone | High, 8.1 | 2.0.4 | [CVE-2027-26759](https://www.cve.org/CVERecord?id=CVE-2027-26759) |
| [TrailSnap](https://github.com/LC044/TrailSnap/security/advisories/GHSA-v5fw-93x5-46hc) | <img src="https://img.shields.io/github/stars/LC044/TrailSnap?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anyone could list, cancel and delete the background tasks of all users without logging in, including the server paths of their photos * | High, 7.3 | 0.23.1 | [CVE-2026-163961](https://www.cve.org/CVERecord?id=CVE-2026-163961) |
| [TrailSnap](https://github.com/LC044/TrailSnap/security/advisories/GHSA-gwvw-5h9m-99pq) | <img src="https://img.shields.io/github/stars/LC044/TrailSnap?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anyone who knew a user name could guess the security answer without any limit and take over the account, including the administrator's | High, 7.4 | 0.23.1 | [CVE-2026-163962](https://www.cve.org/CVERecord?id=CVE-2026-163962) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any administrator account, even one with content permissions only, could obtain a full super administrator session | High, 8.8 | 3.9.2 | [CVE-2026-163642](https://www.cve.org/CVERecord?id=CVE-2026-163642) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any administrator account could write files outside the template directory by uploading a design package, including the application's own configuration file | High, 8.1 | 3.9.2 | [CVE-2026-163643](https://www.cve.org/CVERecord?id=CVE-2026-163643) |
| [AnQiCMS](https://github.com/fesiong/anqicms/releases/tag/v3.9.2) | <img src="https://img.shields.io/github/stars/fesiong/anqicms?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anyone could read the e-mail address, phone number and other account data of every registered user without logging in | High, 7.5 | 3.9.2 | [CVE-2026-163644](https://www.cve.org/CVERecord?id=CVE-2026-163644) |
| [Cloud Commander](https://github.com/coderaiser/cloudcmd/releases/tag/v20.0.5) | <img src="https://img.shields.io/github/stars/coderaiser/cloudcmd?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | A file with a crafted name could run code in the session of a user who edited it and closed the editor | High, 7.3 | 20.0.5 | [CVE-2026-163648](https://www.cve.org/CVERecord?id=CVE-2026-163648) |
| [Cloud Commander](https://github.com/coderaiser/cloudcmd/releases/tag/v20.0.5) | <img src="https://img.shields.io/github/stars/coderaiser/cloudcmd?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | A file with a crafted name could run code in the session of a user who opened it in the media viewer | High, 7.3 | 20.0.5 | [CVE-2026-163647](https://www.cve.org/CVERecord?id=CVE-2026-163647) |
| [bark-server](https://github.com/Finb/bark-server/commit/a0ee81bd96c271cb344a1b779f30a85444a19937) | <img src="https://img.shields.io/github/stars/Finb/bark-server?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anyone who could reach the server could crash it for all users with a single push request | High, 7.5 | 2.4.2 | [CVE-2026-163641](https://www.cve.org/CVERecord?id=CVE-2026-163641) |
| [Streama](https://github.com/streamaserver/streama/releases/tag/v1.11.5) | <img src="https://img.shields.io/github/stars/streamaserver/streama?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any logged-in user could set the password of any other account, including the administrator, and take it over | High, 8.8 | 1.11.5 | [CVE-2026-162899](https://www.cve.org/CVERecord?id=CVE-2026-162899) |
| [Vigil](https://github.com/valeriansaliou/vigil/releases/tag/v1.29.2) | <img src="https://img.shields.io/github/stars/valeriansaliou/vigil?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anyone who could open the status page could read any file the server could read, including the configuration file with its secret tokens | High, 7.5 | 1.29.2 | [CVE-2026-162150](https://www.cve.org/CVERecord?id=CVE-2026-162150) |
| [CodeFever](https://github.com/PGYER/codefever/pull/240) | <img src="https://img.shields.io/github/stars/PGYER/codefever?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Accounts could be taken over by guessing the password-reset code, because attempts were not limited * | Critical, 9.8 | 21078db | [CVE-2026-160227](https://www.cve.org/CVERecord?id=CVE-2026-160227) |
| [CodeFever](https://github.com/PGYER/codefever/issues/242) | <img src="https://img.shields.io/github/stars/PGYER/codefever?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | In default installations, the password-reset code could be calculated from an account's e-mail address, so any account could be taken over, including the administrator's * | Critical, 9.8 | 21078db | [CVE-2023-54432](https://www.cve.org/CVERecord?id=CVE-2023-54432) |
| [SplitPro](https://github.com/oss-apps/split-pro/security/advisories/GHSA-xxcw-jhr2-v247) | <img src="https://img.shields.io/github/stars/oss-apps/split-pro?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any user could obtain another user's bank connection token and use it to read that user's bank transactions * | Medium, 5.9 | 2.2.1 | – |
| [WGDashboard](https://github.com/WGDashboard/WGDashboard/security/advisories/GHSA-6r42-rh28-558x) | <img src="https://img.shields.io/github/stars/WGDashboard/WGDashboard?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Client accounts could be taken over by guessing the password-reset code * | Critical | 4.3.5 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-p386-v34x-pg9w) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any user could get another user's API keys and become admin | High, 8.8 | 9.1.2 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-3j6p-82h2-7v87) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Customers could read, change and delete each other's alerts * | High, 8.3 | 9.1.2 | – |
| [Alerta](https://github.com/alerta/alerta/security/advisories/GHSA-359x-2985-9wrq) | <img src="https://img.shields.io/github/stars/alerta/alerta?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Password-reset links could be pointed at an attacker's server * | High, 8.1 | 9.1.2 | – |
| [Kener](https://github.com/rajnandan1/kener/security/advisories/GHSA-jwm2-xq95-h22p) | <img src="https://img.shields.io/github/stars/rajnandan1/kener?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | A user who could manage users could set the owner's password and sign in as the owner * | High, 8.8 | 4.3.2 | [CVE-2026-160206](https://www.cve.org/CVERecord?id=CVE-2026-160206) |
| [AgentDesk](https://github.com/huabeitech/agent-desk/releases/tag/v1.6.4) | <img src="https://img.shields.io/github/stars/huabeitech/agent-desk?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Support agents could read the credentials of connected channels (bot tokens, SMTP password) | – | 1.6.4 | – |
| [2anki](https://github.com/2anki/2anki.net/security/advisories/GHSA-8hwv-4928-cf9f) | <img src="https://img.shields.io/github/stars/2anki/2anki.net?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | An SVG image in a shared deck could take over the session of anyone who opened its link | High | a2958da | – |
| [Citadel](https://github.com/everydaythingssoftware/citadel/releases/tag/v0.9.2) | <img src="https://img.shields.io/github/stars/everydaythingssoftware/citadel?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Someone with edit access could save a book description that ran script when another user opened it for editing | Medium, 5.4 | 0.9.2 | [CVE-2026-161343](https://www.cve.org/CVERecord?id=CVE-2026-161343) |
| [Ganymede](https://github.com/Zibbp/ganymede/security/advisories/GHSA-fqxf-w54c-gp2w) | <img src="https://img.shields.io/github/stars/Zibbp/ganymede?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | An editor could delete any folder the application could write to, including the archives of other channels | High, 8.1 | 5a6e887 | – |
| [Karakeep](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-qh82-x2c9-f2x7) | <img src="https://img.shields.io/github/stars/karakeep-app/karakeep?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Any user could delete every file and the database | High, 8.1 | 0.35.0 | [CVE-2026-158317](https://www.cve.org/CVERecord?id=CVE-2026-158317) |
| [libopenapi-validator](https://github.com/pb33f/libopenapi-validator/security/advisories/GHSA-jqw8-43g9-626f) | <img src="https://img.shields.io/github/stars/pb33f/libopenapi-validator?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Requests could skip the security rules of the route they reach | Critical, 9.1 | 0.16.3 | [CVE-2026-159159](https://www.cve.org/CVERecord?id=CVE-2026-159159), [CVE-2026-159160](https://www.cve.org/CVERecord?id=CVE-2026-159160) |
| [Mealie](https://github.com/mealie-recipes/mealie/security/advisories/GHSA-j9x8-cw6m-x8q8) | <img src="https://img.shields.io/github/stars/mealie-recipes/mealie?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Recipes leaked across groups through sub-recipes | Medium, 6.5 | 3.31.0 | [CVE-2026-158321](https://www.cve.org/CVERecord?id=CVE-2026-158321) |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma/security/advisories/GHSA-86ch-2247-gr56) | <img src="https://img.shields.io/github/stars/louislam/uptime-kuma?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | A forged Host header could poison the cached RSS feed | Medium, 4.3 | 2.5.9 | [CVE-2026-158808](https://www.cve.org/CVERecord?id=CVE-2026-158808) |
| [Forgejo](https://codeberg.org/forgejo/forgejo/pulls/15534) | <img src="https://img.shields.io/gitea/stars/forgejo/forgejo?gitea_url=https%3A%2F%2Fcodeberg.org&style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Tokens limited to one repository could read the metadata of other private ones | – | 17.0.3 | – |
| [ntfy](https://github.com/binwiederhier/ntfy/releases/tag/v2.35.0) | <img src="https://img.shields.io/github/stars/binwiederhier/ntfy?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Anonymous users could post to a write-protected topic | Medium, 5.3 | 2.35.0 | [CVE-2026-158984](https://www.cve.org/CVERecord?id=CVE-2026-158984) |
| [BookStack](https://github.com/BookStackApp/BookStack/releases/tag/v26.09.3) | <img src="https://img.shields.io/github/stars/BookStackApp/BookStack?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Attachment uploads revealed whether hidden pages exist | Medium, 4.3 | 26.09.3 | [CVE-2026-157274](https://www.cve.org/CVERecord?id=CVE-2026-157274) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Code hidden in a pin description could take over the account of anyone who viewed the pin * | High, 7.3 | 2.1.17 | [CVE-2026-158960](https://www.cve.org/CVERecord?id=CVE-2026-158960) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | A file that was both an image and a web page could run as a page on the site * | High, 7.3 | 2.1.17 | [CVE-2026-158961](https://www.cve.org/CVERecord?id=CVE-2026-158961) |
| [Pinry](https://github.com/pinry/pinry/releases/tag/v2.1.17) | <img src="https://img.shields.io/github/stars/pinry/pinry?style=flat-square&label=%E2%98%85&labelColor=161b22&color=30363d" alt="stars"> | Users' e-mail addresses could be read without signing in * | Medium, 5.3 | 2.1.16 | [CVE-2026-159433](https://www.cve.org/CVERecord?id=CVE-2026-159433) |

<sub>\* Other researchers reported it too, and we share the credit. A dash means the project fixed it and credited me without publishing a score. Reports still with maintainers are not listed.</sub>

### Open source

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/kiwisdr-hf-tdoa-geolocation"><img src="assets/logo/kiwisdr.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/kiwisdr-hf-tdoa-geolocation">KiwiSDR HF geolocation</a></b><br>Finds shortwave transmitters using public radio receivers.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/plasma-ai-quota"><img src="assets/logo/aiquota.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/plasma-ai-quota">AI Quota for KDE Plasma</a></b><br>Puts Claude Code, Codex and Replit limits in your panel.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/delete-all-tweets-x-twitter"><img src="assets/logo/tweets.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/delete-all-tweets-x-twitter">Delete All Tweets</a></b><br>Clears an X account from the browser console, with no API key.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/the-arma-of-efe-hashquine"><img src="assets/logo/hashquine.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/the-arma-of-efe-hashquine">Hashquine</a></b><br>A PNG that displays its own MD5 hash.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/kulup-altyapisi"><img src="assets/logo/kulup.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/kulup-altyapisi">Club platform</a></b><br>A student club's website, QR tickets, door check and certificates in one system.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/gakcoding-sahne-kiti"><img src="assets/logo/gakcoding.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/gakcoding-sahne-kiti">GakCoding stage kit</a></b><br>Runs a hackathon's hall screens live from one control panel.</td>
</tr>
</table>

### Closed source

<table>
<tr>
<td width="50%" valign="top"><a href="https://izleanla.com"><img src="assets/logo/iz.png" width="64" height="64" alt=""></a><br><b><a href="https://izleanla.com">İz</a></b><br>An AI teacher that solves a question step by step, writing and explaining aloud.</td>
<td width="50%" valign="top"><a href="https://haleria.efe.im"><img src="assets/logo/haleria.png" width="64" height="64" alt=""></a><br><b><a href="https://haleria.efe.im">Haleria</a></b><br>A tracking, task and automation platform for healthcare providers.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/logo/kavis.png" width="64" height="64" alt=""><br><b>Kavis</b><br>Bid preparation and site management for construction, from quantity takeoff to progress payments. In development.</td>
<td width="50%" valign="top"><a href="https://www.bytfirat.com"><img src="assets/logo/byt.png" width="64" height="64" alt=""></a><br><b><a href="https://www.bytfirat.com">BYT Fırat</a></b><br>The website and event system of the university's software community.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://www.abtfirat.com"><img src="assets/logo/abt.png" width="64" height="64" alt=""></a><br><b><a href="https://www.abtfirat.com">Adli Bilişim Topluluğu</a></b><br>The website and event system of the digital forensics community.</td>
<td width="50%" valign="top"><img src="assets/logo/manifestos.png" width="64" height="64" alt=""><br><b>manifestOS</b><br>An unofficial Arch Linux fan edition for the Turkish group Manifest.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/logo/ctf.png" width="64" height="64" alt=""><br><b>CTF workbench</b><br>My own workspace for sorting and solving competition challenges.</td>
</tr>
</table>

### Hackathons and earlier work

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/lunay"><img src="assets/logo/lunay.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/lunay">LunAy</a></b><br>An interactive way to learn about the Moon, built at the TUA Astro Hackathon.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/matrix"><img src="assets/logo/matrix.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/matrix">MATRIX FI</a></b><br>A pension and personal finance simulator, built at the AgeSA Insurtech Hackathon.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/deneyapai"><img src="assets/logo/deneyapai.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/deneyapai">DeneyapAI</a></b><br>A study assistant for Deneyap workshops that answers from course documents.</td>
<td width="50%" valign="top"><a href="https://github.com/the-arma-of-owl/Program-Olusturucu"><img src="assets/logo/program.png" width="64" height="64" alt=""></a><br><b><a href="https://github.com/the-arma-of-owl/Program-Olusturucu">Program Oluşturucu</a></b><br>A simple timetable maker for university and everyday use.</td>
</tr>
</table>

### For my university

In development.

<table>
<tr>
<td width="25%" align="center" valign="top"><img src="assets/logo/asistan.png" width="56" height="56" alt=""><br><sub>University assistant</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/senator.png" width="56" height="56" alt=""><br><sub>Senate document review</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/izlence.png" width="56" height="56" alt=""><br><sub>Course syllabuses</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/form.png" width="56" height="56" alt=""><br><sub>Institute forms</sub></td>
</tr>
<tr>
<td width="25%" align="center" valign="top"><img src="assets/logo/mars.png" width="56" height="56" alt=""><br><sub>Mars landform mapping</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/yayilim.png" width="56" height="56" alt=""><br><sub>Atmospheric dispersion</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/logo/eeg.png" width="56" height="56" alt=""><br><sub>EEG cognitive tasks</sub></td>
</tr>
</table>
