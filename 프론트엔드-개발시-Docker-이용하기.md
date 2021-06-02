```
해당 사용방식은 임시로써, 개발시에만 이용해주시기 바랍니다.
```

해당 방식은 docker container를 이용하여 개발을 진행할때 유리합니다.

적혀있지 않은 사용방법 외의 설치방법등은 다른 기타 Docker에 대한 튜토리얼들을 참고하시기 바랍니다.

1. `Dockerfile`을 이용하여 Image를 생성해줍니다.
``` bash
docker build -t frontend-dev .
```

2. `docker-compose.yml`에 다음과 같이 항목을 추가해줍니다.
``` yml
services:
  frontend:
    image: frontend-dev
    working_dir: /app
    ports:
      - "3000:3000"
    volumes:
      - 로컬내의 개발폴더:/app
    command: yarn dev
```

3. `docker-compose up`을 이용하여 컨테이너를 갱신해줍니다.