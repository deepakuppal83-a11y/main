# BDO Nowshera - Android

Android copy of the BDO Nowshera Auto Accounting engine and dashboard (Python via Chaquopy, shown in a WebView).

## Build (GitHub)
1. Push this folder to a GitHub repository (branch `main`).
2. GitHub > Actions > "Build Android APK" builds `app-debug.apk`. Download the artifact `BDO-Nowshera-debug-apk`.
3. Install the APK on the phone (allow installs from this source).

## Data on the phone
- The app keeps its files in `Documents/BDO_Nowshera` on the phone's internal storage.
- Copy your workbook there once over USB: `BDO_Nowshera_Project.xlsx`. If it is missing, an empty workbook is created.
- Open the app and grant "All files access" when asked.
- Inbox, Processed, Challans, Returns and Reports folders are created there automatically.

## Known limits on Android
- Scanned PDFs (Receipt Madwar, Day Book) need Tesseract OCR, which is not on Android. Use text PDFs, or run those on Windows.
- Page images for GSTR-7 / Form 140 / challan PDFs need pypdfium2; if it is missing on the device the PDF is still stored, without images.

## Not yet verified
The project has not been compiled on a device. The first CI build will show whether the pinned Chaquopy packages install.
