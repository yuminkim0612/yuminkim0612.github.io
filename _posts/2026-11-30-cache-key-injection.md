---
title: "컨퍼런스 리뷰 보고서: Cache Key Injection"
date: 2026-11-30 01:30:00 +0900
categories: ["논문/컨퍼런스"]
tags: [Web Security]
---

**컨퍼런스 영상링크: [Cache Key Injection](https://www.youtube.com/watch?v=fWajRG0n8ak)**

## 1. Web Cache

- 서버의 응답을 임시로 저장하고 동일한 요청이 들어오면 재사용하는 기술
- 응답 속도 향상 및 서버 부하 감소

**Cache Key**

- 캐시에 저장된 응답을 식별하기 위한 값
- Scheme, Host, URI, Header, Cookie 등을 조합하여 생성
- Keyed Value: 캐시 키에 포함되는 값
- Unkeyed Value: 캐시 키에 포함되지 않는 값

## 2. Cache Key Injection

- 캐시 키를 구성하는 요소들의 경계가 명확하지 않을 때 발생하는 취약점
- 서로 다른 요청이 동일한 캐시 키를 생성하는 문제를 이용

ex)

- "AB" + "C" → "ABC"
- "A" + "BC" → "ABC"

입력값은 서로 다르지만 결과가 동일하므로 서버가 서로 다른 요청을 동일한 요청으로 판단할 수 있음.

기존 Cache Poisoning은 주로 Unkeyed Value를 이용하지만, Cache Key Injection은 Keyed Value 자체를 이용한다는 것에서 차이가 있음.

## 3. 주요 공격 유형

### Web Cache Deception

- 캐시에 저장된 민감한 정보를 비인가 사용자가 획득하는 공격
- 캐시 키가 동일하게 생성되면 접근이 제한된 페이지의 응답이 외부 사용자에게 노출될 수 있음

### Cache Poisoning & DoS

- 잘못된 응답을 캐시에 저장하는 공격
- 정상 페이지 대신 오류 페이지가 캐시에 저장됨
  => 이후 다른 사용자가 해당 페이지에 접속해도 오류 페이지만 표시되어 서비스를 정상적으로 이용할 수 없게 됨

### Bypassing Edge Cache

- Cloudflare와 같은 CDN이 존재하더라도 원본 서버의 캐시 취약점은 남아 있을 수 있음
- Edge Cache와 Origin Cache의 보안 설정을 모두 확인해야 함

### Stored XSS

- Host Header Injection과 Cache Key Injection이 결합된 사례
- 변조된 응답이 캐시에 저장되면서 정상 사용자에게도 악성 스크립트가 전달될 수 있음
- 데이터베이스가 아닌 캐시에 변조된 응답이 저장된다는 특징이 있음

## 4. 대응 방안

- 캐시 키 구성 요소 사이에 구분자 사용
- 구분자가 입력값에 포함되는 경우도 고려
- 각 구성 요소를 개별적으로 hashing한 후 결합
- 캐시 키 생성 과정 및 Nginx 설정 점검

## 5. 느낀 점

캐시 키를 생성하는 단순한 문자열 결합 과정에서도 보안 취약점이 발생할 수 있다는 것이 신기했다.
또한 접근 제어가 설정되어 있더라도 캐시 설정에 따라 민감한 정보가 노출될 수 있다는 점에서 애플리케이션뿐만 아니라 서버의 설정도 중요하다는 것을 알게 되었다.
