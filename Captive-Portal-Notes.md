- I think captive portal is just too complex for us to find a solution we can all agree upon. How many old devices must we support? Different devices require different strategies. Are trade-offs required? Can we really hope to support them all?
- So I propose that we start accumulating tools that will let us sometime later decide which trade offs we are willing to live with.  What tools?

1. Ability to divert queries to vendor URL's to our server -- dnsmasq
2. Ability to easily change our server (I prefer python - wsgi) to tweak responses.
3. Ability to record mac addresses of clients we know about.
4. Ability to age mac address cache, and restore default behavior after some period.
5. Ability to respond differently based upon {{ iiab_gateway_enabled }} and actual internet visibility.
#### already have the following
6. Dns jail
7. Iptables manipulation