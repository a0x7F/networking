# 01. Small Office Network

Dwie sieci biura spięte jednym routerem. Po lewej jest serwer ze stroną i z nazwami. Po prawej stacja, która dochodzi tam przez bramę.

![Topologia: serwer i PC0 na Switch0, PC1 na Switch1, oba przełączniki do Router0](topology.png)

## Topologia

Router Cisco 2901 stoi w środku. Każdy jego port to osobna sieć `/24`. Po lewej przełącznik 2960 spina serwer i komputer. Po prawej drugi przełącznik spina drugą stację.

```text
        Server0 .5          PC0 (DHCP)
              \             /
               \           /
                Switch0
                   |
              Gi0/0  192.168.1.1
                 Router0
              Gi0/1  192.168.2.1
                   |
                Switch1
                   |
                  PC1 .10
```

## Adresacja

| Urządzenie | Port | Adres | Maska | Brama | DNS |
|------------|------|-------|-------|-------|-----|
| Router0 | GigabitEthernet0/0 | `192.168.1.1` | `/24` | — | — |
| Router0 | GigabitEthernet0/1 | `192.168.2.1` | `/24` | — | — |
| Server0 | FastEthernet0 | `192.168.1.5` | `/24` | `192.168.1.1` | `192.168.1.5` |
| PC0 | FastEthernet0 | `192.168.1.100` z DHCP | `/24` | `192.168.1.1` | `192.168.1.5` |
| PC1 | FastEthernet0 | `192.168.2.10` | `/24` | `192.168.2.1` | `192.168.1.5`, gdy ma wejść po nazwie |

Dwa porty routera nie mogą leżeć w `192.168.1` naraz. Inaczej obie strony twierdziłyby, że to ta sama sieć.

## Usługi

DHCP na routerze obsługuje tylko lewą sieć. Adresy `.1`–`.99` są wyjęte, więc brama i serwer zostają na swoich numerach. Pierwszy komputer dostał `192.168.1.100`, a razem z nim bramę i DNS.

Serwer trzyma stronę HTTP na porcie 80. Rekord A `www.biuro.local` wskazuje `192.168.1.5`.

## Ruch

Stacja w lewej sieci pyta ARP o MAC serwera i dopiero potem wysyła ping ICMP. Stacja po prawej w tabeli ARP ma tylko bramę `192.168.2.1`. Do `192.168.1.5` nie idzie wprost. Pakiet oddaje routerowi, a ten wypuszcza go lewym portem.

Wejście na `www.biuro.local` to najpierw DNS (UDP) do `192.168.1.5`, potem HTTP w TCP na port 80, pod ten sam adres. Wyłączenie DNS gasi nazwę. Ping na `192.168.1.5` dalej wraca.

PC1 otwiera serwer po numerze `192.168.1.5` bez DNS. Po nazwie tylko wtedy, gdy jego pole DNS wskazuje `192.168.1.5`. Samo `.5` znaczyłoby `192.168.2.5`, kogoś w prawej sieci.
