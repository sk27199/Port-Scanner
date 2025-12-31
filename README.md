# Port-Scanner

This project is a Python based port scanner that checks which ports are open on my laptop. I built this project to understand how devices communicate over networks, how services expose themselves through ports, and why open ports can be a security risk if not properly managed.

Port scanning is commonly used in cyber security during reconnaissance and security auditing, so this project helped me understand both attacker and defender perspectives at a fundamental level.

# Why I Built This Project

I wanted to move beyond just learning Python syntax and instead understand how it real world cyber security concepts.

Specifically, this project helped me learn:

* What ports are and how they work
* How services communicate over a network
* Why unnecessary open ports increase attack surface
* How basic security assessments are performed

Rather than using an existing tool, I chose to build the logic myself to fully understand what happens behind the scenes.

# How It Works

* The program attempts to connect to a range of ports on a target host
* If a connection is successful, the port is marked as open
* If not, the port is considered closed or filtered
* Results are printed clearly so the user can see which ports are exposed

This simulates a basic form of network reconnaissance, which is the first stage of many cyber security assessments.

# Key Concepts Used

* Python socket programming
* Networking fundamentals (IP addresses and ports)
* Loops and conditionals
* Error handling for failed connections
* Security awareness and ethical considerations

# Cyber Security Relevance

Open ports can expose services such as web servers, remote access tools, or databases. If these services are misconfigured or outdated, they may be vulnerable to attack.

This project demonstrates:

* Awareness of attack surface
* Understanding of basic network security principles
* Ability to translate theory into practical code

All testing was performed on systems I own or have permission to test.

# What I Learned

Through this project I learned that cyber security is not just about hacking, but about:

* Understanding systems
* Identifying unnecessary exposure
* Reducing risk through informed decisions

It also helped strengthen my Python skills by applying them to a realistic security scenario.

# Possible Improvements

If I were to extend this project further, I would:

* Add service name detection for common ports
* Imporve performance using threading as it took time to show the results
* Log results to a file for reporting to see if there are any changes
* Add input validation and user friendly menus

# Technologies Used

* Python
* Standard Python libraries (socket, sys)
* Command line interface

# Disclaimer

This project is for educational purposes only. Port scanning should only be performed on systems you own or have explicit permission to test otherwise it is Illegal.
