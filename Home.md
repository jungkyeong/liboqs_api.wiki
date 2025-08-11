## 구성
1. KEM 키 생성, 캡슐화, 디캡슐화
2. ML-DSA 키 생성, 서명, 검증
3. 메모리 zero out

## 설치
1. 의존성 설치
* sudo apt install build-essential cmake ninja-build libssl-dev 
2. liboqs 소스 다운로드
* git clone -b main https://github.com/open-quantum-safe/liboqs.git
* cd liboqs 
3. 빌드 디렉토리 생성 및 설정
*  mkdir build && cd build
* cmake -GNinja -DCMAKE_INSTALL_PREFIX=/usr/local .. 
4. 컴파일 및 설치
* ninja 
* sudo ninja install
5. 라이브러리 경로 및 업데이트
* sudo ldconfig
6. 설치 확인 테스트 (다음과 같이 c 파일 생성 후, 실행)

#include <oqs/oqs.h> 
#include <stdio.h> 
int main() { printf("liboqs version: %s\n", OQS_VERSION_TEXT); return 0; }

`gcc -o test test.c -loqs`





