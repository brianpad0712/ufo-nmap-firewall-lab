# ufw-nmap-firewall-lab

<h1>Purpose</h1>

The main goal of doing this project is to get familiar with scanning different computers and turning on firewalls.

<h1>Resources</h1>
I will be using my Ubuntu VM and Ubuntu laptop for this project.

<h1>Step 1: Get IP Addresses</h1>

To get the IP addresses of each machine, I typed 'hostname -I'.

<img width="670" height="60" alt="Screenshot 2026-12-20 at 8 45 37 PM" src="https://github.com/user-attachments/assets/47b0d2a7-e187-470a-9cd3-e44d8bbe30cf" />
IP address of my VM

<img width="679" height="90" alt="Screenshot From 2026-12-20 20-44-28" src="https://github.com/user-attachments/assets/51b59051-f0a4-4705-97d1-1ea24c2606a2" />
IP address of my Ubuntu laptop

<h1>Step 2: Install Nmap</h1>

Nmap does not normally come with the base version of Ubuntu, so I installed it on the VM using 'sudo apt install nmap'

<img width="503" height="31" alt="Screenshot 2026-12-20 at 8 56 04 PM" src="https://github.com/user-attachments/assets/9078b4e1-2915-411d-bc39-8ccb477ba6d1" />


<h1>Step 3: Run nmap on Ubuntu laptop with the firewall diasbled</h1>

Use 'nmap <target-IP>'

<img width="660" height="225" alt="Screenshot 2026-12-20 at 9 29 45 PM" src="https://github.com/user-attachments/assets/b3d8c9b2-ecc4-469a-8629-2e11aff9a4d9" />

Running nmap shows all the open ports that my laptop has.

<h1>Step 4: Run nmap on Ubuntu laptop with the firewall enabled</h1>

To enable the firewall, run 'sudo ufw enable'
<img width="447" height="42" alt="Screenshot From 2026-12-20 21-33-02" src="https://github.com/user-attachments/assets/3b534de9-1592-45a4-9b61-0ba1300ebd20" />

Now run the same nmap command from before.

<img width="649" height="193" alt="Screenshot 2026-12-20 at 9 15 53 PM" src="https://github.com/user-attachments/assets/affd6094-827b-4f57-8aab-ef58058064a3" />

When I first ran nmap, I was initially confused. I didn't know why my Nmap was still able to scan with the firewall on my Ubuntu laptop being turned on.

To try and find the issue, I typed 'sudo ufw status verbose' to see if any of the rules had issues.

<img width="639" height="232" alt="Screenshot From 2026-12-20 21-19-22" src="https://github.com/user-attachments/assets/b4fec266-32ee-4ea0-b58b-53a9c3429650" />

I realized that the default setting allowed all incoming requests, so I turned that off using 'sudo ufw default deny incoming'

<img width="511" height="41" alt="Screenshot From 2026-12-20 21-34-03" src="https://github.com/user-attachments/assets/9c2c9068-131a-4897-a64f-902b0a134e46" />

Now, run the nmap command.

<img width="677" height="81" alt="Screenshot 2026-12-20 at 9 34 40 PM" src="https://github.com/user-attachments/assets/63e4eca7-05fd-4e02-b2df-942fddc14947" />

The output now shows that the host computer was not found, which was caused by the firewall being turned on


<h1>Final Thoughts</h1>

This lab showed me the importance of a firewall, as it prevents unwanted devices from connecting or seeing your devices' information. Also, this lab illustrated how one small setting can lead to unexpected outcomes, meaning that strong problem-solving skills are needed for activities like these.









