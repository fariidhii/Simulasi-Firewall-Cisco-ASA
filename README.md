# Simulasi Firewall Cisco ASA – Cisco Packet Tracer

Latihan mandiri keamanan jaringan (2026). Proyek ini mensimulasikan firewall **Cisco ASA 5505** yang memisahkan jaringan internal (inside) dari jaringan eksternal (outside), dengan kebijakan stateful inspection untuk traffic ICMP.

![Topologi jaringan](topologi.png)

## Tujuan

- Memisahkan jaringan internal dan eksternal menggunakan firewall ASA dengan security level berbeda
- Mengonfigurasi static route dan default route agar traffic dapat melewati firewall
- Membuktikan konsep stateful inspection: koneksi dari dalam ke luar diizinkan, sedangkan koneksi yang dimulai dari luar diblokir

## Topologi

| Perangkat | Peran |
|---|---|
| PC2, PC3 | Host jaringan internal |
| Switch1 (2960-24TT) | Switch jaringan internal |
| Router1 (2911) | Gateway jaringan internal |
| ASA1 (5505) | Firewall, pemisah inside dan outside |
| Router2 (2911) | Router jaringan eksternal (simulasi internet) |
| Switch2 (2960-24TT) | Switch jaringan eksternal |
| PC4 | Host jaringan eksternal |

## Tabel Pengalamatan IP

| Perangkat | Interface | IP Address | Keterangan |
|---|---|---|---|
| PC2, PC3 | NIC | [192.168.1.x]/24 | Gateway: 192.168.1.1 |
| Router1 | Gi0/0 | 192.168.1.1/24 | Ke Switch1 (LAN internal) |
| Router1 | Gi0/1 | 192.168.10.1/24 | Ke ASA1 |
| ASA1 | VLAN 1 (inside) | 192.168.10.2/24 | Security level 100 |
| ASA1 | VLAN 2 (outside) | 192.168.50.1/24 | Security level 0 |
| Router2 | Gi0/0 | 192.168.50.2/24 | Ke ASA1 |
| Router2 | Gi0/1 | [192.168.60.1]/24 | Ke Switch2 (LAN eksternal) |
| PC4 | NIC | [192.168.60.x]/24 | Gateway: [192.168.60.1] |

## Konfigurasi

### Router1

```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.10.2
end
write memory
```

### ASA1

```
enable
configure terminal
interface vlan 1
 nameif inside
 security-level 100
 ip address 192.168.10.2 255.255.255.0
 no shutdown
 exit
interface vlan 2
 nameif outside
 security-level 0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
 exit
interface Ethernet0/0
 switchport access vlan 1
 no shutdown
 exit
interface Ethernet0/1
 switchport access vlan 2
 no shutdown
 exit
route inside 192.168.1.0 255.255.255.0 192.168.10.1
route outside 0.0.0.0 0.0.0.0 192.168.50.2
class-map inspection_default
 match default-inspection-traffic
 exit
policy-map global_policy
 class inspection_default
  inspect icmp
  exit
 exit
service-policy global_policy global
end
write memory
```

### Router2

```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.50.2 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address [192.168.60.1] 255.255.255.0
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 192.168.50.1
end
write memory
```

## Penjelasan Konfigurasi

| Konfigurasi | Fungsi |
|---|---|
| `nameif inside` / `outside` dan `security-level 100` / `0` | Menentukan zona keamanan. Traffic dari level tinggi ke rendah diizinkan otomatis, arah sebaliknya diblokir. |
| `switchport access vlan` | Memetakan port fisik ASA ke interface inside dan outside. |
| `route inside 192.168.1.0 ...` | Static route agar ASA mengetahui jaringan LAN di balik Router1. |
| `route outside 0.0.0.0 ...` | Default route ke arah jaringan eksternal. |
| `ip route 0.0.0.0 ...` pada router | Default route agar traffic menuju arah firewall. |
| `inspect icmp` | Stateful inspection: ASA mencatat ping yang keluar sehingga balasannya boleh masuk. |

## Pengujian

| Pengujian | Hasil yang diharapkan |
|---|---|
| PC2 ping ke PC4 (inside ke outside) | Berhasil |
| PC4 ping ke PC2 (outside ke inside) | Gagal, diblokir firewall |
| Router1 ping ke 192.168.10.2 (ASA inside) | Berhasil |

![Hasil ping dari PC2 ke PC4](ping-inside-ke-outside.png)

![Hasil ping dari PC4 ke PC2](ping-outside-ke-inside.png)

Perintah pendukung di ASA: `show interface ip brief`, `show route`, dan `show service-policy`.

## Pengembangan Selanjutnya

- Menambahkan NAT/PAT agar jaringan internal dapat keluar menggunakan satu IP public
- Menambahkan inspeksi untuk protokol lain seperti HTTP dan DNS
- Membuat access list untuk mengizinkan traffic tertentu dari luar ke server internal (DMZ)

## Cara Membuka

1. Install Cisco Packet Tracer.
2. Buka file `[nama-file].pkt`.
3. Buka CLI pada masing-masing perangkat untuk melihat konfigurasi, lalu uji dengan ping.
