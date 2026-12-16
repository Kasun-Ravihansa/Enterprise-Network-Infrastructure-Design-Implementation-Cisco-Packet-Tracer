# Enterprise Network Infrastructure

Four-floor Cisco Packet Tracer 8.2.2.0400 lab: 4 routers, 4 switches, 40 PCs, 8 department VLANs and a server VLAN. **Status: design and configuration package; simulation validation pending.**

## Build instructions
1. Place four Cisco 2911 routers and four 2960-24TT switches. Power off routers, install HWIC-2T in slot 0, power on.
2. Connect each Rn G0/0 to Sn G0/1 with copper straight-through. Connect five PCs per department to Fa0/1-5 and Fa0/6-10. Connect three Server-PT devices to S3 Fa0/11-13.
3. Connect serial links using DCE cable, clicking the DCE router first: R1 S0/0/0 to R2 S0/0/0; R2 S0/0/1 to R3 S0/0/0; R3 S0/0/1 to R4 S0/0/0; R4 S0/0/1 to R1 S0/0/1. Verify DCE using `show controllers serial`; move clock rate to actual DCE if needed.
4. Paste S1-S4 and R1-R4 configuration files into corresponding fresh devices. If prompted by write memory, accept. Verify interface names and any unsupported commands. Base files include DHCP and server VLAN.
5. Configure PCs via Desktop > IP Configuration > DHCP, or use static addresses from the PDF. DHCP starts at .21; static PCs use .11-.15. DNS 192.168.90.10.
6. Configure servers as below. Run baseline connectivity and failover tests before applying ACLs.
7. Apply SSH-All-Devices in two parts: through `crypto key generate rsa`, then enter 2048 at the prompt, then paste remaining commands. If keys already exist, handle replacement prompt manually. Apply SSH-Additional-VTY only on devices with lines 5-15 (`show line`). Apply port security on switches, generate traffic and save. Apply monitoring commands on all devices if supported. Apply ACL-R1 and ACL-R2 only after baseline tests.
8. Save actual .pkt into Packet-Tracer folder and record results in Testing. Add real screenshots. Do not publish real credentials.

## Server setup
All servers: mask 255.255.255.0, gateway 192.168.90.1, DNS 192.168.90.10. Set static addresses in Desktop > IP Configuration.
- DNS/HTTP: 192.168.90.10. Services > DNS > On; add A records www.enterprise.example -> 192.168.90.10, logs.enterprise.example -> 192.168.90.20, ftp.enterprise.example -> 192.168.90.30. Services > HTTP > On; edit index.html with a company intranet heading.
- Syslog/NTP: 192.168.90.20. Services > SYSLOG and NTP > On. Set server time if needed.
- FTP: 192.168.90.30. Services > FTP > On; add lab user netadmin with a lab-only password, read/write/list permissions. FTP is plaintext; test from IT.

## Verification
Switch: `show vlan brief`, `show interfaces trunk`, `show mac address-table`, `show port-security`. Router: `show ip interface brief`, `show ip ospf neighbor`, `show ip route`, `show ip dhcp binding`, `show access-lists`. Each router should have two FULL OSPF neighbors before failure.

## Security and limitations
Lab credentials in configurations are examples only. HR/Finance ACLs are stateless and include DNS/HTTP response and DHCP exceptions; other return traffic may be blocked. Single floor router/switch is a failure point. Some IOS commands may be unavailable in Packet Tracer. No actual .pkt or verified test results are included.

See Documentation for topology, addressing and policy; Testing for execution records.
