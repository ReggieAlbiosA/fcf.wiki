> A fast, interactive file and folder finder with parallel search and real-time streaming results.

**FCF** is an interactive command-line tool for finding files and folders with advanced pattern matching, real-time streaming results, and easy navigation. Think of it as `find` with a friendly interface - interactive prompts, color-coded output, and instant navigation.

---

## 🚀 Quick Start

### Install in one command:

**Ubuntu/Linux:**

```bash
curl -sSL https://raw.githubusercontent.com/ReggieAlbiosA/fcf/refs/heads/main/ubuntu/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/ReggieAlbiosA/fcf/refs/heads/main/win/install.ps1 | iex
```

### Start using:

```bash
fcf                    # Interactive mode
fcf "*.ts"             # Direct mode - find TypeScript files
fcf "config" ~/projects # Find in specific directory
```

---

## ✨ Key Features

- ⚡ **Parallel Search** - Uses `fd` for blazing fast parallel file searching (5-10x faster)
- 📡 **Real-Time Streaming** - Results appear line-by-line as they're found
- 🎯 **Interactive Mode** - Step-by-step guided search workflow
- 🧭 **Navigation** - Jump directly to any result or path
- 🔍 **Pattern Matching** - Glob patterns, partial names, extensions
- 🎨 **Color-Coded Output** - Visual distinction for folders, files, executables, symlinks
- 🔄 **Loop Workflow** - Search again without restarting

---

## 📚 Documentation

### Getting Started

- [[Installation]] - Detailed installation instructions for all platforms
- [[Quick Start Guide]] - Get up and running in minutes
- [[Basic Usage]] - Learn the fundamentals

### Usage Guides

- [[Interactive Mode]] - Step-by-step interactive workflow
- [[Direct Mode]] - Command-line arguments and options
- [[Pattern Matching]] - Glob patterns, extensions, and search tips
- [[Navigation]] - How to navigate to search results

### Advanced Topics

- [[Performance Tips]] - Optimizing search speed with `fd`
- [[Configuration]] - Customizing FCF behavior
- [[Troubleshooting]] - Common issues and solutions
- [[Platform-Specific Notes]] - Linux/Ubuntu and Windows differences

### Reference

- [[Command Reference]] - Complete list of options and flags
- [[Examples]] - Real-world usage examples
- [[Changelog]] - Version history and updates

---

## 🎯 Common Use Cases

### Find configuration files

```bash
fcf "*.config.*"
fcf -i "config"
```

### Find TypeScript files

```bash
fcf "*.ts" ~/projects
fcf "*.tsx" ./src
```

### Find directories

```bash
fcf -t d test
fcf -t d "__tests__"
```

### Find large files

```bash
fcf --show-size "*.mp4"
fcf --show-size "*.mkv" ~/Videos
```

### Find hidden files

```bash
fcf -H ".env*"
fcf -H ".git*"
```

---

## 🛠️ Platform Support

| Platform         | Status             | Installation                                                    |
| ---------------- | ------------------ | --------------------------------------------------------------- |
| **Ubuntu/Linux** | ✅ Fully Supported | [[Installation#ubuntu-linux\|Install Guide]]                    |
| **Windows**      | ✅ Fully Supported | [[Installation#windows\|Install Guide]]                         |
| **macOS**        | ⚠️ Partial Support | Manual installation (see [[Installation#macos\|Install Guide]]) |

---

## 📊 Performance

FCF uses `fd` for parallel searching when available:

| Tool                     | Type       | Speed            |
| ------------------------ | ---------- | ---------------- |
| `fd`                     | Parallel   | **5-10x faster** |
| `find` / `Get-ChildItem` | Sequential | Fallback         |

The installer will offer to install `fd` automatically for optimal performance.

---

## 🤝 Contributing

We welcome contributions! See our [[Contributing Guide]] for details.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a Pull Request

---

## 📝 License

MIT License - see [LICENSE](https://github.com/ReggieAlbiosA/fcf/blob/main/LICENSE) file for details.

---

## 👤 Author

**Reggie Albios**

- GitHub: [@ReggieAlbiosA](https://github.com/ReggieAlbiosA)

---

## 🔗 Quick Links

- 📖 [Full README](https://github.com/ReggieAlbiosA/fcf/blob/main/README.md)
- 📋 [Changelog](https://github.com/ReggieAlbiosA/fcf/blob/main/CHANGELOG.md)
- 🐛 [Report an Issue](https://github.com/ReggieAlbiosA/fcf/issues)
- 💡 [Request a Feature](https://github.com/ReggieAlbiosA/fcf/issues/new)
- ⭐ [Star on GitHub](https://github.com/ReggieAlbiosA/fcf)

---

**Happy searching! 🎉**

---

## About This Wiki

_This is the official wiki for **FCF (Find File or Folder)**._

- Latest release: see [Changelog](https://github.com/ReggieAlbiosA/fcf/blob/main/CHANGELOG.md)
- Report issues: https://github.com/ReggieAlbiosA/fcf/issues
- Author: [@ReggieAlbiosA](https://github.com/ReggieAlbiosA)

_Last updated: 2026-01-07_
