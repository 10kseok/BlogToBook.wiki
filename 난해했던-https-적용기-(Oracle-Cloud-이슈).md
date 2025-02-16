## **문제 요약 및 해결 과정**

### **문제 상황**
1. 외부에서 HTTP 요청(`curl blog2book.store` 또는 `curl 146.56.110.179`)이 실패하며, 연결이 거부되거나 타임아웃 발생.
2. 내부에서 `curl localhost`를 실행하면 Nginx가 정상적으로 응답.
3. Oracle Cloud에서 SSH 및 SCP는 정상적으로 작동.

---

### **문제 원인 분석**
1. **네트워크 문제**:
   - Oracle Cloud 보안 그룹 및 서브넷 ACL이 포트 80/443 트래픽을 차단했을 가능성.
   - 하지만 확인 결과, 모든 트래픽(포트 80/443 포함)이 허용된 상태.

2. **Nginx와 Docker 간 통신 문제**:
   - Nginx 설정에서 `proxy_pass http://127.0.0.1:8000;`로 설정되어 있으나, Docker 컨테이너가 포트 8000에서 실행되지 않거나 통신 불가.

3. **Docker 네트워크 잔재 문제**:
   - 이전에 실행된 Docker 컨테이너의 네트워크 설정이 남아있어 충돌 가능성.

4. **Nginx 설정 문제**:
   - `/etc/nginx/sites-enabled/default` 파일에서 잘못된 프록시 설정 또는 서버 블록 구성 오류.

---

### **해결 과정**

#### **1. Oracle Cloud 네트워크 설정 확인**
- Oracle Cloud 보안 그룹과 서브넷 ACL을 점검하여 모든 트래픽(포트 80/443 포함)이 허용된 것을 확인.
- 네트워크 ACL이나 보안 그룹 문제는 아님.

#### **2. Nginx 상태 점검**
- `sudo systemctl status nginx` 명령어로 Nginx가 정상적으로 실행 중임을 확인.
- `netstat` 명령어로 포트 80이 리스닝 상태임을 확인:
  ```
  tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
  ```

#### **3. Docker 컨테이너 상태 점검**
- `docker ps` 명령어로 Docker 컨테이너가 실행 중인지 확인.
- 컨테이너가 실행 중이지 않다면 다음 명령어로 재실행:
  ```bash
  docker run -d -p 8000:8000 --name b2b-container koesnam/blog-to-book:1.0.1
  ```
- `curl http://127.0.0.1:8000` 명령어로 Docker 애플리케이션의 응답 확인.

#### **4. Docker 네트워크 정리**
- Docker 네트워크 설정을 정리하여 잔재를 제거:
  ```bash
  docker network prune
  ```

#### **5. Nginx 로그 점검**
- `/var/log/nginx/error.log` 파일을 확인하여 추가적인 오류 메시지 점검:
  ```bash
  sudo tail -f /var/log/nginx/error.log
  ```

#### **6. HTTP 요청 테스트**
- 내부 및 외부 HTTP 요청 테스트:
  ```bash
  curl http://127.0.0.1:8000    # 내부 Docker 애플리케이션 테스트
  curl http://146.56.110.179    # 외부 IP로 Nginx 테스트
  curl http://blog2book.store   # 도메인으로 테스트
  ```

---

### **결론**

1. 1~6번 과정까지 모든 문제가 없었고 내부 방화벽 문제였음
3. 오라클 클라우드에서 제공하는 인스턴스는 처음에 이 내부 방화벽 설정이 되어있어서 추가로 포트를 허용해줘야함
4. 다 포기하고 새로운 인스턴스를 생성하면서 이 사실이 기억나 적용하면서 해결함
 * `sudo iptables -L --line`를 통해 ChainN INPUT 영역에서 REJECT 상태인 `reject-with icmp-host-prohibited`의 번호를 찾는다
 * `sudo iptables -D INPUT 번호`로 REJECT 항목 삭제
 * `sudo iptables -A INPUT -m state --state NEW -p tcp --dport 80 -j ACCEPT`로 80(HTTP) 포트를 열어준다
 * `sudo iptables -A INPUT -m state --state NEW -p tcp --dport 443 -j ACCEPT`로 443(HTTPS) 포트를 열어준다
 * `sudo netfilter-persistent save` 명령어로 서버 재부팅시 초기화될 수 있으니 저장
