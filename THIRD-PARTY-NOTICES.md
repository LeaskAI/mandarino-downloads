# Componenti e riconoscimenti / Components and acknowledgements

Mandarino è creato da **Girolamo Gabriele Ingrassia**.
https://www.linkedin.com/in/girolamo-gabriele-ingrassia/

Le parti originali della versione 2.1.1-preview hanno condizioni di uso
gratuito con diritti riservati: vedere LICENSE. Non si applicano alle opere
di terzi e non revocano diritti già concessi sulle versioni precedenti.
Original contributions in 2.1.1-preview are free to use with reserved rights:
see LICENSE. Third-party licenses and previously granted rights are unaffected.

- **Codice ereditato / Inherited code:** Tangerine for Windows, MIT,
  Copyright (c) 2026 Tangerine for Windows contributors.
  Testo completo / Full notice: licenses/Tangerine-Windows-MIT.txt.
  https://github.com/CristianO2601/tangerine-windows
- **Python 3.12:** PSF, runtime/LICENSE.txt. https://www.python.org/
- **Modello OCR latino / Latin OCR model:** PP-OCRv3 di PaddleOCR tramite
  RapidOCR, Apache-2.0; attribuzione, registro, dizionario e licenza in
  `licenses/ocr-latin/`. Utilizzato localmente per integrare spazi riconosciuti.
- **Qt / PySide6 / Shiboken 6.11.2:** Qt © The Qt Company Ltd. and other
  contributors; licenze secondo modulo / module-specific licenses.
  LGPL e GPL in licenses/; avvisi originali nel runtime.
  Non tutti i moduli Addons sono LGPL / not all Addons modules are LGPL.
  https://doc.qt.io/qt-6.11/licensing.html
- **LibreOffice 26.2.6.3:** tools/libreoffice/license.txt e altri avvisi
  inclusi / additional bundled notices. https://www.libreoffice.org/licenses/
- **FFmpeg / ffprobe 9.0.2 essentials di Gyan:** processi separati /
  separate processes, GPLv3; tools/ffmpeg-LICENSE e tools/ffmpeg-README.txt.
  https://www.gyan.dev/ffmpeg/builds/
  Sorgenti e materiali / Source and build materials: licenses/SOURCES.md.
  Il fornitore dichiara che OpenSSL e libsodium non sono collegati in questa
  build / The supplier states that OpenSSL and libsodium are not linked
  into this build. Vedere / See licenses/ffmpeg/README.md.
- **UnRAR:** copyright Alexander Roshal; tools/UnRAR-Licenza.txt.
  Solo estrattore / extractor only; WinRAR e un encoder RAR non sono inclusi.
  https://www.rarlab.com/rar_add.htm
- **HEIC:** libheif 1.23.6 e libde265 1.1.3, LGPLv3; Kvazaar 2.3.2,
  BSD-3-Clause. DLL separatamente sostituibili, sorgenti completi, licenze e
  ricette di compilazione in components/heif/. CFFI collega l'adattatore
  originale di Mandarino all'API C. / Separately replaceable DLLs, complete
  sources, licenses and build recipes in components/heif/. CFFI connects
  Mandarino's original adapter to the public C API.
- **pillow-heif 1.8.1 / x265:** conservati nella sola copia di sviluppo,
  non più importati dall'app ed esclusi dai nuovi ZIP utenti. La vecchia
  wheel dichiara GPLv2; non confonderla con il nuovo componente LGPL/BSD.
  Retained only in the development copy; no longer imported by the app and
  excluded from new user ZIPs. The old wheel declares GPLv2 and is separate
  from the replacement LGPL/BSD component.
- **EbookLib 0.20:** AGPL, conservato soltanto nel runtime di sviluppo;
  non più usato dall'app ed escluso dalla ricetta dei nuovi ZIP utenti.
  Retained in the development runtime; no longer used by the application
  and excluded from new user ZIPs.
- **Altri componenti / Other components:** Pillow, pypdf, PDFium/pypdfium2,
  OpenCV, RapidOCR, ONNX Runtime, python-docx, openpyxl, python-pptx,
  reportlab, pdfplumber, odfpy, Shapely/GEOS e dipendenze annidate.
  Conservare tutti i LICENSE, COPYING, notices e directory *.dist-info/licenses
  originali in runtime/Lib/site-packages e nelle altre directory incluse.
  Ulteriori configurazioni/provenienza: licenses/native-dependencies/.
  Copyright e licenze dei codec AVIF, delle dipendenze Rust/OpenSSL, Eigen
  e Clipper sono in licenses/component-notices/PROVENANCE.json.
  This software is based in part on the work of the FreeType Team (FTL).
  I runtime Microsoft conservano le proprie condizioni in licenses/microsoft/.
- **Cobble 0.1.4:** autore / author Michael Williamson, BSD-2-Clause come
  dichiarato nella documentazione originale / as stated in upstream README.
  Il pacchetto originale non riporta un avviso copyright compilato; il testo
  generico e i metadati originali sono conservati in component-notices/cobble.

Il nome del progetto ereditato compare qui per conservarne attribuzione e
licenza; non indica un'affiliazione o l'autore delle parti originali Mandarino.
The inherited project name is retained for attribution and licensing; it does
not imply affiliation or authorship of Mandarino's original contributions.

## Stato della verifica / Verification status

Avvisi aggiuntivi e provenienza / Additional notices and provenance:
licenses/component-notices/PROVENANCE.json. Include testi ufficiali per
RapidOCR/PaddleOCR, FlatBuffers e odfpy (alternativa Apache-2.0), nonché i
moduli Qt già raccolti. I tre modelli OCR corrispondono byte per byte alla
wheel ufficiale RapidOCR 1.4.4. Il plugin video FFmpeg opzionale di OpenCV è
escluso dal nuovo pacchetto; OpenCV resta usato per immagini/QR/OCR.
Qt multimedia includes a separate LGPL-2.1-or-later FFmpeg 7.1.5 build;
it is distinct from Gyan's GPL FFmpeg 9.0.2 executables.

Il nuovo download pubblico non è ancora abilitato. L'uso diretto della wheel
GPL per HEIC è stato eliminato; restano gli adempimenti relativi ai materiali
sorgente di FFmpeg/Qt/LibreOffice e agli altri componenti nativi.
Questo elenco non certifica conformità dell'intero pacchetto.
Vedere licenses/SOURCES.md per versioni, punti aperti e sostituzione LGPL.

The new public download remains unavailable. Direct use of the GPL HEIC wheel
has been removed; source-material obligations for FFmpeg/Qt/LibreOffice and
other native components remain under review. This notice is not a compliance
certification of the whole package. See licenses/SOURCES.md for exact
versions, open issues and LGPL library replacement.

I percorsi licenses/, runtime/, tools/ e components/ si riferiscono al pacchetto Windows.
Paths under licenses/, runtime/, tools/ and components/ refer to the Windows package.
Source materials: COMPONENT-SOURCES.txt

Componenti e sorgenti / Components and sources
Mandarino 2.1.1-preview, Girolamo Gabriele Ingrassia

Qt / PySide6 / Shiboken 6.11.2
https://github.com/LeaskAI/mandarino-downloads/releases/download/v2.1.1-preview/Mandarino-2.1.1-preview-componenti-qt.zip

LibreOffice 26.2.6.3
https://github.com/LeaskAI/mandarino-downloads/releases/download/v2.1.1-preview/Mandarino-2.1.1-preview-componenti-libreoffice.zip

Python 3.12.16
https://github.com/LeaskAI/mandarino-downloads/releases/download/v2.1.1-preview/Mandarino-2.1.1-preview-componenti-python.zip

Native dependencies
https://github.com/LeaskAI/mandarino-downloads/releases/download/v2.1.1-preview/Mandarino-2.1.1-preview-componenti-nativi.zip

FFmpeg 9.0.2 essentials
https://github.com/LeaskAI/mandarino-downloads/releases/download/v2.1.1-preview/Mandarino-2.1.1-preview-componenti-ffmpeg.zip

HEIC: components/heif/ contiene sorgenti, licenze e ricette.
HEIC: components/heif/ contains sources, licenses and rebuild recipes.

Le licenze originali accompagnano i componenti. Gli archivi includono manifesti con hash SHA-256 e materiali dei fornitori. I record di verifica storici indicano il perimetro di ciascun controllo.
Original licenses accompany the components. Archives include SHA-256 manifests and supplier materials. Historical verification records describe the scope of each check.

Le librerie LGPL possono essere modificate e sostituite secondo le rispettive licenze. Vedere LICENSE e i testi in licenses/.
LGPL libraries can be modified and replaced under their respective licenses. See LICENSE and the texts in licenses/.
