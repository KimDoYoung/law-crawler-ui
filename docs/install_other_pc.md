# 다른 PC에 law-crawler / law-crawler-ui 설치하기

**작성일**: 2026-12-30

현재 운영 PC(172.20.100.114)와 같은 환경을 새 PC(172.20.100.123)에 만드는 절차입니다.
새 PC는 계정명(`$HOME`)이 `kdy987`이 아닌 것을 전제로 합니다.

| 구분 | 현재 PC | 새 PC |
|---|---|---|
| 대시보드 | `http://172.20.100.114:8004/dashboard` | `http://172.20.100.123:8004/dashboard` |
| 설치 폴더 | `/home/kdy987/law-crawler` | `$HOME/law-crawler` |

## 요약

- `$HOME/law-crawler`를 복사하면 되고, **exe는 다시 컴파일할 필요가 없습니다.**
  - Python까지 포함된 PyInstaller 빌드라 x86_64 리눅스(glibc 2.17 이상)에서 실행됩니다.
  - exe와 DB에는 동작에 영향을 주는 고정 경로가 없습니다. 첨부파일 경로도 상대경로입니다.
- 설정 파일, 스크립트, systemd 파일에 있는 `/home/kdy987` 경로는 바꿔야 합니다.
- 웹 서버는 `0.0.0.0`으로 열리고 코드에 고정 IP가 없어, IP는 바꿀 곳이 없습니다.

## 현재 PC의 서비스와 타이머

| 유닛 | 실행 시각 | 하는 일 |
|---|---|---|
| `law-crawler.timer` | 월~금 09:00, 15:00 | 전체 사이트 크롤링 (약 5분) |
| `homepage-contact-count.timer` | 월~금 09~18시 매 정각 | 홈페이지 미처리 문의 건수 조회, 있으면 메일 발송 |
| `law-crawler-ui.service` | 상시 실행 | 웹 UI (8004 포트) |

- `law-crawler.timer`의 설명과 주석에는 10시/16시로 적혀 있지만 실제 설정은 09시/15시입니다.
- PC가 꺼져 있어 실행을 놓치면 부팅 직후 실행됩니다. 이때 DNS가 준비되지 않아 크롤링이 실패한 적이 있습니다(2026-12-21).

## 복사할 것과 새로 할 것

| 항목 | 방법 |
|---|---|
| `exe/`, `data/`(약 12GB), `ui/` | 복사 |
| `ui/.venv` | 제외하고 새 PC에서 `uv sync` |
| systemd 파일 5개 | `/etc/systemd/system/`에서 복사 (`exe/`, `ui/` 안의 일부 파일은 옛날 값) |
| Google Chrome | 새 PC에 설치 (`better` 사이트 2개가 사용) |
| `mariadb` 클라이언트, `msmtp`, `/etc/msmtprc` | 문의 알림도 옮길 때만 |

`.env` 파일은 git에 포함되지 않으므로 clone만으로는 부족합니다.

### 경로를 바꿔야 하는 파일

| 파일 | 바꿀 것 |
|---|---|
| `exe/.env` | 데이터, 로그 경로 |
| `exe/visit-all-sites.sh` | exe 경로 |
| `ui/.env.fedora` | UI, 크롤러 경로 6개 |
| `ui/homepage-contact-count.sh` | JSON 출력 경로 |
| systemd `.service` 3개 | 경로, `User=`, `Group=` |

## 설치 절차

### 1. 새 PC: 사전 준비

Google Chrome, uv, rsync를 설치하고 SSH를 켭니다. rsync는 현재 PC에도 있어야 합니다.

```bash
sudo systemctl enable --now sshd
sudo ufw allow 22/tcp              # ufw 사용 시
```

### 2. 현재 PC: 복사

크롤링 시간(09시, 15시 직후)을 피해서 실행합니다. `새사용자`는 새 PC의 계정명으로 바꿉니다.

```bash
rsync -a --info=progress2 --exclude ui/.venv ~/law-crawler/ 새사용자@172.20.100.123:law-crawler/
ssh 새사용자@172.20.100.123 mkdir -p units
scp /etc/systemd/system/law-crawler* /etc/systemd/system/homepage-contact-count.* 새사용자@172.20.100.123:units/
```

### 3. 새 PC: 경로 변경

스크립트에 있는 메일 주소는 바뀌지 않도록 경로와 User/Group만 치환합니다.

```bash
bash
cd ~/law-crawler
sed -i "s|/home/kdy987|$HOME|g" exe/.env exe/visit-all-sites.sh ui/.env.fedora ui/homepage-contact-count.sh ~/units/*.service
sed -i "s|^User=kdy987|User=$(id -un)|; s|^Group=kdy987|Group=$(id -gn)|" ~/units/*.service

# 확인: 아무것도 나오지 않아야 정상
grep -nE "/home/kdy987|^(User|Group)=kdy987" exe/.env exe/visit-all-sites.sh ui/.env.fedora ui/homepage-contact-count.sh ~/units/*
```

### 4. 새 PC: 설치 및 시작

```bash
cd ~/law-crawler/ui && uv sync
~/law-crawler/exe/law-crawler better menu_11_74_195   # 크롤러와 크롬 확인

sudo cp ~/units/* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now law-crawler-ui.service law-crawler.timer
sudo ufw allow 8004/tcp                               # ufw 사용 시
```

### 5. 확인

```bash
systemctl status law-crawler-ui --no-pager
systemctl list-timers law-crawler.timer
```

브라우저에서 `http://172.20.100.123:8004/dashboard`에 접속합니다.

## 문의 알림 옮기기 (선택)

두 대에서 켜면 메일이 중복 발송되므로 **한 대에서만** 켭니다.

1. 새 PC에 `mariadb` 클라이언트와 `msmtp`를 설치하고 `/etc/msmtprc`를 옮깁니다.
2. 현재 PC에서 끕니다: `sudo systemctl disable --now homepage-contact-count.timer`
3. 새 PC에서 켭니다: `sudo systemctl enable --now homepage-contact-count.timer`

현재 PC의 `/etc/msmtprc`는 root 외에는 읽을 수 없는데 서비스는 일반 계정으로 실행됩니다.
메일 발송이 실패할 수 있으므로 서비스 계정이 이 파일을 읽을 수 있는지 확인해야 합니다.

## 현재 PC를 중단할 때 (새 PC로 대체하는 경우)

새 PC가 정상 동작하는 것을 확인한 뒤 현재 PC에서 실행합니다.

```bash
sudo systemctl disable --now law-crawler.timer homepage-contact-count.timer law-crawler-ui.service
```

두 대를 모두 운영하면 데이터는 동기화되지 않고 각자 따로 수집됩니다.

## 주의사항

- **`web-deploy.sh`를 그대로 실행하지 않습니다.** `ui/*`를 모두 지우지만 문의 알림 스크립트는 다시 복사하지 않습니다. 저장소에 있는 `homepage-contact-count.sh`는 메일 기능이 없는 옛 버전입니다.
- **새 PC에서 다시 빌드하거나 배포할 때 경로를 확인합니다.** 저장소의 `visit-all-sites.sh`(law-crawler)와 `law-crawler-ui.service`(law-crawler-ui)에는 `/home/kdy987`이 그대로 들어 있습니다.
