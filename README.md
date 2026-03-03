# ACQtoolVT (VT CCB Acquisition Watchman)

ACQtoolVT is a desktop automation tool designed to streamline compliance reporting for Vermont cannabis cultivators and retailers. It automates the tedious process of extracting inbound transfer notices from email and submitting Acquisition Reporting Forms to the Vermont Cannabis Control Board (VT CCB) portal.

## 🚀 Features

* **Automated Email Extraction:** Connects securely to your Gmail via IMAP to pull all new `IT-` transfer numbers from CCB notices.
* **Portal Automation:** Logs into the VT CCB Salesforce portal, searches for pending transfers, and automatically files the acquisition update.
* **Auto-Scheduler:** Can be set to run completely in the background on a Daily, Weekly, or Monthly schedule.
* **Smart Deduplication:** Maintains a historical log (`acquisition_reports.csv`) of all processed items to ensure duplicates are never filed.
* **Auto-Attachments:** Can automatically map and upload lab results or COAs to the portal if the files are named to match the tracking number (e.g., `IT-12345678.pdf`).
* **Email Notifications:** Optionally emails you a CSV summary report of successfully filed items after a background run, or alerts you if a login fails.
* **Auto-Updating:** Built-in updater checks GitHub for new releases and updates the software automatically.

## 📋 Prerequisites

Before using this software, you will need:
1. **VT CCB Portal Credentials:** The username and password you use to log into the state licensing portal.
2. **A Gmail Account:** The email address that receives your CCB Transfer Notices.
3. **A Gmail App Password:** Standard Google passwords will not work for third-party tools. You must generate a 16-digit App Password in your Google Account Security settings (Ensure 2-Step Verification is ON -> Search "App Passwords" -> Generate).

## 🛠️ Installation & Setup

You do not need to install Python to use this tool. 

1. Go to the **[Releases](../../releases/latest)** page on the right side of this GitHub repository.
2. Download the latest `ACQtoolVT.exe` file.
3. Place the `.exe` file into a dedicated folder on your PC (e.g., `C:\CCB_Automation\`).
4. Double-click `ACQtoolVT.exe` to launch the application.

*Note: On your very first run, Windows Defender might show a "Windows protected your PC" blue popup because this is a custom tool. Click **More info** and then **Run anyway**.*

## 📂 Important System Files

Once you run the software, it will generate two critical files in the same folder as the `.exe`. **Do not delete these files!**

* `acquisition_reports.csv`: The historical log file. This tracks every transfer number the system has successfully processed or failed on. If deleted, the system will forget past runs and may attempt to file duplicates.
* `ccb_creds.json`: This stores your saved credentials, settings, and automation schedule locally on your machine.

## ⚖️ License & Terms of Use

**Proprietary Freeware / Source-Available**

This software is provided for free as a best-effort automation tool for personal or internal business operations. The author retains all rights to the source code. It may **not** be integrated into commercial platforms, point-of-sale systems, or sold as a service without express written consent. 

**Disclaimer:** You are strictly required to verify your own compliance data. The author assumes no liability for any compliance issues, legal penalties, or data loss caused by using this software. 

See the [LICENSE](LICENSE) file for full details.

## ✉️ Contact

For support, commercial integration inquiries, or questions, please contact:
**SAcultivation@gmail.com**
