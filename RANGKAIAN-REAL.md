# 🔌 Rangkaian Real - Gambar Lengkap

## 📊 Diagram Lengkap Sistem

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        LAMPU TIDUR OTOMATIS - WIRING DIAGRAM                │
└─────────────────────────────────────────────────────────────────────────────┘


                              AC 220V dari Rumah
                                    │
                                    ↓
                          ┌─────────────────────┐
                          │  Adaptor 5V 2A      │
                          │  (AC ke 5V DC)      │
                          └────────┬────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ↓              ↓              ↓
                  +5V            GND            GND
                  RED            BLACK          (Reference)
                    │              │
        ┌───────────┼──────────────┼──────────────┬──────────────┐
        │           │              │              │              │
        ↓           ↓              ↓              ↓              ↓
   ┌─────────┐ ┌─────────┐  ┌──────────┐   ┌──────────┐   ┌────────┐
   │ ESP32   │ │BH1750   │  │RTC       │   │Relay     │   │ Lampu  │
   │         │ │Sensor   │  │Module    │   │Module    │   │ 5V     │
   │ VIN+5V  │ │Cahaya   │  │(Jam)     │   │(Switch)  │   │(LED)   │
   └──┬──────┘ └───┬─────┘  └────┬─────┘   └────┬─────┘   └───┬────┘
      │            │             │             │              │
      └─ RED ──────┼─────────────┼─────────────┼──────────────┘
                   └─ RED ───────┼─────────────┼──────────────────
                                 └─ RED ───────┼──────────────────
                                               └─ RED
                   ┌────────────────────────────┐
                   │    ALL GND CONNECTED       │
                   │     (Common Ground)        │
                   └────┬───────────────────────┘
                        ↓
      GND (BLACK)  GND (BLACK)  GND (BLACK)  GND (BLACK)
        │              │            │            │
        ↓              ↓            ↓            ↓
    [ESP32]        [BH1750]       [RTC]      [Relay]
     GND PIN         GND PIN       GND       GND PIN
```

---

## 🎯 KONEKSI I2C BUS (Sensor Cahaya + RTC)

```
                    I2C BUS (GPIO 21 & 22)
                           │
           ┌───────────────┼───────────────┐
           │               │               │
      [ESP32]         [BH1750]          [RTC]
      (Master)        (Slave 0x23)    (Slave 0x68)
      │               │               │
   GPIO21 ────────────┼───────────────┬─── SDA (Data Line - Putih)
   (SDA)              │               │
                      │               │
   GPIO22 ────────────┼───────────────┬─── SCL (Clock Line - Kuning)
   (SCL)              │               │
                      │               │
   +5V ───────────────┼───────────────┼─── VCC (Merah)
                      │               │
   GND ───────────────┼───────────────┴─── GND (Hitam)


     ┌─ 10K Ω ─┐        ┌─ 10K Ω ─┐
     │ Pull-up  │        │ Pull-up  │  (Biasanya sudah built-in di module)
    +5V         +5V
     │          │
     ├──────SDA ├──────┐  ┌────────────┐
     │          │      ├──┤ BH1750    │
     ├──────SCL ├──────┐  │            │
     │          │      │  └────┬───────┘
    GND        GND     │       │
                       │   ┌───┴─────────┐
                       ├───┤ RTC        │
                       │   │ DS3231     │
                       │   └────────────┘
                       │
                      ESP32
```

---

## 🔌 KONEKSI RELAY (Kontrol Lampu)

```

ESP32 GPIO 16 ──┬─────[Resistor 220Ω]─────┐
                 │                        │
                 │                   ┌────┴─────────────────┐
                 │                   │  Relay Module 5V     │
                 │                   │  ┌──────────────┐    │
                 │  ┌────────────────┤IN │ (Input)      │    │
                 │  │                │   │              │    │
                 │  │            VCC ├───┤ (5V Power)   │    │
                 │  │             │  │   │              │    │
             +5V ◄─┘             ↓  │   │              │    │
                 │            [+5V] │   │              │    │
                 │                 │ │   │              │    │
                 │            GND ──┼─┤   │              │    │
                 │              │   │ │   │              │    │
                 │             GND  │ │   │              │    │
                 │                  │ │   │              │    │
                 │                  │ │   ├──────────┐   │    │
                 │                  │ │   │          │   │    │
                 │                  │ │   │ [Relay   │   │    │
                 │                  │ │   │  Coil]   │   │    │
                 │                  │ │   │          │   │    │
                 │                  │ └───┤ COM ─────┼───┼────┤────► +5V Lampu
                 │                  │     │ NO       │   │    │
                 │                  │     │ NC       │   │    │
                 │                  │     └────┬─────┴───┘    │
                 │                  │          │ SWITCH       │
                 │                  │          │              │
                 └──────────────────┴──────────┴──────────────┘
                                    GND


┌──────────────────────────────────────────────────────────────────┐
│              RELAY CONNECTION DIAGRAM (Detail)                   │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Relay Module Pinout:                                           │
│  ┌─────────────────────────┐                                    │
│  │  VCC  GND   IN  COM NO NC│                                   │
│  │   │    │     │   │   │  │                                    │
│  └───┼────┼─────┼───┼───┼──┘                                    │
│      │    │     │   │   │                                       │
│    +5V   GND  GPIO16 │   └─── Relay Contacts (Switch)           │
│      │    │     │   │                                           │
│      │    │     │   └──── COM (Common) ──────┐                  │
│      │    │     │                            │                  │
│      │    └─────┼─── All GND must connect    │                  │
│      │          │   together (common ground) │                  │
│      │          │                            │                  │
│      └──────────┴────────────────────────────┴─ Lampu           │
│                                                                  │
│  NO  = Normal Open   (untuk contact yang dibuka jika relay OFF) │
│  NC  = Normal Close  (untuk contact yang tertutup jika relay ON)│
│  COM = Common        (terminal umum)                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🎨 SKEMA LENGKAP DALAM SATU GAMBAR

```

                        ╔════════════════════════════════════════════╗
                        ║     SMART SLEEP LIGHT WIRING COMPLETE     ║
                        ╚════════════════════════════════════════════╝


   AC 220V
   Input                ┌─────────────────────┐
     │                  │   Adapter 5V/2A     │
     ├────────────────→ │  (AC to DC Supply)  │
     │                  └──────┬─────────────┬┘
     │                         │             │
     │                      +5V│            │GND
     │                      (R)│            │(B)
     │                         │             │
     │                  ┌──────┴─────────────┴──┐
     │                  │  Main Power Bus       │
     │                  │  Red(+) Black(-)      │
     │                  └──────┬────────────┬───┘
     │                         │            │
     │        ┌────────────────┼────────────┼────────────┬────────────┐
     │        │                │            │            │            │
     │        ↓                ↓            ↓            ↓            ↓
     │    ┌─────────────┐  ┌──────────┐┌──────────┐┌──────────┐ ┌────────┐
     │    │  ESP32 Dev  │  │BH1750    ││RTC       ││Relay    │ │ Lampu  │
     │    │  Board      │  │Sensor    ││Module    ││Module   │ │ 5V LED │
     │    │             │  │(GY-302) ││(DS3231)  ││5V       │ │        │
     │    │             │  │         ││         ││         │ │        │
     │    │ [30 Pin]    │  │[4 Pin]  ││[4 Pin]  ││[4 Pin]  │ │[+/-]   │
     │    │             │  │         ││         ││         │ │        │
     │    │  VIN --+----┼──+---+     ││    +    ││    +    │ │  +    │
     │    │        │R   │  │   V    ││    V    ││    V    │ │        │
     │    │        │    │  │   C    ││    C    ││    C    │ │        │
     │    │        │    │  │   C    ││    C    ││    C    │ │        │
     │    │        │    │  └───┬────┘└────┬────┘└────┬────┘ │        │
     │    │        │    │      │          │         │      │        │
     │    │ GND ---+----┼──────┼──────────┼─────────┼──────┼──+    │
     │    │        │B   │      │          │         │      │ -    │
     │    │        │    │      │ I2C BUS  │         │      │      │
     │    │        │    │      │(SDA/SCL) │      GPIO      │      │
     │    │        │    │      │          │        16      │      │
     │    │        │    │      │          │      Signal    │      │
     │    │ GPIO21─┼────┼──────┼──┬───────┼───────────────┤      │
     │    │ (SDA)  │    │      │  │       │               │      │
     │    │        │    │      │  │       │               │      │
     │    │ GPIO22─┼────┼──────┼──┴───────┼───────────────┤      │
     │    │ (SCL)  │    │      │          │               │      │
     │    │        │    │      │          │               │      │
     │    │ GPIO16─┼────┼──────┼──────────┼──────R220─────→ IN   │
     │    │        │    │      │          │         ││    │      │
     │    │        │    │      │          │         ││    │      │
     │    └────────┘    │      │          │         ││    │      │
     │                  │      │          │         ││    │      │
     │              ┌───┴──────┴──────────┴─────────┴┴────┴──────┐
     │              │      Common Ground Connection (All GND)    │
     │              │      Black wires from all devices          │
     │              └──────────────────────────────────────────┬─┘
     │                                                          │
     └──────────────────────────────────────────────────────────┘


                           KETERANGAN WARNA KABEL:
                     ┌─────────────────────────────────────┐
                     │ Merah    → +5V (Positif)            │
                     │ Hitam    → GND (Ground/Negatif)     │
                     │ Putih    → SDA (I2C Data)           │
                     │ Kuning   → SCL (I2C Clock)          │
                     │ Hijau    → GPIO Signal (GPIO16)     │
                     │ Orange   → Keluaran ke Lampu        │
                     └─────────────────────────────────────┘
```

---

## 📋 TABEL KONEKSI DETAIL

### Koneksi Power
```
┌──────────────┬──────────────┬────────────┬─────────┐
│ Dari         │ Ke           │ Warna      │ Notes   │
├──────────────┼──────────────┼────────────┼─────────┤
│ Adaptor +5V  │ ESP32 VIN    │ Merah      │ Power   │
│ Adaptor +5V  │ BH1750 VCC   │ Merah      │ Power   │
│ Adaptor +5V  │ RTC VCC      │ Merah      │ Power   │
│ Adaptor +5V  │ Relay VCC    │ Merah      │ Power   │
├──────────────┼──────────────┼────────────┼─────────┤
│ Adaptor GND  │ ESP32 GND    │ Hitam      │ Ground  │
│ Adaptor GND  │ BH1750 GND   │ Hitam      │ Ground  │
│ Adaptor GND  │ RTC GND      │ Hitam      │ Ground  │
│ Adaptor GND  │ Relay GND    │ Hitam      │ Ground  │
│ Adaptor GND  │ Lampu -      │ Hitam      │ Ground  │
└──────────────┴──────────────┴────────────┴─────────┘
```

### Koneksi I2C (Sensor)
```
┌──────────────┬──────────────┬──────────────┬─────────────┐
│ ESP32        │ BH1750       │ RTC          │ Warna       │
├──────────────┼──────────────┼──────────────┼─────────────┤
│ GPIO 21      │ SDA          │ SDA          │ Putih       │
│ GPIO 22      │ SCL          │ SCL          │ Kuning      │
│ +5V          │ VCC          │ VCC          │ Merah       │
│ GND          │ GND          │ GND          │ Hitam       │
└──────────────┴──────────────┴──────────────┴─────────────┘
```

### Koneksi Output (Relay & Lampu)
```
┌──────────────┬──────────────┬──────────────┬─────────────┐
│ ESP32        │ Relay Module │ Ke Lampu     │ Warna       │
├──────────────┼──────────────┼──────────────┼─────────────┤
│ GPIO 16      │ IN           │ -            │ Hijau       │
│ +5V          │ VCC          │ -            │ Merah       │
│ GND          │ GND          │ -            │ Hitam       │
│ -            │ COM          │ + Lampu      │ Orange      │
│ -            │ -            │ - (GND)      │ Hitam       │
└──────────────┴──────────────┴──────────────┴─────────────┘
```

---

## 📸 FOTO REFERENSI PIN

### ESP32 30-Pin Layout (Top View)
```
┌──────────────────────────────────────────┐
│  ESP32 DEVKIT V1 - 30 PIN LAYOUT        │
├──────────────────────────────────────────┤
│                                          │
│  GND    ___                         3.3V │ PIN 29
│  VIN    ┌─┐                         GND  │ PIN 30
│  EN     │ │  ──────────────────     GND  │
│  GPIO36 │ │  USB Port (Micro)           │
│  GPIO39 │ │  ──────────────────         │
│  GPIO34 │_│                             │
│  GPIO35      ┌───────────────────┐      │
│  GPIO32      │  ESP32 Chip       │  GPIO23 │ PIN 17
│  GPIO33      │  (Espressif)      │  GPIO22 │ PIN 18 ⭐ SCL
│  GPIO25      │                   │  GPIO21 │ PIN 19 ⭐ SDA
│  GPIO26      │                   │  GPIO19 │ PIN 20
│  GPIO27      │                   │  GPIO18 │ PIN 21
│  GPIO14      │                   │  GPIO5  │ PIN 22
│  GPIO12      │                   │  GPIO17 │ PIN 23
│  GPIO13      │                   │  GPIO16 │ PIN 24 ⭐ Relay
│  GND         │                   │  GPIO4  │ PIN 25
│  GPIO23      │                   │  GPIO0  │ PIN 26
│              │                   │  GPIO2  │ PIN 27
│              │                   │  GPIO15 │ PIN 28
│              └───────────────────┘         │
│                                            │
│  ⭐ = Pin yang digunakan pada project      │
│                                            │
└────────────────────────────────────────────┘
```

### BH1750 Module (4 Pin)
```
┌──────────────────┐
│   BH1750 GY-302  │
├──────────────────┤
│ VCC  GND  SCL SDA│
│  │    │    │   │ │
│  │    │    │   └─→ GPIO 21 (Putih)
│  │    │    └─────→ GPIO 22 (Kuning)
│  │    └──────────→ GND (Hitam)
│  └───────────────→ +5V (Merah)
│                  │
└──────────────────┘
```

### RTC Module (4 Pin)
```
┌──────────────────┐
│  RTC DS3231      │
├──────────────────┤
│ VCC  GND  SCL SDA│
│  │    │    │   │ │
│  │    │    │   └─→ GPIO 21 (Putih)
│  │    │    └─────→ GPIO 22 (Kuning)
│  │    └──────────→ GND (Hitam)
│  └───────────────→ +5V (Merah)
│  ┌─────────────┐  │
│  │   Battery   │  │
│  │  (CR2032)   │  │
│  └─────────────┘  │
└──────────────────┘
```

### Relay Module (4 Pin)
```
┌──────────────────┐
│  Relay Module 5V │
├──────────────────┤
│ VCC  GND   IN    │  COM NO  NC
│  │    │    │     │   │   │   │
│  │    │    │     │   │   │   │
│  │    │    │     │   │   │   └─→ NC (Normal Close)
│  │    │    │     │   │   │
│  │    │    │     │   │   └─────→ NO (Normal Open)
│  │    │    │     │   │
│  │    │    │     │   └──────────→ COM (Common)
│  │    │    │     │          ├─→ To Lamp +
│  │    │    │     │          └─→ Relay Switch
│  │    │    │     │
│  │    │    └──→ GPIO 16 (via 220Ω resistor) (Hijau)
│  │    │
│  │    └──────────→ GND (Hitam)
│  │
│  └───────────────→ +5V (Merah)
│                  │
└──────────────────┘
```

---

## ⚡ URUTAN PENYAMBUNGAN (STEP BY STEP)

### Step 1: Siapkan Breadboard
```
┌─────────────────────────────────────────────────────────────┐
│           BREADBOARD LAYOUT (830 hole - Recommended)        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ [+] Power Rail  │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│ [-] GND Rail    │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│                 │                                         │
│  Column ABCDE   │  ○ ○ ○ ○ ○ .... (banyak hole)       │
│      1          │  ○ ○ ○ ○ ○                           │
│      2          │  ○ ○ ○ ○ ○                           │
│      .          │  ○ ○ ○ ○ ○                           │
│      .          │  ○ ○ ○ ○ ○                           │
│      30         │  ○ ○ ○ ○ ○                           │
│                 │                                         │
│ [+] Power Rail  │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│ [-] GND Rail    │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│                 │                                         │
└─────────────────────────────────────────────────────────────┘

Langkah:
1. Masukkan Adapter ke power rail: +5V ke [+], GND ke [-]
2. Masukkan ESP32 ke tengah breadboard
3. Hubungkan ESP32 VIN ke rail [+]
4. Hubungkan ESP32 GND ke rail [-]
```

### Step 2: Pasang Sensor I2C
```
BH1750:        RTC:
• VCC → [+]    • VCC → [+]
• GND → [-]    • GND → [-]
• SDA → GPIO21 • SDA → GPIO21 (bersama BH1750)
• SCL → GPIO22 • SCL → GPIO22 (bersama BH1750)

┌─ SDA Rail ──┐  (GPIO 21)
│             │
BH1750──────┤├──────RTC
SDA          └─────────
│
GPIO 21
(White wire)
```

### Step 3: Pasang Relay
```
Relay:
• VCC → [+]
• GND → [-]
• IN → GPIO 16 (via resistor 220Ω)

┌────[220Ω]────┐
│              │
GPIO 16 ──────┤├──── Relay IN
               └─────
        (Green wire)
```

### Step 4: Hubungkan Lampu
```
Lampu LED +5V:
• + (Red)  → Relay NO
• - (Black) → GND

OR dengan Relay Switch:
       +5V
        │
       [Lamp]
        │
      Relay COM────────┐
                       │
                    Relay Switch
                       │
                      GND
```

---

## ✅ FINAL VERIFICATION CHECKLIST

```
┌────────────────────────────────────────────────────┐
│  SEBELUM POWER ON - CEK DAFTAR:                   │
├────────────────────────────────────────────────────┤
│ □ Semua kabel sudah disambung dengan benar        │
│ □ Tidak ada short circuit (kabel kebetulan nempel)│
│ □ I2C: GPIO 21 & 22 untuk SDA & SCL              │
│ □ Relay: GPIO 16 untuk IN signal                 │
│ □ Semua GND terhubung ke common ground           │
│ □ +5V dari adaptor ke VIN semua komponen         │
│ □ Relay VCC dari +5V (bukan GPIO)                │
│ □ Resistor 220Ω antara GPIO 16 dan Relay IN     │
│ □ Breadboard stabil dan tidak goyang             │
│ □ Kabel jumper tidak kusut atau rusak            │
│ □ Adaptor belum dicolok (akan dicolok terakhir)  │
└────────────────────────────────────────────────────┘
```

---

## 🔥 TROUBLESHOOTING GAMBAR

### Jika Sensor Tidak Terdeteksi
```
Penyebab kemungkinan:

GPIO 21 (SDA) ──┬─→ Putus atau longgar?
                ├─→ Terbalik dengan SCL?
                └─→ Belum connect ke GND?

GPIO 22 (SCL) ──┬─→ Putus atau longgar?
                ├─→ Terbalik dengan SDA?
                └─→ Belum connect ke GND?

VCC (Merah) ────┬─→ Not connected?
                └─→ Tidak cukup arus?

GND (Hitam) ────┬─→ Not connected to common ground?
                └─→ Lebih dari satu GND path?
```

### Jika Relay Tidak Nyala
```
GPIO 16 ────┬─→ Belum connect ke Relay IN?
             ├─→ Terbalik polarity?
             └─→ Resistor 220Ω missing?

Relay VCC ──┬─→ Belum connect ke +5V?
             └─→ Tidak cukup arus?

Relay GND ──┬─→ Belum connect ke common GND?
             └─→ Kabel longgar?

Relay IN ───┬─→ Sinyal dari GPIO tidak masuk?
             └─→ Module rusak?
```

---

**🎯 Setelah diagram siap → lanjut upload FIRMWARE**
