# Subnetting - Fundamentos

## O que é IPv4?
IPv4 é um protocolo de endereçamento composto por 32 bits divididos em 4 octetos.

Exemplo:
192.168.0.1

Cada octeto possui 8 bits (0 a 255).

---

## Máscara de rede (CIDR)

A máscara define qual parte do IP representa a rede e qual parte representa os hosts.

Exemplo:
255.255.255.0 = /24

---

## Cálculo de Hosts

/24 → 8 bits para host → 2^8 = 256 → 254 utilizáveis  
/25 → 7 bits → 2^7 = 128 → 126 utilizáveis  
/26 → 6 bits → 2^6 = 64 → 62 utilizáveis  
/27 → 5 bits → 2^5 = 32 → 30 utilizáveis  

---

## Observação

A cada aumento de 1 no CIDR, o número de hosts é dividido por 2.
