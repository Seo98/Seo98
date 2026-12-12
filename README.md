<img src="./assets/astra.svg" width="100%" alt="Seo98 · Unity Game Developer">

Unity와 C#으로 전투와 인벤토리를 만듭니다.  
히트박스를 편집하고 오브젝트 간 참조를 추적하는 에디터 도구도 개발합니다.

[개발 블로그](https://velog.io/@dnfl111/posts) &nbsp;·&nbsp; [dnfl112p@gmail.com](mailto:dnfl112p@gmail.com)

## Gameplay

**Project G** &nbsp;&nbsp; [저장소](https://github.com/Seo98/Unity-Modular-Inventory-Stats-Framework) · [판정 코드](https://github.com/Seo98/Unity-Modular-Inventory-Stats-Framework/blob/8fab93372e2206989a8a2e047313d2ce584ea9c8/Assets/@Scripts/Character/Combat/ServerHitboxQuery.cs#L131-L141) · [팀 데모](https://youtu.be/lBFEAHTD9JI)  
한 번의 공격에 여러 히트박스가 겹쳐도 서버는 같은 대상에게 피해를 한 번만 적용합니다.

**Lucky Defense** &nbsp;&nbsp; [저장소](https://github.com/Seo98/LuckyDefenseGame_Base) · [영웅 합성](https://github.com/Seo98/LuckyDefenseGame_Base/blob/6714963dd8db2ba5c85a54caa56d1d4062c97a63/Assets/@Scripts/Battle/HeroSynthesisService.cs#L110-L166)  
합성 재료를 먼저 예약하고, 새 영웅의 배치와 인구수 등록이 끝난 뒤에만 소모합니다.

## Developer Tools

**한씨 (HanCSharp)** &nbsp;&nbsp; [저장소](https://github.com/Seo98/HanCSharp) · [문장 변환](https://github.com/Seo98/HanCSharp/blob/b3f79f6eebdfd0ef301c6ef7ffbbccc3eec6d6ca/src/HanCSharp.Core/NaturalSentenceSyntax.cs#L72-L83)  
`이 물체는 오른쪽으로 초당 3만큼 움직인다.` 같은 한국어 문장을 Unity C# 코드로 변환합니다.

**Unity Dependency Graph** &nbsp;&nbsp; [저장소](https://github.com/Seo98/Unity_Dependency-Graph) · [참조 분석](https://github.com/Seo98/Unity_Dependency-Graph/blob/7df1316d9d1565696df4a20e14b06b9f35d22dc2/DependencyGraph/Editor/DependencyGraphAnalyzer.cs#L49-L87)  
씬의 오브젝트 참조와 C# 타입 간 의존성을 구분해 그래프로 보여 줍니다.
