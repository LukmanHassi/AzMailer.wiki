AzMailer is a versatile tool for automating document processes, including the creation of XRechnung (XInvoices). Here's a summary and step-by-step guide for working with AzMailer to generate XRechnung files:

### Overview of AzMailer
AzMailer automates document processing using workflows or command-line instructions, making it an efficient solution for businesses that need to streamline invoice creation. It supports various formats such as XRechnung, ZUGFeRD, and Factur-X, adhering to current standards for electronic invoicing.

Key features include:
- Automating workflows based on file placement in specified folders.
- Processing commands embedded in text (.txt) or PDF files to create invoices, ideal for integration with ERP systems.
- Using profiles to manage multiple users and specific tasks.

### Steps to Create an XRechnung with AzMailer

1. **Define Workflow or Command**: You can trigger AzMailer to process a file automatically using predefined profiles, command-line instructions, or text commands within a file (e.g., a .txt or .pdf file). This process is useful for automating invoice creation without manual input.

2. **Set up XBuy Action Parameters**: AzMailer’s XBuy action is specifically designed for XRechnung generation. The parameters for creating an XRechnung are detailed below.

   - **Active**: Set to 1 to activate the action.
   - **Profile**: Assign a unique name to the task or use a default profile.
   - **Target**: Specify the target user or profile.
   - **Preview**: Set to 0 for background processing, or 1 if you require a preview window.
   - **Source**: Provide the full file path to the document you want to process.
   - **Validif**: Choose validation conditions (0 = only process if no errors or warnings, 1 = process if warnings exist, 2 = process without validation).
   - **Format**: Choose the invoice format:
     - `0`: Create a CEFACT CII XML file.
     - `1`: Embed the XML in a PDF (PDF/A-3 format).
   - **Receipt**: This parameter contains all the details of the XRechnung (e.g., buyer information, seller information, invoice items). Fields in the receipt correspond to the standard XRechnung fields, such as:
     - **BT1**: Invoice number
     - **BT2**: Invoice date
     - **BT5**: Currency (e.g., EUR)
     - **BG4**: Seller information
     - **BG7**: Buyer information
     - **BG25**: Line item details (e.g., product descriptions, quantities, and prices).

3. **Create an XRechnung Script**: The invoice generation process can be automated by creating a script that defines all the required parameters. For example:

```
[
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
]
   ```

4. **Validate and Finalize**: Once the script is created, it can be executed through AzMailer. The tool will validate the invoice, generate the XML file, and either embed it into a PDF (PDF/A-3 format) or create a standalone XML file based on your chosen format.

### Tips for ERP Integration
AzMailer’s ability to handle commands in .txt or .pdf files is particularly useful for integration with ERP systems. By automating invoice creation based on predefined commands, ERP systems can generate XRechnung files efficiently, reducing manual effort and minimizing errors.








- **all valid parameters**: 

```  {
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
```  