## Link youtube mới do link trong file word bị lỗi vì dài và nặng ạ: https://youtu.be/DZG_8LraN2Q
1.1. Cấu hình 4 Card mạng trên pfSense
Interface	VirtualBox Mode	Subnet / IP	Vai trò
WAN (em0)	NAT Network (LAB6-WAN)	DHCP (192.168.250.x)	Kết nối Internet
MGMT (em1)	Host-Only Adapter (192.168.56.0/24)	192.168.56.254/24	Quản trị WebGUI từ máy thật (192.168.56.1)
LAN (em2)	Internal Network (lab6-lan)	10.6.0.1/24	Mạng nội bộ cho DC và các máy Client
DMZ (em3)	Internal Network (lab6-dmz)	172.16.6.1/24	Mạng chứa máy chủ dịch vụ Web mô phỏng
1.2. Danh sách thiết bị và IP
pfSense: 192.168.56.254 (MGMT), 10.6.0.1 (LAN), 172.16.6.1 (DMZ)
Domain Controller (DC01): 10.6.0.10/24, Gateway: 10.6.0.1, DNS: 10.6.0.10 (Domain: lab6.test / vietnam.local)
Client-A: 10.6.0.21/24, Gateway: 10.6.0.1
Client-B: 10.6.0.22/24, Gateway: 10.6.0.1
DMZ Web Servers (mô phỏng):
General Site (GENERAL_SITE): 172.16.6.10
Job Site (JOB_SITE): 172.16.6.20
Social Site (SOCIAL_SITE): 172.16.6.30
Restricted Site (RESTRICTED_SITE): 172.16.6.40
2. CẤU HÌNH TRÊN PFSENSE
2.1. Aliases (Firewall > Aliases > IP)
CLIENT_A: 10.6.0.21
CLIENT_B: 10.6.0.22
POLICY_CLIENTS: 10.6.0.21, 10.6.0.22
GENERAL_SITE: 172.16.6.10
JOB_SITE: 172.16.6.20
SOCIAL_SITE: 172.16.6.30
RESTRICTED_SITE: 172.16.6.40
2.2. Schedules (Firewall > Schedules)
LUNCH_WINDOW: 11:30 – 13:00 (Thứ 2 đến Thứ 6)
WORK_HOURS: 08:00 – 17:00 (Thứ 2 đến Thứ 6)
TEST_NOW: 00:00 – 23:59 (Thứ 2 đến Chủ nhật - dùng kích hoạt tức thì khi kiểm thử)
2.3. Firewall Rules
2.3.1: LAN
Rule 1 (Block): Source CLIENT_A -> Destination JOB_SITE, Port 80 (HTTP). Bật Log.
Rule 2 (Block): Source POLICY_CLIENTS -> Destination RESTRICTED_SITE, Port 80 (HTTP). Bật Log.
Rule 3 (Pass): Source CLIENT_B -> Destination SOCIAL_SITE, Port 80 (HTTP). Schedule: LUNCH_WINDOW (hoặc TEST_NOW khi kiểm thử). Bật Log.
Rule 4 (Block): Source CLIENT_B -> Destination SOCIAL_SITE, Port 80 (HTTP). Không gắn schedule. Bật Log.
Rule 5 (Pass): Source POLICY_CLIENTS -> Destination GENERAL_SITE, Port 80 (HTTP).
Rule 6 (Pass): Source POLICY_CLIENTS -> Destination Any, Port 80, 443. Schedule: WORK_HOURS.
Rule 7 (Block): Source POLICY_CLIENTS -> Destination Any, All ports/protocols. Bật Log.
2.3.2: DMZ
Rule 1 (Block): Source DMZ subnets -> Destination LAN subnets, All ports/protocols. Bật Log.
NHỮNG GÌ ĐÃ LÀM VÀ ĐÃ FAIL MỤC TIÊU:
1. Dựng pfSense 4 interface (WAN, MGMT, LAN, DMZ) ( PASS )
2. Tích hợp LDAP & test Diagnostics > Authentication ( LỖI LDAP )
3. Cấu hình Captive Portal trên LAN ( LỖI LDAP )
4. Tạo Alias cho máy trạm và DMZ site ( PASS )
5. Thiết kế policy tương đương Sophos (5 kịch bản) ( PASS )
6. Hiểu rõ giới hạn pfSense L3/L4 vs LDAP user ( PASS )
7. Bật logging, kiểm thử ( PASS ) 
