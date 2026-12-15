# Laboratorium 1\. Temperatura i sterowanie LED przez LoRaWAN i TTN

## 1\. Cel i organizacja

Urządzenie odczytuje DHT11, dołącza do TTN przez OTAA, wysyła pomiary i wykonuje komendy ustawiające LED. W kolejnym uplinku potwierdza wykonanie komendy jej identyfikatorem. Dalszy ciąg: [laboratorium 2](http://lora-grafana-2.md).

Wariant podstawowy: **nRF52832 DK (PCA10040) \+ Dragino LoRa Shield 1.4, 868 MHz**, programowane w środowisku Arduino. Alternatywą dla shielda jest RFM95W połączony przewodami. Z mikrokontrolerów dopuszczonych w specyfikacji wybrano nRF52832 DK, który zapewnia pamięć dla LoRaWAN, DHT11 i obsługi I²C. Szkice dotyczą tego DK; Arduino Uno wymaga innego profilu kompilacji, kontroli pamięci i połączeń.

Całość obejmuje trzy spotkania po 135 minut. Ten dokument odpowiada pierwszemu, a drugi — dwóm następnym. Wariant dwóch spotkań wymaga wcześniej przygotowanych kont, narzędzi i środowiska PC oraz rozdania kodu i konfiguracji jako materiałów startowych.

| Czas | Zadanie | Wynik |
| :---- | :---- | :---- |
| 0–20 min | Architektura i kontrola połączeń | Profil stanowiska |
| 20–40 min | Narzędzia i test DHT11 | Odczyty w terminalu |
| 40–65 min | Rejestracja urządzenia w TTN | Identyfikatory, klucz, dekoder |
| 65–105 min | Program, OTAA, uplink | Pomiar w TTN |
| 105–125 min | Downlink z konsoli | LED i potwierdzenie w uplinku |
| 125–135 min | Diagnostyka i zapis wyników | Sprawozdanie |

Prowadzący przed zajęciami sprawdza zapewnioną bramkę TTN EU868, uplink i downlink w sali oraz dostęp PC do HTTPS i MQTT/TLS na porcie 8883\. Każde urządzenie ma własny DevEUI i AppKey. Bramka jest wspólna; jej instalowanie nie jest zadaniem studentów.

## 2\. Architektura i protokoły

```
DHT11 ── DATA ── nRF52832 DK ── SPI + DIO ── radio
                     │                      ⇅ LoRaWAN EU868
                     └─ I²C ── LED na DK   bramka ⇄ Internet ⇄ TTN
```

**LoRa** jest sposobem transmisji radiowej. **LoRaWAN** określa m.in. ramki, adresowanie, uwierzytelnianie, szyfrowanie i dostęp do sieci. Bramka przekazuje ramki do serwera sieciowego; TTN udostępnia aplikacji payload i metadane odbioru. [Architektura](https://www.thethingsnetwork.org/docs/lorawan/architecture/).

[LoRaSender.ino](http://schematics-samples/LoRaSender.ino) i [LoRaReceiver.ino](http://schematics-samples/LoRaReceiver.ino) z katalogu przykładów używają `LoRa.h` do bezpośredniej komunikacji radiowej. Można nimi osobno sprawdzić sprzęt. Łączenie z TTN wymaga stosu LoRaWAN — tutaj MCCI LMIC. Kanałami i oknami odbioru zarządza stos; nie przenosimy do niego `LoRa.setSyncWord()` ani stałej częstotliwości z przykładów.

**OTAA** ustanawia sesję i klucze sesyjne. `DevEUI` identyfikuje urządzenie, `JoinEUI` określa kontekst dołączania, a `AppKey` jest sekretem konkretnego urządzenia. Tekstowy `Application ID` w TTN jest innym identyfikatorem niż JoinEUI. [OTAA i ABP](https://www.thethingsindustries.com/docs/hardware/devices/concepts/abp-vs-otaa/).

Urządzenie **Class A** otwiera po uplinku okna RX1 i RX2. Komenda zakolejkowana w TTN oczekuje na możliwość odbioru. Przy interwale 120 s droga „komenda → wykonanie → następny uplink potwierdzający” może zająć około dwóch interwałów; przy stratach lub ograniczeniach radiowych dłużej. [Klasy urządzeń](https://www.thethingsnetwork.org/docs/lorawan/classes/).

## 3\. Sprzęt i schemat połączeń

Potrzebne są: nRF52832 DK, USB do programowania/logów, shield 868 MHz albo RFM95W 868 MHz, antena 868 MHz, moduł DHT11 dopuszczający zasilanie 3,3 V, przewody i ewentualny rezystor podciągający DATA do 3,3 V (4,7–10 kΩ, jeśli nie ma go na module).

GPIO nRF52832 i sam RFM95W pracują z logiką 3,3 V. Nie podłączaj do nich sygnałów 5 V. Jeśli posiadany moduł DHT11 wymaga 5 V i podciąga DATA do tego napięcia, zastosuj dopasowanie poziomów. Antenę podłącz przed nadawaniem. DHT11 nie jest urządzeniem I²C; magistrala I²C służy tu ekspanderowi IO na DK.

### 3.1. Dragino LoRa Shield 1.4

Podłącz shield przy wyłączonym zasilaniu. Ustaw SPI przez D11–D13: na schemacie odpowiadają temu **pozycje 2–3 zworek SV2, SV3 i SV4**. Załóż **J\_DIO1** łączącą DIO1 z D6. J\_DIO2 i J\_DIO5 pozostaw otwarte. Potwierdź oznaczenia na egzemplarzu oraz ciągłość połączeń miernikiem.

| Funkcja | Pin Arduino na DK | GPIO nRF52832 |
| :---- | :---- | :---- |
| SCK | D13 | P0.25 |
| MOSI | D11 | P0.23 |
| MISO | D12 | P0.24 |
| NSS/CS | D10 | P0.22 |
| RESET radia | D9 | P0.20 |
| DIO0 | D2 | P0.13 |
| DIO1, przez J\_DIO1 | D6 | P0.17 |
| DHT11 DATA | A0, numer Arduino 14 | P0.03 |
| I²C SDA | SDA, numer Arduino 22 | P0.26 |
| I²C SCL | SCL, numer Arduino 23 | P0.27 |

Kod używa **numerów Arduino**, np. `10`, a nie numerów `P0.xx`. DIO0 i DIO1 muszą być połączone również w trybie odpytywania bez przerwań. W przykładzie `LoRa.h` DIO0 było pomijane; LMIC wymaga innej konfiguracji.

Źródła: [schemat Dragino, strony 1–2](http://schematics-samples/Lora-Shield-v1.4.sch.pdf), [mapowanie core 0.7.0](https://github.com/sandeepmistry/arduino-nRF5/blob/0.7.0/variants/nRF52DK/variant.cpp).

### 3.2. Sam RFM95W, bez shielda

Ustaw w głównym szkicu `USE_DRAGINO_SHIELD` na `0`:

| RFM95W | nRF52832 DK |
| :---- | :---- |
| VCC | Stabilne 3,3 V o wydajności wystarczającej podczas TX |
| GND | Wspólna masa z DK i DHT11 |
| SCK / MOSI / MISO | D13 / D11 / D12 |
| NSS | D10 |
| RESET | A3 \= P0.29 |
| DIO0 | A1 \= P0.04 |
| DIO1 | A2 \= P0.28 |
| ANT | Antena 868 MHz |

DHT11 pozostaje na A0. LED3 jest wtedy sterowana bezpośrednio przez `PIN_LED3`. DIO i RESET umieszczono poza pinami przycisków i LED. Stosuj krótkie przewody i odsprzęganie zasilania przy radiu. [Dokumentacja RFM95W](https://www.hoperf.com/uploads/RFM95W-V2.0_1695351437.pdf).

### 3.3. LED i przyciski po podłączeniu shielda

Na PCA10040 sygnał `SHIELD_DETECT` steruje przełącznikami łączącymi LED i przyciski z ekspanderem **PCAL6408A, adres I²C 0x20**. Przy shieldzie samo `digitalWrite(PIN_LED3, ...)` nie wystarcza.

| Element ekspandera | Funkcja |
| :---- | :---- |
| IO0–IO3 | BUTTON1–BUTTON4, stan niski \= wciśnięcie |
| IO4–IO7 | LED1–LED4, stan niski \= świecenie |
| Rejestr 0x00 | Odczyt wejść |
| Rejestr 0x01 | Zatrzask wyjść |
| Rejestr 0x03 | Kierunek: 1 \= wejście, 0 \= wyjście |

Program zmienia bit IO6 dla LED3, zachowując inne wyjścia; przyciski ustawia jako wejścia. Naciśnięcie BUTTON1 jest odnotowane w terminalu bez dodatkowej transmisji radiowej. [PCA10040, strona PDF 4, „Buttons and LEDs”](http://schematics-samples/PCA10040_Schematic_And_PCB.pdf).

## 4\. Narzędzia i biblioteki

| Składnik | Wersja / ustawienie |
| :---- | :---- |
| Arduino CLI | 1.5.1; opcjonalnie IDE z tymi samymi pakietami |
| Core `sandeepmistry:nRF5` | 0.7.0 |
| Płytka | Nordic Semiconductor nRF52 DK |
| SoftDevice | None, bez BLE |
| MCCI LoRaWAN LMIC library | 4.1.1 |
| DHT sensor library, Adafruit | 1.4.6 |
| Adafruit Unified Sensor | 1.1.15 |
| Terminal | 115200 bit/s |

[Zainstaluj Arduino CLI](https://arduino.github.io/arduino-cli/latest/installation/), następnie:

```sh
arduino-cli config init
arduino-cli config add board_manager.additional_urls https://sandeepmistry.github.io/arduino-nRF5/package_nRF5_boards_index.json
arduino-cli core update-index
arduino-cli core install sandeepmistry:nRF5@0.7.0
arduino-cli lib install "MCCI LoRaWAN LMIC library@4.1.1"
arduino-cli lib install "DHT sensor library@1.4.6" "Adafruit Unified Sensor@1.1.15"
```

Jeśli konfiguracja CLI istnieje, pomiń `config init`. W IDE ten sam adres dodaj do menedżera płytek. [Dokumentacja core](https://github.com/sandeepmistry/arduino-nRF5/tree/0.7.0).

Zastąp zawartość **`project_config/lmic_project_config.h`** w zainstalowanej bibliotece LMIC:

```c
#pragma once
#define CFG_eu868 1
#define CFG_sx1276_radio 1
#define LMIC_LORAWAN_SPEC_VERSION LMIC_LORAWAN_SPEC_VERSION_1_0_3
#define DISABLE_PING
#define DISABLE_BEACONS
#define LMIC_DEBUG_LEVEL 0
```

Katalog sprawdzisz przez `arduino-cli lib list`; zwykle jest pod `Arduino/libraries/MCCI_LoRaWAN_LMIC_library`. Usuń wcześniejsze `CFG_us915`; wybieramy jeden region. `LMIC_USE_INTERRUPTS` pozostaje niezdefiniowane — LMIC odpytuje DIO. Nie edytuj `src/lmic/config.h`. Definicje wyłącznie w `.ino` nie skonfigurują oddzielnie kompilowanych plików biblioteki. Aktualizacja LMIC może zastąpić konfigurację. [Konfiguracja LMIC](https://github.com/mcci-catena/arduino-lmic/blob/v4.1.1/README.md#configuration).

## 5\. Test czujnika

Utwórz `dht_test/dht_test.ino`:

```c
#include <DHT.h>
DHT dht(A0, DHT11);
void setup() { Serial.begin(115200); dht.begin(); }
void loop() {
  delay(2500);
  float t = dht.readTemperature(), h = dht.readHumidity();
  if (isnan(t) || isnan(h)) {
    Serial.println("DHT11: blad odczytu"); return;
  }
  Serial.print("T="); Serial.print(t);
  Serial.print(" C, RH="); Serial.print(h); Serial.println(" %");
}
```

&nbsp;

```sh
arduino-cli compile --fqbn sandeepmistry:nRF5:nRF52DK:softdevice=none dht_test
arduino-cli upload --fqbn sandeepmistry:nRF5:nRF52DK:softdevice=none dht_test
arduino-cli board list
arduino-cli monitor --port /dev/ttyACM0 --config baudrate=115200
```

Wybierz rzeczywisty port z listy. Zamknij monitor przed kolejnym wgrywaniem. DK jest programowane przez wbudowany J-Link/SWD; prowadzący zapewnia uprawnienia do USB i portu. Profil zakłada DK przeznaczone do ćwiczenia, bez aktywnego SoftDevice. Jeśli wcześniej używano innego stosu/bootloadera, prowadzący przywraca właściwy profil według dokumentacji core.

Punkt kontrolny: trzy poprawne pomiary. Główny program oznacza błąd DHT flagą; nie interpretuje go jako 0°C.

## 6\. TTN i protokół aplikacyjny

### 6.1. Rejestracja

1. W [konsoli EU1](https://eu1.cloud.thethings.network/console/) utwórz aplikację dla zespołu.  
2. Dodaj urządzenie ręcznie: **LoRaWAN 1.0.3**, **Regional Parameters 1.0.3 revision A**, **Class A**, plan **Europe 863–870 MHz (SF9 for RX2 — recommended)**. Prowadzący potwierdza plan bramki.  
3. Wybierz OTAA, przydziel unikalny DevEUI i wygeneruj AppKey. JoinEUI uzgodnij z prowadzącym; dla własnego urządzenia korzystającego z Join Server TTN można uzgodnić `0000000000000000`.  
4. Zapisz Application ID, Device ID oraz dane OTAA. Nie udostępniaj AppKey w sprawozdaniu/repozytorium.  
5. W **Payload formatters → Uplink → Custom JavaScript formatter** urządzenia wklej dekoder poniżej.

[Rejestracja ręczna](https://www.thethingsindustries.com/docs/hardware/devices/adding-devices/manual/), [OTAA](https://www.thethingsindustries.com/docs/hardware/devices/adding-devices/manual/otaa/).

### 6.2. Format obu kierunków

Używamy własnego payloadu zawierającego pomiar i potwierdzenie komendy. To inny format niż CayenneLPP z wcześniejszych DOCX. Liczby wielobajtowe w payloadzie są **big-endian**, niezależnie od kolejności EUI w callbackach LMIC.

Uplink: **FPort 1, 12 bajtów**.

| Offset | Bajty | Znaczenie |
| :---- | :---- | :---- |
| 0 | 1 | Wersja: 1 |
| 1 | 1 | Bit 0: poprawny czujnik, bit 1: LED włączona, bit 2: wykonano komendę |
| 2 | 2 | Temperatura × 10, liczba ze znakiem |
| 4 | 2 | Wilgotność × 10, bez znaku |
| 6 | 4 | ID ostatniej wykonanej komendy, wcześniej 0 |
| 10 | 2 | Numer próbki od startu |

Downlink: **FPort 10, 6 bajtów**: wersja `01`, stan LED `00`/`01`, czterobajtowe niezerowe ID komendy. Komenda ustawia stan; jej powtórzenie nie odwraca LED. Uplink z odpowiednim ID jest potwierdzeniem aplikacyjnym. ACK LoRaWAN nie dowodzi wykonania kodu urządzenia. W ćwiczeniu używamy ramek **unconfirmed** w obu kierunkach.

### 6.3. Dekoder TTN

```js
function decodeUplink(input) {
  var b = input.bytes;
  if (input.fPort !== 1 || b.length !== 12 || b[0] !== 1)
    return {errors: ["Wymagany FPort 1, 12 bajtow, wersja 1"]};
  if (b[1] & 0xf8) return {errors: ["Nieznane flagi"]};
  var t = b[2] * 256 + b[3];
  if (t >= 32768) t -= 65536;
  var h = b[4] * 256 + b[5];
  var d = {
    sensor_ok: b[1] & 1, led: (b[1] >> 1) & 1,
    has_command: (b[1] >> 2) & 1,
    command_id: b[6] * 16777216 + b[7] * 65536 + b[8] * 256 + b[9],
    sequence: b[10] * 256 + b[11]
  };
  if (d.sensor_ok) {
    if (h > 1000) return {errors: ["Wilgotnosc poza zakresem"]};
    d.temperature_c = t / 10; d.humidity_pct = h / 10;
  }
  return {data: d};
}
```

Test: FPort 1, HEX `01 07 00 EA 01 F4 00 00 00 01 00 02` → 23,4°C, 50%, LED=1, wykonana komenda 1, próbka 2\. Przy fladze `00` temperatura i wilgotność mają być nieobecne. [Interfejs dekodera](https://www.thethingsindustries.com/docs/integrations/payload-formatters/javascript/uplink/).

## 7\. Główny szkic

Zapisz poniższy kod jako `lora_ttn/lora_ttn.ino`. Uzupełnij tablice: **JoinEUI i DevEUI są LSB-first, AppKey MSB-first**. Np. DevEUI `01 23 45 67 89 AB CD EF` zapisujemy `{0xEF,0xCD,0xAB,0x89,0x67,0x45,0x23,0x01}`. AppKey nie odwracamy. Program nie rozpocznie pracy z pustym DevEUI/AppKey.

```c
#include <SPI.h>
#include <Wire.h>
#include <DHT.h>
#include <lmic.h>
#include <hal/hal.h>
#include <math.h>

#define USE_DRAGINO_SHIELD 1
static const u1_t PROGMEM JOIN_EUI[8] = {0}; // LSB-first
static const u1_t PROGMEM DEV_EUI[8] = {0};  // LSB-first, UZUPELNIJ
static const u1_t PROGMEM APP_KEY[16] = {0}; // MSB-first, UZUPELNIJ
void os_getArtEui(u1_t *p) { memcpy_P(p, JOIN_EUI, 8); }
void os_getDevEui(u1_t *p) { memcpy_P(p, DEV_EUI, 8); }
void os_getDevKey(u1_t *p) { memcpy_P(p, APP_KEY, 16); }

const lmic_pinmap lmic_pins = {
  .nss = 10, .rxtx = LMIC_UNUSED_PIN,
#if USE_DRAGINO_SHIELD
  .rst = 9, .dio = {2, 6, LMIC_UNUSED_PIN},
#else
  .rst = A3, .dio = {A1, A2, LMIC_UNUSED_PIN},
#endif
  .rxtx_rx_active = 0, .rssi_cal = 0, .spi_freq = 1000000
};
constexpr uint32_t TX_INTERVAL_SEC = 120;
constexpr uint16_t MAX_UPLINKS = 12; // Patrz budzet radiowy w instrukcji.
constexpr uint8_t IO_ADDRESS = 0x20, LED_MASK = 1 << 6;
DHT dht(A0, DHT11);
osjob_t sendJob;
uint8_t ioOutputs = 0xff;
bool ledOn = false, hasCommand = false, joined = false, stopped = false;
uint32_t commandId = 0, startedMs = 0;
uint16_t sampleNumber = 0, sentCount = 0;

bool ioRead(uint8_t reg, uint8_t &value) {
  Wire.beginTransmission(IO_ADDRESS); Wire.write(reg);
  if (Wire.endTransmission() != 0) return false;
  if (Wire.requestFrom(IO_ADDRESS, uint8_t(1)) != 1) return false;
  value = Wire.read(); return true;
}
bool ioWrite(uint8_t reg, uint8_t value) {
  Wire.beginTransmission(IO_ADDRESS);
  Wire.write(reg); Wire.write(value);
  return Wire.endTransmission() == 0;
}
bool setLed(bool on) {
#if USE_DRAGINO_SHIELD
  uint8_t next = on ? (ioOutputs & ~LED_MASK) : (ioOutputs | LED_MASK);
  if (!ioWrite(0x01, next)) return false;
  ioOutputs = next;
#else
  digitalWrite(PIN_LED3, on ? LOW : HIGH);
#endif
  ledOn = on; return true;
}
void halt(const char *message) {
  Serial.println(message);
  while (true) delay(1000);
}
void initIo() {
#if USE_DRAGINO_SHIELD
  Wire.begin();
  uint8_t cfg;
  if (!ioRead(0x01, ioOutputs) || !ioRead(0x03, cfg))
    halt("Brak PCAL6408A 0x20; sprawdz shield i profil sprzetu");
  ioOutputs |= LED_MASK; // OFF przed zmiana kierunku.
  cfg = (cfg | 0x0f) & ~LED_MASK; // Przyciski wejscia, LED3 wyjscie.
  if (!ioWrite(0x01, ioOutputs) || !ioWrite(0x03, cfg)) halt("Blad I2C");
#else
  digitalWrite(PIN_LED3, HIGH); pinMode(PIN_LED3, OUTPUT);
  pinMode(PIN_BUTTON1, INPUT_PULLUP);
#endif
  if (!setLed(true)) halt("Blad LED");
  delay(300);
  if (!setLed(false)) halt("Blad LED");
}
void pollButton() {
  static uint32_t lastPoll = 0;
  static uint8_t count = 0;
  static bool candidate = false, stable = false;
  if (uint32_t(millis() - lastPoll) < 30 || (LMIC.opmode & OP_TXRXPEND)) return;
  lastPoll = millis();
  bool pressed;
#if USE_DRAGINO_SHIELD
  uint8_t inputs;
  if (!ioRead(0x00, inputs)) return;
  pressed = (inputs & 1) == 0;
#else
  pressed = digitalRead(PIN_BUTTON1) == LOW;
#endif
  if (pressed != candidate) { candidate = pressed; count = 1; }
  else if (count < 2) ++count;
  if (count == 2 && stable != candidate) {
    stable = candidate;
    if (stable) Serial.println("BUTTON1: nacisnieto, bez dodatkowego uplinku");
  }
}
void put16(uint8_t *p, uint16_t n) { p[0] = n >> 8; p[1] = n; }
void put32(uint8_t *p, uint32_t n) {
  p[0] = n >> 24; p[1] = n >> 16; p[2] = n >> 8; p[3] = n;
}
void sendMeasurement(osjob_t *) {
  if (stopped || !joined || sentCount >= MAX_UPLINKS) return;
  if (LMIC.opmode & OP_TXRXPEND) {
    os_setTimedCallback(&sendJob, os_getTime() + sec2osticks(1), sendMeasurement);
    return;
  }
  // DHT moze blokowac: odczyt przed zleceniem TX, poza oknami RX.
  float t = dht.readTemperature(), h = dht.readHumidity();
  bool ok = !isnan(t) && !isnan(h) && h >= 0 && h <= 100;
  uint8_t payload[12] = {1, 0};
  payload[1] = (ok ? 1 : 0) | (ledOn ? 2 : 0) | (hasCommand ? 4 : 0);
  put16(payload + 2, ok ? uint16_t(int16_t(lroundf(t * 10))) : 0);
  put16(payload + 4, ok ? uint16_t(lroundf(h * 10)) : 0);
  put32(payload + 6, commandId); put16(payload + 10, ++sampleNumber);
  LMIC_setTxData2(1, payload, sizeof(payload), 0);
  Serial.print("Uplink probka="); Serial.print(sampleNumber);
  Serial.print(" sensor_ok="); Serial.print(ok);
  if (ok) { Serial.print(" T="); Serial.print(t); Serial.print(" C"); }
  Serial.println();
}
void processDownlink() {
  if (LMIC.dataLen == 0) return;
  Serial.print("Downlink RSSI="); Serial.print(int(LMIC.rssi) - RSSI_OFF);
  Serial.print(" dBm, SNR="); Serial.print(float(LMIC.snr) / 4.0f);
  Serial.println(" dB");
  if (!(LMIC.txrxFlags & TXRX_PORT) || LMIC.dataBeg == 0 ||
      LMIC.frame[LMIC.dataBeg - 1] != 10 || LMIC.dataLen != 6) {
    Serial.println("Wymagany FPort 10 i 6 bajtow"); return;
  }
  const uint8_t *p = LMIC.frame + LMIC.dataBeg;
  uint32_t id = (uint32_t(p[2]) << 24) | (uint32_t(p[3]) << 16) |
               (uint32_t(p[4]) << 8) | uint32_t(p[5]);
  if (p[0] != 1 || p[1] > 1 || id == 0) {
    Serial.println("Niepoprawna komenda"); return;
  }
  if (hasCommand && id == commandId) {
    Serial.println("Duplikat ID: bez ponownego wykonania"); return;
  }
  if (!setLed(p[1] == 1)) { Serial.println("Blad LED/I2C: brak potwierdzenia"); return; }
  commandId = id; hasCommand = true;
  Serial.print("Wykonano command_id="); Serial.print(commandId);
  Serial.print(" LED="); Serial.println(ledOn ? 1 : 0);
}
void onEvent(ev_t ev) {
  switch (ev) {
    case EV_JOINING: Serial.println("OTAA: dolaczanie"); break;
    case EV_JOINED:
      joined = true; LMIC_setLinkCheckMode(0);
      Serial.println("OTAA: dolaczono");
      os_setTimedCallback(&sendJob, os_getTime() + sec2osticks(2), sendMeasurement);
      break;
    case EV_JOIN_FAILED: Serial.println("OTAA: nieudana proba"); break;
    case EV_TXCOMPLETE:
      ++sentCount; processDownlink();
      Serial.print("TX/RX zakonczone, uplinki="); Serial.println(sentCount);
      if (sentCount < MAX_UPLINKS)
        os_setTimedCallback(&sendJob, os_getTime() + sec2osticks(TX_INTERVAL_SEC), sendMeasurement);
      else Serial.println("Koniec serii; brak kolejnych okien Class A");
      break;
    default: break;
  }
}
void setup() {
  Serial.begin(115200); delay(1000);
  uint8_t eui[8], key[16], anyEui = 0, anyKey = 0;
  os_getDevEui(eui); os_getDevKey(key);
  for (uint8_t b : eui) anyEui |= b;
  for (uint8_t b : key) anyKey |= b;
  if (!anyEui || !anyKey) halt("Uzupelnij DEV_EUI i APP_KEY");
  initIo(); dht.begin(); os_init(); LMIC_reset();
  LMIC_setAdrMode(1); LMIC_setClockError(MAX_CLOCK_ERROR / 100);
  LMIC_setDrTxpow(DR_SF7, 14);
  startedMs = millis(); LMIC_startJoining();
}
void loop() {
  if (!stopped && !joined && uint32_t(millis() - startedMs) > 300000) {
    LMIC_shutdown(); stopped = true;
    Serial.println("OTAA: limit 5 min; popraw konfiguracje przed ponowieniem");
  }
  if (!stopped) { os_runloop_once(); pollButton(); }
}
```

Skompiluj i wgraj jak test DHT11, podając katalog `lora_ttn`. Komunikat LMIC `Board not supported -- use an explicit pinmap` jest informacyjny: szkic dostarcza własny `lmic_pins`. Nie dodawaj długiego `delay()` do `loop()`: LMIC musi terminowo obsługiwać radio. Kod potwierdza ustawienie wyjścia i poprawny zapis I²C, nie mierzy fizycznie świecenia diody.

Po restarcie program ponownie wykonuje OTAA; numer próbki i zapamiętana komenda zaczynają się od początku. Przykład nie zapisuje trwale sesji/DevNonce. Do instalacji z częstymi restartami trzeba dodać trwałość stanu; wyłączanie kontroli liczników w TTN nie jest rozwiązaniem.

## 8\. Uplink i budżet radiowy

W terminalu oczekuj `OTAA: dolaczono`, pomiaru i `TX/RX zakonczone`. W **Live data** TTN sprawdź FPort, payload, dekoder, licznik ramek, data rate/SF i metadane bramki. Samo zakończenie TX/RX w urządzeniu nie dowodzi odbioru uplinku przez TTN.

Publiczny TTN Sandbox ogranicza uplink do **30 s airtime oraz downlink do 10 wiadomości na urządzenie w 24 h**. Osobno obowiązują ograniczenia radiowe EU868. [Fair Use Policy i duty cycle](https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/).

Szkic nadaje najwyżej 12 uplinków w serii, zwykle co najmniej 120 s po poprzednim cyklu. Dla payloadu 12 B bez dodatkowych MAC commands, BW125/CR4/5, airtime wynosi około 1,483 s przy SF12 i 61,7 ms przy SF7. Dwanaście ramek SF12 zajmuje około 17,8 s. Trzeba doliczyć dołączanie, dodatkowe ramki i inne próby danego dnia. [Kalkulator airtime](https://avbentem.github.io/airtime-calculator/ttn/eu868/12).

Licznik serii nie jest trwałym licznikiem dobowym. **Restart nie odnawia limitu TTN.** Zapisuj sumę prób w zespole i przed kolejną serią uzgodnij pozostały budżet. Więcej próbek do ćwiczeń PC można uzyskać z zapisanych wiadomości bez transmisji radiowej. ADR pozostaje włączone; nie wymuszaj stale SF12 ani nie oczekuj pełnej adaptacji po jednym pakiecie. Po pięciu minutach bez sesji kod zatrzymuje dołączanie do czasu naprawy konfiguracji.

## 9\. Downlink z konsoli

1. Wyczyść stare komendy w kolejce własnego urządzenia. W ćwiczeniu jeden zespół zarządza całą tą kolejką.  
2. W czasie trwania serii uplinków wybierz **Messaging → Schedule downlink**.  
3. Wybierz **Replace queue**, FPort **10**, **unconfirmed**, format **HEX/Bytes**.  
4. Wyślij `01 01 00 00 00 01`: włącz LED, ID=1.  
5. Zaczekaj na uplink i okna RX. Sprawdź LED3 i log RSSI/SNR downlinku.  
6. W następnym uplinku sprawdź `led=1`, `has_command=1`, `command_id=1`.  
7. Do wyłączenia użyj `01 00 00 00 00 02`, z nowym ID.

Pozostaw przynajmniej dwa uplinki serii na odbiór i potwierdzenie. Po ostatnim uplinku urządzenie nie otwiera kolejnych okien RX. Komenda może nadal oczekiwać w TTN; po ćwiczeniu wyczyść kolejkę. Także przed uruchomieniem API w kolejnym laboratorium zacznij od pustej kolejki. [Operacje kolejki](https://www.thethingsindustries.com/docs/hardware/devices/configuring-devices/downlink-queue-ops/).

## 10\. RSSI i SNR

**RSSI uplinku** mierzy bramka: w TTN sprawdź `uplink_message.rx_metadata[].rssi` w dBm i `snr` w dB. Przy kilku odbiorach podaj identyfikator bramki. **RSSI downlinku** mierzy radio urządzenia i pokazuje terminal. To różne kierunki i odbiorniki.

W MCCI LMIC 4.1.1 wartość `LMIC.rssi` ma przesunięcie `RSSI_OFF=64`, a `LMIC.snr` jest pomnożone przez 4\. Szkic przelicza obie wartości i drukuje je po odebraniu payloadu downlinku. RSSI nie mierzy się po samym nadaniu. [Kod sterownika](https://github.com/mcci-catena/arduino-lmic/blob/v4.1.1/src/lmic/radio.c), [stałe](https://github.com/mcci-catena/arduino-lmic/blob/v4.1.1/src/lmic/lorabase.h).

## 11\. Diagnostyka

| Objaw | Co sprawdzić |
| :---- | :---- |
| Błąd inicjalizacji radia / assert LMIC | 3,3 V, SX1276, SPI, CS, RESET, zworki i numerację pinów |
| TX nie kończy się | DIO0 i DIO1, J\_DIO1, brak blokad w `loop()` |
| TTN widzi join, urządzenie nie dołącza | Kolejność EUI/klucza, wersję i plan, downlink bramki, DIO i RX |
| Brak join request w TTN | Antenę, pasmo, bramkę, zasięg; osobny test radia |
| Brak ekspandera 0x20 | `USE_DRAGINO_SHIELD`, osadzenie shielda, SDA/SCL, rewizję DK |
| LED nie reaguje | LED3 na DK, nie LED na shieldzie; PCAL6408A i `SHIELD_DETECT` |
| Przycisk nie reaguje podczas TX/RX | Odczyt celowo wstrzymany; przy shieldzie przycisk jest przez I²C |
| Komenda oczekuje | Potrzebny nowy uplink; seria mogła się skończyć; FPort 10 i kolejka |
| Powtórzone ID nie zmienia LED | Ochrona przed duplikatem; nowa operacja wymaga nowego ID |
| `sensor_ok=0` | DHT11 DATA, masa, zasilanie, podciąganie; to nie pomiar 0°C |
| Brak zdekodowanych pól | Formatter, FPort 1, 12 bajtów, wersja; błędy dekodera |
| Problem OTAA po restartach | DevNonce i zdarzenia TTN; ogranicz restarty, dodaj trwałość stanu w docelowym firmware |

## 12\. Zaliczenie i pytania

Oddaj profil sprzętu, wersje narzędzi, trzy pomiary, RSSI/SNR z ID bramki, log downlinku i uplink potwierdzający komendę. Podaj czas od zakolejkowania do wykonania. Usuń sekrety ze zrzutów i kodu oddawanego do oceny.

1. Jakie zadania realizują LoRa, LoRaWAN, bramka i TTN?  
2. Dlaczego szkic z `LoRa.h` nie wykonuje OTAA?  
3. Czym różnią się Application ID, JoinEUI, DevEUI i AppKey?  
4. Dlaczego kolejność bajtów EUI i payloadu trzeba rozpatrywać osobno?  
5. Kiedy Class A odbiera downlink i od czego zależy opóźnienie?  
6. Dlaczego zdarzenie „sent” i ACK nie potwierdzają wykonania komendy?  
7. Kto mierzy RSSI w obu kierunkach? Co oznaczają dBm i dB?  
8. Jak SF i długość ramki wpływają na airtime?  
9. Jak shield zmienia obsługę przycisków i LED na PCA10040?  
10. Jak rozpoznać błąd czujnika, duplikat komendy i restart?

Połączenia opracowano z dołączonych schematów. Przed zajęciami prowadzący sprawdza fizyczne stanowisko; kompilacja nie potwierdza działania radia, czujnika ani TTN. Zakres weryfikacji programowej opisano na końcu drugiego dokumentu.