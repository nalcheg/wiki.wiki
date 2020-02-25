- ping sweep\
`nmap -n -sn -T5 127.0.0.1/24`
- hosts discovery\
`nmap -sP -T5 127.0.0.1/24`
- probe open ports for services, OS detection, timing 5 (0-5 higher is faster)\
`nmap -sV -O -T5 127.0.0.1`