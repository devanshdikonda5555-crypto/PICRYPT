# PICRYPT – Secure Image Steganography

PICRYPT is a Python desktop application for encrypting a secret message and concealing its encrypted payload in a carrier file. The Kivy interface supports PNG, JPEG, PDF, and MP4 carriers on desktop. The repository also contains a service API for authenticated encryption of arbitrary binary files.

The project separates the graphical interface, cryptographic operations, carrier-specific steganography, and service orchestration. Windows desktop use with Python 3.11 (64-bit) is the currently verified configuration.

## Problem statement

Encryption protects message contents but does not hide that a protected message exists. Steganography can conceal data within an ordinary-looking carrier, but hiding data alone does not protect its contents if discovered. PICRYPT combines both ideas so a user can encrypt a message before embedding it in a carrier.

## Proposed solution

For GUI message encryption, PICRYPT derives an AES-256 key from the supplied password and a random salt, encrypts the message, serializes the payload, and passes it to the selected carrier service. The corresponding decrypt action extracts and parses the payload before decrypting it.

The separate binary-file service uses an authenticated AES-GCM container and scrypt key derivation. It is available through Python service functions; it is not currently a workflow in the Kivy screens.

## Key features

- Kivy Home, Encrypt, and Decrypt screens.
- Message encryption and extraction for PNG, JPEG, PDF, and MP4 carriers on desktop.
- RGB least-significant-bit embedding for PNG images.
- Coefficient-domain embedding for JPEG, content-stream embedding for PDF, and frame-domain DCT/QIM embedding for MP4.
- Message payload serialization, capacity checks, input validation, and output-file handling.
- Decrypted messages can be displayed and copied from the GUI.
- Separate binary-file encryption services that preserve the original filename inside an authenticated `.picrypt` container.
- Android-specific document selection and export code, with PNG and PDF exposed by the Android format selector.
- Automated unit, integration, service, and GUI-dispatch tests.

## Technology stack

- Python 3.11 (64-bit; verified in the current environment)
- Kivy for the desktop GUI
- PyCryptodome for AES and scrypt
- Pillow for image handling
- `jpeglib` for JPEG coefficient access
- NumPy and PyAV for MP4 frame processing
- `pypdf` for PDF handling
- PyMuPDF for PDF test rendering
- pytest for automated tests
- Buildozer configuration and a separate Android requirements file for packaging preparation

## Project architecture

```text
Kivy screens (ui/)
        |
Format selection and dispatch (ui/format_support.py)
        |
Carrier services (picrypt/)
        |
Crypto and payload handling (crypto/, utils/)
        |
Carrier embedding/extraction (steganography/)
```

The message workflow uses `crypto/aes_crypto.py` and the versioned payload helpers in `utils/`. The carrier backend embeds or extracts that payload. The separate `crypto/file_crypto.py` and `picrypt/file_service.py` modules implement binary-file encryption and decryption.

### Folder structure

```text
PICRYPT/
├── assets/
│   └── .gitkeep
├── crypto/
│   ├── aes_crypto.py
│   └── file_crypto.py
├── picrypt/
│   ├── __init__.py
│   ├── file_service.py
│   ├── jpeg_service.py
│   ├── mp4_service.py
│   ├── pdf_service.py
│   └── service.py
├── steganography/
│   ├── __init__.py
│   ├── jpeg.py
│   ├── lsb.py
│   ├── mp4.py
│   └── pdf.py
├── tests/
│   ├── __init__.py
│   ├── test_crypto.py
│   ├── test_file_service.py
│   ├── test_gui_integration.py
│   ├── test_integration.py
│   ├── test_jpeg_service.py
│   ├── test_lsb.py
│   ├── test_mp4_service.py
│   ├── test_pdf_service.py
│   └── test_service.py
├── ui/
│   ├── __init__.py
│   ├── android_storage.py
│   ├── decrypt_screen.py
│   ├── dialogs.py
│   ├── encrypt_screen.py
│   ├── format_support.py
│   ├── main_screen.py
│   └── theme.py
├── utils/
│   ├── __init__.py
│   ├── constants.py
│   ├── payload.py
│   └── validation.py
├── .gitignore
├── buildozer.spec
├── keyboard_test.py
├── main.py
├── requirements-android.txt
├── requirements.txt
└── README.md
```

## System requirements

- Windows desktop for the currently verified setup
- Python 3.11, 64-bit
- Git
- pip (included with the standard Python installation)

The desktop dependencies are listed in `requirements.txt`. Android packaging uses the separate `requirements-android.txt`; the Android configuration is not a verified APK release.

## Installation and environment setup

### 1. Clone the repository

After the public repository has been created under the owner's GitHub account, clone it in PowerShell and move into the project directory:

```powershell
git clone https://github.com/devanshdikonda5555-crypto/PICRYPT.git
cd PICRYPT
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script activation, activation is optional. Run each Python command through the environment executable instead:

```powershell
.\.venv\Scripts\python.exe -m pip --version
```

### 4. Upgrade pip

With the environment activated:

```powershell
python -m pip install --upgrade pip
```

Without activation:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

### 5. Install dependencies

With the environment activated:

```powershell
python -m pip install -r requirements.txt
```

Without activation:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 6. Verify dependencies

```powershell
python -m pip check
```

When using the direct-executable alternative, run `.\.venv\Scripts\python.exe -m pip check`.

## Launch the application

From the project root, with the virtual environment activated:

```powershell
python main.py
```

Or launch directly without activating the environment:

```powershell
.\.venv\Scripts\python.exe main.py
```

`main.py` starts the Kivy application on its Home screen. Close the application window to exit.

## Application usage

### Encrypt a message

1. Choose **Encrypt Message** on the Home screen.
2. Select a carrier format and choose a source file.
3. Enter the message and a password.
4. Choose **Encrypt**. The resulting carrier can be previewed where applicable and saved with the **Download / Save** action.

### Decrypt a message

1. Choose **Decrypt Message**.
2. Select the carrier format and the PICRYPT output file.
3. Enter the password and choose **Decrypt**.
4. The recovered message appears in the result area and can be copied.

On desktop, the format selector supports PNG, JPEG, PDF, and MP4. On Android, the configured UI offers PNG and PDF only. The standalone binary-file service can be called from Python:

```python
from picrypt.file_service import decrypt_file, encrypt_file

encrypted_path = encrypt_file("document.pdf", password="your password")
restored_path = decrypt_file(encrypted_path, password="your password")
```

## Testing and verification

Run the test suite from the repository root with the project environment active:

```powershell
python -m pytest -q
```

The same test command without environment activation is:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

The current project environment was verified with Python 3.11.0 (64-bit). `pip check` reported no broken requirements, and the complete suite passed: **108 passed**. The Kivy application also reached its main event loop when launched with `python main.py`.

## Current limitations

- The GUI message-encryption path uses AES-256-CBC with a key derived as `SHA-256(password_bytes + salt)`. This is not a deliberately slow password KDF, and CBC does not authenticate the encrypted message. Do not treat this message workflow as providing cryptographic integrity or as a substitute for a reviewed secure-messaging system.
- The binary-file service is separate from the GUI. It uses AES-GCM with scrypt and authenticates its container; its security properties should not be confused with the GUI message workflow.
- PNG LSB data can be lost when an image is recompressed or transformed. PDF content streams may be changed by editors or optimizers. MP4 embedding is limited to 4 KiB and is designed around the project’s own encode pipeline; arbitrary transcoding, resizing, cropping, and codec changes are unsupported. PDF payloads are limited to 64 KiB.
- The Android files are packaging and UI preparation, not evidence of a built or verified Android package. Windows executable packaging is also not included.
- Only the Windows Python 3.11 (64-bit) environment described above has been verified for this release.
- `requirements.txt` does not pin package versions, so a future install may resolve newer dependency versions than the environment used for this verification.
- No software license file is included. A public GitHub repository does not, by itself, grant permission to reuse or redistribute the project.

## Future enhancements

- Migrate GUI message encryption to authenticated encryption and a dedicated password-based KDF, with a versioned payload migration plan.
- Build and validate Android and Windows packages on their target platforms.
- Add carrier robustness and compatibility tests for media that has passed through external editors or encoders.
- Pin a tested dependency set or add a lockfile for more repeatable installations.
- Integrate the binary-file service into a user-facing workflow if that is desired.
- Select and add a software license only with the project owner's approval.

## Author

Developed and maintained by **[Devansh Dikonda](https://github.com/devanshdikonda5555-crypto)**.

**Repository:** [devanshdikonda5555-crypto/PICRYPT](https://github.com/devanshdikonda5555-crypto/PICRYPT)

Copyright © 2026 Devansh Dikonda. Sanskar Rewale authorized use of his laptop and GitHub account during development; existing commits retain their original Git attribution.