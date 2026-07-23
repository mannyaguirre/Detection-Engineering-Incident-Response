# Detection-Engineering-Automated-Incident-Response-

# Part 1 — Build & validate the attack (Phases 1-3)

Set up the environment, run the attack, and confirm every step is captured in the logs. Before building any detection, we first prove two things: that the attack actually works, and that execution, persistence, archive, exfiltration is being recorded. Verifying the telemetry lands here means the detection we build later has reliable evidence to work with.

## Phase 1 — Foundation (14 Steps)

**Step 1. Create Resource group and Log Analytics workspace**

Why? the container for all lab resources, and the central store every telemetry stream flows into.
portal.azure.com > sign in.

Top search bar > type Log Analytics workspaces > click it.
Create.
Subscription: yours.
Resource group: Create new > name it rg-ir-lab.
Name: law-ir-lab (or your own — just keep it consistent and memorable).
Region: pick the one closest to you and note it down — every resource in this lab goes in this same region. This is the one easy-to-miss gotcha; mismatched regions cause friction later.
Pricing tier: leave at the default (pay-as-you-go).
Review + Create > Create, and wait for "deployment succeeded."

**Step 2. Create Virtual network, subnet and NSG**

Why? the network the VM lives in, plus the security group that will later carry the isolation deny-rule. Note: Azure NSGs allow all outbound traffic to the internet by default (each NSG has a default rule allowing all traffic within the virtual network 	and outbound traffic to the internet, with all other traffic denied), while inbound from the internet is blocked by default. That means the scenario's "allow-by-default egress" weakness isn't something that needs to be configured, it's the out of the box behavior that was never tightened. This is a realistic flaw for companies that do not tighten their security.

**A. The virtual network + subnet**

Search bar > Virtual networks > Create.
Resource group: rg-ir-lab. Name: vnet-ir-lab. Region: the same one as your workspace.
On the IP addresses tab, accept the defaults (VNet 10.0.0.0/16, a subnet at 10.0.0.0/24). You can rename the subnet to snet-victim if you like. (Address space = the pool of private IPs; the subnet carves out a slice; your VM will draw one private IP from it.)
Review + Create > Create.

**B. The network security group**

Search bar > Network security groups > Create.
Resource group: rg-ir-lab. Name: nsg-ir-lab. Region: same one again.
Review + Create > Create.

**C. Associate the NSG with the subnet**

Open nsg-ir-lab > left menu Subnets > Associate > pick vnet-ir-lab and the subnet > OK.

**Step 3. Create Victim Windows VM**

Why? holds the synthetic proprietary data.

Provision VM to act as the compromised endpoint


**Step 4. Install Sysmon on VM**

Why? Sysmon is a free Microsoft tool that works like a detailed security camera inside the Windows machine, logging which programs run, what they connect to, and what files they create. We pair Sysmon with the SwiftOnSecurity config, a respected ready made set of logging rules,  so it records the right things without having to write rules from scratch.

Run each PowerShell command below separately to install Sysmon:

Working folder
New-Item -ItemType Directory -Path C:\\Sysmon -Force
Set-Location C:\\Sysmon

Download Sysmon (Microsoft-signed) and unzip
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive -Path "Sysmon.zip" -DestinationPath "C:\\Sysmon" -Force

Download the SwiftOnSecurity config (the recognized baseline)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "sysmonconfig.xml"

Install Sysmon with that config
.\\Sysmon64.exe -accepteula -i sysmonconfig.xml

After Sysmon has been installed open PowerShell and run the following command and follow the instructions:

Why? We need Sysmon to log files that are compressed such as .zip, .7z, and .rar . This is part of our detection that will take place in later phases when the attacker compresses the file containing the information he will exfiltrate.

Open Powershell and run this command:

notepad C:\Sysmon\sysmonconfig.xml

Press Ctrl+F and find <FileCreate onmatch="include">.
Make sure it's FileCreate, not FileCreateTime — they look alike but are different events 
