# Pivoting And Tunneling

# 피벗팅 & 터널링

내 컴퓨터에서 직접 접근할 수 없는 내부 서비스에 발판 머신을 경유해 접속하는 방법을 정리한다. 먼저 **어느 머신에서 연결을 시작하는지**, **발판에서 어느 주소까지 닿는지**, **어떤 프로토콜을 전달해야 하는지** 확인한다.

---

## 개념: 피벗팅과 횡이동

- 피벗팅(Pivoting): 발판을 경유해 원래 닿지 않던 네트워크 또는 서비스로 접속 경로를 만든다.
- 횡이동(Lateral Movement): 다른 호스트에 인증하거나 취약점을 이용해 그 호스트의 권한을 얻는다.

경로가 만들어져도 내부 대역의 모든 호스트와 포트에 접근 가능한 것은 아니다. SSH `-L`은 지정한 서비스, SOCKS 터널은 프록시를 사용하는 프로그램의 연결을 전달한다. 접근 범위는 발판의 라우팅과 방화벽에도 좌우된다.

### 연결 방향부터 구분

```text
내 컴퓨터 → 발판 → 내부 서비스       # 내부 웹·SMB·SSH 등에 접속
내부 호스트 → 발판 또는 내 컴퓨터   # 리버스 셸처럼 내부에서 먼저 연결
```

SSH `-L`·`-D`와 sshuttle은 주로 **내가 시작하는 연결**에 사용한다. 이 경로만 만들었다고 내부 호스트가 내 리스너로 시작하는 연결까지 자동으로 전달되지는 않는다. 리버스 연결은 내부 호스트가 도달할 수 있는 리스너 주소를 확인하고, 필요하면 SSH `-R`이나 발판의 전달용 리스너를 구성한다.

같은 IP에서 웹·DB·SMB가 응답해도 같은 백엔드 컴퓨터라고 단정하지 않는다. 프록시, 컨테이너, 가상 호스트 또는 공유 저장소가 있을 수 있다. 업로드한 파일의 위치와 실제 셸이 실행된 머신은 응답과 파일 경로로 확인한다.

---

## 상황 파악

```bash
# 발판에서 인터페이스와 라우트 확인
ip -br a
ip route
ifconfig                    # ip 명령이 없을 때

# 이미 알려진 내부 이름과 최근 통신한 이웃 확인
cat /etc/hosts
ip neigh
arp -a
```

인터페이스 이름이나 사설 IP라는 이유만으로 내부망을 확정하지 않는다. 접속에 사용한 주소, 라우팅 테이블, 실습 범위를 함께 본다. `docker0`은 Docker 브리지일 수 있으며, 내부 대상망과 별개일 수 있다.

### 사설 IP 대역 (RFC 1918)

```text
10.0.0.0/8      10.0.0.0    ~ 10.255.255.255
172.16.0.0/12   172.16.0.0  ~ 172.31.255.255
192.168.0.0/16  192.168.0.0 ~ 192.168.255.255
```

`172.x.x.x` 전체가 사설망은 아니다. 사설 주소라도 그것이 곧 공격 범위라는 뜻은 아니므로 주어진 스코프와 대조한다.

### 내부 호스트 발견

```bash
# 발판에서 먼저 좁은 대역 확인 — 실제 대상 CIDR로 수정
nmap -sn <내부대역>/24
fping -a -g <내부대역>/24 2>/dev/null

# 발견 스캔에 안 나와도 서비스가 열려 있을 수 있음
nmap -Pn -sT -p 22,80,443,445,3389 <내부IP>

# nmap/fping이 없을 때 — 예시 대역 수정
for i in $(seq 1 254); do
  (ping -c 1 -W 1 192.168.1.$i &>/dev/null && echo "192.168.1.$i") &
done; wait
```

`-sn` 결과에 없다고 오프라인으로 확정하지 않는다. 대상이 발견 패킷에 응답하지 않을 수 있다. 로컬 이더넷에서는 Nmap이 ARP 발견을 사용할 수도 있어 `-sn`을 단순히 ICMP ping과 동일하게 보지 않는다.

```bash
# 넓은 /16이 꼭 필요할 때는 동시 실행 수 제한
for a in $(seq 0 255); do
  for b in $(seq 1 254); do echo "192.168.$a.$b"; done
done | xargs -P 50 -I{} sh -c 'ping -c1 -W1 {} &>/dev/null && echo {}'
```

넓은 대역의 무제한 병렬 스캔은 발판에 부하를 준다. 먼저 알려진 IP 주변이나 주어진 스코프를 확인한다.

### 호스트명은 역할의 단서

```bash
# SMB/NetBIOS 이름과 역방향 DNS 확인
nxc smb <내부대역>/24 2>/dev/null
nmblookup -A <IP>
smbclient -L <IP> -N
host <IP>
```

`DC`, `AD`, `WEB`, `SQL`, `DB`, `FILE`, `FS`, `DEV`, `TEST` 같은 이름은 역할을 추측할 단서다. 이름만으로 실제 서비스나 보안 수준을 확정하지 말고 포트·배너·설정을 확인한다.

---

## SSH 포트 포워딩 — 발판에 SSH가 열려 있을 때

먼저 발판 SSH 서비스에 접속할 수 있어야 한다. 최종 목적지가 내부 웹사이트라면 그 웹서버에 SSH가 열려 있을 필요는 없다.

```bash
# 발판에 RDP 등으로 접속해 있고 SSH 서버가 꺼져 있을 때 — 발판에서
sudo systemctl start ssh
ss -lnt | grep ':22'

# 내 컴퓨터에서 발판 셸로 접속
ssh <사용자>@<발판IP>

# Local (-L): 내 8080 → 발판에서 접근 가능한 내부 웹서비스 80
ssh -N -L 8080:<내부IP>:80 user@<발판IP>
ss -lnt | grep ':8080' # 연결 확인
# 내 브라우저에서 /etc/host를 127.0.0.1으로 등록 후 http://127.0.0.1:8080
# 만약 따로 수신 주소를 지정하고 싶으면 -L <Pwnbox에서_수신할_주소>:<Pwnbox_포트>:<내부_목적지_주소>:<목적지_포트> 사용


# Dynamic (-D): 내 1080에 SOCKS 프록시 생성
ssh -N -D 1080 user@<발판IP>
# 브라우저 SOCKS5: 127.0.0.1:1080
# 또는 proxychains 설정 후 내부 서비스에 접속

# 키 파일이 필요하면
ssh -N -i <키파일> -D 1080 user@<발판IP>
```

SSH `-R`은 **SSH 서버 쪽에 리스닝 포트**를 만든다. 어느 쪽에서 SSH 클라이언트를 실행했는지에 따라 실제 포트가 열리는 머신이 달라진다. 내부 호스트의 리버스 연결을 전달하려면 리스너의 바인드 주소, SSH 서버의 `GatewayPorts` 설정, 내부 호스트에서 그 주소까지의 도달성을 함께 확인한다.

### 웹 터널은 작동하지만 bind 셸 세션이 열리지 않을 때

SSH `-L`은 지정한 **목적지 포트 하나**만 전달한다. 웹 요청용 터널로 업로드와 페이로드 실행에 성공했어도, bind 셸이 다른 포트에서 기다리면 그 포트로 연결할 경로가 따로 필요하다.

```text
내 머신 8080 → 발판 → 내부 웹서버 80       웹 요청
내 머신 4444 → 발판 → 내부 대상 4444       bind 셸 연결
```

기존 웹 터널은 열어 둔 채 **내 머신의 다른 터미널**에서 셸 포트용 터널을 추가한다.

```bash
ssh -N -L 4444:<내부IP>:4444 user@<발판IP>
```

`4444`는 bind 페이로드의 `LPORT`에 맞춰 바꾼다. 페이로드의 `LPORT`만 변경해도 기존 SSH 터널의 목적지는 바뀌지 않는다. 업로드·실행 성공 메시지와 **세션이 열렸다는 메시지**를 구분해서 확인한다.

Metasploit을 발판에서 직접 실행하고 발판이 내부 대상 포트에 접속할 수 있다면, 이 로컬 포트 터널은 필요하지 않다.

### ProxyJump (`-J`) — 최종 호스트에도 SSH로 로그인할 때

```bash
# 발판 1개를 거쳐 내부 SSH 서버에 로그인
ssh -J user1@<발판IP> user2@<내부SSH_IP>

# 발판 2개 이상
ssh -J user1@<발판1IP>,user2@<발판2IP> user3@<최종SSH_IP>

# 최종 SSH 서버에서만 접근 가능한 서비스가 있을 때
ssh -J user1@<발판IP> -N -L 8080:127.0.0.1:80 user2@<내부SSH_IP>

# SOCKS 접속도 최종 SSH 서버를 출구로 사용할 때
ssh -J user1@<발판IP> -N -D 1080 user2@<내부SSH_IP>

# ~/.ssh/config에 자주 쓰는 경로 저장
# Host pivot
#   HostName <발판IP>
#   User user1
# Host internal
#   HostName <내부SSH_IP>
#   User user2
#   ProxyJump pivot
```

`-J`는 최종 호스트의 SSH 서비스로 접속한다. 내부 호스트에 SSH가 없고 웹·SMB만 있다면 발판에 `-L` 또는 `-D`를 연결한다. `-J`와 `-L`을 조합할 수도 있지만, 포워딩의 목적지 기준은 최종 SSH 서버다.

---

## sshuttle — SSH 경유 TCP 라우팅

발판에 SSH 접속이 가능하고 원격에 Python이 있을 때 사용한다. 내 컴퓨터에서는 방화벽 규칙을 설정할 권한이 필요하다. 기본 Linux `nat` 방식은 주로 TCP를 전달하며 ICMP ping이나 일반 UDP까지 동일하게 전달하는 VPN으로 생각하면 안 된다.

```bash
# 내부 대역은 실제 스코프로 수정
sudo sshuttle --dns -r user@<발판IP> <내부대역>/24

# SSH 키를 지정해야 할 때
sudo sshuttle --dns -r user@<발판IP> \
  --ssh-cmd 'ssh -i <키파일>' <내부대역>/24

# 이후 별도 터미널에서 확인
curl http://<내부IP>/
nmap -sT -Pn -p 80,443 <내부IP>
```

SSH 접속 주소는 기본적으로 터널 대상에서 자동 제외된다. 라우팅이 꼬이는 경우 `-x <발판IP>`를 검토한다. 내부 DNS가 필요하면 `--dns`를 사용하되 실제 이름이 어디에서 해석되는지 확인한다. `sshuttle`에도 SSH 접속 권한이 필요하다.

---

## Chisel — SSH를 사용할 수 없을 때의 터널

발판에서 내 머신의 Chisel 서버로 연결할 수 있고 양쪽에서 실행 파일을 사용할 수 있을 때 후보가 된다. 릴리스 파일명에는 버전이 포함되므로 고정된 `latest/download/chisel_linux_amd64.gz` 주소를 쓰지 않는다.

설치: https://github.com/jpillora/chisel/releases/latest 에서 양쪽 OS·아키텍처에 맞는 자산을 받는다. 압축을 풀고 `file`과 `./chisel --version`으로 확인한다. 양쪽은 호환되는 버전을 사용한다.

### Reverse SOCKS5 — 내부망의 여러 TCP 서비스

```bash
# 내 머신: 서버
./chisel server --reverse --port 8080

# 발판: 클라이언트
./chisel client <내IP>:8080 R:socks

# 내 머신: 127.0.0.1:1080에 SOCKS5 리스너가 생겼는지 확인
ss -lnt | grep 1080
```

`R:socks`의 SOCKS 리스너는 Chisel **서버 쪽**에 생기고, 목적지 접속은 **클라이언트인 발판 쪽**에서 나간다. 서버에 `--reverse`가 필요하다.

### Reverse 포트 포워딩 — 특정 서비스 하나

```bash
# 내 머신: 서버
./chisel server --reverse --port 8080

# 발판의 로컬 3306 → 내 머신의 13306
./chisel client <내IP>:8080 R:13306:127.0.0.1:3306

# 발판에서 접근 가능한 다른 내부 호스트의 80 → 내 머신의 18080
./chisel client <내IP>:8080 R:18080:<내부IP>:80

# 내 머신에서 접속 확인
curl http://127.0.0.1:18080/
```

Windows 발판이라면 Windows 자산을 받아 같은 `client` 명령을 실행한다.

```powershell
# Windows 발판 — chisel.exe를 받은 뒤
.\chisel.exe client <내IP>:8080 R:socks
```

파일 다운로드 방식은 [Linux → Windows 파일 전송](https://github.com/jaejun835/Cheat_Sheet/blob/main/common/file-transfer/linux-to-windows.md)을 참고한다.

---

## Ligolo-ng — TUN 인터페이스로 내부망 접근

내 머신에 TUN 인터페이스를 만들고 발판의 agent가 proxy에 연결한다. 내 머신에서는 네트워크 인터페이스를 생성할 권한이 필요하지만, agent 측은 일반 사용자로 실행할 수 있다. SOCKS 설정 없이 내부 주소로 도구를 사용할 수 있다.

설치: https://github.com/nicocha30/ligolo-ng/releases/latest 에서 `proxy`와 발판 OS에 맞는 `agent` 자산을 각각 받는다. 실제 자산 이름과 버전을 확인하고 압축을 푼다.

```bash
# 내 머신: TUN 생성 (또는 proxy 콘솔의 interface_create 사용)
sudo ip tuntap add user "$(whoami)" mode tun ligolo
sudo ip link set ligolo up

# 내 머신: proxy 시작
./proxy -selfcert -laddr 0.0.0.0:11601

# 발판: agent 시작
# selfcert 환경에서는 가능하면 proxy의 certificate_fingerprint 값을 확인해 사용
./agent -connect <내IP>:11601 -accept-fingerprint <지문>
# 실습·디버깅 환경에서만: -ignore-cert

# proxy 콘솔: 세션 선택 후 내부 인터페이스 확인
ligolo-ng » session
[Agent : user@pivot] » ifconfig
[Agent : user@pivot] » tunnel_start --tun ligolo

# 내 머신: 내부 대역 라우트 추가
sudo ip route add <내부대역>/24 dev ligolo

# 내 머신: 접근 확인
ip route get <내부IP>
nmap --unprivileged -sT -Pn -p 80,445 <내부IP>
```

버전에 따라 proxy 콘솔에서 `interface_create`와 `interface_add_route`로 인터페이스·라우트를 관리할 수도 있다. Ligolo-ng가 TUN을 사용해도 원격의 raw SYN 패킷을 그대로 보내는 것은 아니다. SYN 스캔은 agent 측에서 `connect()`로 처리되므로 결과를 확인한다.

```powershell
# Windows 발판 — Windows용 agent.exe를 받은 뒤
.\agent.exe -connect <내IP>:11601 -accept-fingerprint <지문>
```

### agent 측 리스너 — 내부 호스트의 역방향 연결 전달

```bash
# proxy 콘솔: 발판의 4444로 들어오는 TCP 연결을 내 4444로 전달
[Agent : user@pivot] » listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444 --tcp

# 확인·중지
[Agent : user@pivot] » listener_list
[Agent : user@pivot] » listener_stop <리스너ID>
```

내부 호스트가 발판의 실제 내부 IP와 해당 포트에 도달할 수 있어야 한다. 내 머신에서도 전달 목적지 포트에 맞는 프로그램이 실행 중이어야 한다. Windows 발판은 Windows용 agent를 사용한다.

---

## proxychains 설정과 검증

SSH `-D`나 Chisel `R:socks`로 만든 SOCKS 리스너를 일반 TCP 프로그램에서 사용한다. SSH `-D`는 SOCKS4와 SOCKS5를 지원하며, 아래처럼 SOCKS5로 맞춰 쓰면 된다.

```text
# /etc/proxychains4.conf — ProxyList 부분
socks5 127.0.0.1 1080
```

`strict_chain`은 등록된 프록시가 모두 살아 있어야 하고, `dynamic_chain`은 연결되지 않는 프록시를 건너뛴다. **홉 수가 많아서 `dynamic_chain`을 켜는 것은 아니다.** 프록시가 하나뿐이면 차이가 거의 없다. 내부 도메인을 쓴다면 `proxy_dns`와 대상 측 이름 해석도 확인한다.

```bash
# 먼저 특정 서비스로 프록시 작동 확인
proxychains curl http://<내부IP>/
proxychains ssh user@<내부SSH_IP>

# Nmap은 TCP connect 스캔만 제한적으로 시험하고 결과를 교차 확인
proxychains nmap -sT -Pn -n -p 80,443 <내부IP>
```

프록시를 통한 Nmap 결과가 `filtered`로 나오거나 지나치게 느릴 수 있다. ICMP·SYN raw 패킷 스캔은 일반 SOCKS로 전달되지 않는다. Nmap 자체의 `--proxies` 옵션은 포트 스캔 단계에 적용되지 않고 주로 NSE·버전 탐지 단계에 영향을 준다. 포트 결과가 중요하면 발판에서 직접 스캔하거나, 지원 범위를 확인한 TUN 방식과 교차 검증한다.

---

## 발판에서 도구를 직접 실행할 때

프록시 경유 스캔이 불안정하면 발판에서 직접 스캔한다. 일반 사용자도 Nmap의 TCP connect 스캔(`-sT`)을 실행할 수 있다. 도구가 없거나 오래된 환경이라면 전송할 실행 파일의 아키텍처·라이브러리 의존성을 확인한다.

```bash
# 원래 실행 파일 위치와 의존성 확인
command -v nmap
file "$(command -v nmap)"
ldd "$(command -v nmap)" 2>/dev/null

# 정적 바이너리 후보를 준비했다면 로컬에서 먼저 검사
file ./nmap
./nmap --version

# 발판에 SSH가 가능할 때 전송 예시
scp -i <키파일> ./nmap user@<발판IP>:/tmp/nmap

# 발판에서 실행
chmod +x /tmp/nmap
/tmp/nmap -sT -Pn -p 80,443 <내부IP>
```

정적 바이너리 후보: https://github.com/andrew-d/static-binaries/tree/master/binaries/linux/x86_64 — 오래된 빌드일 수 있으므로 파일 형식과 실행 결과를 확인한다. SSH가 없으면 [파일 전송](https://github.com/jaejun835/Cheat_Sheet/tree/main/common/file-transfer) 문서에서 현재 사용 가능한 경로를 고른다.

### 다운로드 파일이 HTML 또는 오류 응답일 때

```bash
curl -fL <다운로드URL> -o tool
file tool
head -c 80 tool
```

`429`·`403`·`404` 응답을 실행 파일로 착각하지 않는다. 실패 원인은 URL 변경, 요청 제한, 접근 권한 등 여러 가지다. 원본 저장소의 릴리스 파일명을 다시 확인하거나 저장소 clone을 시도한다. CDN 미러를 사용했다면 원본과 버전·해시를 대조한다.

```bash
# Git 저장소 전체를 가져올 수 있을 때
git clone --depth 1 https://github.com/<사용자>/<저장소>.git

# jsDelivr 미러를 사용할 때는 원본 파일과 무결성 대조
curl -fL 'https://cdn.jsdelivr.net/gh/<사용자>/<저장소>@<ref>/<경로>' -o tool
```

---

## 발판에서 패시브 트래픽 확인

발판에 내부망 인터페이스가 있고 캡처 권한이 있을 때 해당 인터페이스의 트래픽을 확인할 수 있다. 스위치 환경에서는 **그 발판이 실제로 송수신하거나 볼 수 있는 패킷**만 보이는 경우가 많다. 암호화된 통신의 비밀번호가 평문으로 보이는 것은 아니다.

```bash
# 발판에서 60초간 캡처
sudo timeout 60 tcpdump -i <내부인터페이스> -nn -s 0 -w /tmp/capture.pcap

# 로컬로 옮긴 뒤 확인 (SSH 전송이 가능할 때)
scp user@<발판IP>:/tmp/capture.pcap .
tcpdump -r capture.pcap -nn
# 상세 분석: Wireshark
```

FTP나 암호화되지 않은 HTTP 인증은 평문 자격증명이 보일 수 있다. SMB NTLM은 평문 비밀번호가 아니라 인증 교환 자료가 보일 수 있다. 서버 간 관리 트래픽이나 브로드캐스트만 보이는 경우도 있다.

---

## 발판이 호스트인지 컨테이너인지 확인

컨테이너 여부와 피벗 가치는 별개의 판단이다. 컨테이너라도 내부 서비스에 연결돼 있으면 발판으로 유용할 수 있다. 인터페이스 이름이나 사설 IP 하나만으로 호스트·컨테이너를 확정하지 않는다.

```bash
# 네트워크와 실행 환경의 단서 모으기
ip -br a
ip route
cat /proc/1/cgroup
ls -la /.dockerenv 2>/dev/null
systemd-detect-virt --container 2>/dev/null
```

- `docker0`·`br-*`·`veth*`: 일반적인 Docker 호스트에서 보이는 경우가 많다. 다만 호스트 네트워크를 공유하는 컨테이너도 인터페이스를 볼 수 있어 단독 확정 근거는 아니다.
- `/.dockerenv`, cgroup 경로: 컨테이너 단서다. 파일이 없거나 cgroup에 `docker`가 안 보여도 다른 런타임·cgroup 설정일 수 있다.
- `172.17.0.0/16`, `172.18.0.0/16`~`172.31.0.0/16` 등: Docker가 사용할 수 있는 주소지만 일반 내부망도 같은 사설 대역을 쓸 수 있다.
- `192.168.122.0/24`: libvirt 기본 가상 네트워크일 수 있다. 역시 IP만으로 판단하지 않는다.

컨테이너로 보인다면 실제 도달 가능한 대역(`ip route`), 실행 권한, 마운트, 네트워크 네임스페이스를 함께 확인한다. 다른 호스트로 닿는 경로가 있는지가 피벗 가치의 핵심이다.

### 컨테이너 경계 확인 메모

```bash
# 권한과 마운트된 런타임 소켓 확인
capsh --print 2>/dev/null
cat /proc/self/status | grep '^Cap'
find / -maxdepth 3 \( -name docker.sock -o -name containerd.sock -o -name crio.sock \) 2>/dev/null
ls -l /var/run/docker.sock 2>/dev/null

# PID 1이 누구인지, 호스트 PID 공간이 공유되는지 확인
ps -p 1 -o pid,comm,args
readlink /proc/1/ns/pid
```

위험한 capability나 소켓의 **존재만으로** 호스트 권한을 얻는 것은 아니다. 소켓을 실제로 사용할 권한과 런타임 설정을 확인해야 한다. Docker 데몬 소켓에 충분한 접근 권한이 있다면 호스트 파일시스템 마운트를 통한 권한 획득 가능성이 크다. `nsenter -t 1 ...`도 PID 1이 컨테이너의 프로세스라면 컨테이너 네임스페이스로 다시 들어갈 뿐이다. 호스트 네임스페이스가 실제로 노출돼 있는지 먼저 확인한다.

```bash
# Docker 소켓에 접근 가능하고, 범위에 포함될 때 확인
docker -H unix:///var/run/docker.sock info

# 쓰기 권한이 있는 rootful Docker 데몬에서 호스트 루트 마운트 가능 여부 확인
docker -H unix:///var/run/docker.sock run --rm -it -v /:/mnt ubuntu chroot /mnt /bin/sh

# 호스트 PID 네임스페이스와 필요한 권한이 실제로 노출된 경우에만 의미 있음
nsenter -t 1 -m -u -n -i -p /bin/sh

# 도구 후보: 컨테이너 설정·소켓·capability 점검
# https://github.com/stealthcopter/deepce
# https://github.com/cdk-team/CDK
```

---

## 관련 작업

- Metasploit 세션에서 내부 라우트와 SOCKS를 만들 때: [Metasploit — autoroute + socks_proxy](https://github.com/jaejun835/Cheat_Sheet/blob/main/common/tools/metasploit.md#L147)
- RDP 연결에서 파일을 주고받을 때: [Linux → Windows — RDP 드라이브 리다이렉션](https://github.com/jaejun835/Cheat_Sheet/blob/main/common/file-transfer/linux-to-windows.md#L108)
- 발판에 파일을 보낼 때: [파일 전송 목차](https://github.com/jaejun835/Cheat_Sheet/tree/main/common/file-transfer)

---

## 흐름

```text
발판의 인터페이스·라우트·실습 범위 확인
  → 내 컴퓨터에서 시작하는 연결인지, 내부 호스트가 시작하는 연결인지 구분
  → 발판 SSH가 되면 -L / -D / -J / sshuttle 중 목적에 맞게 선택
  → SSH가 안 되면 양쪽 실행 파일과 연결 경로를 확인해 Chisel / Ligolo-ng 검토
  → 작은 접속 테스트로 터널 확인
  → 스캔 결과가 이상하면 발판의 직접 연결 결과와 교차 확인
```
