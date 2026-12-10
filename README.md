# 2-kurs Kompyuter tarmoqlari — 10-Amaliy (Cisco Packet Tracer)

**Mavzu:** Cisco Packet Tracerda kommutator portlari xavfsizligini (Port Security) sozlash

## Topologiya
| Qurilma | IP | SW1 porti | Port Security |
|---|---|---|---|
| MARKAZ-R1 (2911) G0/0 | 192.168.10.1/24 | G0/1 | — (uplink) |
| PC0 | 192.168.10.11/24 | Fa0/1 | sticky, max 1, shutdown |
| PC1 | 192.168.10.12/24 | Fa0/2 | sticky, max 1, restrict |
| Server0 | 192.168.10.100/24 | Fa0/3 | sticky, max 1, shutdown |
| Begona (Laptop) | 192.168.10.50/24 | test uchun | — |
| Bo'sh portlar | — | Fa0/4–24, G0/2 | shutdown |

## Fayllar
- `2-kurs Kompyuter tarmoqlari 10-Amaliy Cisco.pkt` — Packet Tracer loyihasi
- `A10_Port_Security_qadamlar_va_buyruqlar.txt` — qadamlar va IOS buyruqlari
- `A10_natijalar_hisoboti.txt` — natijalar jadvali va xulosa
- `skrinshotlar/` — majburiy skrinshotlar

## Asosiy natijalar
- 3 ta SecureSticky MAC o'rganildi va startup-config ga saqlandi
- Begona → Fa0/1: port **err-disabled** (Secure-shutdown, Violation Count 1)
- Begona → Fa0/2: port yoqiq qoldi (Secure-up, Restrict, Violation Count 2)
- Fa0/1 `shutdown` / `no shutdown` bilan tiklandi, PC0 dan ping 4/4
