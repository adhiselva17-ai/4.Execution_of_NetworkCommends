## 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>



## PROGRAM
```
import subprocess

# Get the host name or IP address
host = input("Enter IP address or hostname: ")

# Execute ping command
result = subprocess.run(
    ["ping", "-n", "4", host],
    capture_output=True,
    text=True
)

# Display the result
print("\nPing Output:\n")
print(result.stdout)

if result.returncode == 0:
    print("Host is reachable!")
else:
    print("Host is not reachable!")
```


## Output
<img width="702" height="326" alt="image" src="https://github.com/user-attachments/assets/cfa9f92c-40a2-413f-a1a3-bb576eed1df4" />

## Result
Thus Execution of Network commands Performed 
