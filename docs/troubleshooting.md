# Portainer CE 문제 해결

대상 VM에서 프로젝트 상태를 먼저 확인합니다. 로그에 인증 값이 있을 수 있으므로 외부에 공유하기 전에 가리세요.

```bash
cd /app/portainer-docker
sudo docker compose config --quiet
sudo docker compose ps -a
sudo docker compose logs --tail 50
```

## 네트워크 검사 실패

Docker role에서 동일한 `dkr_network`를 생성하거나 공유 네트워크를 사용하지 않는 경우에만 옵션을 끕니다.

## Docker 연결 불가

호스트 데몬과 소켓 경로를 확인합니다. 소켓을 모든 사용자에게 개방하지 마세요.

## 실행할 때마다 컨테이너가 바뀜

템플릿 작업이 변경으로 보고한 파일과 입력값을 비교합니다. 실행 중인 컨테이너를 먼저 내리지 말고 설정 변경과 중지 상태 복구를 구분하세요.

[README로 돌아가기](../README.md)
