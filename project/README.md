# DevOps 프로젝트 완주 기록 (C반)

## 1. 설정 변경 및 이미지 빌드 확인
- configmap.yaml에서 APP_TITLE을 "mingy 방명록", THEME_COLOR를 "#1E90FF"로 수정 후 kubectl apply 적용
- deployment.yaml에서 replicas를 1에서 2로 수정하고, livenessProbe 경로(/wrong-healthz) 테스트 후 /healthz로 원복 및 kubectl apply 적용
- service.yaml에서 targetPort를 5000으로 수정 후 kubectl apply 적용
- app.py 기본 타이틀 문구를 일부 수정한 뒤 Dockerfile.multistage로 guestbook:v2-mingy 이미지 빌드 및 태그 생성 확인

## 2. 실패담 기록

### 실패담 1: docker push 시 권한 오류(insufficient_scope: authorization failed) 발생
- 증상: docker login 성공 후 mingy/my-guestbook:v2-mingy 및 202544081-arch/my-guestbook:v2-mingy 푸시 시 insufficient_scope: authorization failed 발생
- 확인 명령어: docker login, docker tag guestbook:v2-mingy ..., docker push ..., docker images
- 원인: 저장소 미존재 또는 로그인 계정/권한 범위(scope) 불일치로 원격 푸시가 거부됨
- 조치: 로컬에서 새 태그(guestbook:v2-mingy) 빌드 및 생성을 완료하고, 푸시 실패 원인 및 과정을 기록함
- 결과: 로컬 이미지 빌드·태깅과 원격 푸시 권한 확인 흐름을 직접 경험함

### 실패담 2: replicas 2 적용 후에도 파드가 1개만 유지됨 (1/2)
- 증상: deployment.apps/guestbook을 replicas 2로 적용했으나 파드가 1개만 보이고 1/2로 표시됨
- 확인 명령어: kubectl apply -f week13/guestbook/k8s/deployment.yaml, kubectl get deployments,pods -o wide, kubectl get rs
- 원인: 기존 ReplicaSet(guestbook-554f65499b)의 desired replicas가 기존 값에 머물러 있거나 추가 파드 스케줄링이 이루어지지 않음
- 조치: 변경 전후 상태를 비교 기록하고 deployments와 pods 출력을 통해 실제 반영 여부를 확인함
- 결과: 설정 파일 수정과 kubectl apply 반영 흐름을 직접 확인하고 변화 지점을 기록함

### 실패담 3: Argo CD 파드 및 ReplicaSet 미생성
- 증상: argocd 네임스페이스에 Deployment와 StatefulSet이 있으나 파드와 ReplicaSet이 보이지 않음
- 확인 명령어: kubectl get pods -n argocd, kubectl get rs -n argocd, kubectl describe node minikube
- 원인: 노드는 Ready 상태였으나 컨트롤러/리소스 생성 단계에서 파드가 생성되지 않음
- 조치: 현재 상태와 노드 상태를 점검하고 트러블슈팅 사례로 정리함
- 결과: 문제 발생 위치를 좁혀서 확인하는 과정을 경험함

### 실패담 4: kubectl logs 조회 시 프록시 권한 에러 발생
- 증상: kubectl logs -n kube-system -l component=kube-controller-manager --tail=20 실행 시 Authorization error 발생
- 확인 명령어: kubectl logs -n kube-system -l component=kube-controller-manager --tail=20, kubectl get --raw='/readyz?verbose'
- 원인: API 서버 readyz는 정상이었으나 노드 프록시 조회 경로에서 권한 오류가 발생함
- 조치: 단일 명령어 대신 get pods, get rs, describe, --raw='/readyz?verbose'로 나누어 상태를 확인함
- 결과: 막히는 명령어가 있어도 다른 진단 명령어로 대체 점검하는 방법을 익힘

## 3. 도구별 느낀 점 및 다시 한다면
- 느낀 점: 왕초보라 처음엔 낯설었지만, configmap, deployment, service 설정과 livenessProbe 경로 원복, 멀티스테이지 Dockerfile 빌드까지 직접 해 보며 각 도구의 역할을 조금씩 이해할 수 있었음
- 다시 한다면 먼저 할 것: 처음부터 설정 변경 전후 출력과 막힌 에러 메시지를 바로바로 기록하면서 진행하겠음
