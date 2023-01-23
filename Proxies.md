We currently support the following protocols: http(s), socks4, socks5
You can use authentification with the types:
 - ip:port (no authentification)
 - user:password@ip:port
 - ip:port:user:password

If you dont include protocol it will default to http

an proxy should look like this: 
 - protocol://ip:port
 - protocol://user:password@ip:port
 - protocol://ip:port:user:password
 - ip:port
 - user:password@ip:port
 - ip:port:user:password

examples:
 - http://example.com:1080
 - socks4://itsMe:GotIt@betterExample.net:1080
 - socks5://niceserver:3128:me:myPassword
 - https://secureserver:443

# What proxy types should you use

You should use ONLY resedential proxies. Datacenter/ISP views
will get removed by youtube

free proxies are never recommended because the people
running the proxies may monitor you or inject malware into 
the network packets

# Rotating proxies

My opinion is that rotating proxies (with a TTL of 10-15 minutes)
are the easiest to set up, and once set up you will never
have to change proxy settings again

# Proxies recommended by me

* If you want cheap resedential proxies, you could use my 
proxy service for an very small price PLUS a 15% price 
reduction for using my code (Not released yet)

I provide rotating socks4, socks5 and http proxies, for the 
cheapest price for resedential proxies


* Alternatively, You could use IPRoyal

IPRoyal has high-bandwith, low latency and relatively small price (Still higher price than mine,
but its older so more proxies all over the world).

They have rotating socks5/http proxies

You can get my referral here: https://iproyal.com?r=162918