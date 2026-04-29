# 🤖 GİKAL FRC — 2024 RI3D (Robot in 3 Days) Code

**Göztepe İhsan Kurşunoğlu Anadolu Lisesi (GİKAL)** FRC takımının 2024 *CRESCENDO* sezonu **RI3D** (Robot in 3 Days) kaynak kodudur.

> **Dil:** Java 17 · **Framework:** WPILib 2024 (GradleRIO 2024.1.1) · **Konsept:** RI3D — Kickoff sonrası 3 gün içinde çalışan bir robot prototipi

---

## RI3D Nedir?

**Robot in 3 Days (RI3D)**, FRC sezonunun açılışından (Kickoff) hemen sonra 3 gün içinde çalışan bir robot prototipi ortaya koymayı hedefleyen bir topluluk girişimidir. Amaç:

- Oyun mekaniğini hızlıca anlamak ve test etmek
- Basit ama fonksiyonel bir robot ile strateji doğrulamak
- Yeni takımlara ilham vermek ve açık kaynak referans sunmak
- Build season planlamasına erken veri sağlamak

---

## 2024 CRESCENDO Sezonu

2024 FRC oyunu **CRESCENDO**'da robotlar NOTE (köpük halka) topluyor ve SPEAKER'a fırlatıyor veya AMP'e bırakıyor. Sezon sonu STAGE'e tırmanma (CLIMB) ve TRAP skorlama içeriyor.

---

## Teknik Altyapı

| Bileşen | Detay |
|---------|-------|
| **Build Sistemi** | GradleRIO 2024.1.1 |
| **Java Sürümü** | Java 17 |
| **Robot Framework** | WPILib 2024 — Command-Based |
| **Ana Sınıf** | `frc.robot.Main` |
| **Simülasyon** | WPILib SimGUI + DriverStation desteği |
| **Test** | JUnit 5.10.1 |

---

## Kurulum ve Çalıştırma

```bash
# Projeyi klonla
git clone https://github.com/ByX0000/2024-RI3D-Code-main.git
cd 2024-RI3D-Code-main

# Ön koşul: WPILib 2024 kurulu olmalı
# https://docs.wpilib.org

# Derleme
./gradlew build

# Simülasyon
./gradlew simulateJava

# roboRIO'ya deploy
./gradlew deploy
```

---

## Proje Yapısı

```
2024-RI3D-Code-main/
├── src/
│   └── main/
│       ├── java/frc/robot/       # Robot kaynak kodu
│       │   ├── Main.java
│       │   ├── Robot.java
│       │   ├── RobotContainer.java
│       │   ├── Constants.java
│       │   ├── commands/         # Komut sınıfları
│       │   └── subsystems/       # Alt sistem sınıfları
│       └── deploy/               # roboRIO'ya deploy edilen dosyalar
├── vendordeps/                   # Vendor kütüphaneleri (REVLib, CTRE, vb.)
├── build.gradle                  # GradleRIO yapılandırması
├── settings.gradle               # Gradle ayarları
├── gradlew / gradlew.bat         # Gradle wrapper
├── networktables.json            # NetworkTables yapılandırması
├── simgui.json                   # Simülasyon GUI ayarları
├── simgui-ds.json                # Simülasyon DriverStation ayarları
└── WPILib-License.md             # WPILib BSD lisansı
```

---

## İlgili Repolar

| Repo | Sezon | Açıklama |
|------|-------|----------|
| [2023-Robot-Code-main](https://github.com/ByX0000/2023-Robot-Code-main) | 2023 Charged Up | MAXSwerve + Elevator + Intake + Pneumatic |
| **2024-RI3D-Code-main** | 2024 Crescendo | RI3D prototipi (bu repo) |
| [2024-FRC-PathPlanner-main](https://github.com/ByX0000/2024-FRC-PathPlanner-main) | 2024 Crescendo | PathPlanner otonom yolları |
| [2025-Robot-Code-main](https://github.com/ByX0000/2025-Robot-Code-main) | 2025 Reefscape | YAGSL tabanlı swerve |

---

## Lisans

WPILib BSD License — detaylar için [WPILib-License.md](WPILib-License.md) dosyasına bakın.

---

<p align="center">
  <b>GİKAL FRC Takımı</b> · Kadıköy, İstanbul<br>
  <i>Göztepe İhsan Kurşunoğlu Anadolu Lisesi</i>
</p>
