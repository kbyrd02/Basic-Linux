
# Basic-Linux
Hands-on Linux administration labs in VMware, starting with troubleshooting CentOS networking and verifying SSH access from Windows.

I troubleshot a CentOS VM in VMware that wasn't getting an IPv4 address. CentOS detected the ens33 network interface, but it only showed the MAC address. I identified the active Wi-Fi adapter on my Windows laptop and configured VMware to bridge directly to it. I then verified that CentOS received an IPv4 address using the *ip a* command, then confirmed the fix by connecting to the VM over SSH from Windows Command Prompt. 

<img width="865" height="559" alt="Screenshot 2026-12-10 193128" src="https://github.com/user-attachments/assets/31e8763f-e9d8-4960-8131-b929bb3fc8cc" />

<img width="593" height="520" alt="Screenshot 2026-12-10 195025" src="https://github.com/user-attachments/assets/6db4333c-e8e3-4982-adb5-57bb2dd8d803" />

I used 'Get-NetAdapter' in PowerShell to identify my laptop's Wi-Fi adapter as the MediaTek Wi-Fi 6E MT7902 Wireless LAN Card. I then selected that adapter in VMware's Bridged to dropdown for VMnet0 so my CentOS VM could get an IPv4 address from my home network. *Windows username redacted for privacy.*

<img width="938" height="695" alt="Screenshot 2026-12-10 201709" src="https://github.com/user-attachments/assets/1d4b2491-ba8f-435c-b858-42d6c09da2f7" />

<img width="853" height="382" alt="Screenshot 2026-12-10 200850" src="https://github.com/user-attachments/assets/ec4d18e9-44f1-4f3a-aa33-e6273dda033b" />

After updating VMware's bridged network settings, I ran the *ifconfig* command in CentOS and confirmed that ens33 had recieved the IPv4 address *10.0.0.27*. I then connected to that address from Windows Command Prompt over SSH and verified that I could log in to the VM. *Global IPv6 address redacted for privacy.*
