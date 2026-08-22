# Commit Convention

한 번의 학습 단위 또는 한 가지 변경 목적당 하나의 커밋을 만듭니다. 제목은 짧은 명령형으로 작성합니다.

```text
<type>(<area>): <summary>
```

사용 가능한 `type`은 다음과 같습니다.

- `docs`: 노트, 퀴즈, 학습 기록
- `lab`: 실습 구성, 설정, 캡처
- `fix`: 문서 또는 실습 오류 수정
- `chore`: 구조, 도구, 관리성 변경

예시:

```text
docs(ccna): summarize IPv4 addressing
lab(vlan): add trunk verification steps
fix(linux): correct systemd command
```

비밀번호, API 키, 개인 IP, 회사·기관 내부 정보는 커밋하지 않습니다.

