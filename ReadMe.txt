Auto Print Image Script
This script automatically detects a newly uploaded image, sends it to a connected printer, and prints it without manual intervention.
It is ideal for setups like photo booths, event instant prints, or automated office workflows.

📌 Features
Monitors a folder or incoming file source for new images

Sends detected images directly to the printer

Supports common formats: JPG, PNG, etc.

Works on Windows, macOS, and Linux (depending on printer drivers)

🛠 Requirements
Python 3.7+

Required libraries:

bash
Copy
Edit
pip install pillow watchdog
Printer connected and configured in the OS

Image folder or source ready for monitoring

🚀 Usage
Clone or download this repository

bash
Copy
Edit
git clone https://github.com/yourusername/auto-print-image.git
cd auto-print-image
Place your images in the configured watch folder

Run the script:

bash
Copy
Edit
python auto_print.py
Every new image dropped into the folder will be printed automatically

⚙ Configuration
You can set:

Watch folder path

Printer name

Image size & scaling

Modify these values in the script as needed.

📷 Example
Take a photo

Save it in the watch folder

Script detects it → sends to printer → instant print

