1.Make sure zeek in Ubuntu server up and running

2.Windows
- Install python from Win app store.
- run http server
`python -m http.server`

3.Attack
  - run command toward Windows webserver
    sudo nmap -sV -p 8000 192.168.234.139
	sudo nikto -h 192.168.234.139:8000

4.Buidling query
![eeedb43c613c153b2a0c1ba3c4e61020.png](../../_resources/eeedb43c613c153b2a0c1ba3c4e61020.png)
![b9c23f4e610cdafa48c7870b6946aca4.png](../../_resources/b9c23f4e610cdafa48c7870b6946aca4.png)

`event.dataset:"zeek.http" and user_agent.original : *Nmap* or *Nikto*`
![f4afdfd41e558e88cf4a8d26aa73c8b4.png](../../_resources/f4afdfd41e558e88cf4a8d26aa73c8b4.png)
5.Set rule and alert
Rule:Excessive web traffic : Theshold
![d4730f53632d9a9f4215d69473324eff.png](../../_resources/d4730f53632d9a9f4215d69473324eff.png)
Give query and do grouping to focus on particular traffice.
![ddf7bc9bea95f94fbceac0d0080e86bd.png](../../_resources/ddf7bc9bea95f94fbceac0d0080e86bd.png)

![ecd2250286de5ddf2f3e9d0ba87ae8cd.png](../../_resources/ecd2250286de5ddf2f3e9d0ba87ae8cd.png)
6.Alert triggered
![d31c84a9ddc96a6326e432a38a1076b0.png](../../_resources/d31c84a9ddc96a6326e432a38a1076b0.png)