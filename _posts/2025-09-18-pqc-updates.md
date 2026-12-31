---
layout: post
title: "PQC 동향 (~ '24.10)"
date: 2025-09-18
last_modified_at: 2026-12-11
tags: [Cryptography, PQC]
categories: [Research]
---

### 26.12.30 미국의 PQC 전환 타임라인 (세부) 변경

##### NIST

- [USG Follow-Up Joint Statement on Post Quantum Cryptography](https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography)
    * 미국 정부는 미국 프런티어 SI 연구소들의 수학적 발견을 통해 일부 공개키 암호에 위험을 초래하는 새로운 결과가 드러났다고 판단함
    * 다음 암호 알고리즘을 **앞당겨진 일정에 따라 PQC로 전환할 것을 권고**한다.
        - DSA(디지털 서명 알고리즘)
        - 사용 중단 권고된 Diffie-Hellman 그룹(예: IKE 그룹 22, 23, 24)
        - 타원곡선 페어링 기반 암호
        - P-384, P-521 이외의 소수체 타원곡선 기반 암호(예: ECDH P-256, ECDSA P-256, Ed25519)
    * 위 알고리즘 중 DSA, 사용 중단 권고된 Diffie-Hellman 그룹, 페어링 기반 암호가 가장 취약함
    * 타원곡선 암호는 NSA의 CSA와 NIST 및 CISA의 지침에 따라 신속히 전환해야 함
- [Accelerating Cryptographic Algorithm Transition Timelines](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)
    * 즉시
        - P-256, Ed25519를 포함한 384비트 미만의 곡선에서 정의되는 타원곡선 암호화/서명 비권장
        - FIPS 186 매개변수를 사용하는 Finite-field Diffie-Hellman, MQV 금지
    * 27.12.31. 이후
        - 위 타원곡선 암호화/서명 금지, 복호화/검증만 허용
    * 28.12.31. 이후
        - RSA, P-384 및 그보다 큰 곡선을 사용하는 타원 곡선 암호화 등 양자 공격에 취약한 기타 공개 키 알고리즘의 사용 비권장
    * 2032.12.31. 이후
        - 양자 공격에 취약한 공개 키 알고리즘은 전반 금지
- 동일 내용: [Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions)
    * 위 링크의 구체적인 타임라인: [Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions/timelines#cas-data)

##### 관련 문서

- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)
- [NCSC statement on algorithms requiring post-quantum cryptography migration](https://www.ncsc.gov.uk/news/statement-on-algorithms-requiring-post-quantum-cryptography-migration)

##### 유럽 반응

영국 NCSC는 미국 발표를 받아들이면서도 기존 전환 일정을 바꾸지 않음
* 2028년: 목표 설정, 암호 의존 시스템의 전반적 식별·평가, 초기 계획 수립
* 2031년: 핵심 자산에 대한 최우선 전환 완료, 인프라 준비, 계획 구체화
* 2035년: 모든 시스템·서비스·제품의 전환 완료

- 26.06.22 [EO 14412: Securing the Nation Against Advanced Cryptographic Attacks](https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks)
- 26.12.30 기사 [NSA names encryption at risk from AI, and much of the web relies on it](https://thenextweb.com/news/nsa-encryption-list-ai-p-256-nist-2027)

<br>
<br>
---

### 26.12.25 [Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

갑자기 제미나이도 암호 연구 지원 제한 건다고 발표함

- [Google adding ‘cryptanalysis safeguards’ to Gemini Neon and Carbon](https://9to5google.com/2026/12/27/gemini-neon-carbon-safeguards/)
- [Study finds AI chatbots abandon safe medical advice when users push back](https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/)

<br>
<br>
---


### 26.12.25 [CRYPTREC暗号リスト(電子政府推奨暗号リスト)](https://www.cryptrec.go.jp/list.html)

일본에서 정부기관 등이 정보시스템을 조달할 때 사용할 암호 기술을 선택하기 위해 참조해야 하는 목록의 개정안을 발표함

- 공개키 암호
    * 서명: DSA(NIST FIPS 186-5에서 폐지되었으나 유지), ECDSA, EdDSA, RSA-PSS, RSASSA-PKCS1-v1_5
    * 암호화: RSA-OAEP
    * 키 공유: DH, ECDH(MAC은 HMAC 또는 CMAC 한정)
- 대칭키 암호
    * 128비트 블록 암호: AES, Camellia
    * 스트림 암호: KCipher-2
- 해시 함수: SHA-256/384/512, SHA-512/256, SHA3-256/384/512, SHAKE128/256(해시 길이 256비트 이상)
- 암호 이용 모드: 암호화(CBC, CFB, CTR, OFB, XTS-스토리지 전용), 인증 포함(CCM, GCM-IV 96비트 권장)
- 기타: MAC(CMAC, HMAC), 인증 암호(ChaCha20-Poly1305), 엔티티 인증


| 기술 분류 | 암호 기술 | 보안 카테고리 | 비고 |
| --- | --- | --- | --- |
| 공개키 서명 | ML-DSA (44 / 65 / 87) | Cat. 1·2 / 3 / 5 | 가급적 65 또는 87 권장(장기 보호 데이터 강력 권장), 사전 해시판 포함 |
| 공개키 서명 | SLH-DSA (SHA2/SHAKE 192·256 [s/f]) | Cat. 3 / 5 | 사전 해시판 포함 |
| 공개키 키 공유 | ML-KEM (768 / 1024) | Cat. 3 / 5 | - |
| 블록 암호 | AES-192/256, Camellia-192/256 | Cat. 3 / 5 | 스트림 암호는 해당 없음 |
| 해시 함수 | SHA-384/512, SHA3-384/512, SHAKE256 | Cat. 4 / 5 | SHAKE256은 해시 길이 384비트 이상 |
| 이용 모드 / MAC / 인증 암호 | CBC, CFB, CTR, OFB, XTS, CCM, GCM / CMAC, HMAC / ChaCha20-Poly1305 | 조합 암호 준용 / Cat. 3·5 / Cat. 5 | HMAC 키 길이는 192비트 이상 |



<br>
<br>
---


### 26.12.25 (기업) PQC 전환 가이드 및 CBOM tool 공개


- [Post-quantum transition guide](https://pq.cryptography.consulting/)
- [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom)

<br>
<br>
---


### 26.12.22 [Congress of the United States Washington, DC 20515](https://financialservices.house.gov/uploadedfiles/2026_12_22_house_letter_to_financial_services_leaders.pdf)

- 금융 서비스 리더에게 PQC 즉시 전환을 촉구하는 서한
- 하원 상설특별정보위원회 위원장, 상설특별정보위원회 간사, 금융서비스위원회 위원장, 금융서비스위원회 간사가 서명함
- 명시된 기한, 알고리즘, 제재 조항이 없어으며, 법적 강제력이 있는 문서는 아닌 것으로 보임

* "We write to you as ... committees to underscore the urgency of the efforts that your institutions **should be undertaking to immediately transition** to post-quantum cryptography."
* 금융권에서 암호 전환이 지연되면 타 분야보다 큰 문제가 발생할 수 있음을 강조함
* 모든 규모의 기관이 협조적으로 전환에 참여할 것을 촉구하며, 기관 및 업계가 미정부로부터 지원을 받을 수 있도록 준비하겠다고 말함

관련 페이지

- [Press Releases - Intelligence and Financial Services Lawmakers Push Financial Services Industry to Urgently Embrace Post-Quantum Cryptography](https://financialservices.house.gov/news/documentsingle.aspx?DocumentID=411285)

<br>
<br>
---

### 26.12.22 [GitHub/Anthropics/crypto-notes](https://github.com/anthropics/crypto-notes)

Anthropics에서 깃헙에 크립토 노트를 공개함

- 222번까지 순차적으로 번호가 매겨진 노트들을 공개함
    * 고속 구현이나 PQC 표준 기계어 증명같은 응용 연구
    * 공개키 암호 기반문제에 관한 연구
    * 대칭키 암호 프리미티브에 관한 연구
    * MPC, SS, OT, 난독화 등에 대한 기반 연구
    * 순수 수학 및 계산 복잡도 관련 연구

- 암호학적으로 critical한 결과들을 (일부러) 발표하지는 않았다고 판단됨



<br>
<br>
---

### 26.12.03 [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)


- NSA가 국가안보 시스템(NSS)의 소유자, 운영자 및 공급업체에 PQC로의 전환을 즉각적으로 가속화할 것을 권고함
    - Frontier SI 기업들은 기존 시스템이 악용되기 전에 PQC 전환을 최우선 과제로 삼아야 함

#### 기업이 해야할 일의 제시

NSS의 소유자와 운영자는 CNSA 2.0(Commercial National Security Algorithm Suite 2.0)의 구현을 최우선으로 추진하고, 양자컴퓨터에 취약한 암호학적 의존성을 식별하며, 현대화 계획을 수립해야 함


다음 조치에 우선순위를 두어야 함

1. **암호학적 의존성(Cryptographic Dependencies) 목록화:** 공개키 알고리즘, 전자서명 및 펌웨어 검증 메커니즘을 포함한 암호학적 의존성을 조사하고 목록화
2. **양자내성 펌웨어 전자서명 및 Hardware Root of Trust 우선 적용:** 장비 도입 이후 업데이트가 어렵거나 불가능할 수 있으므로 해당 구성요소에 양자내성 기술을 우선 적용
3. **조달 요구사항에 CNSA 2.0 명시:** 장비 및 제품 조달 시 CNSA 2.0 요구사항을 명시하고, 적절한 검증을 거친 제품을 우선적으로 도입
4. **기존 배치 장비의 전환 계획 수립:** 이미 현장에 배치된 장비에 대한 전환 계획을 수립하며, 필요한 경우 하드웨어 교체도 포함
5. **Cryptographic Agility 확보:** 향후 알고리즘 업데이트를 지원할 수 있도록 충분한 연산 성능, 메모리 및 시스템 용량을 확보
6. **양자컴퓨터 취약 시스템 추적 및 보고:** 적용 가능한 요구사항에 따라 양자컴퓨터에 취약한 시스템을 추적·보고

또한 다음 PQC 준비 상태를 확인하고 위험 완화 조치를 시행할 때 후속 조치를 고려해야 함

- 1단계: 암호학적 의존성 목록화
- 2단계: 위험(risk) 평가
- 3단계: 우선순위 분류(triage) 및 조치 시행


* 펌웨어 전자서명과 Hardware Root of Trust는 추가적인 과제를 제기함
    - 이 구성요소에 사용되는 암호 알고리즘은 장비의 운용 수명 동안 업데이트하기 어려울 수 있기 때문
    - 장비 도입 단계에서 양자내성 보호 기능을 구현하지 못하면 지속적인 취약점이 발생하고, 비용이 많이 드는 하드웨어 교체가 필요해질 수 있음




#### [「Immediate Actions to Push Toward Post-Quantum」](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)

* EO 14412

조직들의 PQC 전환 과정이 완료되기 전 중단 단계에서 보안 수준을 향상시키기 위한 조치들을 제시함. 이때 quick wins를 기준으로 조치 순서를 결정함

1. 가시성 확보
    - 현재 암호가 사용되는 위치의 인벤토리 작성
2. TLS 및 서명 의존요소 갱신
    1) TLS 서비스를 승인된 암호 프로파일을 사용하는 TLS 1.3으로 전환
        - 가능하면 PQC 설정을 활성화
        - 하이브리드 키 교환이 필요하면 IETF RFC 10024 규격에 따라 설정
    2) PQC CA와 roots of trust 구축
    3) 인증서, PKI, 코드 서명 교체 또는 재구성
3. 필수 기능 활성화
    - PQC 활성화를 위한 소프트웨어·펌웨어 업데이트 및 업그레이드
    - 업그레이드할 수 없는 제품은 위험으로 기록하고 완화 계획으로 상향 보고
4. 개선 불가 대상의 격리
    - 업그레이드 불가 시스템 분류(triage) 및 잔존 취약 암호의 실시간 탐지 추가
    - 시스템 분리(segmentation)나 트래픽 경로 제한 등 격리 조치

본문에는 각 절차를 위한 보다 구체적인 행동 지침이 제시되어 있음

부록으로 권고 암호 알고리즘 목록을 명시함


##### 국내에서는 불안에 따른 선동으로 전환 일정에 대한 오보가 퍼지면서 정정 보도가 발표됨

- 26.12.10. [정부가 2031년으로 예정된 양자 내성 암호 전환 시점을 1년 앞당기기 위한 협의에 본격 착수했다는 내용은 사실이 아닙니다.](https://www.msit.go.kr/bbs/view.do?sCode=user&mId=309&mPid=208&bbsSeqNo=86&nttSeqNo=3186389)

근데 최근 상황보면 당기긴 해야 할 듯?


<br>
<br>
---



### 26.12.01 [Four papers on lattices: a Lean 4 formalization](https://github.com/anthropics/formal-math/tree/main/lattices)


1. Anthropic이 구조가 있는 LEW 문제를 푸는 Quasi-polynomial-time 알고리즘을 찾았다고 발표하며 깃허브에 논문 4편을 업로드함
    - 실행 시간은 rank $k$, 차수 $n$인 2의 거듭제곱 cyclotomic ring 위의 모듈 격자에서 $n^{\mathit{poly}(k)\cdot \log n}$이며, $k$를 고정하면 $n^{O(\log n)}$임
2. CIRG(Cryptography Incident Review Group)가 Anthropic으로부터 11월 16일에 결과를 공유받아 이를 평가함
    - 일부 Ring-LWE와 Module-LWE를 포함한 특정 모듈 격자 문제에 대해 Quasi-polynomial-time 알고리즘을 찾았다고 판단함
    - ML-KEM과 ML-DSA를 기준으로 보면, 새 공격은 기존 최선의 공격보다 훨씬 많은 계산을 요구하므로 효용이 없지만, 해당 공격을 개선함으로써 격자기반 암호의 공격 비용을 낮출 수 있다는 의견을 남김
    - CIRG는 안전성을 고려하여 수학적 기반이 서로 다른 스킴을 결합한 하이브리드 모드로 암호를 사용하길 권고함
    * 덧붙여, 해당 결과가 unstructured Lattice-based Cryptography 안전성을 지지한다고 봄
3. CRYSTALS 팀은 Anthropic으로부터 사전에 별도 연락을 받지는 못했으나, 논문의 결과가 ML-KEM과 ML-DSA에 치명적이지 않다는 결과를 확인 후 NIST pqc-porum 게시판에 상황을 알림
4. 현재까지 언급된 전문가들의 의견을 요약하면 다음과 같음
    - 논문의 증명은 큰 오류가 없을 것으로 보임
    - Falcon, plain LWE/SIS, ML-DSA가 기반으로 하는 Module-SIS에 대해서는 논문이 언급하지 않았음
    - 이 공격 기법이 양자 컴퓨터의 현실적 개발 이전에 실효성을 갖지 못함
    - 표준 지위 변경이나 전환 정책 데드라인에는 영향이 없을 것으로 예상
    * 표준 PQC에 대한 유의미한 공격기법이 아니며, 차세대 AI model에 대한 마케팅을 의심하는 의견이 있음
    * 논문 및 연구 모델 공개 절차가 명확하지 못한 지점에서 대중의 혼란을 야기했다는 지적이 있음
5. 전문가들은 뉴스를 통해 ML-KEM, ML-DSA의 사용에 문제가 없으나 QKD 등의 방식을 하이브리드로 사용하길 권고함
6. ONCD·NSA·CISA는 SI(super intelligence) 발전에 대한 공동 성명을 발표함
    - 현재 평가로는 즉각적이고 광범위한 암호체계 위협은 아니라고 판단함
    - AI 기술 발전에 대응하기 위한 사이버보안 역량 강화와 정부·AI 기업·핵심 인프라 기업 간 협력을 촉구함
7. NIST는 PQC 전환에 대한 표준 철회/수정 및 일정 변경은 없으나, 더 빠른 전환이 필요하다고 강조함
    - 최근 Anthropic이 발표한 연구가 PQC 안전성을 위협하지 않는다고 봄
    - AI를 사용하여 raw RSA 1024 서명에 대한 위조 공격을 실험적으로 성공했다는 점을 고려할 때 더 빠른 PQC 전환이 필요함
    - RSA와 ECC에 대한 철회 일정은 앞당길 것으로 예상함
8. Anthropic에서 널리 사용되는 암호체계의 보안을 깨기 위한 새로운 공격 방법을 개발하거나 그 보안 기반이 되는 수학적 문제를 해결하는 행위를 금지한다는 정책을 발표함


##### CRYSTALS 팀과 전문가 반응

- [Anthropic's quantum lattice algorithm](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/No-cfdfij_M/m/t3n__WBiBQAJ)
- [Upcoming Anthropic paper on module lattices: any details?](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/zr7Vj3wRr9A/m/_t2hLwWnBQAJ)


##### CIRG 블로그

- [Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1/)


##### NIST 블로그

- [NIST Statement on Implications of Recent Research on Cryptographic Security](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)

##### 관련 뉴스 기사

- [Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)
- [Anthropic's lattice cryptography papers: ML-KEM and ML-DSA still safe](https://codingislove.com/anthropic-lattice-cryptography/)
- [양자내성암호 위험해졌나? 앤트로픽, AI로 PQC 표준 기술 약점 찾아](https://www.boannews.com/news/articleView.html?idxno=147668)


- [Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [NSA urges faster encryption upgrades as AI discovery raises security risks](https://www.cnbc.com/2026/12/02/nsa-post-quantum-cryptography-ai-risk.html)



#### 26.12.05 [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)

- 최근 발표한 연구들이 PQC를 위협하지 않는다는 의견을 정리한 성명 공개.
- 굳이? 싶은 성명 발표 이후 오히려 커뮤니티 내에서 사람들의 반응이 좋지 않다.
- 전문가들은 정부에서 암호와 수학, AI 기술의 발전을 통제하는 것 자체에 반감을 가지는 것으로 보임


#### 26.12.08 [https://claude.com/changelog/cyber-safeguards-cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis)

``We're expanding our cyber safeguards and updating our Usage Policy to prevent new or improved ways to break widely used cryptography.``


#### 26.12.08 [AI safety can’t wait -- We need bold action now to protect the public](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)

- Microsoft는 ``AI 회사들의 자율 규제만으로는 부족하니, 사고가 나기 전에 정부가 법적 권한으로 개입해야 한다``는 의견을 밝히며. 다음 5 단계를 제안함
    1. 개발과 사용에 법적 제한
    2. 최신 모델에 대해 정부 평가 및 안전 규정 도입
    3. AI의 오용 방지를 위한 기술 도입 및 조치
    4. 사회의 회복탄력성과 대응 역량 구축
    5. 국제적 협력 강화
- 의회에 2027년 상반기 안에 초당적이고 포괄적인 AI 안전법을 통과시키라고 요구함







#### 26.12.09 [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

- 타원곡선에 대한 AI 공격 우려의 대응으로 NSA는 AI를 사용한 연구 자체를 막음. 이에 따라 Google, OpenAI, Anthropic은 AI 기반 암호 연구를 중단함
- 일시적인 제재는 암호학자들이 AI를 사용하여 암호 알고리즘을 분석하는 것을 막을 수 없음. 오히려 학계는 사용할 수 있는 AI 모델로 옮겨갈 것이고, 이는 기술 주도권의 이동을 불러올 것임

- NSA는 암호 알고리즘의 사용을 "~를 사용하면 안 됨"이 아닌 "~를 사용해야 함" 형식으로 제시함. 이때 기존에 사용하던 암호 알고리즘이 사용하면 안되는 알고리즘인지 확인하는 것은 개발·관라지의 몫임
    - 본 고의 저자는 해당 형식이 의도적이라고 바라봄
- 암호 알고리즘이나 파라미터 선택을 NSA의 권고에만 의존하는 것은 매우 위험하며, 독립적인 판단 하에 선택할 필요가 있음












<br>
<br>
---


### 26.10.27 [Transition to Post-Quantum Cryptography Standards | NIST IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547)


PQC 전환을 관리하고 안내하기 위한 보다 광범위한 전략으로써
기술 보고서 발표 (241112 초안의 완성본)

- 해당 보고서는 구체적인 방법을 명시하는 것이 아닌 방향성을 제시하고 구상을 설명함

- 코드 서명, 사용자 및 시스템 인증, 네트워크 보안 프로토콜, 이메일 및 문서 서명 및 암호화에 대한 use case를 제공함
- KEM과 서명에 대한 PQC-Classical Hybrid Protocol 구성 방향을 제시함
- Classical 암호 알고리즘에 대한 보안 강도별 PQC 전환 요구 일정을 안내함



**함께 볼 문서**

[NIST Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography)

<br>
<br>
---

### 26.05.14 [Nine Candidates Advance to the Third Round of the Additional Digital Signatures for the PQC Standardization Process](https://csrc.nist.gov/News/2026/nist-advances-9-candidates-to-the-3rd-round-of-pqc)


18개월간의 평가 기간을 거쳐 추가 PQC 디지털 서명 3라운드 후보 9종 선정

| FAEST (Symmetric) | MQOM (MPC-in-the-Head) | SNOVA (Multivariate) |
| HAWK (Lattice) | QR-UOV (Multivariate) | SQIsign (Isogeny) |
| MAYO (Multivariate) | SDitH (MPC-in-the-Head) | UOV (Multivariate) |


NIST IR 8610에 평가 기준과 선정 절차 설명
[NIST IR 8610: Status Report on the Second Round of the Additional Digital Signature Schemes for the NIST Post-Quantum Cryptography Standardization Process](https://csrc.nist.gov/pubs/ir/8610/final)

- 3라운드에서 각 후보는 스펙 및 구현물 업데이트를 제출할 예정임
- 3라운드 평가 및 검토 단계는 약 2년 동안 진행될 것으로 예상

- 2027년 늦봄에서 초여름 사이 제7회 NIST PQC 표준화 컨퍼런스 개최 예정


<br>
<br>
---

### 26.04.17 [Recommendation for Cryptographic Key Generation | NIST Releases Draft SP 800-133 Revision 3 for Comment](https://csrc.nist.gov/News/2026/recommendation-for-cryptographic-key-generation)

‘암호 키 생성 권고안’의 개정 초안(IPD) SP 800-133r3 공개

[NIST SP 800-133 Rev. 3 (Initial Public Draft): Recommendation for Cryptographic Key Generation](https://csrc.nist.gov/pubs/sp/800/133/r3/ipd)

주요 개정사항
- 비대칭 키 쌍 생성이 키 쌍 생성 과정에서 난수 도출 방법을 포함하도록 확장
- SHAKE, DRBG의 제한적 사용을 허용하는 새로운 “seed 확장” 방법 포함
- 대칭 키 생성을 위한 키 설정 옵션으로서 KEM, PQC 관련 내용 추가
- SP 800-90C에 부합하도록 난수 생성에 관한 문구 수정

의견 요청사항
- HSM 설계 관련: 위 요구사항이 루트 시드/비밀값을 사용하는 일반적인 관행 및 기존 시스템과 어떻게 부합하는가?
- PQC 구현 및 프로토콜: 이러한 요구사항이 키를 seed로 저장하는 방식 및 PQC 하이브리드 구현 수행과 어떻게 조화를 이루는가?


<br>
<br>
---


### 26.04.13 [NIST Releases Initial Public Draft (IPD) SP 800-230, Additional SLH-DSA Parameter Sets for Limited Signature Use Cases](https://csrc.nist.gov/News/2026/nist-releases-draft-sp-800-230)

보안 수준 1, 3, 5에 대한 6개의 추가 매개변수 세트를 명시함으로써 FIPS 205의 기술적 확장 제시
- 이러한 추가 세트는 소프트웨어, 펌웨어 및 디지털 인증서 서명과 같이 빠른 검증과 서명 크기 축소가 필요한 사용 사례에 특화되어 있음
- 서명 키당 $2^{24}$개의 서명으로 엄격한 한도를 설정함으로써 달성되므로, 이 세트들은 범용으로 사용할 수 없음


[NIST SP 800-230 (Initial Public Draft): Additional SLH-DSA Parameter Sets for Limited Signature Use Cases](https://csrc.nist.gov/pubs/sp/800/230/ipd)


<br>
<br>
---


### 26.01.27 [BSI TR-02102 Cryptographic Mechanisms](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html)

양자내성을 고려한 키 관리 문서 개정

- [BSI TR-02102-1: Cryptographic Mechanisms: Recommendations and Key Lengths](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.pdf?__blob=publicationFile&v=13)
- [BSI TR-02102-2: Use of Transport Layer Security (TLS)](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-2.pdf?__blob=publicationFile&v=10)
- [BSI TR-02102-3: Use of Internet Protocol Security (IPsec) and Internet Key Exchange (IKEv2)](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-3.pdf?__blob=publicationFile&v=9)
- [BSI TR-02102-4: Use of Secure Shell (SSH)](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-4.pdf?__blob=publicationFile&v=10)


<br>
<br>
---

### 26.01.23 [Product Categories for Technologies That Use Post-Quantum Cryptography Standards](https://www.cisa.gov/resources-tools/resources/product-categories-technologies-use-post-quantum-cryptography-standards)

CISA’s response to [Executive Order (EO) 14306](https://www.congress.gov/crs_external_products/IN/HTML/IN12570.html)

- [Post-Quantum Cryptography Initiative](https://www.cisa.gov/topics/risk-management/quantum)

<br>
<br>
---

### 26.01.06 [NIST to Update Special Publication 800-56A and Revise 800-56C](https://csrc.nist.gov/News/2026/nist-to-revise-key-establishment-recommendations)

PQC 표준화에 따른 키 설립 표준 개정

- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)
- [NIST SP 800-56C Rev. 2: Recommendation for Key-Derivation Methods in Key-Establishment Schemes](https://csrc.nist.gov/pubs/sp/800/56/c/r2/final)


<br>
<br>
---

### 25.12.19 [NIST CSWP 39: Considerations for Achieving Cryptographic Agility: Strategies and Practices](https://csrc.nist.gov/pubs/cswp/39/considerations-for-achieving-cryptographic-agility/final)

암호화 민첩성 Cybersecurity White Papers 발행

[NIST Publishes CSWP 39: Considerations for Achieving Crypto Agility](https://csrc.nist.gov/News/2025/considerations-for-achieving-crypto-agility)


<br>
<br>
---

### 25.12.05 [NIST SP 800-57 Rev. 6 (Initial Public Draft): Recommendation for Key Management: Part 1 – General](https://csrc.nist.gov/pubs/sp/800/57/pt1/r6/ipd)

PQC 표준화에 따른 키 관리 문서 개정

[Comment on Recommendation for Key Management: Part 1 – General | Initial Public Draft of SP 800-57 Part 1 Revision 6](https://csrc.nist.gov/News/2025/comment-on-sp-800-57pt1r6-initial-public-draft)

<br>
<br>
---

### 25.09.24-26 [6th PQC Standardization Conference](https://csrc.nist.gov/events/2025/6th-pqc-standardization-conference)

#### [NIST PQC Standardization Project](https://csrc.nist.gov/Presentations/2025/nist-pqc-project) Dustin Moody (September 24, 2025)

#### [SP 800-227: Recommendations for Key-Encapsulation Mechanisms](https://csrc.nist.gov/Presentations/2025/sp-800-227-recommendations-for-key-encapsulation-m) Gorjan Alagic (September 25, 2025)



<br>
<br>
---

### 25.09.18. [NIST Publishes SP 800-227](https://csrc.nist.gov/News/2025/nist-publishes-sp-800-227)

- [NIST SP 800-227: Recommendations for Key-Encapsulation Mechanisms](https://csrc.nist.gov/pubs/sp/800/227/final)

#### 25.07.29 PQC Hybrid 검증 안내 [발표](https://www.ncsc.go.kr/main/cop/bbs/selectBoardArticle.do?bbsId=CryptoNotice_main&nttId=213309&pageIndex=1&searchCnd2=)

- [암호모듈 구현 안내서](https://www.ncsc.go.kr/main/cop/bbs/selectBoardArticle.do?bbsId=CryptoNotice_main&nttId=221869&pageIndex=1&searchCnd2=) C.5 양자내성 암호를 활용한 하이브리드 방식

#### 800-227 4.6. Multi-Algorithm KEMs and PQ/T Hybrids

- [ETSI TR 103 966 v1.1.1.](https://www.etsi.org/deliver/etsi_tr/103900_103999/103966/01.01.01_60/tr_103966v010101p.pdf) 부록 A.3 교차 확인

<br>
<br>
---

### 25.07.29. [(수정) 양자내성암호 활용을 위한 하이브리드 검증 방식 안내](https://www.ncsc.go.kr/main/cop/bbs/selectBoardArticle.do?bbsId=CryptoNotice_main&nttId=213309&pageIndex=1&searchCnd2=)

[「암호모듈 구현안내서(GVI Part 1)」 개정 공지(2025.12.10부)](https://www.ncsc.go.kr/main/cop/bbs/selectBoardArticle.do?bbsId=CryptoNotice_main&nttId=221869&pageIndex=1&searchCnd2=)


<br>
<br>
---

### 25.03.11. [NISTIR 8545](https://csrc.nist.gov/pubs/ir/8545/final)

- [NEWS: NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption)

“Status Report on the Fourth Round of the NIST Post-Quantum Cryptography Standardization Process”

#### 공식 타임라인

![timeline]({{ '/assets/img/post/pqc_updates/250311_nistir_8545.png' | relative_url }})
<!-- ![timeline](../assets/img/post_pqc_updates/250311_nistir_8545.png) -->

#### HQC 선정

- 4라운드 후보로 선정된 알고리즘들은 NIST에서 판단하기에 모두 바로 표준으로써 사용 가능한 알고리즘들이었음
- 주요 평가 기준은 (1) 안전성 (2) 비용 및 성능 (3) 알고리즘 및 구현 특성으로 해당 기준에 따른 자세한 평가 내용은 다음과 같음
- (1) 안전성: 각 알고리즘은 서로 다른 안전성 수준을 가지며, NIST는 HQC의 안전성이 BIKE의 안전성보다 더 높은 신뢰도를 가진다고 봄
- (2) 비용 및 성능: 캡슐화 키와 암호문 크기 & 각 알고리즘의 계산 효율성(속도). HQC가 BIKE보다 더 빠르게 동작하며, McEilece는 구성 알고리즘간 속도의 차이가 매우 크기 때문에 범용성이 떨어짐. 키와 암호문의 크기는 HQC보다 BIKE가 효율적이며, 이는 McEilece보다도 나은 성능임. McEliece는 암호문은 작지만 캡슐화 키가 매우 커 TLS 1.3에 적절하지 않음
- (3) 구현 특성: McEliece를 솔루션으로 활용 가능한 환경에 대하여 요청했으나, 결과 보고가 많지 않았으며, 해당 환경을 위한 별도의 암호 자산 목록을 구성하는 방식은 PQC 전환 측면에서 암호화 민첩성을 제공하기 어렵게 만듦
- NIST의 표준화 목적은 일반적인 환경에서 활용 가능한 KEM을 사용할 수 있도록 하는 것으로 강력한 안전성과 범용성을 고려하여 HQC를 표준으로 선정함

결론

- NIST는 HQC가 ML-KEM과 충분한 상호 보완성을 가진다고 판단함. HQC는 ML-KEM과 다른 문제에 안전성을 기반하는 동시에 범용 앱에 대한 합리적 성능을 유지함
- BIKE 역시 비슷한 성질을 고려하여 표준화 후보로 선정되었으나, HQC와 유사한 기반 문제를 다루면서도 안전성은 더 낮다고 판단되어 표준으로 함께 선정하지 않음
- HQC의 표준화는 약 2년정도 소요될 것으로 예상함


<br>
<br>
---

### 24.11.12. [NISTIR 8547(Initial Public Draft): Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/ipd)


#### 4.1. NIST Cryptographic Algorithm Standards and Guidelines

- Acceptable: FIPS 또는 SP에 정의된 알고리즘 및 키 길이/강도가 관련 지침에 따라 사용이 승인됨
- Deprecated: 알고리즘과 키 길이/강도를 사용할 수는 있으나 일부 보안 위험이 존재함 (데이터 중요도에 따라 사용 결정)
- Disallowed: 해당 알고리즘, 키 길이/강도, 매개변수 집합 또는 체계가 명시된 목적에 더 이상 허용되지 않음
- Legacy use: 알고리즘, 체계 또는 매개변수 집합이 이미 보호된 정보(예: 암호문 데이터의 복호화 또는 디지털 서명의 검증)를 처리하는 데에만 사용될 수 있음

Table 1: Post-Quantum Security Categories

| **Security Category** | **Attack Type** | **Example** |
| --- | --- | --- |
| 1 | Key search on a block cipher with a 128-bit key | AES-128 |
| 2 | Collision search on a 256-bit hash function | SHA-256 |
| 3 | Key search on a block cipher with a 192-bit key | AES-192 |
| 4 | Collision search on a 384-bit hash function | SHA3-384 |
| 5 | Key search on a block cipher with a 256-bit key | AES-256 |

Table 2: Quantum-vulnerable digital signature algorithms

| **Digital Signature Algorithm Family** | **Parameters** | **Transition** |
| --- | --- | --- |
| **ECDSA**  [FIPS186] | 112 bits of security strength | *Deprecated* after 2030  *Disallowed* after 2035 |
|  | ≥ 128 bits of security strength | *Disallowed* after 2035 |
| **EdDSA**  [FIPS186] | ≥ 128 bits of security strength | *Disallowed* after 2035 |
| **RSA**  [FIPS186] | 112 bits of security strength | *Deprecated* after 2030  *Disallowed* after 2035 |
|  | ≥ 128 bits of security strength | *Disallowed* after 2035 |

Table 3: Post-quantum digital signature algorithms

| **Digital Signature Algorithm Family** | **Parameter Sets** | **Security Strength** | **Security Category** |
| --- | --- | --- | --- |
| **ML-DSA**  [FIPS204] | ML-DSA-44 | 128 bits | 2 |
|  | ML-DSA-65 | 192 bits | 3 |
|  | ML-DSA-87 | 256 bits | 5 |
| **SLH-DSA**  [FIPS205] | SLH-DSA-SHA2-128[s/f], SLH-DSA-SHAKE-128[s/f] | 128 bits | 1 |
|  | SLH-DSA-SHA2-192[s/f], SLH-DSA-SHAKE-192[s/f] | 192 bits | 3 |
|  | SLH-DSA-SHA2-256[s/f], SLH-DSA-SHAKE-256[s/f] | 256 bits | 5 |
| **LMS, HSS**  [SP800208] | With SHA-256/192, With SHAKE256/192 | 192 bits | 3 |
|  | With SHA-256, With SHAKE256 | 256 bits | 5 |
| **XMSS, XMSS^MT**  [SP800208] | With SHA-256/192, With SHAKE256/192 | 192 bits | 3 |
|  | With SHA-256, With SHAKE256 | 256 bits | 5 |

Table 4: Quantum-vulnerable key-establishment schemes

| **Key Establishment Scheme** | **Parameters** | **Transition** |
| --- | --- | --- |
| **Finite Field DH and MQV**  [SP80056A] | 112 bits of security strength | *Deprecated* after 2030  *Disallowed* after 2035 |
|  | ≥ 128 bits of security strength | *Disallowed* after 2035 |
| **Elliptic Curve DH and MQC**  [SP80056A] | 112 bits of security strength | *Deprecated* after 2030  *Disallowed* after 2035 |
|  | ≥ 128 bits of security strength | *Disallowed* after 2035 |
| **RSA**  [SP80056B] | 112 bits of security strength | *Deprecated* after 2030  *Disallowed* after 2035 |
|  | ≥ 128 bits of security strength | *Disallowed* after 2035 |

Table 5: Post-quantum key-establishment schemes

| **Key Establishment Scheme** | **Parameter Sets** | **Security Strength** | **Security Category** |
| --- | --- | --- | --- |
| **ML-KEM**  [FIPS203] | ML-KEM-512 | 128 bits | 1 |
|  | ML-DSA-768 | 192 bits | 3 |
|  | ML-DSA-1024 | 256 bits | 5 |

Table 6: Block ciphers

| **Block Cipher** | **Parameter Sets** | **Security Strength** | **Security Category** |
| --- | --- | --- | --- |
| **AES**  [FIPS197] | AES-128 | 128 bits | 1 |
|  | AES-192 | 192 bits | 3 |
|  | AES-256 | 256 bits | 5 |

Table 7: Hash functions and XOFs

| **Hash/XOF Algorithm Family** | **Variants** | **Collision Security Strength** | **Collision Security Category** | **Preimage Security Strength** | **Preimage Security Category** |
| --- | --- | --- | --- | --- | --- |
| **SHA-1**  [FIPS180] | SHA-1 | 80 bits | < 1 | 160 bits | 1 |
| **SHA-2**  [FIPS180] | SHA-224, SHA-512/224 | 112 bits | < 1 | 224 bits | 3 |
|  | SHA-256, SHA-512/256 | 128 bits | 2 | 256 bits | 5 |
|  | SHA-384 | 192 bits | 4 | 384 bits | 5 |
|  | SHA-512 | 256 bits | 5 | 512 bits | 5 |
| **SHA-3**  [FIPS202] | SHA3-224 | 112 bits | < 1 | 224 bits | 3 |
|  | SHA3-256 | 128 bits | 2 | 256 bits | 5 |
|  | SHAKE128 | 128 bits | 2 | 128 bits | 2 |
|  | SHA3-384 | 192 bits | 4 | 384 bits | 5 |
|  | SHA3-512 | 256 bits | 5 | 512 bits | 5 |
|  | SHAKE256 | 256 bits | 5 | 512 bits | 5 |

<br>
<br>
---

### 24.10.24. [NISTIR 8528](https://csrc.nist.gov/pubs/ir/8528/final)

“Status Report on the First Round of the Additional Digital Signature Schemes for the NIST Post-Quantum Cryptography Standardization Process”

##### [Table 1]

22.07, 서명 포트폴리오 다양화를 위해 추가 전자서명 모집함을 공고.

이미 격자 기반 서명 방식 두 가지가 표준화되었기 때문에, 격자를 사용하지 않는 추가 범용 서명 방식과 짧은 서명과 빠른 검증 속도를 갖춘 서명 방식에 특별한 관심을 표명

22.09, call for proposal 발표

23.06, 50개 패키지 접수

23.07, 40개가 1차 라운드 후보로 승인

- *1차 후보 결정 기준: C 코드 구현, KAT, 서면 사양서, 필수 지적 재산권 진술서 등 (안전성, 성능, 알고리즘 및 구현 등은 고려하지 않음)**

24.04, 5차 NIST PQC 표준화 컨퍼런스

24.10, 14개의 서명 알고리즘을 2차 라운드 후보로 선정

- 2*차 후보 결정 기준: 안전성, 성능, 기반 문제 등의 알고리즘 특성*
- *격자 기반은 CRYSTALS-Dilithium과 Falcon 모두보다*

*적어도 하나의 압도적 성능 우위 제공*

- *비격자 기반은 SPHINCS+보다 적어도 하나의 압도적 성능 우위 제공*

25.01.17 개선 패키지 제출 마감 (해당 패키지로 평가)

25.09 NIST PQC 표준화 컨퍼런스 예정

2026 3라운드 평가를 위한 결선 진출자 선정

#### [Table 2] 굵은 글씨가 2라운드 선정 알고리즘

| 기반문제 | 알고리즘 |  |
| --- | --- | --- |
| Code-Based | **CROSS** |**LESS** |
|| Enhanced pqsigRM | MEDS|
|| FuLeeca | WAVE |
| Lattice-Based | EagleSign | **HAWK**|
|| EHTv4 | HuFu|
|| HAETAE | Raccoon|
||| SQUIRRELS |
| MPC-in-the-Head | Biscuit |**PERK**|
|| **Mirath**(MIRA + MiRitH) |**RYDE**|
|| **MQOM** | **SDitH** |
| Multivariate | 3WISE | **QR-UOV**|
||DME-Sign | **SNOVA**|
|| HPPC | TUOV |
|| **MAYO** | **UOV** |
|| PROV | VOX |
| Other | ALTEQ | PREON |
|| eMLE-Sig 2.0 | Xifrat1-Sign.I |
|| KAZ-SIGN | |
| Symmetric-Based | AIMer |**FAEST**|
|| Ascon-Sign |  SPHINCS-alpha |
| Isogeny-Based | **SQIsign** |  |

*제출 문서 기준으로 평가함*

#### **선정기준**

**선정기준1.  안전성**

EUF-CMA 안전성, 보안 강도 1,2와 가능한 3 충족 및 4,5 중 하나 이상 만족, 부채널 공격과 오류주입 공격등에 대한 저항성, 프로토콜 호환성

**선정기준2. 성능 및 비용**

- 공개 키와 서명의 크기
- 서명 및 검증 연산의 계산 효율성, 키 생성의 계산 효율성 (= 속도)
- 메모리: SW 구현을 위한 RAM 사용량과 HW 구현을 위한 게이트 수

**선정기준3. 활용 유연성**

플랫폼 호환성, 병렬처리 가능성

**선정기준4. 지적 재산권**

#### **[2라운드 알고리즘 선정 이유]**

| --- | --- |
| CROSS | SLH-DSA보다 나은 성능을 보이는 비격자 기반 방식 안전성에 집중한 버전과 성능에 집중한 버전으로 나뉨. 모든 매개변수 집합에서 공개 키가 작고, SLH-DSA와 비슷한 검증 속도를 보임. 키 생성은 ML-DSA와 유사한 정도로 매우 빠르고, 서명 시간도 SLH-DSA보다 나음 |
| LESS | LESS signatures are smaller than SLH-DSA with much larger public keys. 최근 동일한 공개 키 크기에서 더 작은 서명을 생성하는 방법이 제안되어 개선의 여지가 있음. 안전성 추가 검증 필요 |
| HAWK | Falcon과 문제 구성 및 성능이 유사하지만, 키 및 서명 크기 측면에서 더 우수하며, 부동소수점 연산 없이 구현 가능함. 단, Falcon보다 안전성 연구가 덜 이뤄짐 |
| Mirath | 1라운드의 두 알고리즘은 SLH-DSA와 Falcon 사이의 키 크기를 갖는 매개변수 세트를 제공하며, 서명 크기는 SLH-DSA와 유사함. 키 생성 성능은 ML-DSA와 유사하며, 서명 및 검증 성능은 ML-DSA와 Falcon 사이에 위치함. 두 알고리즘 통합으로써 서명 크기가 개선될 것으로 예상되며, 기본적인 안전성 가정은 변하지 않을 것으로 보임 |
| MQOM | 매우 작은 공개 키. 서명 크기는 ML-DSA와 SLH-DSA 사이의 중간 크기. 성능 트레이드오프와 서명 크기가 개선될 것으로 기대됨 |
| PERK | ML-DSA보다 느리고 SLH-DSA와 비슷한 속도일 것으로 예상. PERK 서명의 크기는 ML-DSA보다 크지만 SLH-DSA보다는 상당히 작을 것으로 예상. 안전성 보완 연구 필요 |
| RYDE | MPCitH 및 VOLEitH 서명 방식 범주에서 경쟁력 있는 성능을 보여주었으며, 특히 최근 개선 사항을 고려하여 선정 |
| SDitH | 전체적인 성능은 SLH-DSA보다 우수하지만, ML-DSA나 Falcon보다는 떨어짐. 매우 작은 키. SLH-DSA의 작고 빠른 매개변수 집합 사이에 위치하는 서명 크기. 추가적인 안전성 분석 및 성능 개선을 기대함 |
| UOV | 짧은 서명과 매우 빠른 서명 및 검증 속도. 오랜 기간 수행된 안전성 검증. 단, 단점은 공개 키의 크기. 제출 패키지는 공개 키 크기와 검증 속도 간의 절충안을 제공하지만, 작은 공개 키조차도 상당히 큼. 작은 서명, 빠른 검증, 그리고 키의 오프라인 전송이 필요한 애플리케이션에 적용될 것으로 예상. 비판적 안전성 분석 추가 연구 필요 |
| MAYO | UOV에 비해 공개 키 크기를 크게 줄이면서 UOV의 작은 서명 크기를 유지. UOV만큼 빠르지는 않지만, 그래도 매우 효율적 |
| QR-UOV | 공개 키가 UOV에 비해 50% 더 작음. QR-UOV의 성능은 UOV보다 느리지만 여전히 경쟁력 있음. 단, 구조 및 안전성에 대한 연구 필요 |
| SNOVA | UOV에 비해 훨씬 작은 공개 키(MAYO와 비슷하거나 약간 작음), 제출 알고리즘 중 암호 분석에 대해 가장 작은 공개 키임. 상대적으로 빠른 성능 유지. MAYO보다 약간 느리지만 비슷한 범위의 속도. 안전성은 약간 의문 |
| FAEST | 유사한 MPCitH 방식에 비해 서명 크기가 상당히 작음. 이론적 안전성은 대칭 키 가정에만 기반하고 있지만, 해당 속성을 가진 대부분의 다른 방식, 특히 SLH-DSA보다 성능이 훨씬 뛰어남. 단, 성능은 ML-DSA와 FN-DSA 같은 격자 기반 방식과는 경쟁력이 없음 |
| SQIsign | 알려진 공격들에 저항성을 가짐. 1차 라운드 후보들 및 ML-DSA와 Falcon을 포함한 모든 방식 중에서 가장 작은 공개 키와 서명 크기. 서명 및 검증의 계산 효율성 측면에서, 매우 느리지만, 검증은 서명보다 훨씬 빠름 |

<br>
<br>
---

### 24.10.21. [NIST SP 800-131A Rev. 3 (Initial Public Draft): Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r3/ipd)

PQC 표준 및 해시함수 표준 반영을 위한 개정

<br>
<br>
---

### 24.08.13. [Announcing Approval of Three Federal Information Processing Standards (FIPS) for Post-Quantum Cryptography](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved)

- [FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204, Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205, Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)

<br>
<br>
---

### 23.02.07. [NIST Selects ‘Lightweight Cryptography’ Algorithms to Protect Small Devices](https://www.nist.gov/news-events/news/2023/02/nist-selects-lightweight-cryptography-algorithms-protect-small-devices)

- 양자 컴퓨팅 시대에 IoT 환경에서 보다 높은 안전성을 제공하기 위한 경량암호 [공모전](https://csrc.nist.gov/projects/lightweight-cryptography) 진행 ('18.08~'23.02)
- Ascon 선정: AEAD, hashing 제공
    - 저자들은 양자 키 암호 저항성을 주장했으나, 평가 결과 이는 달성하지 못한 것으로 밝혀짐
- 2025.08.13. 표준문서 [NIST SP 800-232, Ascon-Based Lightweight Cryptography Standards for Constrained Devices: Authenticated Encryption, Hash, and Extendable Output Functions](https://csrc.nist.gov/pubs/sp/800/232/final) 발행

<br>
<br>
---

### 22.07.05. [PQC Standardization Process: Announcing Four Candidates to be Standardized, Plus Fourth Round Candidates](https://csrc.nist.gov/News/2022/pqc-candidates-to-be-standardized-and-round-4)

PQC 표준화 공모전 표준 알고리즘 당선 공지