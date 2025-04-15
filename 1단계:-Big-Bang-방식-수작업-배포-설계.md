# Big Bang 방식 수작업 배포 설계

## 수작업 배포 아키텍처 다이어그램
<img width="491" alt="image" src="https://github.com/user-attachments/assets/557c7c73-069d-4c9a-a01e-1b9369c2c4cf" />

### 서버 내부 구성도

<img width="471" alt="image" src="https://github.com/user-attachments/assets/97379985-e74d-484b-9401-c1ab98c1524d" />

## 배포 절차 설명서

### 담당자 역할

| 역할 | 담당자 | sub | 설명 |
|------|--------|------|------|
| 인프라 구축 | jeff | dora | 서버 접속, 서비스 프로세스 제어 및 시스템 로그를 통해 인프라를 안정적으로 운영합니다. |
| 애플리케이션 배포 & 빌드 | dora | jeff | 애플리케이션 빌드 수행 및 배포 파일 전송, 배포 전후 기능 정상 여부를 검증합니다. |
| 오류 대응 & 모니터링 | jeff, dora | team Cafeboo |  배포 및 실행 중 발생하는 오류를 분석하고, Cloud Logging을 통해 시스템 상태를 지속적으로 모니터링합니다. |

### 예상 소요 시간 및 다운타임
| 항목 | 예상 소요 시간 | 다운타임 여부 |
|------|----------------|----------------|
| 코드 빌드 | 약 1~2분 | ❌ 없음 |
| 파일 전송 | 약 1분 | ❌ 없음 |
| 서비스 재시작 | 약 3~5초 | ✅ **잠깐의 중단 가능성** |
| 전체 배포 | 약 5분 내외 | ✅ 최대 수 초 이내 다운 가능성 있음 |

### 배포 절차 단계별 설명

| 단계 | 설명 | 명령어 / 도구 |
|------|------|----------------|
| 1. GitHub 최신 코드 Pull | 로컬에서 최신 코드를 가져옴 | `git pull origin main` |
| 2. 빌드 수행 (Spring) | `.jar` 생성 | `./gradlew build` |
| 3. 서버 접속 (SSH) | Compute Engine에 접속 | `gcloud compute ssh [INSTANCE_NAME] --zone [ZONE]` |
| 4. 기존 서비스 종료 | 백그라운드 실행 중인 프로세스 종료 | `sudo systemctl stop spring-app` or `kill -9 [PID]` |
| 5. 파일 전송 (JAR) | 로컬 → 서버로 전송 | `scp build/libs/app.jar ubuntu@[EXTERNAL_IP]:~/app.jar` |
| 6. 실행 및 백그라운드 처리 | Spring Boot 재시작 | `sudo systemctl start spring-app` or `nohup java -jar app.jar &` |
| 7. 로그 확인 | 오류 여부 확인 | `journalctl -u spring-app` or `tail -f log.txt` |
| 8. Slack 알림 확인 | 오류 발생 시 자동 알림 수신 | Cloud Logging → Slack |
| 9. 사용자 테스트 | 웹 접속 후 이상 여부 확인 | 브라우저 or Postman |

### 배포 체크리스트

- [ ] GitHub 코드 최신화
- [ ] 로컬 빌드 완료
- [ ] 서버 접속 성공
- [ ] 기존 서비스 중지
- [ ] 새 JAR 전송
- [ ] 서비스 재시작
- [ ] 로그 정상 확인
- [ ] Slack 알림 확인
- [ ] 최종 기능 테스트 완료

## 도입 배경 및 한계 분석

## 기타 

### 참고 사항

- Nginx는 정적 파일(React) 및 API 리버스 프록시(Spring)를 담당합니다.
- FastAPI는 Spring에서 내부 요청으로만 사용됩니다 (Nginx 프록시 제외).
- MySQL은 Compute Engine 내부에서 로컬 IP 기반으로 연결됩니다.
- Cloud Logging은 `stdout` 또는 `/home/ubuntu/logs/*.log` 경로 기반으로 로그를 수집합니다.