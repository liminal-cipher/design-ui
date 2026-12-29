# design-ui

> 제품의 목적에 맞는 UI를 설계하고, 기존 화면의 사용성과 시각적 완성도를 검증하는 Agent Skill.

## 어떤 Skill인가?

새로운 화면의 설계, 기존 화면의 개선, UI 리뷰에 적용한다. 기능과 전달해야 할 정보를 보존하면서 제품 고유의 시각적 방향을 선택하고, 불필요한 요소를 줄인다.

- **설계:** 사용자 행동과 콘텐츠에서 출발해 서로 다른 화면 구조를 검토하고, 적합한 방향을 선택한다.
- **개선:** 브랜드와 기존 동작을 유지하며 정보 위계, 문구, 간격, 색, 컴포넌트를 필요한 만큼 수정한다.
- **검증:** 실제 화면과 대표 사용 흐름을 확인하고, 오류 상태, 반응형, 접근성 및 미검증 항목을 구분한다.

단순히 AI가 만든 것처럼 보이는 요소를 금지하거나 특정 디자인 스타일을 일괄 적용하지 않는다. 리뷰만 요청한 경우에는 수정하지 않으며, UI와 무관한 백엔드 변경이나 일반적인 문서 교정에는 적용하지 않는다.

## 구성 및 사용

- [SKILL.md](SKILL.md): Agent Skills 형식의 독립적인 디자인 지침.
- [develop-software](https://github.com/liminal-cipher/develop-software): 개발·요구사항·테스트·인계에 관한 별도 Skill. 필요한 경우 함께 적용한다.

Agent Skills 형식을 지원하는 에이전트에서 이 저장소의 `SKILL.md`를 읽거나, 해당 에이전트의 스킬 등록 방식에 따라 `design-ui` 폴더를 배치한다. 환경마다 자동 발견과 명시 호출 방식이 다르다. 외부 서비스나 추가 실행 의존성은 필수가 아니다.

예: “이 화면에서 사용자가 가장 중요한 행동을 쉽게 찾을 수 있는지 검토하고, 실제 렌더링을 대조해 필요한 개선만 제안해 줘.”

## 검증 및 한계

이전 두 초안은 독립적인 스킬 미적용·적용 비교에서 쿠폰 지갑과 편지 서비스 랜딩 페이지를 각각 생성하고, 데스크톱 및 모바일 크기로 렌더링해 검토했다. 두 조건 모두 지정된 정보와 기본 구조를 유지했으며, 일부 사용성과 문구 개선이 관찰됐다. 디자인에 대한 선호 및 성능 우위가 일반적으로 입증된 것은 아니다.

현재 문서는 두 비교에서 확인한 한계를 바탕으로 구조 대안, 레퍼런스 활용 및 템플릿 재검토 기준을 보강했다. 이 마지막 보강의 독립 행동 비교, 자동 활성화, 낮은 추론 수준의 모델 및 실제 제품의 상호작용 검증은 아직 수행하지 않았다.

## 참고 자료

[deslop-ui](https://github.com/gwevans/skills), [unslop](https://github.com/heydamir/unslop) (Damir Sokolovsky, CC BY 4.0), [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design), [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines), [WCAG 2.2](https://www.w3.org/TR/WCAG22/)를 참고해 독립적으로 작성했다.
