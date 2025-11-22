# 📸 QR Code Generator (Node.js CLI)

A simple and interactive Node.js command-line tool that generates a **QR code** from any URL entered by the user. It also saves the URL into a text file for future reference.

---

## 🚀 Features

* 🔤 Prompts the user to enter a URL
* 🖼️ Generates a **QR code image** (`qr_img.png`)
* 📝 Saves the entered URL into `URL.txt`
* ⚡ Lightweight and beginner-friendly project
* 📦 Built using:

  * **Inquirer** – for CLI interaction
  * **qr-image** – for generating QR codes
  * **fs** – to write files

---

## 📂 Project Structure

```

📁 project-folder
 ├── index.js
 ├── package.json
 ├── URL.txt         (auto-generated)
 └── qr_img.png      (auto-generated)
```

---

## 📥 Installation

1. Clone the repository:

```bash
git clone <your-repo-url>
cd <project-folder>
```

2. Install dependencies:

```bash
npm install
```

---

## ▶️ Usage

Run the application with:

```bash
node index.js
```

You will be prompted to enter a URL:

```
Type your URL here:
```

After entering the URL:

* A QR image (`qr_img.png`) will be generated
* A text file (`URL.txt`) will be saved with your URL
* Terminal will show: `The file has been saved!`

---

## 📦 Dependencies

| Package  | Purpose                  |
| -------- | ------------------------ |
| inquirer | Takes user input via CLI |
| qr-image | Generates QR code images |
| fs       | Writes files to disk     |

---

## 🧠 How It Works

The script takes user input → converts it to a QR code → streams the image to a file → saves the original URL using Node’s filesystem module.

---

## ✨ Author

Made with ❤️ by **Tejashree**
