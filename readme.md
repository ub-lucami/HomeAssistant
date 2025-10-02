# Home Assistant LUCAMI projekti
## Praktično vse že stoji, potrebne so nekatere izboljšave:

### Načrtovane dopolnitve za centralni HA
- Entia REST API --> websocket (nujno za realtime dvosmerno komunikacijo)
- Konfiguracije vseh entitet v Dnevni sobi
- Integracija NEO/E-Oskrba
- Namestitev zvočnika
### Integracija kovčka kot remote HA (custom integration)
Trenutni dostop do kovčka je z uporabo cloudflare zero-trust tunelske povezave
- Namestimo **Remote Home-Assistant** custom integration
- opcijsko se ekran v kovčku preusmeri na centralni HA (ki vedno deluje)
- vzpostavi se dashboard (zavihek) v glavnem HA za virtualno sobo=Entia v kovčku.

### Shranjevanje dogodkov HA
- Namesti se SQL ali INfluxDB na glavnem HA; konfigurira se retention
- Pripravi se skripte/API s filtra za download želenih dogodkov (grupa entitet, časovni okvir)
```mermaid
---
config:
  layout: elk
---
flowchart TD
 subgraph Mikrostoritve["Mikrostoritve"]
        LogDB["SQLite/ MQTT / InfluxDB"]
        Izvoz["Izvoz podatkov: CSV / API"]
        RecSys["Priporočilni sistem"]
        Agent["Konverzacijski agent"]
  end
 subgraph VM_na_fakulteti["HA VM"]
        HA_Core["Home Assistant"]
        Certifikat@{ label: "Port forwarding + Let's Encrypt" }
        RemoteHA["Remote Home Assistant integracija"]
        Mikrostoritve
  end
 subgraph Mobilna_konzola["Mobilna konzola"]
        Konzola["Web UI"]
        DvojnaKonfiguracija["Dvojna konfiguracija"]
  end
 subgraph Laboratorijska_soba["Dnevna soba"]
        Zvočnik["Zvočnik"]
        Cloud["Cloud"]
        EntiaLab["Entia senzorji in aktuatorji"]
        TV["Pametni TV"]
        STB["STB"]
  end
 subgraph s1["Oddaljeni HA"]
        EntiaMob["Entia senzorji + LED luči"]
        Krmilnik["Pametni krmilnik"]
        DigitalniDvojcek["3D prikazovalnik - digitalni dvojček"]
        LTE["LTE"]
        Cloudflare["Cloudflare"]
        WiFi["WiFi Access Point"]
        HA_Mob["Home Assistant - lokalni"]
  end
    HA_Core --- RemoteHA & Mikrostoritve & Certifikat & Cloud
    HA_Mob --- EntiaMob & Krmilnik & DigitalniDvojcek & Cloudflare
    DvojnaKonfiguracija --- Konzola
    RemoteHA --- LTE
    Cloudflare -.- DvojnaKonfiguracija
    LTE --- HA_Mob & WiFi
    Certifikat --- Konzola
    Cloud --- EntiaLab & TV & STB
    Agent --- Zvočnik
    LogDB --- Izvoz
    RecSys --- Agent
    Certifikat@{ shape: rect}
     LogDB:::Peach
     Izvoz:::Peach
     Agent:::Rose
     RemoteHA:::Peach
     Zvočnik:::Rose
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    linkStyle 0 stroke:#FF6D00,fill:none
    linkStyle 9 stroke:#FF6D00,fill:none
    linkStyle 17 stroke:#D50000
    linkStyle 18 stroke:#FF6D00,fill:none
