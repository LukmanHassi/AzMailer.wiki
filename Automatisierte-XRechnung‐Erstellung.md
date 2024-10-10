Möchtest du den Text ins Deutsche übersetzen, um die Anleitung für deutschsprachige Benutzer anzupassen? Falls ja, hier ist der Text auf Deutsch:

---

### AzMailer für die automatisierte XRechnung-Erstellung

AzMailer ist ein Tool, das entwickelt wurde, um Dokumentenprozesse zu automatisieren, einschließlich der Erstellung von XRechnungen (XRechnung, ZUGFeRD) mithilfe vordefinierter Workflows oder benutzerdefinierter Befehlszeilenanweisungen. Hier ist eine umfassende Anleitung, wie man AzMailer zur Erstellung von XRechnung-Dokumenten verwendet:

#### Überblick über AzMailer

AzMailer vereinfacht die Dokumentenautomatisierung durch:
- **Befehlszeilensteuerung**: Führe Aufgaben nahtlos ohne manuelle Eingriffe aus.
- **Flexible Workflows**: Passen Sie Prozesse an spezifische Bedürfnisse an, um die betriebliche Effizienz zu steigern.

#### Automatisierte XRechnung-Erstellung

Um die Erstellung von XRechnungen mit AzMailer zu automatisieren, befolgen Sie diese Schritte:

1. **Einrichtung und Konfiguration**:
   - Stellen Sie sicher, dass AzMailer auf Ihrem System installiert und konfiguriert ist.
   - Definieren Sie Parameter wie Dateipfade, Validierungsbedingungen und Rechnungsformate.

2. **Dateivorbereitung**:
   - Bereiten Sie Quelldokumente (z. B. PDFs, TXT-Dateien) vor, die Rechnungsdaten enthalten.
   - Optional: Erstellen oder validieren Sie vorhandene XML-Dateien, die als XRechnung-Vorlagen dienen.

3. **Ausführung des Prozesses**:
   - Verwenden Sie Befehlszeilenanweisungen oder vordefinierte Profile, um den Erstellungsprozess automatisch zu starten.
   - AzMailer liest die Eingabedateien, extrahiert die erforderlichen Daten und erstellt XRechnung-Dokumente im XML-Format.

#### Beispiele

##### XRechnung aus PDF erstellen

```
**[
   {"XBuy": {"Preview": "0","Validif": "0","Format": "0",
         "Receipt": {"BT1": "00001","BT2": "20240925","BT3": "380","BT5": "EUR","BT9": "20240926","BT10": "04011000-1234512345",
            "BG4": {"BT27": "TestSeller GmbH","BT30": "HRB 987654 B","BT31": "DE123456789","BT34": "contact@testseller.de",
               "BG5": {"BT35": "Musterstraße 1","BT37": "Berlin","BT38": "10115","BT40": "DE"},
               "BG6": {"BT41": "Max Mustermann","BT42": "+493012345679","BT43": "max.mustermann@testseller.de"}},
            "BG7": {"BT44": "TestBuyer AG","BT49": "info@testbuyer.de",
               "BG8": {"BT50": "Beispielweg 10","BT52": "Munich","BT53": "80331","BT55": "DE"}},
            "BG13": {
              "BG15": {"BT75": "Beispielweg 10","BT77": "Munich","BT78": "80331","BT80": "DE"}},
            "BG16": {"BT81": "58",
               "BG17": [{"BT84": "DE75512108001245126199","BT85": "TestBuyer AG","BT86": "BicXXX"}]},
            "BG23": [{"BT118": "S","BT119": "19","BT120": ""}],
            "BG25": [{"BT126": "1","BT129": "1","BT130": "XPP",
            "BG29": {"BT148": "100,00"},
                  "BG30": {"BT151": "S","BT152": "19"},
                  "BG31": {"BT153": "Monitor","BT154": "Dell Monitor 27 Zoll"}}]}}}
]**
```

##### Validierung einer vorhandenen XRechnung-XML

```
**[
{"XBuy": {"Preview": "0","Validif": "0","Format": "0", "Source":"C:\\Users\\User\\Dokumente\\Xrechnung.xml"}},
]**
```

### Hinweis:

Jede Sammlung von Informationen muss immer in eckigen Klammern `[]` eingeschlossen sein. Zum Beispiel muss jede Zeile oder Produktposition (wie `BG-25` in einer Rechnung) in einem eigenen Satz von eckigen Klammern platziert werden. Dies stellt sicher, dass die Daten korrekt strukturiert sind, wenn sie von AzMailer verarbeitet werden. Ohne diese korrekte Strukturierung könnte die Rechnung nicht korrekt verarbeitet werden, was zu Fehlern oder unvollständigen Daten in der XRechnung führen könnte.

---

AzMailer vereinfacht den Prozess der XRechnung-Erstellung durch die Automatisierung der Extraktion, Validierung und Formatierung von Rechnungsdaten in konforme XML-Formate. Durch die Nutzung der Funktionen von AzMailer können Unternehmen eine höhere Effizienz und Genauigkeit in ihren Dokumentenmanagement-Workflows erzielen. Weitere Informationen finden Sie in der Dokumentation von AzMailer oder kontaktieren Sie den Support für individuelle Unterstützung.

---
### alle gültigen Parameter:
    "XBuy": {
      "ID": "",
      "Active": "",
      "Profile": "",
      "Target": "",
      "Preview": "",
      "Source": "",
      "Validif": "",
      "Format": "",
      "Receipt": {
        "BT1": "",
        "BT2": "",
        "BT3": "",
        "BT5": "",
        "BT6": "",
        "BT7": "",
        "BT8": "",
        "BT9": "",
        "BT10": "",
        "BT11": "",
        "BT12": "",
        "BT13": "",
        "BT14": "",
        "BT15": "",
        "BT16": "",
        "BT17": "",
        "BT18": "",
        "BT19": "",
        "BT20": "",
        "BG1": [
          {
            "BT21": "",
            "BT22": ""
          },
          {
            "BT21": "",
            "BT22": ""
          }
        ],
        "BG2": {
          "BT23": "",
          "BT24": ""
        },
        "BG3": [
          {
            "BT25": "",
            "BT26": ""
          }
        ],
        "BG4": {
          "BT27": "",
          "BT28": "",
          "BT29": [],
          "BT30": "",
          "BT31": "",
          "BT32": "",
          "BT33": "",
          "BT34": "",
          "BG5": {
            "BT35": "",
            "BT36": "",
            "BT162": "",
            "BT37": "",
            "BT38": "",
            "BT39": "",
            "BT40": ""
          },
          "BG6": {
            "BT41": "",
            "BT42": "",
            "BT43": ""
          }
        },
        "BG7": {
          "BT44": "",
          "BT45": "",
          "BT46": "",
          "BT47": "",
          "BT48": "",
          "BT49": "",
          "BG8": {
            "BT50": "",
            "BT51": "",
            "BT163": "",
            "BT52": "",
            "BT53": "",
            "BT54": "",
            "BT55": ""
          },
          "BG9": {
            "BT56": "",
            "BT57": "",
            "BT58": ""
          }
        },
        "BG10": {
          "BT59": "",
          "BT60": "",
          "BT61": ""
        },
        "BG11": {
          "BT62": "",
          "BT63": "",
          "BG12": {
            "BT64": "",
            "BT65": "",
            "BT164": "",
            "BT66": "",
            "BT67": "",
            "BT68": "",
            "BT69": ""
          }
        },
        "BG13": {
          "BT70": "",
          "BT71": "",
          "BT72": "",
          "BG14": {
            "BT73": "",
            "BT74": ""
          },
          "BG15": {
            "BT75": "",
            "BT76": "",
            "BT165": "",
            "BT77": "",
            "BT78": "",
            "BT79": "",
            "BT80": ""
          }
        },
        "BG16": {
          "BT81": "",
          "BT82": "",
          "BT83": "",
          "BG17": [
            {
              "BT84": "",
              "BT85": "",
              "BT86": ""
            }
          ],
          "BG18": {
            "BT87": "",
            "BT88": ""
          },
          "BG19": {
            "BT89": "",
            "BT90": "",
            "BT91": ""
          }
        },
        "BG20": [
          {
            "BT92": "",
            "BT93": "",
            "BT94": "",
            "BT95": "",
            "BT96": "",
            "BT97": "",
            "BT98": ""
          }
        ],
        "BG21": [
          {
            "BT99": "",
            "BT100": "",
            "BT101": "",
            "BT102": "",
            "BT103": "",
            "BT104": "",
            "BT105": ""
          }
        ],
        "BG22": {
          "BT106": "",
          "BT107": "",
          "BT108": "",
          "BT109": "",
          "BT110": "",
          "BT111": "",
          "BT112": "",
          "BT113": "",
          "BT114": "",
          "BT115": ""
        },
        "BG23": [
          {
            "BT116": "",
            "BT117": "",
            "BT118": "",
            "BT119": "",
            "BT120": "",
            "BT121": ""
          }
        ],
        "BG24": [
          {
            "BT122": "",
            "BT123": "",
            "BT124": "",
            "BT125": ""
          }
        ],
        "BG25": [
          {
            "BT126": "",
            "BT127": "",
            "BT128": "",
            "BT129": "",
            "BT130": "",
            "BT131": "",
            "BT132": "",
            "BT133": "",
            "BG26": {
              "BT134": "",
              "BT135": ""
            },
            "BG27": [
              {
                "BT136": "",
                "BT137": "",
                "BT138": "",
                "BT139": "",
                "BT140": ""
              }
            ],
            "BG28": [
              {
                "BT141": "",
                "BT142": "",
                "BT143": "",
                "BT144": "",
                "BT145": ""
              }
            ],
            "BG29": {
              "BT146": "",
              "BT147": "",
              "BT148": "",
              "BT149": "",
              "BT150": ""
            },
            "BG30": {
              "BT151": "",
              "BT152": ""
            },
            "BG31": {
              "BT153": "",
              "BT154": "",
              "BT155": "",
              "BT156": "",
              "BT157": "",
              "BT158": [],
              "BT159": "",
              "BG32": [
                {
                  "BT160": "",
                  "BT161": ""
                },
                {
                  "BT160": "",
                  "BT161": ""
                }
              ]
            }
          }
        ]
      },
      "Note": "",
      "LastModifiedUser": "",
      "LastModifiedTime": "",
      "CreationUser": "",
      "CreationTime": ""
    }
  }