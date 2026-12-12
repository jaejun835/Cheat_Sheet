# SearchSploit

Exploit-DB의 로컬 목록에서 공개 exploit과 PoC를 검색하고 코드를 확인하는 도구다. `searchsploit`은 **검색·복사 도구**이며, 결과를 찾았다고 취약점이 확인되거나 코드가 실행되는 것은 아니다.

---

## 1. 검색

```bash
# 키워드로 검색
searchsploit <검색어>

# 검색 결과에 Exploit-DB ID 표시
searchsploit --id <검색어>

# 제목만 검색해 경로에서 일치한 결과 제외
searchsploit -t <검색어>

# CVE 번호로 검색
searchsploit --cve <YYYY-NNNN>

# 로컬 목록 업데이트
searchsploit -u

# 사용 가능한 옵션 확인
searchsploit -h
```

검색어 여러 개를 쓰면 **모든 검색어와 일치하는 결과**를 찾는다. 결과가 없으면 검색어를 줄여서 다시 찾고, 로컬 목록이 오래됐다면 업데이트한다.

---

## 2. 결과에서 확인할 것

검색 결과의 `Title`은 exploit 설명이고, `Path`는 로컬 Exploit-DB 안의 파일 위치다. Exploit-DB ID, CVE 번호, Metasploit 모듈 경로는 서로 다른 식별자이므로 혼동하지 않는다.

코드를 사용하기 전에 다음을 확인한다.

- 실제 대상과 exploit의 영향 범위가 맞는가
- 인증이나 특정 설정이 필요한가
- 정보 확인용 PoC인지, 파일 변경이나 명령 실행을 수행하는 코드인가
- 독립 실행형 코드인지, 다른 도구에 등록해야 하는 모듈인가

검색 결과의 제목이나 버전만으로 취약 여부를 확정하지 않는다. 배포판 보안 패치나 서버 설정에 따라 결과가 달라질 수 있다.

---

## 3. 코드 위치 확인·열람·복사

```bash
# 로컬 exploit 파일의 전체 경로 확인
searchsploit -p <EDB-ID>

# 코드를 읽기 전용으로 열기
searchsploit -x <EDB-ID>
# 페이지에서 나갈 때 q

# 현재 작업 디렉터리로 파일 복사
searchsploit -m <EDB-ID>

# 복사 위치와 파일 형식 확인
pwd
ls -la
file <복사된파일>
```

`-m`은 **로컬 Exploit-DB 파일을 현재 디렉터리로 복사**한다. 인터넷에서 다운로드하거나 exploit을 실행하는 명령이 아니다. `-x`로 먼저 코드를 읽고, 수정하거나 별도로 실행해야 할 때 `-m`으로 복사한다.

```bash
# Exploit-DB 웹페이지 주소 출력
searchsploit -w <검색어>
```

`-w`도 파일 다운로드가 아니라 원본 페이지 주소를 보여주는 옵션이다.

---

## 4. 복사한 파일 사용 전

```bash
# 파일 첫 부분의 설명·사용법 확인
head -n 80 <복사된파일>

# 코드에서 인자와 필수 조건 찾기
grep -nEi 'usage|argument|option|username|password|target|port' <복사된파일>
```

파일 확장자만 보고 실행 방법을 결정하지 않는다. `.rb`는 Ruby 파일이라는 뜻이며, 독립 실행형 코드일 수도 있고 Metasploit 모듈일 수도 있다. 코드에 `class MetasploitModule`처럼 Metasploit 구조가 있으면 해당 도구에 모듈로 등록해서 사용한다.

**SearchSploit의 목록과 Metasploit의 모듈 목록은 별개다.** SearchSploit에서 파일이 검색돼도 Metasploit의 `search`에 자동으로 나타나지 않는다. 외부 모듈 등록 방법은 [Metasploit](metasploit.md)에 정리한다.

---

## 문제 해결

| 증상 | 확인할 것 |
| --- | --- |
| 검색 결과가 없음 | 검색어를 줄이고 `searchsploit -u`로 로컬 목록 확인 |
| `-m` 후 파일을 못 찾음 | `pwd`, `ls -la`로 현재 작업 디렉터리 확인 |
| Metasploit에서 검색되지 않음 | 해당 파일이 Metasploit에 별도로 등록됐는지 확인 |
| 코드를 실행해도 동작하지 않음 | 코드의 사용법·인증 조건·대상 설정·영향 범위 확인 |

참고: [SearchSploit 공식 매뉴얼](https://www.exploit-db.com/searchsploit)
