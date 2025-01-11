**git-flow** 전략 사용

- 5가지의 주요 브랜치를 구분하여 프로젝트를 진행함.
- 5가지 브랜치의 목적에 맞는 상태를 유지하면서 프로젝트를 진행하는 전략.

![](![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/63f2245e-851a-4d72-a5d3-d29d48995336/6c8450e0-0fbf-49c3-bdf3-9e9bbc0915c4/image.png))

**브랜치 종류**

1. **Main**
    - 배포 가능한 (프로덕션)안정된 코드를 관리
    - 프로젝트 시작 시 생성
2. **Develop**
    - 개발 코드의 기본 브랜치
    - 다음 출시 버전을 대비하여 개발하는 브랜치
    - 개발 완료 후, main브랜치로 병합
3. **Feature**
    - 추가 기능 개발을 위한 실험적인 브랜치
    - Develop에서 생성 후 개발 완료되면 다시 Develop으로 병합
    - 네이밍은 **feature/branch-name** 과 같은 형태로 생성
4. **Release**
    - 다음 버전 출시를 준비하는 브랜치
5. **Hotfix**
    - Main에서 발견된 긴급한 버그 수정을 위한 브랜치
    - Main에서 분기되고 문제 해결 후 수정 사항은 Develop, Main에 병합
    - 네이밍은 **hotfix/v1.0.1** 과 같은 형태로 생성