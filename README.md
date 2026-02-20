🔐 Certificate & Private Key Extractor (HTML Version)

A 100% browser-based tool to extract certificates and private keys from .p12 / .pfx files — no backend, no uploads, no server involved.

Built using HTML + JavaScript + node-forge, this tool runs entirely in your browser and is safe to use for local and enterprise certificates.

✨ Features

✅ Supports .p12 / .pfx files

🔑 Detects certificates with or without private keys

🔐 Converts private keys to PKCS#8

-----BEGIN PRIVATE KEY-----

🧠 Smart certificate classification

🟢 Leaf Certificate

🟡 Intermediate CA

🔵 Root CA

🧾 Displays:

Common Name (CN)

Issuer

Expiry date (expired certificates highlighted)

SHA-1 thumbprint

📋 One-click thumbprint copy

🔎 Search by CN / Issuer / Thumbprint

📤 Export selected certificates & private keys

🖥️ Works offline once loaded

🧠 Certificate Classification Logic
Certificate Type	Detection Rule
Root CA	CA = TRUE and Subject = Issuer
Intermediate CA	CA = TRUE and Subject ≠ Issuer
Leaf Certificate	CA = FALSE

This logic matches how browsers and OpenSSL classify certificates.

📁 Export Format
Item	Format	Filename
Certificate	PEM	<THUMBPRINT>.txt
Private Key	PKCS#8 PEM	<THUMBPRINT>_key.txt

Thumbprint is SHA-1

Uppercase

No colons in filenames

🚀 How to Use

Open index.html in any modern browser

Select a .p12 or .pfx file

Enter the file password

Click Extract Certificates

Select the certificates you want

Click Export Selected


🔐 Security & Privacy

✔️ No file uploads

✔️ No server-side processing

✔️ No network calls

✔️ Everything runs locally in your browser

✔️ Private keys never leave your machine

Safe for enterprise and production use.

🛠️ Built With

HTML5

JavaScript

node-forge

📸 Screenshots

Add screenshots here for better presentation

📄 License

MIT License
Free to use, modify, and distribute.

🤝 Contributions

Contributions, bug reports, and feature requests are welcome.
Feel free to open an issue or submit a pull request.

⭐ Support

If this project helped you, please ⭐ the repository.

Happy hacking 🚀

