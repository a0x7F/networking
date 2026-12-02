# 01. Small Office Network

Małe biuro na jednej sieci IPv4. Router jest bramą, przełącznik spina stacje, serwer trzyma stronę i nazwy. Komputery dostają adres same.

## Topologia

Gwiazda. Każdy host ma osobny kabel do przełącznika. Przełącznik jednym kablem wchodzi do routera.

```text
                    Router
                 192.168.1.1/24
                      |
                   Switch
         _____________|_____________
        |         |        |        |
       PC1       PC2      PC3     Server
     (DHCP)    (DHCP)   (DHCP)  192.168.1.10/24
                                 HTTP + DNS
```

## Adresacja

Jedna podsieć `/24`, maska `255.255.255.0`. Trzy pierwsze liczby adresu są wspólne, więc urządzenia w biurze są dla siebie lokalne.

| Urządzenie | Interfejs | Adres | Maska | Brama | DNS |
|------------|-----------|-------|-------|-------|-----|
| Router | GigabitEthernet0/0 | `192.168.1.1` | `/24` | — | — |
| Server | FastEthernet0 | `192.168.1.10` | `/24` | `192.168.1.1` | `192.168.1.10` |
| PC1–PC3 | FastEthernet0 | z puli `.100`–`.150` | `/24` | `192.168.1.1` | `192.168.1.10` |

Pula DHCP jest na routerze. Nazwa `www.biuro.local` wskazuje na `192.168.1.10`.

## Usługi

- DHCP rozdaje adres, maskę, bramę i serwer DNS.
- DNS na serwerze tłumaczy `www.biuro.local` na `192.168.1.10`.
- HTTP na tym samym serwerze oddaje stronę.
- Brama domyślna `192.168.1.1` jest drogą poza biuro. Do serwera w tej samej sieci stacja jej nie potrzebuje.

## Ruch

1. Stacja bez adresu rozgłasza DHCP Discover. Serwer DHCP odpowiada Offer, stacja bierze adres Requestem, router potwierdza Acknowledge.
2. Pierwszy kontakt z serwerem zaczyna się od ARP: stacja pyta o MAC adresu `192.168.1.10` i dostaje go, zanim poleci cokolwiek dalej.
3. Wejście na `www.biuro.local` to zapytanie DNS po UDP do `192.168.1.10`.
4. Sama strona idzie już TCP na port 80.
5. Ping do serwera albo bramy to ICMP.

## Awarie, które ta sieć tłumaczy

| Stan | Skutek |
|------|--------|
| Maska stacji zmieniona na `/25` | Serwer `.10` wypada z lokalnej połowy adresu z puli `.100+`. Ping pada mimo kabla |
| Pusta brama | Serwer w tej samej sieci nadal odpowiada. Cel poza biurem już nie |
| Brak DNS | Ping na `192.168.1.10` działa. Nazwa `www.biuro.local` nie |
