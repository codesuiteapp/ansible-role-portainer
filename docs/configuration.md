# Portainer CE 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `portainer_https` | 9443 | 호스트에 게시하는 포트입니다. |
| `portainer_home` | /app/portainer-docker | Compose 프로젝트 경로입니다. |
| `portainer_image` / `portainer_ver` | portainer/portainer-ce / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | true / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `portainer_http` | 8000 | 컨테이너 8000으로 전달됩니다. 웹 관리용 HTTP 포트와 다릅니다. |
| `portainer_port` | 9000 | HTTP 관리 포트입니다. |
| `portainer_data` | /data/portainer | 컨테이너 내부 /data에 연결합니다. |
| `portainer_password` | 템플릿에서 미사용 | 이 값만 변경해도 관리자 암호는 설정되지 않습니다. 초기 관리자 설정을 별도로 완료합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
