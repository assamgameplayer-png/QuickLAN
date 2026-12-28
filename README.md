# QuickLAN – Fast, Direct & Reliable File Sharing Over Local Networks

**QuickLAN** is a cross-platform, peer-to-peer file transfer application that allows users to transfer files and folders directly between Windows PCs and Android devices over a local Wi-Fi network or mobile hotspot.

Designed with simplicity, reliability, and efficiency in mind, QuickLAN eliminates the need for internet connectivity, cloud storage, user accounts, or third-party file-sharing services. Devices communicate directly with each other over the local network, keeping the entire transfer process under the user's control.

What makes QuickLAN particularly interesting is its custom communication protocol, **LFT1**, independently implemented in Go and Kotlin to enable seamless communication between Windows and Android.

---

## ✨ Key Features

- **Direct Device-to-Device Transfer:** Transfer files directly between Windows and Android without uploading them to an external server.
- **No Internet Required:** Works over a shared Wi-Fi network or mobile hotspot, even without internet access.
- **Automatic Device Discovery:** Automatically discovers nearby QuickLAN devices using UDP broadcasting.
- **File and Folder Sharing:** Transfer individual files or entire directory structures while preserving folder organisation.
- **Resumable Transfers:** Automatically reconnects after interruptions and resumes transfers from the last verified checkpoint.
- **Data Integrity Verification:** Uses SHA-256 hashing to verify received data and detect corruption or mismatches.
- **Memory-Efficient Streaming:** Transfers large files in chunks instead of loading entire files into memory.
- **Optional PIN Protection:** Supports challenge-response authentication using HMAC-SHA256.
- **Transfer Acceptance Control:** Allows the receiving device to accept or decline incoming transfers.
- **Background Transfers on Android:** Uses an Android foreground service to keep transfers running when the screen is off.
- **Self-Contained Windows Application:** The PC application includes its interface and backend in a single executable.

---

## 🏗️ Architecture

QuickLAN consists of two independent applications communicating through a shared custom protocol.

| Component | Technology | Responsibility |
|---|---|---|
| Windows Application | Go 1.22 | Networking, file transfers, device discovery and application logic |
| Android Application | Kotlin 1.9 | Device discovery, file transfers and Android integration |
| Windows UI | HTML, CSS, JavaScript | Desktop control interface |
| Communication Protocol | LFT1 | Structured communication between devices |
| Transport | TCP and UDP | File transfers and device discovery |
| Integrity | SHA-256 | File verification |
| Authentication | HMAC-SHA256 | Optional PIN-based authentication |

The Windows application uses a lightweight local HTTP server and Microsoft Edge's application mode to provide a desktop-style interface. The Android application uses native Android APIs without requiring AndroidX.

## 🔄 How It Works

QuickLAN follows a direct peer-to-peer communication model.

1. **Device Discovery:** Both applications periodically broadcast UDP beacons containing their device information. Other QuickLAN devices on the same network listen for these announcements.
2. **Connection Establishment:** When a user selects a receiving device, the sender establishes a TCP connection with it.
3. **Protocol Handshake:** Both devices initiate communication using the LFT1 protocol, beginning with a protocol identifier and a challenge-response exchange.
4. **Transfer Request:** The sender transmits file metadata, including the file name, size and relevant folder information.
5. **Receiver Approval:** The receiving device presents an Accept / Decline prompt. Folder transfers require approval only for the first file.
6. **Data Transfer:** File contents are streamed through TCP in chunks of up to 1 MiB.
7. **Integrity Verification:** SHA-256 hashes are used to verify the received content.
8. **Completion:** Once verification succeeds, the temporary file is renamed to its original filename.

## ⚡ LFT1 – A Custom File Transfer Protocol

One of the central components of QuickLAN is **LFT1**, a custom binary communication protocol designed specifically for this project.

Rather than relying on an existing file-transfer protocol, LFT1 defines its own framing structure, control messages, transfer negotiation, integrity verification and recovery mechanism.

Each frame consists of:

- 1-byte message type
- 4-byte payload length
- Variable-length payload

Control information is exchanged through JSON payloads, while file contents are transmitted as raw binary data.

The protocol supports:

- Initial connection handshake
- Transfer offers and receiver approval
- Existing-transfer detection
- Partial-transfer verification
- Chunk-based streaming
- Final integrity verification
- Folder and batch transfer management
- Interrupted-transfer recovery

LFT1 is implemented independently in Go and Kotlin, allowing both platforms to communicate using the same protocol specification.

## 📦 Reliable Large File Transfers

QuickLAN is designed to handle large files without requiring memory proportional to the file size.

Instead of loading an entire file into memory, the application streams data using a maximum chunk size of 1 MiB.

For interrupted transfers, QuickLAN maintains temporary `.part` files and corresponding metadata files.

The receiver periodically saves verified progress to disk, using checkpoints at 32 MiB intervals. When a connection is interrupted, the sender reconnects and verifies the existing partial data before continuing.

This prevents unnecessary retransmission and helps protect against corrupted or incomplete files.

## 📁 Folder Transfer

QuickLAN supports transferring complete directory structures.

Folders are processed as batches of individual file transfers, with each file retaining its relative directory path.

Additional safeguards include:

- Path sanitisation and directory traversal prevention.
- A transfer journal to track completed files.
- Skipping files that have already been received during a resumed batch.
- Preservation of original modification times on Windows.

## 🔐 Security

Security is considered throughout the communication and file-handling process.

QuickLAN implements several safeguards:

- Private IP address validation.
- Receiver-controlled transfer acceptance.
- Optional PIN-based challenge-response authentication.
- HMAC-SHA256 for PIN authentication.
- SHA-256 for file integrity verification.
- Directory traversal prevention.
- Input sanitisation for filenames and device information.
- Random per-run authentication tokens for the local Windows control interface.
- Host-header validation to help protect against DNS rebinding attacks.

**Current security limitation:** File contents are not encrypted during transmission. SHA-256 provides integrity verification, not confidentiality. Users should therefore prefer trusted Wi-Fi networks or personal hotspots. TLS encryption is a potential future improvement.

## 🛠️ Technology Stack

**Windows**
- Go 1.22
- HTML5
- CSS3
- Vanilla JavaScript
- PowerShell
- Microsoft Edge App Mode

**Android**
- Kotlin 1.9
- Android SDK 34
- Native Android APIs
- Foreground Services
- MediaStore
- DocumentsContract

**Core Technologies**
- TCP/IP
- UDP Broadcasting
- JSON
- Binary Protocol Framing
- SHA-256
- HMAC-SHA256

## 🧪 Testing

The project includes several layers of testing:

- Go unit and integration tests.
- Go race-detector testing.
- Large-file transfers using 1.5 GB test files.
- Folder transfers involving 811 MB and 48 files.
- Interrupted-transfer and recovery testing.
- JavaScript interface testing using jsdom.
- Execution of actual Kotlin networking classes on a PC against the Go implementation.

**Physical-device testing status:** Real Windows hardware, a physical Android device and a real mobile hotspot have not yet been validated as part of the documented testing process.

## 🚀 Project Goals

QuickLAN was developed to explore and implement a practical cross-platform networking solution while learning and applying concepts such as:

- Peer-to-peer networking.
- Custom protocol design and implementation.
- Cross-language interoperability.
- Concurrent network programming.
- Streaming large files.
- Data integrity and fault recovery.
- Android background execution.
- Secure local application interfaces.

The project also demonstrates how a lightweight application can be built using native platform capabilities and standard libraries without depending on large third-party frameworks.

## 🔮 Future Improvements

Potential areas for future development include:

- TLS-based end-to-end transport encryption.
- Improved network discovery across different router configurations.
- Better transfer diagnostics and network error reporting.
- Transfer speed optimisation.
- Improved Android and Windows user interfaces.
- Expanded automated testing on physical devices.

## 📌 Project Status

**Development status:** Functional implementation with automated and simulated integration testing. Physical-device validation is pending.

QuickLAN is a personal software engineering project focused on reliable, direct file sharing between Windows and Android devices.

---

**Built with Go, Kotlin and a custom protocol – LFT1.**

*No cloud. No accounts. No internet. Just your devices and your local network.*
