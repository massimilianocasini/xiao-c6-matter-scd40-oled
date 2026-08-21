# Roadmap

## Bug fix

- [x] **LED Router — pattern errato** (`thread_status_led_task`)
  Il codice produceva 1000ms ON + 250ms OFF, indistinguibile dall'End Device (solid ON).
  Corretto a 250ms ON + 750ms OFF come da documentazione.

- [x] **Dead code in `app_attribute_update_cb`**
  Il controllo `if (cluster_id == OnOff::Id && attribute_id == OnOff::Attributes::OnOff::Id)`
  appariva due volte di seguito. Unificato in un unico blocco.

## Miglioramenti

- [ ] **Debounce ingressi GPIO**
  Il `gpio_input_task` rileva il cambio di stato ma non ha debounce. Un contatto rimbalzante
  può generare più eventi Matter per una singola chiusura fisica. Aggiungere almeno
  2-3 letture stabili consecutive prima di notificare.

- [x] **OLED indipendente dal ciclo SCD40**
  L'aggiornamento del display è ora gestito da `display_rotation_task`, un task
  dedicato con cadenza propria (`CONFIG_DISPLAY_UPDATE_INTERVAL_MS`), separato
  da `scd40_sensor_task` (lettura ogni 5s). Inoltre, se il sensore smette di
  rispondere (letture I2C fallite consecutive oltre `SCD40_MAX_ERRORS_BEFORE_REINIT`),
  `scd40_available` viene rimessa a `false` e l'OLED mostra un messaggio
  lampeggiante "SCD40 ERR" al posto del valore rotante, invece di congelarsi
  sull'ultima lettura valida.

- [ ] **Backoff su recovery I2C fallita**
  Quando la reinizializzazione del bus I2C fallisce, il contatore errori viene comunque
  azzerato. Questo causa un nuovo tentativo ogni 3 letture invece di attendere più a lungo.
  Introdurre un backoff progressivo.

## Refactoring

- [ ] **Helper NVS generico**
  `nvs_save_altitude` e `nvs_save_temp_offset` hanno struttura identica.
  Estrarre un helper `nvs_save_value()` per ridurre la duplicazione.

## Funzionalità future

- [ ] **Configurare il server NTP locale da menuconfig**
  Attualmente l'indirizzo IPv6 del server NTP è un `#define` nel codice.
  Spostarlo in `Kconfig.projbuild` per renderlo configurabile da `menuconfig`
  senza modificare il sorgente.

- [ ] **Selezione antenna via Matter (runtime)**
  Attualmente la selezione antenna (interna/esterna) è un `#define` a compile-time.
  Esporre un endpoint Matter On/Off per cambiarlo a runtime e salvare la preferenza in NVS.

- [ ] **Visualizzazione commissioning QR sull'OLED**
  Il codice chiama già `oled_show_commissioning_info()` ma la funzione mostra solo
  il codice numerico. Valutare se aggiungere il QR code grafico (richiede font bitmap).
