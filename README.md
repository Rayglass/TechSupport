Building My Star Wars–Themed Active Directory Lab in Hyper-V

Tonight, I took my virtual home lab to the next level by deploying a fully automated Active Directory Domain Services environment themed around the Star Wars universe.

Using Hyper-V, I built a Windows Server VM (Yoda-DC1) from a local ISO, configured static IPs, DNS, and firewall rules, and then scripted an end-to-end setup that:

Promotes the server to a Domain Controller for republic.local

Installs and authorizes DHCP to manage dynamic IP assignments

Imports OUs, users, and security groups automatically from CSV files

Populates AD with Jedi Council, Rebel Alliance, Empire Command, Mandalorian Guild, and Droid Operations organizational units

Uses PowerShell automation to streamline domain promotion, DHCP configuration, and object creation

This project strengthened my PowerShell scripting, domain services configuration, and Hyper-V networking skills while adding a creative twist to my cybersecurity and systems administration learning path.

Next step: adding client machines to join the Republic network and validating group policy deployments.
