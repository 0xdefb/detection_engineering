Step 1 – Disable Tamper Protection

Go to Settings → Privacy & Security → Windows Security → Virus & threat protection.

Click Manage settings under Virus & threat protection settings.

Turn Tamper Protection to Off.

Step 2 – Configure Both Policies

In gpedit.msc, configure:

Computer Configuration → Administrative Templates → Windows Components → Microsoft Defender Antivirus → Turn off Microsoft Defender Antivirus
→ Set to Enabled (disables the service completely)

Real-time Protection → Turn off real-time protection
→ Set to Enabled