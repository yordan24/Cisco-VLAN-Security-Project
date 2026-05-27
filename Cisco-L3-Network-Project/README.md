# Corporate Multi-VLAN Network with L3 Routing & Security

## 📝 Оригинално задание (Project Assignment)
Да се разработи завършен продукт за проектиране на фирмена мрежа в Packet Tracer

---

## 📌 За проекта (Project Overview)
This project demonstrates a secure corporate network architecture built in Cisco Packet Tracer. It features network segmentation, Inter-VLAN routing via a Layer 3 Switch, and strict access control layer security.

## 🛠 Технически детайли (Technical Specifications)
* **VLAN Segmentation:** Three separate VLANs (10, 20, 30) to isolate departments.
* **L3 Inter-VLAN Routing:** Routing is handled efficiently by a Layer 3 Switch using SVIs (Switch Virtual Interfaces).
* **Port Security:** Configured `Sticky MAC` and `Violation Shutdown` on end-device access ports to prevent unauthorized access.
* **Management Security:** Encrypted `enable` passwords and protected `VTY/Console` lines.
* **Infrastructure Layer:** 802.1Q encapsulation for Trunk links between switches.

## ✅ Резултати (Verification)
All end devices (PC1, PC2, PC3) have full inter-VLAN connectivity, verified via successful ICMP (ping) tests with 0% packet loss.