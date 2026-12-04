# Macros

There are eight macros, **F1-F8**. Press the key or click the button in the macro bar. The first macro press also starts the transmission.
Open the **Macros** button to edit the labels and texts, and to set your name and QTH.

## Default macros
| Key | Label | Text |
|---|---|---|
| F1 | CQ | `CQ CQ CQ de %M %M %M pse k` |
| F2 | Answer | `%C %C de %M %M pse k` |
| F3 | QSO | `%C de %M tnx fer call. Name is %N, QTH %Q. Hw? %C de %M k` |
| F4 | 73 | `%C de %M tnx QSO, 73 73 e e` |
| F5 | QRZ? | `QRZ? de %M k` |
| F6 | AGN | `%C de %M pse agn agn k` |
| F7 | BTU | `%C de %M btu k` |
| F8 | Info | `Name %N, QTH %Q. Rig: ___, ant: ___, pwr: ___ W. %C de %M k` |

## Codes
| Code | Replaced by |
|---|---|
| `%M` | your callsign (Radio window) |
| `%C` | the other station's callsign (Call field of the log bar) |
| `%N` | your name (Macros window) |
| `%Q` | your QTH (Macros window) |
| `%O` | the other station's name (Name field, also filled by [Callsign Lookup](Callsign-Lookup)) |
| `%L` | the other station's QTH (QTH field) |
| `%%` | a percent sign |
| `\n` | new line |

If a needed value is empty, the program shows a message (for example "Enter the other callsign in the Call field") and does not transmit.

The macros are stored in the config file (`maclabel1=`, `mactext1=` ...).