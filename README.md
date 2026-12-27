# Endercrep

İlgimi çeken mühendislik hesapları üzerine Python ile kapasitem yettiğince yeniden üretilebilir analizler yapıyorum. Her çalışma açık veri, kontrol betiği ve dürüst sınır notlarıyla birlikte paylaşılır.

Reproducible Python analyses focused on FPV drones and engineering calculations. Every project documents its inputs, verification checks, and model limits.

## Öne çıkanlar / Highlights

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Endercrep/fpv-flight-calc"><img src="https://raw.githubusercontent.com/Endercrep/fpv-flight-calc/main/gorsel/tw_ve_ucus_suresi.png" alt="FPV Dron Kalkış Ağırlığı vs. Uçuş Süresi ve T/W Grafiği"></a>
<br><b>fpv-flight-calc — FPV Dron Uçuş Süresi ve T/W Hesaplayıcısı</b><br>
T-Motor V2207 V3 1950KV + T5143S-3 tezgâh verileriyle 650 g / 6S 1300 mAh bazında maks. T/W = 9.68, %80 kullanılabilir kapasiteyle 6.99–8.15 dk hover bandı ve 0.55–0.64 V voltaj düşüşü hesaplandı; ideal momentum teorisine göre tepe toplam verim %36.8 (%80 gaz).<br>
<sub>Python, NumPy, Pandas, Matplotlib</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Endercrep/fpv-hover-pid"><img src="https://raw.githubusercontent.com/Endercrep/fpv-hover-pid/main/gorsel/hover_inis_animasyon.gif" alt="1D Dikey Hover ve İniş PID Animasyonu"></a>
<br><b>fpv-hover-pid — 1D Dikey Hover ve İniş PID Simülatörü</b><br>
RK4 ve anti-windup ile 0–5 m hover + 1.0 m/s rampa iniş simülasyonu; ζ = 1.0 için 2.92 s yerleşme ve kütle sapmasında Ki ile -0.023 m kalıcı hata.<br>
<sub>Python, NumPy, Pandas, Matplotlib</sub>
</td>
</tr>
</table>

## Çalışmalar

### FPV / İtki ve Güç Sistemleri

| Çalışma | Konu | Araçlar |
|---|---|---|
| [fpv-flight-calc](https://github.com/Endercrep/fpv-flight-calc) | Hover süresi, T/W oranı, C-rate ve voltaj düşüşü (sag) hesabı | Python, NumPy, Pandas, Matplotlib |
| [fpv-hover-pid](https://github.com/Endercrep/fpv-hover-pid) | 1D dikey hover/iniş PID simülasyonu ve anti-windup | Python, NumPy, Pandas, Matplotlib |

## Lisans

Listelenen depoların lisansları kendi klasörlerindedir (`fpv-flight-calc`: MIT; `fpv-hover-pid`: MIT kod, CC BY 4.0 içerik/görsel).

---

Documentation is in Turkish with short English summaries. Check each repository for its specific license.
