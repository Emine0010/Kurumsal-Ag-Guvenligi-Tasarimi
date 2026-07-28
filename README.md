# 🏢 KOBİ Kurumsal Ağ Tasarımı — Cisco ASA Firewall ile Çoklu-VLAN Segmentasyonu

Küçük ve Orta Ölçekli bir İşletme (KOBİ) için **Cisco Packet Tracer** üzerinde tasarlanıp simüle edilmiş, kurumsal seviyede bir LAN mimarisi. Proje; VLAN'lar, Layer 3 multilayer switch üzerinde Inter-VLAN routing, çevre güvenliği için **Cisco ASA firewall** ve departmanlar arası izolasyonu sağlayan Extended ACL'ler ile **Zero-Trust segmentasyon modelini** hayata geçiriyor.

> 📄 Bu proje, Manisa Celal Bayar Üniversitesi Bilgisayar Mühendisliği bölümü kapsamında bir tasarım projesi olarak hazırlanmıştır.

---

## 📐 Ağ Topolojisi

![Ağ Topolojisi](images/network_topology.png)

---

## 🎯 Projenin Amaçları

- Yayın (broadcast) alanlarını ve saldırı yüzeyini azaltmak için kurumsal ağı izole departmanlara bölmek
- Departmanlar arasında **En Az Yetki (Least Privilege) prensibini** Layer 3 ACL'lerle uygulamak
- Stateful bir firewall ile korunan, dışa açık bir **DMZ** (Web + Mail + DNS) sunmak
- Kritik departman donanımlarında Tek Arıza Noktası (SPOF) riskini ortadan kaldırmak
- **Port Security (Sticky MAC)** ile fiziksel erişimi güvence altına almak
- Router-on-a-Stick yerine Layer 3 Core Switch üzerinden hat hızında (wire-speed) routing sağlamak

---

## 🧱 Ağ Segmentasyonu (VLAN Planı)

|                 Bölge                 | VLAN ID |     Ağ       | Subnet Mask |    Gateway    |              Açıklama                  |
|                                       |         |              |             |               |                                        |
| Sistem Odası (İç Sunucular)           | 10      | 10.0.10.0    |   /28       | 10.0.10.9     | Dahili DNS/DHCP, statik IP             |
| Muhasebe                              | 20      | 10.0.20.0    |   /27       | 10.0.20.10    | Yüksek gizlilik, DHCP (helper-ip)      |
| Standart Kullanıcılar                 | 30      | 10.0.30.0    |   /26       | 10.0.30.45    | Genel personel, DHCP                   |
| Misafir Ağı                           | 40      | 10.0.40.0    |   /24       | 10.0.40.1     | Sadece internet erişimi, tamamen izole |
| DMZ                                   | —       | 10.0.50.0    |   /24       | 10.0.50.1     | Web / Mail / DNS sunucuları            |
| Yönetim ve BT                         | 99      | 192.168.99.0 |   /28       | 192.168.99.11 | Sadece SSH ile yönetim                 |

---

## 🛡️ Güvenlik Mimarisi

- **Layer 2:** Muhasebe ve Yönetim switch'lerinde Sticky MAC ile Port Security → ihlal durumunda otomatik `err-disable`
- **Layer 3:** Core Switch üzerinde Extended ACL'ler ile:
  - Misafir ağı yalnızca internete çıkar (yanal hareket engellenir)
  - Standart kullanıcıların Muhasebe ve Yönetim ağlarına erişimi engellenir
  - Stateless ACL'lerin neden olduğu dönüş trafiği (return traffic) sorununu çözmek için `echo-reply` istisna kuralları
- **Layer 4/7 (Firewall):** Cisco ASA üzerinde:
  - Web sunucusuna yalnızca HTTPS ile erişim (HTTP tamamen kapalı)
  - Gelen POP3 trafiği tamamen engellenir (e-posta okuma yalnızca iç ağdan yapılabilir)
  - İç ağ adreslemesini dış dünyadan gizlemek için NAT

---

## 🖧 Cihaz Rolleri

|           Cihaz             |                                   Görev                                               |
|                             |                                                                                       |
| Core Switch (L3 Multilayer) | SVI tabanlı Inter-VLAN routing, merkezi ACL uygulaması                                |
| Access Switch'ler (L2)      | VLAN ataması, Port Security, kritik departmanlar için fiziksel olarak ayrı switch'ler |
| Cisco ASA Firewall          | Stateful inceleme, NAT, DMZ sınır kontrolü                                            |
| Edge Router                 | ISP/WAN bağlantısı                                                                    |
| Sunucular                   | Dahili DHCP/DNS, DMZ'de Web/Mail/DNS                                                  |

---

## 🐞 Karşılaşılan Sorunlar ve Çözümleri

|                          Sorun                                 |                          Kök Neden                               |                                        Çözüm                                             |
|                                                                |                                                                  |                                                                                          |
| Departmanlar arası tek yönlü ping hatası                       | Stateless ACL'nin dönüş trafiğini engellemesi                    | `permit icmp ... echo-reply` istisna kuralları eklendi                                   |
| Paylaşımlı access switch'te SPOF riski                         | Muhasebe ve Yönetim aynı fiziksel switch'te                      | Ayrı fiziksel switch'lere taşındı (maliyet yerine yüksek erişilebilirlik tercih edildi)  |
| Port Security ihlali sonrası portun açılmaması                 | Cisco'nun `err-disable` mekanizması manuel müdahale gerektiriyor | SSH ile switch'e bağlanıp ilgili arayüzde `shutdown` / `no shutdown` komutları uygulandı |
| Packet Tracer'da mail servislerinde native SSL/TLS desteği yok | Simülatör kısıtlaması                                            | Savunma Layer 4'e kaydırıldı — gelen POP3 engellendi, web'de HTTPS zorunlu kılındı       |

---

## 📁 Depo Yapısı

```
.
├── NetworkProje.pkt          # Cisco Packet Tracer proje dosyası
├── docs/
│   └── Network_Design_Report.pdf   # Tam teknik rapor (IP planı, ACL'ler, OSI katman bazlı trafik analizi)
├── images/
│   └── network_topology.png  # Fiziksel/mantıksal topoloji şeması
└── README.md
```

---

## ▶️ Nasıl Açılır

1. [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) programını kur (Cisco NetAcad hesabıyla ücretsiz).
2. `NetworkProje.pkt` dosyasını aç.
3. IP adresleme tabloları, ACL konfigürasyonları ve OSI katmanı bazlı trafik akışı analizi için `docs/Network_Design_Report.pdf` dosyasına bak.

---

## 🧑‍💻 Hazırlayan

**Emine Çetin** — Bilgisayar Mühendisliği Öğrencisi, Manisa Celal Bayar Üniversitesi
