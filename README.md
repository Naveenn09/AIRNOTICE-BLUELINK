AirNotice BlueLink – Secure Wireless Display System

📌 Project Description
AirNotice BlueLink is a secure wireless electronic notice board system developed as a modern alternative to traditional notice boards. The system enables authorized users to send notices from an Android smartphone via Bluetooth. The received message is authenticated using a predefined security passkey, stored in EEPROM, and displayed on a dot-matrix LED display with a scrolling effect.

This solution provides secure, flexible, and effortless communication, making it ideal for schools, offices, public places, and announcement-based environments.

🎯 Objectives

Replace conventional notice boards with a wireless digital system
Enable secure notice transmission using Bluetooth
Display scrolling messages on dot-matrix LED displays
Store messages safely using EEPROM
Allow only authorized users to update notices

✨ Key Features

Bluetooth-based wireless notice transmission
Passkey-protected secure message update
Scrolling text display on dot-matrix LEDs
EEPROM-based message storage
Automatic display of last stored message after power restart
Default message display when no notice is available

🛠️ Hardware Requirements

LPC2148 Microcontroller
4 × 8×8 Dot Matrix LED Displays
74HC573 (Latch)
74HC164 (Shift Register)
AT25LC512 EEPROM
HC-05 Bluetooth Module
DB-9 Cable / USB-UART Converter

💻 Software Requirements
KEIL C Compiler
Embedded C Programming
Flash Magic

🔄 System Working Principle

User sends a message from an Android mobile via HC-05 Bluetooth
Message includes a predefined security passkey
Microcontroller validates the passkey
Authorized message is extracted and stored in EEPROM
Stored message is scrolled continuously on the dot-matrix display
When a new valid message arrives, the display updates automatically

🔐 Message Security Format

To ensure authorized access, the message must follow a specific syntax.

Example:

Input via Bluetooth:
$$786Vector India$$


Output on Display:
Vector India

Only messages with the correct passkey are accepted and displayed.

🧩 Implementation Sequence

Create a project folder and organize all required files
Display a single character on one dot-matrix LED
Display a 4-character string on four dot-matrix LEDs (e.g., HELP)
Implement scrolling for strings longer than 10 characters
Write and read multiple bytes to/from EEPROM
Store a user-defined string in EEPROM and scroll it on the display
Implement UART transmission and reception using interrupts
Verify Bluetooth communication using Android HC-05 terminal app
Integrate all peripheral drivers into projectmain.c
Initialize peripherals and continuously display stored messages
Update EEPROM and display only when a new authorized message is received

⚠️ Default Behavior

If EEPROM contains no message, the display scrolls:
Waiting for message

A dedicated EEPROM location is used to track message availability

🚀 Applications

Educational Institutions
Corporate Offices
Public Notice Boards
Hospitals
Transport Terminals

🔮 Future Enhancements

Wi-Fi or IoT-based message updates
Mobile application with GUI authentication
Multiple notice scheduling
Cloud-based notice storage

👨‍💻 Author

Naveen Gandla
Embedded Systems Engineer (Fresher)

📜 License

This project is developed for academic and learning purposes.
