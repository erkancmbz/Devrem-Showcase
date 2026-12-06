# ⚡ Devrem Studio (EEM Rehber) — Architectural Showcase & Portfolio

> **Elektrik-Elektronik Mühendisleri İçin Sıfır-Kurulum, Web & 3D WebGL Tabanlı Profesyonel Çalışma & Gelişim İstasyonu**  
> *Bu depo, [Devrem (EEM Rehber)](https://github.com/erkancmbz/Devrem) projesinin mimarisini, 66 interaktif simülatörünü (52 IDE + 14 3D WebGL), 3D elektrik makineleri & kontrol/yarıiletken/mikro şebeke laboratuvarlarını, A4 PDF deney raporunu ve görsel galerisini sergileyen resmi vitrin (showcase) reposudur.*

---

[![Showcase](https://img.shields.io/badge/Showcase-Official_Architecture_Portfolio-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/erkancmbz/Devrem-Showcase)
[![3D WebGL](https://img.shields.io/badge/3D_Engine-Three.js_WebGL_60FPS-f59e0b?style=for-the-badge&logo=threedotjs&logoColor=white)](simulators/asenkron_motor_3d_v2.html)
[![Engineering Tools](https://img.shields.io/badge/Laboratory-66_Simulators_%26_Tools-38bdf8?style=for-the-badge&logo=codepen&logoColor=white)](index.html)
[![Bologna Curriculum](https://img.shields.io/badge/Curriculum-8_Semesters_|_240_AKTS-10b981?style=for-the-badge&logo=gitbook&logoColor=white)](docs/OGRETICI_REHBER.md)
[![Pure Vanilla Stack](https://img.shields.io/badge/Stack-HTML5_|_CSS3_|_Vanilla_JS-f59e0b?style=for-the-badge&logo=javascript&logoColor=white)](index.html)
[![Android APK](https://img.shields.io/badge/Android_APK-v2.5.0_Offline-3DDC84?style=for-the-badge&logo=android&logoColor=white)](Devrem-v2.5.0.apk)
[![License: Non-Commercial](https://img.shields.io/badge/License-Non--Commercial_|_Gayri_Ticari-dc2626?style=for-the-badge)](LICENSE)

---

<p align="center">
  <img src="docs/images/overview/portal_secim_kapisi.png" alt="Devrem 2.0 Portal Seçim Kapısı" width="900">
</p>
<p align="center">
  <em><b>DEVREM 2.0 İki Bağımsız Portallı Mimari:</b> 🎓 Devrem Akademi &amp; Lab ⇄ 💼 Devrem Kariyer &amp; Topluluk</em><br><br>
  <a href="docs/OGRETICI_REHBER.md"><strong>📖 Resimli Görsel Öğretici Rehber</strong></a> •
  <a href="Devrem_Ogretici_Rehber.pdf"><strong>📥 PDF Kitapçık İndir (A4)</strong></a> •
  <a href="Devrem-v2.5.0.apk"><strong>🤖 Android Offline APK İndir (v2.5.0)</strong></a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/overview/portal_akademi_hero.png" alt="Devrem Akademi Portalı" width="100%"><br>
      <sub><b>🎓 1. Portal: Devrem Akademi &amp; Sanal Laboratuvar</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/overview/portal_kariyer_hero.png" alt="Devrem Kariyer Portalı" width="100%"><br>
      <sub><b>💼 2. Portal: Devrem Kariyer, Mülakat &amp; İlan Radarı</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/overview/portal_akademi_laboratuvar.png" alt="Devrem 66 Araçlık Mühendislik Laboratuvarı Kataloğu" width="900"><br>
  <sub><b>Mühendislik Laboratuvarı &amp; İnovasyon Üssü:</b> 3D WebGL Stüdyo (14 Tam Ekran Lab) vitrini, tek tıkla <b>Labı Yeni Sekmede Aç</b>, <b>A4 PDF Rapor</b> ve ✨ YENİ rozetiyle 52 IDE aracı + 14 tam ekran 3D WebGL simülatörü.</sub>
</p>

---

## 🌐 1. Yeni Nesil 3 Boyutlu (3D WebGL / Three.js) Laboratuvarlar

### ⚡ 1.1 3D Asenkron Motor V2 — CAD Anatomi, X-Ray Eşdeğer Devre & Sınav Modu
> **Canlı Aç:** [`simulators/asenkron_motor_3d_v2.html`](simulators/asenkron_motor_3d_v2.html)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_3d_v2_cad.png" alt="3D Asenkron Motor V2 CAD Anatomi" width="100%"><br>
      <sub><b>12 Parçalı CAD Anatomisi, Teknik Kesit &amp; Numaralı Etiketler</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_3d_v2_xray.png" alt="3D X-Ray Eşdeğer Devre Bağlantısı" width="100%"><br>
      <sub><b>Tıkla &amp; Parlat: Eşdeğer Devre ↔ 3D X-Ray Fiziksel Karşılık Bağlantısı</b></sub>
    </td>
  </tr>
</table>

* **Eşdeğer Devre ↔ 3D X-Ray Parlama:** Devredeki $R_1, jX_1, R_c\|jX_m, jX_2', R_2'/s$ elemanlarına tıklandığında dış gövde röntgen moduna geçip ilgili 3D parçayı aydınlatır; rotor eşdeğer yük ayrımı ($\frac{R_2'}{s} = R_2' + R_2'\frac{1-s}{s}$) canlı hesaplanır.
* **3D Lorentz Kuvveti ($F = B \cdot I \cdot L$), RMF & DOL vs. $Y/\Delta$:** Senkron hızda ($s=0$) okların sıfırlanması, $Y/\Delta$ yol vermede kalkış torkunun $1/3$'e düşüşü, Sankey güç akış şelalesi, Boşta/Kilitli Rotor deneyleri ve final soru kanıtlayıcısı.

### ⚙️ 1.2 3D Asenkron Motor V1 — 5 Çalışma Rejimi & Bilezikli Rotor
> **Canlı Aç:** [`simulators/asenkron_motor_3d.html`](simulators/asenkron_motor_3d.html)

<p align="center">
  <img src="docs/images/simulators/asenkron_motor_3d_desktop.png" alt="3D Asenkron Motor V1 Masaüstü Laboratuvarı" width="900">
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_3d_wound_rotor.jpg" alt="3D Sargılı Rotor ve Kayar Bilezikler" width="100%"><br>
      <sub><b>Bilezikli Rotor: 3 Fazlı Sargılar, 3 Bronz Kayar Bilezik &amp; Karbon Fırçalar</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_3d_exploded.jpg" alt="Rotor Stator Modüler Ayrıştırma" width="100%"><br>
      <sub><b>Rotor - Stator Patlatılmış Montaj &amp; Katman Ayrıştırma</b></sub>
    </td>
  </tr>
</table>

* Boşta, Nominal, Devrilme ($s_k$), Kilitli Rotor ($s=1$) ve Jeneratör ($s < 0$) rejimleri; harici reosta ($R_{ext}$) ile Kloss eğrisi kayması ve `0.2x–2.0x` hız kontrolü.

### 🔋 1.3 3D Güç Transformatörü V2 — CAD Anatomi & Canlı Manyetik Akı Akışı
> **Canlı Aç:** [`simulators/transformator_3d_v2.html`](simulators/transformator_3d_v2.html)

<p align="center">
  <img src="docs/images/simulators/transformator_3d_v2_cad.png" alt="3D Güç Transformatörü V2 CAD Kesit ve Akı Akışı" width="900"><br>
  <sub><b>9 Parçalı Güç Transformatörü CAD Kesiti:</b> Dalga duvarlı yağ kazanı, YG/AG porselen buşingler, genleşme deposu, Buchholz rölesi ve 3 fazlı canlı akı akışı.</sub>
</p>

### 🧭 1.4 3D Üç Fazlı Transformatör V1 — Nüve, Fazör Saati & Osiloskop
> **Canlı Aç:** [`simulators/transformator_3d.html`](simulators/transformator_3d.html)

<p align="center">
  <img src="docs/images/simulators/transformator_3d_desktop.png" alt="3D Transformatör V1 Masaüstü Laboratuvarı" width="900">
</p>

### 🆕 1.5 – 1.9 Yeni Eklenen 5 Tam Ekran 3D WebGL Laboratuvarı

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/senkron_makine_3d.png" alt="3D Senkron Makine Güç Açısı ve Kutup Atlaması" width="100%"><br>
      <sub><b>1.5 3D Senkron Makine:</b> Çıkık/Silindirik Kutup, Güç Açısı $\delta$ Köprüsü &amp; Kutup Atlaması</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/snubber_termal_3d.png" alt="3D MOSFET RCD Snubber FLIR Termal X-Ray" width="100%"><br>
      <sub><b>1.6 3D MOSFET + RCD Snubber FLIR Termal:</b> Isı Taşınımı ($Q_1 \to R_s$) &amp; Akım Parçacıkları</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dc_makine_3d.png" alt="3D Fırçalı DC Makine Komütatör ve Kıvılcım" width="100%"><br>
      <sub><b>1.7 3D Fırçalı DC Makine:</b> Bakır Komütatör, Endüvi Reaksiyonu (MNA), Kıvılcım &amp; Yardımcı Kutup</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/phased_array_3d.png" alt="3D Radar Phased Array AESA Beam Steering" width="100%"><br>
      <sub><b>1.8 3D Radar / Phased Array AESA:</b> 4×4 Dizi, Elektronik Beam Steering &amp; 3D Işıma Lobu</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/simulators/ev_powertrain_3d.png" alt="3D Elektrikli Araç Güç Aktarma BMS ve Rejeneratif Frenleme" width="760"><br>
  <sub><b>1.9 3D Elektrikli Araç (EV) Güç Aktarma &amp; BMS:</b> 400V/800V Mimari, 32-Hücre BMS &amp; Rejeneratif Frenleme</sub>
</p>

### 🩻 1.10 Tüm 3D Laboratuvarlarda Birleşik CAD Wireframe X-Ray Modu (11/11) & 3D Stüdyo Kiti

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dc_makine_3d_xray.png" alt="3D Fırçalı DC Makine X-Ray Kasa Görünümü" width="100%"><br>
      <sub><b>3D Fırçalı DC Makine — X-Ray Kasa:</b> Şeffaf Boyunduruk İçinde Komütatör, Kıvılcım ve MNA Düzlemi</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/transformator_3d_v2_xray.png" alt="3D Güç Transformatörü V2 X-Ray Kazan Görünümü" width="100%"><br>
      <sub><b>3D Güç Transformatörü V2 — X-Ray Kazan:</b> Şeffaf Dalga Kazan İçinde Nüve &amp; 3 Fazlı Akı Akışı</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_3d_xray.png" alt="3D Asenkron Motor V1 X-Ray Kasa Görünümü" width="100%"><br>
      <sub><b>3D Asenkron Motor V1 — X-Ray Kasa:</b> CAD Wireframe Dış Gövde İçinde 3 Faz Sargılar &amp; Kloss</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/phased_array_3d_xray.png" alt="3D Phased Array AESA Anten X-Ray Şasi Görünümü" width="100%"><br>
      <sub><b>3D Phased Array AESA — X-Ray Şasi:</b> Şeffaf Soğutucu &amp; Substrat İçinde 16 Koaksiyel Besleme Pini</sub>
    </td>
  </tr>
</table>

### ⚡ 1.11 – 1.12 Yeni 3D Laboratuvarlar: Yüksek Gerilim / SF₆ Kesici, DC-DC X-Ray PCB & KVL Ok İzleme

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/yuksek_gerilim_3d.png" alt="3D Yüksek Gerilim Korona ve SF6 Kesici" width="100%"><br>
      <sub><b>1.11 3D Yüksek Gerilim &amp; Şalt:</b> Pilon, Mor Korona Deşarjı, SF₆ Ark Söndürme &amp; Ferranti V(x)</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/yuksek_gerilim_3d_xray.png" alt="3D Yüksek Gerilim X-Ray Şalt" width="100%"><br>
      <sub><b>3D Yüksek Gerilim — X-Ray Şalt:</b> Şeffaf SF₆ Hücresi &amp; İzolatörler İçinde Bakır Kontak</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dcdc_donusturucu_3d.png" alt="3D DC-DC Buck Boost H-Bridge PCB" width="100%"><br>
      <sub><b>1.12 3D DC-DC Dönüştürücü PCB:</b> Buck / Boost / H-Bridge, DT / (1-D)T Çevrimi &amp; Osiloskop</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dcdc_donusturucu_3d_xray.png" alt="3D DC-DC X-Ray PCB Görünümü" width="100%"><br>
      <sub><b>3D DC-DC — X-Ray PCB:</b> Şeffaf MOSFET Çipi, Elektrolitik Kondansatör &amp; Ferrit Akısı</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/pid_sarkac_3d.png" alt="3D Ters Sarkaç ve PID Kontrol Sistemleri Labı" width="100%"><br>
      <sub><b>1.13 3D Ters Sarkaç &amp; PID Lab:</b> RK4 Dinamiği, Kₚ/Kᵢ/K_d, Dürtü +/- &amp; Canlı Osiloskop</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/pid_sarkac_3d_xray.png" alt="3D Ters Sarkaç X-Ray Şasi" width="100%"><br>
      <sub><b>3D Ters Sarkaç — X-Ray Şasi:</b> Saydam Gövde İçinde DC Motor &amp; Optik Enkoder</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/mosfet_fizik_3d.png" alt="3D MOSFET ve PN Eklem Kanal Fiziği" width="100%"><br>
      <sub><b>1.14 3D MOSFET &amp; PN Eklemi:</b> Dinamik Pinch-Off Kanalı, Depletion Bölgesi &amp; e⁻/h⁺ Akısı</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/mosfet_fizik_3d_xray.png" alt="3D MOSFET X-Ray Kristal" width="100%"><br>
      <sub><b>3D MOSFET — X-Ray Kristal:</b> Şeffaf Silikon/SiO₂ İçinde Terslenme Dilimleri &amp; Taşıyıcılar</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/mikrosebeke_3d.png" alt="3D Akıllı Şebeke PV Rüzgar BESS" width="100%"><br>
      <sub><b>1.15 3D Akıllı Mikro Şebeke:</b> 6× Güneş PV, PMSG Rüzgar Türbini, BESS &amp; Şebeke İhracı</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/mikrosebeke_3d_xray.png" alt="3D Akıllı Mikro Şebeke X-Ray" width="100%"><br>
      <sub><b>3D Mikro Şebeke — X-Ray:</b> Rüzgar Nacelle Statoru, LiFePO₄ BESS Rafları &amp; IGBT Evirici</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/simulators/kvl_kcl_thevenin_ok_izleme.png" alt="KVL KCL Thevenin Adım Adım Ok İzleme Çözücüsü" width="840"><br>
  <sub><b>🧭 İnteraktif Devre KVL / KCL / Thevenin &amp; Analog Ok İzleme Laboratuvarı:</b> Kaynaktan hedefe adım adım hareketli ok çizimi, 5 devre topolojisi, rastgele sınav üretici &amp; <b>Labı Yeni Sekmede Aç</b>.</sub>
</p>

---

## ⚙️ 2. Elektrik Makineleri & Güç Sistemleri (6 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/senkron_makine_koyu.png" alt="Senkron Makine Laboratuvarı" width="100%"><br>
      <sub><b>Senkron Makine (Jeneratör/Motor Fazör, Güç Açısı δ &amp; V-Eğrileri)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/transformator_guc_donusum_koyu.png" alt="Transformatör Eşdeğer Devre Laboratuvarı" width="100%"><br>
      <sub><b>Transformatör Eşdeğer Devre &amp; Güç Dönüşüm Labı</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/zigzag_analizor_koyu.png" alt="3-Faz Zikzak Analizörü" width="100%"><br>
      <sub><b>3-Faz Sargı Bağlantıları &amp; Zikzak (Zn) Vektör Saati</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/asenkron_motor_koyu.png" alt="Asenkron Motor Kloss V/f Lab" width="100%"><br>
      <sub><b>Asenkron Motor Kloss Karakteristiği &amp; V/f Sürücü</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dc_motor_koyu.png" alt="DC Motor H-Bridge PWM Lab" width="100%"><br>
      <sub><b>DC Motor &amp; 4-MOSFET H-Bridge PWM Sürüşü</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/iletim_hatti_koyu.png" alt="İletim Hattı ABCD ve Ferranti Etkisi" width="100%"><br>
      <sub><b>İletim Hattı (ABCD Matrisi, Ferranti Etkisi &amp; Kompanzasyon)</b></sub>
    </td>
  </tr>
</table>

---

## 🔋 3. Güç Elektroniği & Yenilenebilir Enerji (8 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/spwm_inverter_koyu.png" alt="SPWM İnvertör Simülatörü" width="100%"><br>
      <sub><b>Sinüzoidal PWM (SPWM) İnvertör &amp; LC Filtre Osiloskopu</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dogrultucu_koyu.png" alt="AC-DC Kontrollü Doğrultucu" width="100%"><br>
      <sub><b>AC-DC Kontrollü Tristör Doğrultucu (α Açısı &amp; Serbest Diyot)</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dcdc_donusturucu_koyu.png" alt="DC-DC 3-Kanal Osiloskop" width="100%"><br>
      <sub><b>DC-DC Buck / Boost / Buck-Boost (CCM/DCM Osiloskop)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/smps_tasarimci_koyu.png" alt="SMPS Buck Boost Tasarım" width="100%"><br>
      <sub><b>SMPS Buck / Boost Güç Tasarım Simülatörü</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/snubber_lab_koyu.png" alt="Snubber Devresi Laboratuvarı RCD RC Turn-On L SOA" width="100%"><br>
      <sub><b>Snubber Devresi Lab (Turn-Off RCD, Basit RC, Turn-On L &amp; SOA Yörüngesi)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/solar_mppt_koyu.png" alt="Güneş Paneli PV ve MPPT" width="100%"><br>
      <sub><b>Fotovoltaik (PV) Güneş Paneli &amp; P&amp;O MPPT Tepe Güç Takipçisi</b></sub>
    </td>
  </tr>
</table>

* Ayrıca: **AC-AC Gerilim Kontrolcüsü & Siklodönüştürücü** (`Triyak faz kıyıcı, burst mod, f/2, f/3`) ve **Isıl Tasarım & Soğutucu Boyutlandırma** ($T_j \le T_{j,\max}$). Snubber Labı içinde MOSFET + $R_{\text{yük}}-L-D_f$ canlı şeması, $C_s = \frac{I_o t_f}{2 V_d}$, $d_{\min}\text{–}d_{\max}$ & hedef $P_{\text{off}}$ çözücüsü ($V', 3RC, I_{D,\text{eff}}^2$), SOA yörüngesi ve devre modelli çözümlü 14 klasik sınav sorusu yer alır.

---

## 🔌 4. Devre Teorisi, Analog Elektronik & Yarıiletkenler (10 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/devre_analizi1_koyu.png" alt="Devre Analizi 1 Labı" width="100%"><br>
      <sub><b>Devre Analizi 1: Thevenin, Norton, Süperpozisyon &amp; Max Güç</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/fazor_analizi_koyu.png" alt="Fazör Analizörü" width="100%"><br>
      <sub><b>Fazör Analizörü &amp; AC Trigonometrik İzdüşüm</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/uc_faz_guc_koyu.png" alt="3-Faz Güç Analizörü" width="100%"><br>
      <sub><b>3-Fazlı AC Şebeke &amp; P, Q, S Güç Analizörü (Y / Δ)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/opamp_osiloskop_koyu.png" alt="Op-Amp Osiloskopu" width="100%"><br>
      <sub><b>Op-Amp 7 Devre Topolojisi &amp; ±Vcc Doyum Osiloskopu</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/mosfet_analog_kvl_koyu.png" alt="MOSFET ve BJT KVL Gerilim İzleme Oku Labı" width="100%"><br>
      <sub><b>MOSFET &amp; BJT Analiz Lab: Kaynaktan Hedefe Canlı KVL Oku &amp; Q-Noktası</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/diyot_zener_koyu.png" alt="Zener Regülatörü ve Diyot Labı" width="100%"><br>
      <sub><b>Zener Regülatörü, Shockley Diyot Karakteristiği &amp; Kırpıcı/Kenetleyici Lab</b></sub>
    </td>
  </tr>
</table>

* Ayrıca: **Devre Analizi 2 (AC Y-Δ & Dengesiz Köprüler)**, **AC Empedans & Rezonans (RLC)**, **RLC Geçici Rejim (Transient)** ve **BJT Küçük Sinyal (Q-Point)**. Snubber Labı ayrıca **MOSFET $R_{DS(\text{on})}$ & Miller Platosu** sekmesini barındırır.

---

## 📡 5. Sinyaller, Sistemler, DSP & Elektromanyetik / RF (12 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/bode_filtre_koyu.png" alt="Bode Filtre Tasarımcısı" width="100%"><br>
      <sub><b>Aktif &amp; Pasif Filtre Tasarımcısı (Canlı Bode Plot)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/dsp_zplane_koyu.png" alt="DSP Z-Düzlemi" width="100%"><br>
      <sub><b>DSP Z-Düzlemi (|z|=1 Birim Çember &amp; Sayısal Filtre)</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/konvolusyon_koyu.png" alt="Grafiksel Konvolüsyon" width="100%"><br>
      <sub><b>Grafiksel Konvolüsyon Laboratuvarı [x(t) * h(t)]</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/fourier_sentez_koyu.png" alt="Fourier Sentezi" width="100%"><br>
      <sub><b>Fourier Serisi (N=1..49) &amp; Gibbs Fenomeni</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/em_dalga_koyu.png" alt="EM Dalga Polarizasyonu" width="100%"><br>
      <sub><b>3B/2B Elektromanyetik Dalga &amp; RHCP/LHCP Polarizasyon</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/smith_chart_koyu.png" alt="Smith Chart RF" width="100%"><br>
      <sub><b>Smith Chart RF Empedans, Γ &amp; VSWR</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/rf_mikroserit_koyu.png" alt="RF Mikroşerit Hat" width="100%"><br>
      <sub><b>RF Mikroşerit Hat (50Ω Hat Sentezi &amp; ε_eff)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/sinyal_jeneratoru_koyu.png" alt="Sinyal Jeneratörü" width="100%"><br>
      <sub><b>Web Audio Canlı Ses &amp; Fonksiyon Jeneratörü</b></sub>
    </td>
  </tr>
</table>

---

## 🧠 6. Yapay Zeka (YSA) & Otomatik Kontrol Sistemleri (4 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/ysa_lab_koyu.png" alt="YSA Laboratuvarı" width="100%"><br>
      <sub><b>Yapay Sinir Ağları (YSA) İleri/Geri Yayılım &amp; Sınav Soru Bankası</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/pid_kontrolcu_koyu.png" alt="PID Kontrolcü" width="100%"><br>
      <sub><b>İnteraktif PID Kontrolcü (Kp, Ki, Kd &amp; Bozucu Yük)</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/simulators/kontrol_sistemi_koyu.png" alt="2. Derece Sistem Basamak Yanıtı" width="760"><br>
  <sub><b>2. Derece Sistem Yanıtı: Sönüm Oranı (ζ), Doğal Frekans (ωn) &amp; Aşım (Mp)</b></sub>
</p>

---

## 💻 7. Mikrodenetleyiciler (PIC C), Sayısal Mantık & C# Yazılım Labı (8 Simülatör)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/pic_mcu_lab_koyu.png" alt="PIC16F877A CCS C Lab" width="100%"><br>
      <sub><b>PIC16F877A (CCS C) Sanal Deney Seti &amp; Sınav Kod Simülatörü</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/protokol_analizor_koyu.png" alt="Protokol Analizörü" width="100%"><br>
      <sub><b>Gömülü Protokol Analizörü (UART, I²C, SPI, CAN Bus)</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/kmap_cozucu_koyu.png" alt="K-Map Çözücü" width="100%"><br>
      <sub><b>Karnaugh Haritası (K-Map) &amp; Quine-McCluskey Çözücü</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/simulators/fsm_tasarimci_koyu.png" alt="FSM ve Verilog Tasarımcısı" width="100%"><br>
      <sub><b>Görsel FSM Tasarımcısı (Moore/Mealy) &amp; Verilog Üreteci</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/simulators/csharp_lab_koyu.png" alt="C# Debugger Lab" width="100%"><br>
      <sub><b>C# Programlama &amp; Adım Adım Bellek (Locals) Debugger</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/pinouts/esp32_devkit_koyu.png" alt="MCU Pinout Hub" width="100%"><br>
      <sub><b>MCU Pinout Hub (ESP32, STM32 BlackPill, RP2040, Arduino Uno)</b></sub>
    </td>
  </tr>
</table>

---

## 🎓 8. 8 Yarıyıl / 240 AKTS Müfredat, KaTeX Flashcards & Kariyer Ekosistemi

| Yarıyıl | Odak Alanı &amp; Temel Kazanımlar | AKTS | Doğrudan Laboratuvar Köprüsü |
| :---: | :--- | :---: | :--- |
| **1–2. Yarıyıl** | Matematik, Fizik, EEM Giriş, DC Devreler &amp; C# | 60 | *DC Devre Analizi 1, Direnç Ağları &amp; C# Debugger* |
| **3–4. Yarıyıl** | AC Ağlar, Lojik, Yarıiletkenler, Sinyaller &amp; YSA | 60 | *Fazör, K-Map, FSM, Diyot/Op-Amp, Konvolüsyon, YSA* |
| **5–6. Yarıyıl** | Kontrol, Mikrodenetleyiciler, EM/RF &amp; Makineler | 60 | *3D Motor &amp; Trafo V1/V2, PIC16F877A, PID, Bode, Smith Chart* |
| **7–8. Yarıyıl** | Güç Elektroniği, DSP, Bitirme &amp; Kariyer | 60 | *SPWM, Doğrultucu, DC-DC, MPPT, DSP Z-Plane, Mülakat &amp; CV* |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/flashcards/flashcard_on_yuz_koyu.png" alt="KaTeX Flashcard Ön Yüz" width="100%"><br>
      <sub><b>KaTeX Formül Flashcard (Ön Yüz)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/overview/portal_kariyer_ilanlar.png" alt="Canlı EEM İş ve Staj Radarı" width="100%"><br>
      <sub><b>Otomatik EEM İş, Staj &amp; Yarışma Radarı</b></sub>
    </td>
  </tr>
</table>

---

## 📄 9. Lisans & Telif Bildirimi

Bu proje **[PolyForm Noncommercial 1.0.0 & CC BY-NC-SA 4.0](LICENSE)** lisansı altındadır.
* ✅ Eğitim, bireysel çalışma ve yarışma projelerinde ücretsizdir.
* ❌ Ticari satışı, kiralanması veya ücretli platformlara dahil edilmesi yasaktır. Telif hakkı sahibi: **Erkan Cambaz**.
