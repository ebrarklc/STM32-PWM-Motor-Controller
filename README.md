#  STM32 PWM DC Motor Kontrolü ve LCD HMI Sistemi

Bu proje, STM32F407 mikrodenetleyicisinin Timer (Zamanlayıcı) birimini PWM (Pulse Width Modulation) modunda kullanarak bir DC motorun hız ve yön kontrolünü sağlamak amacıyla geliştirilmiştir[cite: 3]. Sistem, kullanıcı etkileşimini donanımsal butonlar ile alıp, anlık durum bilgilerini (Hız Yüzdesi ve Dönüş Yönü) eş zamanlı olarak 16x2 LCD ekran üzerinde görüntüler[cite: 3].


## 🚀 Öne Çıkan Özellikler (Highlights)

*   **Donanımsal PWM Üretimi:** DC motorun hız kontrolü için TIM9 birimi kullanılarak 5 kHz frekansında donanımsal PWM sinyali üretilmiştir[cite: 3].
*   **L293D Motor Sürücü Entegrasyonu:** Mikrodenetleyiciden gelen sinyaller, L293D sürücü entegresi üzerinden motorun dönüş yönünü (Saat Yönü / Saat Yönünün Tersi) ve hızını ayarlamak için kullanılmıştır[cite: 3].
*   **Özel 4-Bit LCD Kütüphanesi:** Piyasada hazır bulunan HAL kütüphaneleri yerine, 16x2 karakter LCD'yi 4-bit modunda sürmek için pin seviyesinde özel bir donanım soyutlama katmanı (`lcd.c`, `lcd.h`) yazılmıştır[cite: 3].
*   **İnsan-Makine Arayüzü (HMI):** Fiziksel butonlar ile motor hızı %20'lik dilimler halinde artırılıp azaltılabilmekte ve dönüş yönü anlık olarak tersine çevrilebilmektedir[cite: 3].

## 🛠️ Donanım ve Pin Yapılandırması

Sistemdeki dış birimlerin STM32F407 üzerindeki pin atamaları aşağıdaki gibidir[cite: 3]:

| Bileşen | Pin Kodu | Kullanım Modu | Açıklama |
| :--- | :--- | :--- | :--- |
| **PWM Çıkışı (Hız)** | `PE5` | TIM9 CH1 | Motor hız kontrolü için L293D Enable pinine bağlanır[cite: 3]. |
| **Motor Yön 1** | `PE4` | GPIO_Output | L293D IN1 Girişi[cite: 3]. |
| **Motor Yön 2** | `PE6` | GPIO_Output | L293D IN2 Girişi[cite: 3]. |
| **Buton (HIZ+)** | `PD14` | GPIO_Input | Motor hızını artırır[cite: 3]. |
| **Buton (HIZ-)** | `PD12` | GPIO_Input | Motor hızını azaltır[cite: 3]. |
| **Buton (YÖN)** | `PD13` | GPIO_Input | Motor dönüş yönünü değiştirir[cite: 3]. |
| **LCD Kontrol** | `PD2`, `PD3` | GPIO_Output | LCD RS (`PD2`) ve EN (`PD3`) pinleri[cite: 3]. |
| **LCD Veri** | `PC4`, `PC13-15` | GPIO_Output | 4-bit haberleşme için LCD D4-D7 veri hattı[cite: 3]. |

## 📂 Yazılım Mimarisi

*   `Core/Inc/lcd.h` & `Core/Src/lcd.c`: LCD ekranın başlatılması, komut/veri gönderilmesi ve imleç konumlandırması için sıfırdan geliştirilen kütüphane dosyaları[cite: 3].
*   **PWM Parametreleri:** 168 MHz sistem saati, 5 kHz PWM sinyali elde etmek için Prescaler (PSC) 168-1 ve Counter Period (ARR) 200-1 olarak hesaplanmış ve yapılandırılmıştır[cite: 3].
*   **Durum Makinesi:** Ana döngü (`while(1)`) içerisinde butonlardan gelen girişler okunur (ark önleme gecikmeleriyle), CCR register'ına yeni PWM değeri yazılır ve güncel yüzde (`%0-100`) LCD'ye basılır[cite: 3].

## 💻 Nasıl Çalıştırılır?

1.  Projeyi `STM32CubeIDE` ile açın.
2.  Kodu derleyin (`Build`) ve ArmApp-18 üzerindeki STM32F407 kartına yükleyin[cite: 3].
3.  Sistem başladığında LCD ekranda "DC MOTOR KONTROL" mesajı belirecek ve motor durma pozisyonunda başlayacaktır[cite: 3].
4.  Geliştirme seti üzerindeki "Sağ", "Sol" ve "Yukarı" tuşlarını kullanarak motor dinamiğini ve ekrandaki anlık değişimi gözlemleyebilirsiniz[cite: 3].

<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/ba371c39-f2f5-4704-8080-ca6f74cf0a96" />

