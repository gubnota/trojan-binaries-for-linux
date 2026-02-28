# Trojan-Go Binaries

This repository provides pre-compiled, ready-to-use binaries for **Trojan-Go**. Trojan-Go is a Trojan proxy implementation in Go, featuring high performance, multi-platform support, and advanced features like multiplexing and CDN forwarding.

## Quick Download

Select the version that matches your Operating System and CPU architecture.

| OS        | Architecture   | Download Link                                                                                                 |
| :-------- | :------------- | :------------------------------------------------------------------------------------------------------------ |
| **Linux** | 64-bit (amd64) | [Download](https://github.com/gubnota/trojan-binaries-for-linux/releases/download/0.10.6/trojan-go_amd64.zip) |
| **Linux** | Arm64          | [Download](https://github.com/gubnota/trojan-binaries-for-linux/releases/download/0.10.6/trojan-go_arm64.zip) |

---

## How to Use

1. **Download** the archive for your system from the table above.
2. **Extract** the contents to a folder.
3. **Configure** your `config.json` file.
4. **Run** the binary via terminal or command prompt:

### Run

```bash
chmod +x ./trojan-go
./trojan-go --config config.json
```
